---
title: "Qwen4-35B-A3B vs. Qwen3.8-27B on a Single L40S"
description: "I compared Qwen4-35B-A3B and Qwen3.8-27B on four coding tasks on one 48GB GPU. Here are the speed and accuracy numbers, why I picked a 6-bit quant over 3-bit, and what I checked after switching my server to Qwen4."
lang: en
translationKey: qwen4-vs-qwen38-l40s-agentic-test
tags:
  - ai-llm
pubDate: 2026-12-24
draft: false
---

**What you'll get from this post**

- Measurements from running Qwen4-35B-A3B and Qwen3.8-27B through the same four coding-agent tasks on one 48GB GPU (an L40S). Decoding (generating tokens) on short prompts went from 16.8 to 108-137 tokens per second, and the time to finish all four tasks dropped from about 1,650 seconds to about 75.
- Why I saw no reason to use a 3-bit quant with 48GB available, with a table of the error at each quantization level.
- How the test harness grades models with hidden tests, and why I threw out one of those tests.
- Numbers from running the same model on vLLM, and why I didn't adopt it.

**Good fit:** you run a coding-agent model on your own GPU server, or you're planning to.

**Keep in mind:** there are only four tasks. Qwen3.8 ran each one once and Qwen4 ran each one five times. The two models also used different inference engines and quantization, so read this as my old setup against my new one, not as a pure model comparison.

I use one [g6e.xlarge](https://aws.amazon.com/ec2/instance-types/g6e/) in the AWS Seoul region (an L40S with 48GB) as the backend for my personal agent and coding tools. Until early December it ran Qwen3.8-27B-Uncensored-FP8 on [vLLM](https://vllm.ai/). That's a fine-tuned dense model, which computes all 27B parameters for every token, quantized to FP8. In August I measured decoding at 16.8 tokens per second, and prefill (processing the input) took 87.7 seconds for a 180k-token prompt. Agents reread long conversations over and over, so that speed was my biggest complaint.

Then I read that Qwen4-35B-A3B was out, and that even a 3-bit quant ran well on this instance type. I asked [Claude Code](https://claude.com/product/claude-code) to research the model, set it up on the server, and compare it with the one I had. Claude Code did the research, the draft configuration, the tests, and the runs. I decided at each stage whether to go on.

## What Qwen4-35B-A3B is

[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) is a Mixture of Experts (MoE) model released under Apache 2.0 in early December. It has 35B parameters in total but only computes 3B of them for each token. The native context is 1M tokens. Of its 40 layers, 30 use linear attention (Gated DeltaNet) and 10 use sparse attention, which keeps the KV cache small. That cache is the model's memory of earlier tokens, and it normally grows with context. On my server, adding 131,072 tokens of context cost about 3GB of VRAM.

It also has an n-gram embedding table with 20 billion parameters, called the engram. The table doesn't have to sit on the GPU, because the server can read the rows it needs from disk. So the model takes far less GPU memory than its file size suggests.

## Why I picked 6-bit over 3-bit

The case for 3-bit came from the model card of [ISTA-DASLab's GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF), which says its IQ3_XXS build reaches 100.2% of the base model's score. But the authors measured that themselves, and two of the agent benchmarks ran with a single seed.

[Unsloth's Qwen4 guide](https://unsloth.ai/docs/models/qwen4) publishes the error at each quantization level. KL divergence measures how far the quantized model's output distribution drifts from the reference model, so lower is better.

| Quant | Mean KL divergence | Eval accuracy (vs. original) |
|---|---|---|
| UD-IQ3_XXS | 0.0760 | 94.8% (-0.5) |
| UD-Q4_K_XL | 0.0375 | 95.0% (-0.3) |
| UD-Q6_K | 0.0259 | 95.3% (0.0) |

On accuracy alone, 3-bit only loses half a point, and it can be a sensible choice if you're short on memory. But the error keeps shrinking as you add bits, and my card had room. UD-Q6_K has 29.19GB of weights and a 21.76GB engram table. With the table on disk, only about 30GB goes to the GPU. At a 131,072-token context it used 29.4GB of VRAM, or 31.1GB with MTP, which I explain below. **On a 48GB card, I saw no reason to go down to 3-bit.**

## Running it on llama.cpp

My server was already on vLLM, but when we started on December 9, the documentation we found didn't cover enough of the vLLM setup for Qwen4. Unsloth's quantized files, in GGUF format, had a documented path on [llama.cpp](https://github.com/ggml-org/llama.cpp), so we tried that first.

Claude Code drafted a docker compose file, then checked each flag against `llama-server --help` on the server. The model files are about 51GB and the EBS volume had 53GB free, so the first download went to the instance's local NVMe drive. That drive is wiped when the instance stops, so a permanent setup needs the files on a persistent volume.

## Speed

These runs used a 131,072-token context, a KV cache reduced to 8 bits (q8_0), and one request at a time.

| | Before (Qwen3.8, vLLM) | Qwen4 UD-Q6_K | Qwen4 + MTP |
|---|---|---|---|
| Decode, short prompt | 16.8 tok/s | 108 tok/s | 137 tok/s |
| Decode, ~89k context | about the same | 78 tok/s | 109 tok/s |
| Prefill | 87.7 s for 180k tokens | 15.8 s for ~89k tokens | 17.5 s for ~89k tokens |

The "before" numbers are from August 15 and used the official Qwen3.8 checkpoint. I didn't remeasure them on the fine-tuned version. MTP (Multi-Token Prediction) lets the model guess several tokens ahead and accept the ones that turn out right. With two guesses at a time, short coding answers came out about 27% faster. Prefill didn't get faster with MTP.

## Four tasks, graded by hidden tests

Speed doesn't help if the answers are wrong, so I had Claude Code write four coding tasks. The model gets a bash tool and a file-writing tool. When it says it's done, hidden tests grade the result. Every command the model runs stays inside a Docker container with no network. To make sure the grading was sound, Claude Code also wrote a reference solution for each task and confirmed that the starter code failed the tests and the reference passed.

- **TTL cache fix:** repair a cache whose expiry, recency order, and refresh rules don't match the spec.
- **Expression calculator:** implement precedence, exponents, unary signs, function calls, and error handling from scratch.
- **Lexicographic topological sort:** order items by their dependencies, always taking the smallest available item first. It has to report the path of any cycle and handle a 100,000-node chain within 5 seconds.
- **Monthly CSV totals:** get the sums right in a file with two date formats, commas inside quotes, refunds, and broken rows.

| Task (hidden tests) | Qwen3.8-27B (1 run) | Qwen4 UD-Q6_K (5 runs) |
|---|---|---|
| TTL cache (13) | 13/13, 399 s | all 5 passed, 16-45 s |
| Calculator (16) | 16/16, 173 s | all 5 passed, 14-36 s |
| Topological sort (10) | 10/10, 889 s | all 5 passed, 13-56 s |
| CSV totals (9) | 8/9, 186 s | 2 full passes, the rest 8/9 or 6/9 |

Qwen3.8 needed about 1,650 seconds for the full set and Qwen4 about 75. In an earlier trial run that isn't in the table, Qwen4 scored 9/10 on the topological sort, so it isn't perfect every time.

Both models missed the CSV test for broken rows. That test treats `1e3` as not a number, but the spec we gave the models never said so. The test was ambiguous, so I left it out of my decision. One Qwen4 run also missed two other CSV tests. Qwen4 may be a bit less reliable on messy input, but five runs can't settle that.

## What I checked after switching

Accuracy was similar and the speed gap was large, so I made Qwen4 the server's default model. The first comparison had left some questions open, and we answered most of them during the switch and the days after.

- **Engram table on EBS:** I was worried that disk reads would slow decoding on a network volume. With the table on the persistent EBS volume, decoding ran at 141 tokens per second, the same level as local NVMe.
- **Reusing long prompts:** agents resend the same opening text again and again, so this matters a lot. A 35.7k-token prompt took 6.8 seconds the first time and 0.27 seconds when sent again unchanged. If only part of that opening changes, it can still be slow, because llama.cpp doesn't support `--cache-reuse` for this model. I haven't measured that case.
- **Idle shutdown:** the script that stops the server when it's idle was reading vLLM's metric names, so it had to learn llama.cpp's too. Without the fix, it could have shut the server down while I was using it.
- **Larger context:** I raised it from 131,072 to 262,144 tokens, and VRAM use came to 33.7GB.

### Trying vLLM after all

On December 12 we ran the FP8 version of the same model on vLLM.

| | llama.cpp UD-Q6_K + MTP | vLLM FP8 + MTP |
|---|---|---|
| Decode, short prompt | 137 tok/s | ~82 tok/s |
| Prefill | 17.5 s for ~89k tokens | 10.6 s for ~84k tokens |
| VRAM at 131,072 tokens | 31.1GB | 42.9GB |

vLLM was faster at prefill but about 40% slower at decoding. By default it loads the engram table into system memory, and the 32GiB on a g6e.xlarge wasn't enough, so it crashed at startup. It only ran after we told it to read the table from disk, which probably cost some decoding speed too. You may see a different result on an instance with more memory, or if most of your work is reading long new inputs. Decoding speed matters more to me, so I stayed on llama.cpp.

## Conclusion

On the same hardware, Qwen4-35B-A3B was much faster than my old setup and about as accurate on small coding tasks. If you run a similar server, I think it's worth the download. But every task here was a small problem with a few files, and I can't say the same would hold for long tool-calling sessions in a large repository. Try it on a few of your own tasks before you switch.

Less than ten days after I moved to Qwen4, Meta released Muse Glimmer 1.5, a model of about the same size. I cover that comparison in [the next post](/blog/muse-glimmer-vs-qwen4-l40s/).

### References

- [Qwen4-35B-A3B model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Unsloth's Qwen4 guide](https://unsloth.ai/docs/models/qwen4)
- [Unsloth Qwen4-35B-A3B GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
- [ISTA-DASLab GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
