---
name: llm-art-smells
description: Write image-generation prompts and review generated images and image-led designs (banners, posters, covers) for the nine LLM art smells (unmotivated light, lacquer, prompt residue, bullseye composition, greeble debt, sunset monoculture, epic loneliness, period costume, counterfeit artifacts). Use before generating any image, when writing or improving an image prompt, when designing a banner or poster around imagery, and when asked to critique, audit, or pick between generated images. Do not apply to photographs or human-made art unless the user asks.
metadata:
  version: 0.3.0
  license: CC-BY-4.0
---

# LLM Art Smells

Generated images drift toward the center of the training distribution: glowing, glossy, centered, saturated, epic. This skill pushes back in two places: **before** generation (the brief) and **after** generation (the audit).

The governing rule is **motivation**. Every element of the image (light, detail, color, emotion) must be motivated by the subject, not by the model's defaults. A choice is never a smell if the brief motivates it. A centered subject is fine when the brief says "symmetrical, frontal, formal portrait." It is a smell when nobody decided it.

`docs/LLM_ART_SMELLS.md` in the repository is the long-form guide for human readers. This file is the operating procedure.

## 1. Modes

| The user asks for | Mode |
|---|---|
| An image, or a prompt for an image | Brief, then prompt (sections 2–3) |
| A critique of an image, or "which one is best" | Audit (section 4) |
| An image, and you can see the result | Brief, prompt, generate, audit, then at most one revision pass |
| A design: banner, poster, cover, social card | Brief, then build with `references/design-craft.md`, then audit plus its proof list (section 4), then at most one revision pass |

If you cannot see images, run the brief and prompt modes only. Say that no visual audit was done. Do not guess what an image looks like from its prompt.

**Graphic design.** The skill also applies to banners, posters, covers, and other designs built around images. There, set type and a centered logo lockup are normal. Judge the type as part of the image: a typeface is a period signal like any other (smell 8). Read `references/design-craft.md` before you build a design: it holds the checks for hierarchy, type, layout, color, cropping, reduction, and proofing.

## 2. The brief

Before writing any prompt, fill in this brief. Take each field from the user's request. When the request does not settle a field, choose deliberately and say what you chose. Never leave a field to the model's default.

```text
About:     What the image is about, in one sentence. (Not the subject: the point.)
Light:     The source(s) and direction. Time of day. Quality (hard, soft, flat, dying).
Surfaces:  The two or three main materials and their wear or history.
Text:      None, or the exact strings. Exact strings are set in post, not generated.
Type:      If the design sets type: the face and why it fits the subject, era or
           medium. "Looks old" is not a reason.
Framing:   Lens, aperture, camera height, and where the subject sits in the frame.
Focus:     The one region that holds the eye. Everything else is quieter.
Palette:   Three or four named colors and where each one lives.
Action:    What the subject is doing. Small, physical, specific.
Medium:    Photograph, painting, illustration, etc. Analog cues only if the image
           is meant to be a photograph from that context, with a named camera/film.
Objects:   Any real kind of object the image shows (trading cards, coins, stamps,
           maps, packaging, book covers). Use real, licensable images of real
           ones. Never generate imitations for an audience that knows the originals.
```

## 3. Writing the prompt

Build the prompt from the brief, in plain descriptive language.

**Do:**
- Name the light source and direction ("one overhead fluorescent tube, flat, slightly green").
- Describe wear on surfaces ("cracked vinyl, cigarette burn near the edge").
- State framing as camera settings ("28mm, f/8, subject small in the lower left").
- Name the palette as specific colors in specific places.
- Give the subject a concrete action.
- Ask for no text, signage, signatures, or watermarks unless the brief requires text.
- When the subject is a real kind of object that collectors or experts know, do not prompt for it. Find real images with a known license (museum open-access collections, public-domain archives, the user's own scans) and design around them.

**Do not use these tokens.** They pull the image toward the defaults this skill exists to avoid:

```text
masterpiece, best quality, 8k, 4k, ultra HD, hyperrealistic, octane render,
unreal engine, trending on artstation, award-winning, cinematic lighting,
dramatic lighting, volumetric lighting, god rays, epic, breathtaking,
stunning, intricate, highly detailed, ultra detailed, bokeh (unless the
brief's aperture calls for it), film grain / light leaks / Portra (unless
the medium field calls for them)
```

If the user's own prompt contains these tokens, keep their intent and replace the token with the specific thing it stood for. "Cinematic lighting" becomes a named source and direction.

## 4. The audit

Inspect the image against each smell. For each one, give a verdict and point to evidence in the image.

| # | Smell | Fails when |
|---|---|---|
| 1 | Unmotivated light | A highlight, rim light, glow, or shaft of light has no source in the scene, or shadows disagree on direction. |
| 2 | Lacquer | Skin has no pores or texture; different materials share the same smooth sheen. |
| 3 | Prompt residue | Any almost-text, literal prompt words rendered as signage, pseudo-signatures, or watermark ghosts. Real text cut mid-word by a crop, an overlap, or the frame edge counts too: at a glance it reads as almost-text. |
| 4 | Bullseye | The subject is centered and frontal, or the background is blurred, without the brief asking for it. A centered logo lockup or masthead is `Motivated`. |
| 5 | Greeble debt | Squinting at the image leaves no region that stands out; ornament and detail are evenly spread. |
| 6 | Sunset monoculture | Teal/orange or magenta/cyan grading, peach-to-violet skies, or every hue at high saturation, without the brief asking for it. |
| 7 | Epic loneliness | A lone figure seen from behind facing something vast and glowing, or a face with generic wistful/stoic resolve, without a specific action. |
| 8 | Period costume | Signals of an era with no cause in the subject, era or medium: film grain, light leaks or flash look on an image that is not a photograph of that time, or that do not share a physical cause; ribbons, scrollwork, distressed textures, or "old-timey" typefaces (italic serifs, spaced-out caps, "Est.") applied as style. |
| 9 | Counterfeit artifacts | Invented versions of real kinds of objects (trading cards, coins, stamps, banknotes, maps, packaging) shown to an audience that knows the originals, or an invented object that resembles a known character or brand. |

**Verdicts:** `Clean`, `Smell`, or `Motivated` (the smell's features are present but the brief asked for them). Use `Not visible` only when the image does not show enough to judge.

**Output format:**

```text
| # | Smell | Verdict | Evidence |
|---|-------|---------|----------|
| 1 | Unmotivated light | Smell | Gold rim light on the figure's left side; the only source (window) is on the right. |
...

Biggest fix: <the single change that removes the most smell, as a prompt edit or a post step>
```

For a design, add the craft results after the table: the proof steps from `references/design-craft.md` section 7 that you ran, and each failed check with its evidence. List failures only. The biggest fix can come from either list.

Rules for the audit:

- Evidence names a region of the image ("upper left", "the figure's jacket"). A verdict without evidence is not allowed.
- Do not report a smell you cannot point to. Do not invent detail you cannot see.
- Rank by impact. Counterfeit artifacts (9) and prompt residue (3) are usually the most damaging, because the audience spots them fastest. For an expert audience, (9) comes first.
- Give one biggest fix, not nine. After one revision pass, stop and report what remains; do not loop.
- When comparing several images, audit each one, then choose the one with the fewest unmotivated smells, not the one that looks most impressive at thumbnail size.

## 5. Summary rule

If you cannot say where the light comes from, why the subject is where it is, and where the eye should land first, the image is not finished. It is an average.
