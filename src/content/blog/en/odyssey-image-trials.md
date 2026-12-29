---
title: "Months of failed Odyssey illustrations, then half a day to finish them"
description: "The Odyssey illustrations stalled on compositing, 3D, SVG and open image models, then took half a day with ChatGPT image generation. The failures, prompt rules and allowance."
lang: en
translationKey: odyssey-image-trials
tags:
  - ai-llm
  - solopreneur
pubDate: 2026-12-29
draft: false
---


**What you'll get from this post**

- Where each approach broke down: parts compositing, 3D, SVG and open-weight image models.
- The order of work that took 68 scene panels, a cover and ending cards to a live story with image generation on ChatGPT Business.
- The reference image and prompt rules that held characters and body proportions steady.
- The image allowance I measured on my account: about 95 images per 5 hours and 550 per week.

**Good fit:** you want AI-made illustrations where the same characters recur, for stories, games or learning content.

**Keep in mind:** this isn't a controlled benchmark. The attempts differ in date, prompts and review method, and the allowance figures come from one account on one day.

I run a side project called [What If Classics](https://whatifclassics.com), which turns classic books into choice-based stories. The text for The Odyssey was ready, but the illustrations kept it unpublished for months. Every scene needs the same Odysseus, and the story is full of bodies lying down, overlapping and tangled: a giant's cave, a sleeping crew, men escaping under the bellies of rams.

On December 28 I changed tools. The images were done that afternoon and the story was [live](https://whatifclassics.com/stories/odyssey/start/) that evening. Here is what came before. Coding agents such as Claude did most of the running and coding. I set the direction and decided whether each result was good enough.

![Before and after for three scenes. On the left, men play tug-of-war with a giant with no rams in sight, two arms cross and merge into one fist, and one torso has a head at each end. On the right are the finished versions of the same scenes.](./odyssey-image-trials-before-after.jpg)
*Left: first versions from the open model FLUX.2-klein in December. Right: the published art. From top: the escape under the rams, the giant's fist and the night watch. The style instructions differed between the two runs.*

## Attempt 1: assembling scenes from parts

In early September the plan was to stop generating a new picture per scene and assemble backdrops and character parts instead, using [toonstrip](https://toonstrip.danielkimdev.com/), a comic rendering library I built. With 41 backdrops, plus six faces and three body gestures for each of five characters, code could compose every scene.

The neck joint killed it. In the first full build all five characters had heads floating above their bodies. Some of that was a bug in the library and could be fixed. Getting an image model to draw a part cut exactly at the neckline couldn't. Gemini answered a request for transparency by painting a checkerboard into the picture. ChatGPT returned real transparency, but it ignored the framing of the guide image, so the cut line moved from drawing to drawing. I stopped without a single clean character sheet.

## Attempt 2: posing characters in 3D

In November I tried 3D. Build a character once, render any pose, and consistency stops being a problem. I ran this test on Elizabeth and Darcy from Pride and Prejudice, not on The Odyssey.

![Four 3D test results: a flat 3D figure seated in a painted drawing room, a scanned model with a smeared face, figures built from primitive shapes that look like wooden dolls, and inflated cut-outs with torn textures on their sides.](./odyssey-image-trials-3d.jpg)
*From top left: a free 3D character, a model generated from an image, primitive shapes and an inflated cut-out of the original art.*

- **A free 3D character in [Blender](https://www.blender.org):** sitting and holding a cup worked, but the figure and the painted room looked like two different art styles.
- **Original art turned into a 3D model with [TRELLIS.2](https://github.com/microsoft/TRELLIS.2):** it could be rigged and animated, but the face and hands came out smeared.
- **A figure built from primitive shapes:** clean and consistent, and a wooden doll rather than my character.
- **Inflating the original art:** the best style match, but the sides tore past about 25 degrees of rotation and the pose stayed whatever was painted.

The more freely an approach let me pose a character, the further it drifted from the look I wanted.

## Attempt 3: SVG and open-weight models

In December I tested open models on a GPU server on AWS. SVG came first. [OmniSVG](https://github.com/OmniSVG/OmniSVG) turned text prompts into shapes I couldn't recognize. [Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) was excellent at converting an existing picture to SVG, but it doesn't create new scenes. When a language model edited the SVG code to change one arm's pose, the arm ended up behind the head.

![SVG failures. The top row shows the original character, an unrecognizable black and white shape, and an edit with the arm behind the head and a glove at the chin. The bottom row shows gray blocks and orange bars.](./odyssey-image-trials-svg.jpg)
*Top row from left: the input, OmniSVG's image conversion and a language model's arm edit. Bottom row: OmniSVG asked for a castle on a green hill and a baby dragon.*

Next, [FLUX.2-klein](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) generated 68 panels in one run. A vision model checked the 57 with people in them and found limb or hand defects in 24, about 42%. Restaging the scenes replaced 25 panels, and I still rejected the set. Two other open models didn't help: on the four hardest scenes, each passed only 2 of 8 images.

I've written up the speeds and comparisons in [my test of five open image models on one GPU](https://danielkimdev.com/blog/open-image-models-one-gpu/). My conclusion at that point was to wait for a better open model.

## The day I changed tools

On December 28 I tried image generation on ChatGPT Business, which I had on a one-month free trial. OpenAI's terminal coding tool, the [Codex CLI](https://github.com/openai/codex), has an image generation tool built in, so a ChatGPT sign-in is enough and no API key is needed. I asked Claude to make the Odyssey art with it and to measure the plan's allowance along the way.

The order of work was simple.

1. **Make character references first.** A reference image is a fixed drawing the model receives along with each scene. I reviewed one Odysseus. His head was too big, so we asked again for natural adult proportions, and after I approved him the same rule went to the giant, Circe, Eurylochus and the sailors.
2. **Attach only the references a scene needs.** A script added the giant's reference when the scene description mentioned him, the sailors' when it mentioned crew, and so on.
3. **Test the hardest compositions.** The escape under the rams, the sleeping crew and the wounded sailor kept their anatomy and characters, so the full run went ahead.
4. **Generate everything, then review each panel.** Three of 68 were redrawn: the wrong monsters, Odysseus drawn as the wounded man, and a steering wheel on a Bronze Age ship.

![Character reference images: the one-eyed giant, Circe, Eurylochus and three sailors in the same line and color style.](./odyssey-image-trials-refs.jpg)
*The references attached when generating scenes.*

![Six finished scenes: the beach after the wreck, the giant in his cave, sharpening a stake beside the sleeping giant, escaping under the rams, striking the giant's eye and Poseidon in a storm.](./odyssey-image-trials-panels.jpg)
*The same hero held up while lying, hanging and fighting.*

Every scene got this style instruction.

```text
Square 1:1 graphic-novel panel for adults and teens. Flat colour, bold black outlines,
hard edges, no gradients, terracotta, ochre, black and sea-blue palette, Bronze Age Greece,
same drawing style as the reference.
Odysseus (when present) matches the reference: curly dark-brown hair, grey-streaked beard,
grey-bronze cuirass, leather strap skirt.
Correct anatomy: every person has one head, two arms, two legs.
Natural adult proportions, figures about 7.5 heads tall, no oversized heads.
Mature adult faces with defined jaws and small eyes, never childish, chibi or cute.
No gore. No text, labels, borders or guide lines.
```

Mistakes in the prompt became mistakes in the pictures. Five panels showed the giant without his eye before anyone had blinded him, and our instruction caused it, not the model. Each scene had to say whether he still had the eye at that point in the story.

The same tool made the cover. The 64 personality cards at the endings first used a generated frame. Then I realized that ending art plus an SVG frame would need no further generation. Code sets the text, so there are none of the spelling errors image models tend to make. This is where SVG earned its place.

## The allowance

Claude logged Codex usage around each image. These are the figures after 85 images.

| Window | Usage per image | Estimated maximum |
|---|---|---|
| 5 hours | about 1% | about 95 images |
| Week | about 0.18% | about 550 images |

OpenAI [publishes no image count](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits), and the allowance is shared with other ChatGPT and Codex use. Your plan and habits may give different numbers.

## What made the difference

I think the biggest factor was the model's drawing ability. The limb defects that kept returning with open models didn't show up as a reason to redraw this time. I didn't run the same checker that produced December's 42%, though. Claude and I reviewed by eye, so the two results can't be compared as numbers.

The model wasn't the only change.

- **I asked for something different.** In September ChatGPT also failed when I wanted pixel-accurate parts. This time I asked for one finished scene.
- **The repetition was automated.** I had made art for another story in the ChatGPT app in November, in batches of nine that had to be cut apart. This time a script attached the references and description for each scene and ran them in turn.
- **The rules already existed.** Earlier failures had taught adult proportions, per-scene references and testing the hardest scenes first.

## Conclusion

For months I tried to solve this with the GPU and tools I already had. I learned a lot, but if finished art was the goal, I should have tried a paid model sooner. Open models and a pipeline of my own were good for learning. I'll keep using them to learn, and check a subscription tool first when the result has a deadline.

If you have a similar job ahead, pick your four or five hardest scenes and give them to every candidate tool first. A free trial or one month's subscription can answer a question you might otherwise spend months on.
