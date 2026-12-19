# Prompt templates

Fill the `[brackets]`. Keep the structure; it is what makes the prompts work.

## Contents
1. Name the style (step 2)
2. Style description and Midjourney prompts (step 3)
3. Example Midjourney prompt (step 3)
4. Midjourney ending with style references (step 4)
5. Tweak the character (step 5)
6. GPT Image: character sheet (step 6)
7. GPT Image: location sheet (step 6)
8. GPT Image: prop sheet (step 6)
9. GPT Image: edit the master sheet (step 6)
10. Seedance 2.5 request (step 7)
11. Example Seedance 2.5 prompt (step 7)

---

## 1. Name the style (step 2)

Task you perform when the user attaches an image:

```
Look at this image and tell me what animation or illustration style it is.
Give me the name of the style, the era or studio it comes from, and
5 search terms I can use on Pinterest to find more images like it.
```

## 2. Style description and Midjourney prompts (step 3)

Task you perform when the user attaches their references:

```
First describe the visual style like an art director would: line work,
shapes, shading, color palette, texture, lighting and backgrounds.

Then write 10 Midjourney v7 prompts in this exact style:
- 4 prompts for the main character: [character]
- 3 prompts for the main location: [place]
- 3 prompts for key moments in the story: [moments]

Start every prompt with the shot type and camera angle, then foreground,
midground and background, then lighting, then the style words from the
description, then the palette. End with --ar 16:9 --v 7
```

## 3. Example Midjourney prompt (step 3)

```
Low angle medium shot of a lone WWI soldier standing in a field of red
poppies at dusk. He wears a wide brimmed field hat, an old leather gas
mask with round brass goggles glowing cyan, a worn olive trench coat with
leather straps and ammo pouches, a navy scarf, and a bolt-action rifle
slung across his back. Foreground: one huge out of focus red poppy at
lower left. Midground: the soldier, turned three quarters to camera.
Background: a dark mountain ridge under a violet and pink sunset sky.
Strong rim light from the sunset behind him, cool blue shadows, cyan glow
from the goggles. Hand-painted 2D illustration, bold readable shapes,
clean graphic shading with painted texture, limited palette of olive,
navy, crimson and cyan --ar 16:9 --v 7
```

## 4. Midjourney ending with style references (step 4)

```
[prompt] --ar 16:9 --v 7 --sref [reference image URLs] --sw 200
```

| Setting | What it does | Start with |
|---|---|---|
| `--sref` | Uses the images as the style to copy (look, not content) | 3 to 5 strongest references |
| `--sw` | How strongly style references are followed | 200, higher if it drifts |
| `--ar` | Aspect ratio | 16:9 YouTube, 9:16 Reels |
| `--v 7` | Midjourney version | Same for every image |

## 5. Tweak the character (step 5)

Given the user's character prompt and the list of changes, return the updated prompt with
**only** those changes; style, palette and everything else stay exactly the same.

## 6. GPT Image: character sheet (step 6)

```
Create a character sheet of the character in image 1.

LAYOUT: three panels side by side on a plain flat grey background.
Panel 1: close-up of the face at a three quarter angle.
Panel 2: full body from the front.
Panel 3: full body from the back.

LOCKED: the same character in every panel, same face, same outfit, same
proportions, same palette and same art style as image 1.

MUST HOLD: [style, e.g. hand-painted 2D] style exactly like image 1. No text,
no labels, no arrows, no color swatches, no extra views. No 3D render look,
no glossy plastic finish, no photoreal skin.

INPUT MAPPING: image 1 is the design and style source.
```

## 7. GPT Image: location sheet (step 6)

```
Create a clean location plate of the place in image 1, in the same
[style, e.g. hand-painted 2D] style. Three quarter view so the layout of the
space is clear. No people, no characters. Keep the same light direction and
time of day as image 1. No dramatic light rays, no text.
```

## 8. GPT Image: prop sheet (step 6)

```
Create a prop sheet of the [prop] from image 1 on a plain grey background,
shown from the front, the side and the back, in the same [style] style and
palette. No text, no labels.
```

## 9. GPT Image: edit the master sheet (step 6)

One change per edit.

```
Use the attached character sheet.
ONLY EDIT: [the one change, e.g. remove the gas mask, show his face].
LOCKED: everything else, including the outfit, proportions, palette,
art style, three panel layout and grey background.
MUST HOLD: same character in every panel, no text.
```

## 10. Seedance 2.5 request (step 7)

What the user gives you (or what you ask for): element names, the style, what happens, the length.

```
I am attaching my character sheet [@Character], location [@Location] and
prop [@Prop]. Before you write anything, research how [2D style]
animation actually moves: timing, held poses, how the camera behaves.

Then write a Seedance 2.5 prompt for a [10] second scene: [what happens].
Split it into shots with the camera position, movement and timing for each
one. Start the prompt with an animation rules block, and only describe
motion, not how things look.
```

## 11. Example Seedance 2.5 prompt (step 7)

```
ANIMATION RULES: hand-painted 2D animation matching the attached sheets.
Animated on twos, held poses that snap into the next pose. Flat painted
layers with parallax. One camera move per shot. No 3D camera orbit, no
photoreal lighting, no smooth floaty motion.

SHOT 1 (0-4s): wide shot, static camera at knee height. @Soldier stands
still in @PoppyField, the poppies and his scarf move in the wind.
SHOT 2 (4-8s): medium shot, slow push-in. He turns his head toward camera
in two quick held steps, the goggles flicker cyan.
SHOT 3 (8-10s): close-up on the goggles. One hard pulse of cyan light,
then hold.
```
