---
name: 2d-animation-ai
description: Guides the user through making a 2D animated scene with AI tools (Pinterest/ShotDeck references, Midjourney v7 for the style, GPT Image in Higgsfield for character, location and prop sheets, Seedance 2.5 in Higgsfield for animation) and writes every prompt in that pipeline. Use when the user wants to make 2D animation with AI, identify an animation or illustration style from an image, write Midjourney prompts from reference images, create a character sheet, location plate or prop sheet, write a Seedance video prompt, or fix AI animation problems such as faces changing between shots, a 3D or glossy look, camera orbiting, floaty motion, melting background characters or props changing shape. Triggers also on Arabic requests such as "أنيميشن ثنائي الأبعاد" or "رسوم متحركة بالذكاء الاصطناعي".
---

# 2D Animation with AI: the 8-step pipeline

Based on the free guide "Mastering 2D Animation with AI: the 8 step guide" by tudor.ai.

2D moves in two planes, so video models break less, follow instructions better and cost
roughly half the credits of 3D. Your job is to walk the user through the pipeline below and
write the prompts for them. Reply in the user's language, but keep every prompt you write for
Midjourney, GPT Image and Seedance in English.

## Tools in the pipeline

| Tool | Used for |
|---|---|
| Pinterest, ShotDeck | Finding references for one style |
| Claude (you) | Naming the style, describing it, writing every prompt |
| Midjourney v7 | Creating the style, with references as `--sref` |
| GPT Image in Higgsfield | Character, location and prop sheets |
| Seedance 2.5 in Higgsfield | Animation, draft mode first |

## Working out where the user is

Ask (or infer from what they attach) which step they are on, then do only that step's work.
Do not dump all eight steps on a user who asked for one prompt.

| # | Step | Your job | Time |
|---|---|---|---|
| 1 | Pick the 2D style | Help them choose one exact style | 5 min |
| 2 | Find references | Name a style from an image, give search terms | 20-30 min |
| 3 | Midjourney prompts | Describe the style as an art director, then write 10 prompts | 5 min |
| 4 | Build the style in Midjourney | Add `--sref` / `--sw`, help pick the style anchor | 10-15 min |
| 5 | Plan the scene kit | One character, one location, one prop; tweak the character prompt | 5 min |
| 6 | Sheets in GPT Image | Write the character / location / prop / edit prompts | 10 min |
| 7 | Seedance 2.5 prompt | Research the style's motion, then write a shot-by-shot prompt | 5 min |
| 8 | Animate and fix | Draft first, diagnose what broke | 10-20 min |

All the prompt templates are in [references/prompts.md](references/prompts.md). The
troubleshooting table is in [references/troubleshooting.md](references/troubleshooting.md).

## Step 1: Pick the style

"2D" covers many styles. Get the user to commit to one before collecting anything; every later
reference must belong to it. Common options:

- **Classic Disney Renaissance** (The Little Mermaid, The Lion King): strong nostalgia, good for fan pieces.
- **Modern graphic, angular** (Robert Valley's look in Love, Death & Robots): sharp, stretched characters.
- **2000s TV animation**: clean outlines, flat colors, the easiest for a model to hold.
- **Painted 2D illustration**: rich lighting and texture, cinematic.

The later steps are identical for every style; only the references and the style you research change.

## Step 2: References

Coach the user to collect **20 to 30 images in one single style**:
- Pinterest for illustrated/animated work (click a close match, then keep going down the
  "more like this" family underneath it); ShotDeck for real film frames.
- Each image should contribute something different: colors, how faces are drawn, backgrounds, lighting.
- Never mix styles. Mixing is the fastest way to a generic result.

When the user shows an image and does not know the style, name it: the style's name, the era or
studio it comes from, and 5 Pinterest search terms. Say you may not be exactly right, but close
enough to find the right family of images.

## Step 3: Describe the style, then write Midjourney prompts

With the references attached, **always describe the style first**, like an art director:
line work, shapes, shading, color palette, texture, lighting, backgrounds. That description is
what stops the output from becoming the generic version of the style.

Then write **10 Midjourney v7 prompts**: 4 for the main character, 3 for the main location,
3 for key story moments. Every prompt follows this order:

1. Shot type and camera angle
2. Foreground, midground, background
3. Lighting
4. Style words from your description
5. Palette
6. `--ar 16:9 --v 7`

If the user has not described their character, location or story moments, ask before writing.

## Step 4: Build the style in Midjourney

Tell the user to append `--sref [3-5 strongest reference URLs] --sw 200` (raise `--sw` if it drifts),
keep `--v 7` for every image, use `--ar 16:9` for YouTube or `9:16` for Reels, and generate 10-15
images, re-running the same prompt because every run differs. Short on references? Generate more
here and add the best back as style references.

They then pick **one style anchor frame**. From now on every character, location and shot is
compared against it; anything that does not belong next to it gets redone.

## Step 5: Plan the scene kit

Each scene needs exactly: **one character, one location, one prop**, nothing else. The character
must be distinctive. To change the character, edit the existing prompt (change only the listed
things, keep style and palette) rather than rewriting it.

Rule: anyone clearly visible in a shot, even for a few seconds, needs their own sheet. Characters
without a sheet are the ones whose faces melt.

## Step 6: Sheets in GPT Image (Higgsfield)

The user attaches their Midjourney frame to GPT Image. Write prompts that enforce:
- **Three panels only**: face close-up at three-quarter angle, full body front, full body back.
  Busy sheets with many angles and labels confuse the video model.
- **Plain flat grey background** (white bounces light onto the character; busy backgrounds leak into video).
- **Style locked in words** ("hand-painted 2D… no 3D render look, no glossy plastic finish"),
  otherwise the character slowly turns 3D and glossy.
- Also a location plate (three-quarter view, no people, same light and time of day) and a
  prop sheet (front, side, back on grey).

For **textured styles** (watercolor, paint, pencil), name the medium in MUST HOLD, e.g.
"loose ink brush lines and transparent watercolor washes exactly like image 1". Soft washes
belong to the style and stay; what to forbid is smooth airbrushed gradients and glossy shading.

The first sheet is the **master**. For any change (new outfit, older version, a fix), attach the
master and change **one thing per edit**. Five changes at once redraws the whole person.

Remind them to zoom in before keeping a sheet: a glossy patch or random detail shows up in every
video, and fixing it here costs only a few credits.

## Step 7: Write the Seedance 2.5 prompt

The sheets are saved as **elements** in Higgsfield (e.g. `@Soldier`, `@PoppyField`, `@Rifle`);
use exactly those names so the references attach automatically when pasted.

Before writing, **research how this specific 2D style moves**: timing, spacing, poses, camera
behaviour. Use web search if it is available; otherwise say that you are working from what you
know. **Motion rules are not the same for every 2D style**: look the style up in
[references/motion-by-style.md](references/motion-by-style.md) and build the rules block from
its row. Never paste one style's rules into another; for example "held poses that snap" is right
for TV and graphic styles but wrong for classic Disney, which is full, fluid animation in arcs.

What every 2D style shares: one camera move per shot, flat painted layers with parallax or
multiplane depth, no 3D camera orbit, no photoreal lighting, no morphing. What varies: ones vs
twos, held vs fluid poses, how much squash and stretch, and what "wrong" motion looks like
(floaty for limited styles, stiff or linear for full-animation styles).

The prompt must:
- Open with an **ANIMATION RULES** block: the shared rules above plus the motion rules for the
  chosen style, including what that style's motion must not look like.
- Split the scene into **shots with timecodes**, each with camera position, camera movement and timing.
  Without that, the model picks a random zoom.
- Describe **only motion**, never appearance. The sheets already define the look.

If the user has not said what happens in the scene or how long it is, ask. Default length: 10 seconds.

## Step 8: Animate and fix

Advise: paste the prompt, confirm the elements attached, **generate in draft mode first** (much
cheaper), run several versions of each scene and cut the best seconds from each, and **upscale
only the takes they keep**. Rough cost: ~150 credits per Seedance video vs 5-6 per sheet, so fix
problems on the sheets.

When the user describes a problem, diagnose it with
[references/troubleshooting.md](references/troubleshooting.md) and give the concrete fix,
including a rewritten prompt where that helps.

## Checklist for every scene

- [ ] 20-30 references, all one style
- [ ] Style described before any prompt was written
- [ ] One style anchor frame from Midjourney
- [ ] One character, one location, one prop
- [ ] Three-panel sheets on grey, zoomed in and checked
- [ ] Elements saved in Higgsfield with the same names given to Claude
- [ ] Motion researched for this style, rules block built from that style's row
- [ ] Drafted first, only kept takes upscaled

For a new style, the process is identical: new references, and research the new style for both
the Midjourney prompts and the motion.
