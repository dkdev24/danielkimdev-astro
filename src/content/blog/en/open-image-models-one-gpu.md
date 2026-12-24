---
title: "What Five Open Image Models Could and Couldn't Do on One GPU"
description: "I tested five FLUX, Z-Image and Qwen-Image models on a single 48GB L40S to illustrate a side project. Here's the speed and VRAM, how editing held up, and where characters and anatomy broke."
lang: en
translationKey: open-image-models-one-gpu
tags:
  - ai-llm
  - solopreneur
pubDate: 2026-12-24
draft: false
---

**What you'll get from this post**

- Speed and memory numbers for four image generation models on one 48GB GPU. A 1024x1024 image took 1.5 seconds on the fastest and 160 seconds on the slowest.
- A small editing test (shoe color, time of day) where all 8 edits followed the instruction, but the colors of the whole image shifted along with them.
- How two models failed when I needed new scenes built from character reference images, with counts from 40 images.
- Why 68 finished illustrations went unused, and which review steps helped along the way.

**Good fit:** you want to make illustrations for a story or a game yourself with open models.

**Keep in mind:** these are small tests with at most four images per condition. Claude judged the December 22-23 images by eye, so don't read this as a formal benchmark.

I run a side project called [What If Classics](https://whatifclassics.com), which turns classic novels into stories where you choose what happens next. One story needs dozens of illustrations, and the main character has to keep the same face and clothes in all of them. That's much harder than getting one good-looking picture.

Licensing was a problem too. In November I dropped Qwen-Image-2.1 from my server because its license is non-commercial. So this time I only looked at models released under Apache 2.0, and wanted to know which jobs each one could handle.

## The setup and who did what

Everything ran on one AWS [g6e.xlarge](https://aws.amazon.com/ec2/instance-types/g6e/) in Seoul, with a 48GB L40S GPU and about 30GB of system memory. Claude wrote and ran the scripts and judged the December 22-23 images. I set the direction and decided whether an earlier set of illustrations was good enough to use.

I had five models tested:

- [FLUX.2-klein-4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) (klein below) is a small model that accepts reference images. It's the one my server uses now.
- [FLUX.1-schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell) is a fast model from the previous generation, and takes text only.
- [Z-Image-Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) is another fast text-to-image model.
- [Qwen-Image-2512](https://huggingface.co/Qwen/Qwen-Image-2512) is a large model that takes many more steps per image.
- [Qwen-Image-Edit-2511](https://huggingface.co/Qwen/Qwen-Image-Edit-2511) (Qwen-Edit below) edits an existing image, or builds a new scene from reference images.

## The slowest model took 100 times longer

The first test covered the four generation models, leaving out Qwen-Edit. It was ten scenes from the Odyssey, drawn as flat illustrations in the style of ancient Greek vase painting. All four got the same prompts and the same seeds (the starting numbers that make a result repeatable). Steps are the passes a model makes to refine noise into an image.

| Model | Steps | Time per image | Peak VRAM |
|---|---|---|---|
| FLUX.2-klein-4B | 4 | 1.5 s | 17.3 GiB |
| FLUX.1-schnell | 4 | 2.6 s | 33.8 GiB |
| Z-Image-Turbo | 9 | 4.0 s | 21.7 GiB |
| Qwen-Image-2512 (8-bit) | 50 | 160 s | 38.9 GiB |

These times leave out downloading and loading the model. Qwen-Image-2512 had its main network reduced to 8-bit so it would fit in 48GB.

Z-Image-Turbo followed the flat style most cleanly. But in the scene where lightning splits a ship's mast, it left out both the split mast and the sailors in the water. klein drew richer lines and borders, and Qwen-Image-2512 had the most texture and period detail.

The shared mistake was the clothes. The prompts said "captain" and "sailor", and klein put ancient Greeks in modern naval caps and coats. Qwen-Image-2512 did it too, and Z-Image-Turbo put naval caps on some of its figures. In the captain scene below, only FLUX.1-schnell avoided the cap, and it drew him from behind.

![Four versions of a ship's captain. The klein and Qwen-Image-2512 captains wear modern naval caps and coats, the Z-Image-Turbo one wears a tunic with a naval cap, and the FLUX.1-schnell one stands with his back turned in a robe.](./open-image-models-captain.jpg)
*The same prompt and seed on all four models. The prompt asked for a captain at a ship's bow in ancient Greek vase-painting style.*

If a 160-second wait doesn't get rid of mistakes like that, it's more practical to make several images with a fast model and pick one. For base art, Z-Image-Turbo came out ahead.

## An editing model I'd shelved became usable

Qwen-Image-Edit-2511 was tested once in November and shelved. Back then it only fit on the GPU at 4-bit, took 98 seconds per image, and the output was grainy.

This time the same model ran in a different setup. It used 8-bit floating point (FP8) weights and the [Lightning version](https://huggingface.co/lightx2v/Qwen-Image-Edit-2511-Lightning), which is tuned to finish in 4 steps, inside [ComfyUI](https://www.comfy.org). One edit took about 6 seconds. Precision, step count and software all changed together, so I can't say how much each one helped.

The edits started from Wizard of Oz scenes made with Z-Image-Turbo. There were two instructions:

- Make the girl's shoes ruby red and keep everything else the same.
- Turn the scene into night with a full moon and lantern light, and keep the characters, poses and style.

Two scenes in two styles made 8 edits. All 8 followed the instruction and kept the characters and composition. The night versions also gained a lantern, which sometimes ended up in Dorothy's or the Lion's hand.

![Three versions of a watercolor scene with Dorothy, Toto and the Scarecrow. Dorothy's silver shoes turn red in the second, and the third is a moonlit night with a lantern in her hand.](./open-image-models-edits.jpg)
*Left to right: the original from Z-Image-Turbo, the shoe edit and the night edit.*

Color was the catch. Even when only the shoes were supposed to change, saturation and contrast went up, and the off-white watercolor paper turned pure white. You'd have to match the colors again before mixing edited and unedited images in one story. Flaws in the source also stay. A scene with two Totos still had two after the edit, though nobody asked the model to fix that.

## Keeping characters across new scenes is still hard

My project mostly needs a model that takes character art as a reference and draws a new scene. Z-Image-Turbo made the references for Dorothy, Toto, the Scarecrow and the Lion. Then klein and Qwen-Edit each got the same five scenes, in two styles with two seeds, for 20 images per model.

The table counts how many of the 4 images for each scene met the condition.

| Condition | klein | Qwen-Edit |
|---|---|---|
| The gatekeeper in green is at the Emerald City gate | 0 | 4 |
| The Scarecrow keeps his blue clothes at the gate | 0 | 4 |
| The witch in Munchkinland wears her own shoes | 1 | 4 |
| The witch kisses Dorothy's forehead | 0 | 0 |
| No duplicate or extra characters in the lion attack | 1 | 0 |
| Toto is black in the poppy field | 0 | 0 |
| The Scarecrow-on-a-pole scene is correct | 4 | 4 |

klein stayed consistent from one seed to the next, but it drew two Dorothys in some images and left out the gatekeeper. Qwen-Edit filled the roles better and overcrowded the picture. Girls and dogs nobody asked for showed up in the lion scene, and one poppy field got a giant dog.

![Two scenes drawn by klein and Qwen-Edit. At the gate, klein shows only Dorothy and the Scarecrow, while Qwen-Edit adds a gatekeeper in green. In the lion attack, klein draws a second Dorothy and puts a gingham dress on Toto, while Qwen-Edit adds another girl and a spotted dog.](./open-image-models-references.jpg)
*Top: the Emerald City gate. Bottom: the lion attack. Both models got the same references and seed.*

Some of this comes from how the test was designed. The poppy prompt names the Lion and the Tin Woodman, but neither one's reference image was passed in. Every prompt also said "do not add other main characters," which conflicts with a scene that needs a gatekeeper who has no reference. So I wouldn't treat this table as the best these models can do.

## Why I didn't use 68 finished illustrations

A character can look right and still have a broken body. On December 12, before this comparison, klein had made 68 illustrations for the Odyssey. Some of them looked fine shrunk down on an overview sheet and turned out to have anatomy errors at full size.

So Qwen4, a language model with image input that I host on a separate GPU server, checked the 57 images with people in them one at a time at full size. It found defects in 24, about 42%. They clustered in people lying down, tangled crowds, and hands.

The reference images were one suspect. Five of the worst scenes were made again with the same prompts and seeds and no references, and 4 of the 5 still had defects. One had a detached head. At least for these scenes, dropping the references wasn't the fix.

Restaging the scene did help. People lying down became people sitting in the distance, and crowds became a few figures standing apart. I had 25 scenes rerun this way with three seeds each, and 13 of them got at least one image that passed the check. For the rest, someone had to pick from the candidates or run another round.

Switching models didn't solve it either. On four of the hardest scenes with two seeds each, Qwen-Edit and Z-Image-Turbo each passed 2 out of 8. Both of Qwen-Edit's passes showed the wrong scene entirely. An anatomy check alone can approve a picture of the wrong thing, so the scene needs its own check.

After 25 images were replaced, I looked at the whole set again and decided not to use it. I'd rather wait for a better open model than keep rerolling seeds.

## What I'd pick today

| Job | Pick | Why |
|---|---|---|
| Base art and character references | Z-Image-Turbo | 4 seconds per image, cleanest flat style |
| Color and time-of-day edits | Qwen-Image-Edit-2511 FP8 + Lightning | 8 of 8 applied, needs color matching |
| Scenes built from references | Nothing I'd trust unattended | Make several, then have a person or a vision model check them |
| Detail matters more than speed | Qwen-Image-2512 | 160 seconds per image |

A few prompt rules came out of this too:

1. **Describe only the characters in the scene.** When every prompt carried every description, the witch wore the Scarecrow's clothes and a lion wore Dorothy's dress.
2. **Use one character per reference image, on a plain background.** A long style description drowns out the plain-background instruction, and the decoration then leaks into the next scene.
3. **Pass a reference for every character you name.** A neutral pose works better. The Scarecrow's reference had him on his pole, and Qwen-Edit often kept his arms out in other scenes.

I haven't tested all of these rules together yet, so I don't know how much proper references would improve the scenes.

## Conclusion

One GPU was enough to make base art quickly and to edit parts of an image. Illustrations where the same characters carry on from scene to scene still need a person to look at every one. If you're planning something similar, start with four or five of your most complicated scenes. A single character standing alone won't show you these problems.

### References

- [FLUX.2-klein-4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) model card
- [FLUX.1-schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell) model card
- [Z-Image-Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) model card
- [Qwen-Image-2512](https://huggingface.co/Qwen/Qwen-Image-2512) model card
- [Qwen-Image-Edit-2511](https://huggingface.co/Qwen/Qwen-Image-Edit-2511) model card
- [Qwen-Image-Edit-2511-Lightning](https://huggingface.co/lightx2v/Qwen-Image-Edit-2511-Lightning) accelerated version
