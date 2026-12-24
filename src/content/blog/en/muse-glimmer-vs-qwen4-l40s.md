---
title: "Why I Kept Qwen4 as My Default After Testing Muse Glimmer 1.5"
description: "I compared Muse Glimmer 1.5 30B and Qwen4-35B-A3B on six coding tasks on one 48GB L40S. They passed 18/18 and 17/18 runs, and Qwen4 took about half the time. Here are the numbers, and what this test can't tell you."
lang: en
translationKey: muse-glimmer-vs-qwen4-l40s
tags:
  - ai-llm
pubDate: 2026-12-24
draft: false
---

**What you'll get from this post**

- Measurements of Muse Glimmer 1.5 30B and Qwen4-35B-A3B under the same conditions on one 48GB GPU (an L40S). Over six coding tasks with three runs each, Glimmer passed all 18 runs and Qwen4 passed 17. Glimmer took about 1,700 seconds in total and Qwen4 about 900.
- Why Glimmer decoded twice as fast with speculative decoding even though only about 11% of the guessed tokens were right.
- Why my test showed no quality gap when published benchmarks put Glimmer ahead, and when Glimmer could be the better pick.
- What went wrong in the grading tests themselves, and how it was fixed.

**Good fit:** you're choosing an open model for a coding agent on a 24-48GB GPU.

**Keep in mind:** there are six tasks and all of them are small. I didn't test image input or long agent sessions, and I ran Glimmer one reasoning level below the one Meta used for its benchmarks.

In [the last post](/blog/qwen4-vs-qwen38-l40s-agentic-test/), I switched the default model on my AWS g6e.xlarge server (an L40S with 48GB) to Qwen4-35B-A3B. Less than ten days later, on December 18, Meta released Muse Glimmer 1.5. Meta's own numbers put it ahead of Qwen4 on many benchmarks. I wanted to know if I had to switch again, so I asked [Claude Code](https://claude.com/product/claude-code) to run another comparison. Claude Code wrote the tests and ran them. I set the task and picked the model from the results.

## Similar size, different design

[Muse Glimmer 1.5](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) is a dense model with about 30B parameters, so it computes all of them for every token. Qwen4-35B-A3B is a Mixture of Experts (MoE) model that has 35B in total but computes only 3B per token. Both are released under Apache 2.0, support up to 1M tokens of context, and take images and video as input.

Both also support speculative decoding. Something cheap guesses several tokens ahead, the main model checks them all at once, and the correct ones are kept. Qwen4 guesses with an MTP layer built into the model. Glimmer loads a separate small model called [DFlash-2](https://inco.ai/blog/dflash2/).

## Matching the conditions

Last time the two models ran on different inference engines, so I couldn't say much about the models alone. This time both ran on the same [llama.cpp](https://github.com/ggml-org/llama.cpp) build (13597) with a 262,144-token context, an 8-bit KV cache (q8_0), and reasoning effort set to `high`. Both used Unsloth's 6-bit files.

| | Qwen4 UD-Q6_K + MTP | Glimmer UD-Q6_K_XL + DFlash |
|---|---|---|
| Decode, code | 127 tok/s | 53 tok/s |
| Decode, prose | 115 tok/s | 53-89 tok/s |
| Prefill, same long text | 28 s (117k tokens) | 44 s (103k tokens) |
| Prefill, twice the length | 54 s (244k tokens) | 110 s (209k tokens) |
| Prefill on follow-up questions | 0.2 s | 0.3 s |
| VRAM | 33.9GB | 30.9GB |

The token counts differ for the same text because each model splits text into tokens its own way. Qwen4 was about 2.4 times faster at decoding code and 1.6 to 2 times faster at reading long input. On follow-up questions, neither model had to reprocess the earlier text, so there was almost no wait. Glimmer used 3GB less VRAM.

## 11% of guesses right, twice the speed

With DFlash off, Glimmer decoded at 26 tokens per second. On code, only about 11% of DFlash's guesses were accepted, which makes it look like it isn't worth turning on. But with it on, speed doubled to 53.

The reason is how many tokens it guesses at once. DFlash guesses 15, so even at 11% you get about 1.6 extra tokens per step. Qwen4's MTP guesses only 2 and gets about 55% of them right on code, for about 1.1 extra. **Acceptance rate alone is a poor way to compare speculative decoding setups.** Measure tokens per second with it on and off instead.

Glimmer still didn't catch up with Qwen4. I think the design matters more here, since a dense model has to read all of its weights for every token and an MoE model reads only some of them.

## Six tasks didn't separate them

As before, each model got a bash tool and a file-writing tool, and hidden tests graded the result. Four tasks cover the same ground as last time: a TTL cache, a calculator, a topological sort, and CSV totals. We added two more. In one, the model has to find bugs spread over several files and fix how a package picks versions. In the other, it builds a ledger with nested transactions and rollback. The hidden tests were rewritten, so these numbers don't compare directly with the last post.

| | Qwen4 | Glimmer |
|---|---|---|
| Passed (6 tasks, 3 runs each) | 17/18 | 18/18 |
| Total time, 18 runs | ~900 s | ~1,700 s |
| Output tokens, 18 runs | ~123k | ~141k |

Qwen4 failed the ledger task once. One failure in 18 can easily be chance, so I called accuracy a tie. When both models score almost perfectly, the tasks are also too easy.

### The grading tests can be wrong too

In the last post I threw out one CSV test because it expected a rule about `1e3` that wasn't in the spec. This time the rule was in the spec, and both models passed the CSV task in all three runs.

The topological sort had a new problem. One test checks that the model's code handles 100,000 nodes within 5 seconds, but the test's own checking code slowed down sharply as the input grew. Claude Code fixed the test and regraded the saved solutions from both models, and all six passed. Without the fix, a flaw in the grading could have been recorded as a model failure. Save the solutions your models write. Then you can regrade them without running the models again.

## Why published benchmarks look different

The numbers on [Meta's model card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B#benchmarks) tell a different story from mine.

| Benchmark | Muse Glimmer 1.5 | Qwen4-35B-A3B |
|---|---|---|
| DeepSWE v1.1 | 74.1 | 63.0 |
| Terminal-Bench 4.1 | 34.9 | 21.2 |
| Output tokens per task (Artificial Analysis) | 66.2K | 205.1K |

These benchmarks are much harder than my tasks. When both models get nearly everything right, a difference in ability doesn't show. The effort level was different too. The card's scores use `xhigh`, the highest setting, for both models, and I ran both one level lower at `high`. I also didn't see Glimmer use fewer tokens. In my runs it used about 15% more than Qwen4.

So my results don't contradict Meta's. They only show that on small coding tasks the two were about equally accurate, and Qwen4 was about twice as fast.

## So I kept Qwen4

I'm keeping Qwen4 as the default. I couldn't find a difference in accuracy, so I'd rather have the faster one. Glimmer is still on the server, and I can switch to it with one command. Two situations could change my mind.

- **Hard tasks with a lot of retries:** a model that's twice as fast still loses if it needs three tries and the other needs one. If Qwen4 keeps failing at something you do often, run the same task on Glimmer.
- **Running at 4-bit:** Meta also released a 4-bit version trained with quantization in mind. According to [Unsloth's guide](https://unsloth.ai/docs/models/muse-glimmer), the UD-Q4_K_XL file converted from it is 15.69GB, much smaller than the 26.25GB file I used. A dense model gets faster when there's less weight to read, so the speed gap could shrink. I haven't tested this.

If you plan to switch between the two, note that a llama.cpp server with one model loaded ignores the model name in the request. You can pick Glimmer in your coding tool and still get answers from Qwen4 if that's what is loaded. The switch script Claude Code wrote asks the server which model is loaded and prints the name.

## Conclusion

If I had switched based on the announcement alone, small coding tasks would have become slower on my server. This time the harness is saved as a script in my repository, so the next model will take less work to compare. But the current tasks are too easy to separate these two. Seeing a real difference would take harder tasks from an actual repository, run at `xhigh`.

### References

- [Muse Glimmer 1.5 model card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)
- [Unsloth's Muse Glimmer guide](https://unsloth.ai/docs/models/muse-glimmer)
- [Unsloth Muse-Glimmer-1.5-30B GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF)
- [Qwen4-35B-A3B model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [About DFlash-2](https://inco.ai/blog/dflash2/)
