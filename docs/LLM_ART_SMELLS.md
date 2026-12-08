# LLM Art Smells: A Field Guide to Generated-Image Slop

> The model can render anything. That is exactly the problem. When every pixel is free, nothing in the frame has to earn its place, and the image fills up with things that are there only because they were cheap to make.

---

## 1. The Core Philosophy: Motivated Light

Cinematographers have a working rule called **motivated lighting**: every light in the frame needs a plausible source in the world of the scene. A window, a lamp, a fire, the sky. If a face has a glowing rim and nothing behind it could cast that glow, the audience may not be able to say what's wrong, but they feel it. The scene reads as staged.

Generalize the rule and you get the whole guide:

**Every element of an image should be motivated by the subject, not by the model's priors.**

- Light should come from somewhere.
- Detail should be where the eye is meant to go, and absent where it isn't.
- Color should belong to the place and time, not to a preset.
- Emotion should come from the situation, not from a stock expression of Epic Contemplation.

Generated images fail this test in recognizable, repeatable ways. Those are the smells.

---

## 2. Why Models Produce Slop

None of this is because the model is "bad at art." It is very good at a specific, narrow thing: producing the image that most strongly resembles the center of its training distribution for your prompt. Four forces push it there.

**Regression to the aesthetic mean.** Diffusion models denoise toward high-density regions of what they learned. Classifier-free guidance, turned up, sharpens that pull: more saturated, more prototypical, more like *the* picture of the thing rather than *a* picture of it. Ask for "a lighthouse" and you get the platonic lighthouse, at golden hour, from the postcard angle.

**Aesthetic-score filtering and preference tuning.** Training sets are routinely filtered by aesthetic predictors trained on human ratings, and models are then tuned on which output people preferred. Raters, glancing quickly, reward contrast, saturation, glow, sharpness, and drama. The model learns that "good" means "loud."

**Prompt-culture residue.** A generation of prompters typed incantations like *masterpiece, best quality, 8k, octane render, trending on artstation, cinematic lighting.* Models learned what those tokens look like, and newer models bake that look in as the default. You get the incantation's aesthetic whether or not you typed it.

**Thumbnail selection.** Generated images are chosen from a grid of four at a few hundred pixels wide. What wins in a grid is whatever reads instantly at small size: a centered subject, a bright glow, high contrast. What wins in a grid often fails on a wall, a page, or a 27-inch monitor.

---

## 3. The Taxonomy of Smells

### Smell 1: Unmotivated Light

**What it looks like:** Rim light on every subject. Volumetric god rays in a room with no windows. Faces lit from three directions at once. A forest floor glowing like a stage. Every scene is "golden hour," including the ones set indoors at midnight.

**Why it happens:** Glow and backlight score well with raters and dominate the "cinematic" region of training data. The model doesn't simulate light; it paints the *signifiers* of good lighting.

**The fix:** Name the light source in the prompt and its direction ("single overhead fluorescent tube, flat and slightly green"). Then audit the result: trace every highlight and shadow back to that source. Anything you can't trace, paint out or regenerate. Flat, honest light is a choice, not a failure.

> ❌ A librarian among the stacks, rim-lit in gold, dust motes swirling in a shaft of light from nowhere.
> ✅ A librarian among the stacks under a buzzing ceiling panel, one aisle dimmer because the tube is dying.

---

### Smell 2: The Lacquer

**What it looks like:** Skin with no pores, rendered like warm wax. Fabric that looks laminated. Wood, stone, and metal all sharing the same soft specular sheen, as if the whole world got a coat of clear varnish. Everything is slightly damp.

**Why it happens:** Smoothness reads as "high quality" at thumbnail size, and denoising naturally averages away fine, irregular texture. The model knows what a surface is *called*, not how it *wears*.

**The fix:** Ask for wear, not for "realistic." Specify the history of a surface: "cracked vinyl seat, cigarette burn near the edge," "chalky dry skin on the knuckles." Then check materials against each other. If the brick and the leather jacket have the same highlight, one of them is lying.

---

### Smell 3: Prompt Residue

**What it looks like:** Words from the prompt rendered literally into the scene: ask for "a cozy café" and get a sign that says COZY CAFE. Almost-text on every surface — signage, book spines, labels — that is letter-shaped but not letters. A smudged pseudo-signature in the bottom-right corner. Ghost watermarks.

**Why it happens:** The model saw millions of images where text, signatures, and stock watermarks co-occur with certain subjects, and it reproduces the *pattern* of their presence. Literal prompt words leak because text-in-image is one way to "match" a caption.

**The fix:** Treat every glyph in the image as a defect until proven otherwise. Either make the text real (set it yourself, in a real font, in post) or remove it. Never ship almost-text; it is the single fastest tell to a viewer, and it says "nobody looked at this." Real text counts too when a crop or an overlap cuts it mid-word: a sliced caption reads as almost-text at a glance.

> ❌ A bookshop window with eleven spines reading *Thhe Arnt of Wnder*.
> ✅ A bookshop window where the spines are out of focus, or where three are legible because you put them there.

---

### Smell 4: The Bullseye

**What it looks like:** Subject dead center, facing the camera, in perfect bilateral symmetry. Background melted into creamy bokeh regardless of whether the scene would have depth of field. Every image is a portrait-mode hero shot, including the ones that should be about the place, the crowd, or the weather.

**Why it happens:** Training data over-represents product shots, portraits, and stock photos composed for the center crop. Centered subjects also win the four-up grid because they read in a fraction of a second.

**The fix:** Decide what the image is *about* before deciding where the subject goes. Ask for the subject small in frame, cut off by the edge, seen from behind a foreground object, or absent. Specify lens and aperture as if they were real ("28mm, f/8, everything sharp") so depth of field becomes a choice instead of a filter. A logo lockup or masthead is the exception: centering is a convention there, and a reason.

---

### Smell 5: Greeble Debt

**What it looks like:** Filigree on every surface. Armor with ornament on the ornament. Cities with antennae, pipes, cables, and signage packed into every square inch. Fantasy interiors where every column, rug, and ceiling is equally intricate. The eye scans the whole frame and never lands.

**Why it happens:** "Detailed" and "intricate" correlate with high ratings, and detail costs the model nothing. Human artists budget detail because it is expensive; that budget is what creates hierarchy. Remove the cost and you remove the hierarchy.

**The fix:** Put detail on a budget. Pick the one region that should hold the eye and let it be dense; make everything else quieter, simpler, or out of focus. A useful test: squint until the image blurs. If no region still stands out, there is no focal point — only texture.

> Rule of thumb: rest areas are not empty space. They are the frame that tells the viewer where the picture is.

---

### Smell 6: The Sunset Monoculture

**What it looks like:** Teal shadows and orange highlights. Magenta-and-cyan "cyberpunk" neon. Every sky is a gradient from peach to violet. Saturation maxed on every hue at once, so nothing pops because everything does.

**Why it happens:** Teal-and-orange is the dominant grade of two decades of blockbuster stills and stock imagery, and high guidance pushes saturation up across the board. The model's "pleasant" defaults to the most common pleasant.

**The fix:** Write a palette, not a vibe. Name three or four specific colors and where they live ("brick red, wet asphalt grey, one sodium-yellow streetlamp"). Allow most of the image to be low-saturation so the one strong color means something. Look at real photographs of the place and season you're depicting; overcast Ohio in March is not teal and orange.

---

### Smell 7: Epic Loneliness

**What it looks like:** A lone hooded figure, seen from behind, facing something enormous and glowing: a ruined city, a planet on the horizon, a colossal tree, a portal. Faces, when shown, wear the same expression of wistful, stoic determination. Every image is the poster for a movie about destiny.

**Why it happens:** This is the visual equivalent of marketing copy. The *Rückenfigur* (figure from behind) is a centuries-old device that lets the viewer project themselves into the scene, and its descendant, the "epic concept art" frame, rates extremely well. The model learned that significance looks like scale plus solitude plus glow.

**The fix:** Give the subject something to *do*, and let them be ordinary while doing it. Specific, small, physical actions beat grand gestures: a woman checking her phone at the edge of the ruins; a kid who is bored at the portal. If the emotion of the image can be summarized as "epic," rewrite the prompt until it can be summarized as something a person actually feels on a Tuesday.

> ❌ A cloaked wanderer gazes upon the shattered moon.
> ✅ Two people arguing about directions under the shattered moon, one holding a paper map upside down.

---

### Smell 8: Period Costume

**What it looks like:** The over-correction, and its relatives. Someone noticed the lacquer and the glow, so now every image is "shot on Kodak Portra 400, 35mm, candid, film grain, light leaks." Uniform grain over a digitally clean image. Light leaks in the same corner every time. In design work the same move wears different clothes: ribbon banners, scrollwork, distressed textures, an italic serif and a line of spaced-out capitals saying "EST. 2006." The era is applied as a filter, not drawn from the subject.

**Why it happens:** Prompt culture discovered that analog cues defeat the gloss, and design culture discovered that "vintage" cues signal taste. Both tricks spread until they became their own monoculture. Real film has imperfections that follow physics (grain in the shadows, halation around bright highlights, focus falling off on a plane). Real period design follows its printing technology and its subject. Costume follows a preset.

**The fix:** Ask what era the subject actually belongs to, and take cues only from that, for a reason you can state. If the image shows 1880s tobacco cards, the type can come from the condensed gothics those cards were captioned in, not from a generic "old-timey" serif. If the grain, the leak, the ribbon, or the typeface does not share a cause with the subject, it is costume. An honest modern image beats a dishonest old one.

---

### Smell 9: Counterfeit Artifacts

**What it looks like:** Invented versions of real kinds of objects: trading cards from sets that never existed, coins with nonsense legends, stamps, banknotes, maps, cereal boxes. The model knows the *shape* of the genre, so the result is plausible at thumbnail size. Sometimes an invented card drifts into a known character or brand, which is a rights problem as well as a taste problem.

**Why it happens:** The model renders the category, not an instance. For most viewers that is invisible. For the people who care most about the subject (collectors, numismatists, historians, fans), it is the first thing they see, and it tells them the maker did not know or did not care what the real ones look like.

**The fix:** Do not generate the object. Use real ones: museum open-access collections, public-domain archives, or the audience's own scans, with the license checked and a credit line. Then design *around* them: light, type, layout, and palette are where the model or the designer adds value. Crop and overlap so the objects' own printing stays whole (see Smell 3).

> ❌ A forum banner for card collectors with five cards from sets that never existed.
> ✅ The same banner with five real 1880s cards from a museum's public-domain collection, credited.

---

## 4. The Quick Audit

Run this before you ship, post, or print.

| Check | Question | If it fails |
|---|---|---|
| **Light** | Can I point to the source of every highlight and shadow? | Name a source, regenerate or paint out the rest |
| **Surface** | Do different materials look like different materials? | Prompt for wear and history; break up the sheen |
| **Text** | Is every glyph real, intended, correct, and whole (not sliced by a crop or overlap)? | Remove it, set it yourself in post, or re-crop |
| **Composition** | Is the subject centered because the image needs it, or by default? (A logo lockup may be.) | Reframe; specify lens, aperture, and placement |
| **Hierarchy** | When I squint, does one region still hold the eye? | Budget detail; quiet the rest of the frame |
| **Palette** | Could I name the colors, and do they belong to this place and time? | Write an explicit palette; cut saturation |
| **Emotion** | Is the feeling specific, or is it just "epic"? | Give the subject a small, concrete action |
| **Period cues** | Do the grain, ornament, and typefaces share a cause with the subject's era or medium? | Remove them, or take cues from the real period |
| **Objects** | Are real kinds of objects (cards, coins, maps) real ones, licensed and credited? | Replace invented ones with real images |

---

## 5. The Summary Rule

**If you can't say where the light comes from, why the subject is where it is, and where the eye should land first, you don't have an image yet. You have an average.**
