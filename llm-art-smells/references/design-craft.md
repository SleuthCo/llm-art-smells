# Design craft: checks for image-led design

Read this when the output is a design: a banner, poster, cover, social card, slide visual, or anything that combines imagery with set type. The smells in SKILL.md say what to remove. These checks say what a professional designer verifies before calling a design done.

Every check has the same shape: a rule, and a way to test it. If you cannot test a rule on the design in front of you, say so instead of guessing.

The governing rule is still motivation. Each element needs a job you can state in a few words. "It looked empty" is not a job.

## 1. Hierarchy

- **One primary element.** The brief's `Focus` field names it. Everything else is secondary or tertiary.
  *Test:* blur or squint. The primary element is still the first thing you see.
- **Three levels of emphasis, at most.** Primary, secondary, tertiary. Each step down is at least 1.5× smaller, or clearly lower in contrast. Two elements that are almost the same size look like a mistake.
  *Test:* list each text and image element and give it a level. If more than three levels appear, or two levels are within 1.5× of each other, merge or separate them.
- **A reading order.** Write down what the viewer reads first, second and third.
  *Test:* look at the design cold. Does your eye follow that order? If it lands on a secondary element first, that element is too strong.
- **Value carries hierarchy, not hue.**
  *Test:* convert to grayscale. The primary element still has the highest contrast against its background.

## 2. Typography

- **Type has a reason.** The face fits the subject, the era, the medium, or the brand's own system. "Looks vintage" or "looks modern" is not a reason (smell 8).
- **Two families at most.** One is often enough. Pair by role (display and text), not by contrast of style for its own sake.
- **Real weights only.** Load the bold and italic you use. Never let the renderer fake them.
- **Leading by role.** Display type: line height 0.9–1.05. Text: 1.3–1.5. Text lines: 45–75 characters long.
- **Tracking by size and case.** Add letter-spacing only to small all-caps text (about +5–10%). Never track lowercase. Large display type can tighten slightly.
- **Minimum sizes at the final display size**, not on a zoomed canvas: screen text 16 px for reading, 12 px for credits and captions; print 8–9 pt for captions, 10–12 pt for text.
  *Test:* view the design at 100% on the target surface and read the smallest text.
- **Correct characters.** Curly quotes and apostrophes, en dashes for ranges (1887–1893), × for dimensions, no double spaces, no fake small caps.
- **Line breaks by sense.** Break headlines between phrases, not inside them. No single word alone on the last line of a headline.
- **Never generate type.** Set every word in a real font, in post or in markup (smell 3).

## 3. Layout and grid

- **Margins first.** Choose one outer margin and keep it on every side that holds content.
- **Shared edges.** Every element shares an edge or a center line with at least one other element.
  *Test:* draw vertical lines at each element's left edge. Fewer, longer lines are better.
- **One spacing scale.** Use a base unit (4 or 8 px) and its multiples. Space inside a group is smaller than space between groups, so grouping reads without boxes or rules.
- **Optical alignment.** Round letters (O, S), pointed letters (A, V) and images with light borders sit slightly outside the line to look aligned. Nudge them; do not trust the numbers alone.
- **Tangents.** Edges that almost touch create tension. Overlap clearly, or leave clear space.
  *Test:* measure, do not eyeball. Rotated elements reach further than their boxes suggest. Compute the gap between every pair of elements and between each element and the frame edge; anything under about 2% of the frame's short side (8 px on a 400 px banner) is a tangent. Move one, or overlap it clearly.
- **Safe areas.** Keep text, faces and key objects out of the outer 5% of the frame, and out of any area that another size or platform will crop.

## 4. Color

- **Start from the subject.** Sample the palette from the imagery or the subject's real world before you invent one (smell 6).
- **Dominant, secondary, accent.** One color covers most of the area, one supports, and one accent appears once or twice. An accent used everywhere is not an accent.
- **Contrast for text.** 4.5:1 for normal text and 3:1 for large text (WCAG AA), measured on the real background, including text over images.
  *Test:* measure the lowest-contrast text in the design, not the headline.
- **Text over images** only over calm, even areas, or on a solid panel. A gradient wash added by default is a smell, not a fix.
- **Colors that must differ** differ in lightness too, not only hue, so the design survives color blindness and grayscale printing.

## 5. Imagery and cropping

- **Crop with intent.** Crop tight to the subject, or give it generous room. Avoid the in-between crop that looks undecided.
- **Never cut through** printed text (smell 3), faces at the eyes or chin, limbs at joints (wrists, elbows, knees, ankles), or the corner of a key object. When something runs off the edge, cut decisively, through an area with no text: at least 15–20% of it, not a sliver.
- **No white around inserted images on a colored ground.** Scans and photos usually arrive on a white or near-white backdrop. On a dark or colored background it reads as a white frame. Knock the backdrop out instead of cropping: make the white that is connected to the image's outer edge transparent, so the background shows through and the whole object keeps its own border, corners, and wear. Only edge-connected white goes; white inside the object (a flag's stripes, a highlight) stays. Then remove stray specks outside the object's outline. Use a format with transparency that stays small (WebP), and let the shadow follow the object's real outline.
  *Test:* view every edge and corner enlarged on the real background. No backdrop white shows, nothing inside the object turned the background color, and no part of the object was cropped.
- **Pick objects for the ground.** An object printed on pale stock still reads as a white block on a dark ground, however tightly you crop it. Choose objects whose own tone suits the background, or change the background.
- **One treatment for all images.** One shadow direction and softness, one corner radius, one border rule. Mixed treatments read as collage by accident.
- **One emblem beats three icons.** Small silhouettes of specific objects rarely read at thumbnail size, and each one is another chance to get a real object wrong. When an image must say what something is from a distance, use one large emblem and let the words carry the rest.
  *Test:* view at 25%. Every image element is still identifiable; if not, enlarge it, drop it, or merge to one.
- **Real objects are real** (smell 9): use licensed images of real things, keep the license, and credit them where the audience will see it.
- **Resolution.** Export images at 2× their display size. Never upscale past the source. If the source is too small, show it smaller.

## 6. Reduction

- **Every element has a job.** Write the job in a few words. An element with no job goes.
- **Remove one thing.** Before you finish, try removing each element in turn. If the design still works without it, leave it out.
- **Ornament is the first suspect.** Rules, frames, badges, flourishes and background textures need the strongest reason (smells 5 and 8).

## 7. Proof before you ship

Run these in order. Report which ones you ran and what failed.

1. **Actual size, real surface.** View the design at 100% in the place it will live: the page's real header slot, the real slide, the real printed size.
2. **In context.** Put it next to what surrounds it: the rest of the page, the nav bar, the ads, the other slides. Neighbors change how it reads.
3. **Small.** View it at 25% or thumbnail size. The primary element and the reading order still hold.
4. **Narrow.** If it will appear on phones, view it at phone width. Recompose a narrow version instead of shrinking the wide one when text becomes unreadable.
5. **Squint and grayscale** (section 1).
6. **Read every word**, including words inside images: names, dates, numbers, spelling.
7. **The file.** Correct pixel dimensions; PNG or SVG for flat graphics and type, JPEG or WebP for photographs; a sensible file weight for the medium (a web banner well under 300 KB); alt text that says what the image shows.

## 8. Handover

- Give the source file and the exports, with dimensions in the file names.
- List the fonts and image sources with their licenses and credits.
- If the design will appear at more than one size, deliver each size, composed for that size.
