# Example: antiques shop sign

**Request:** "A classic sign for an antiques and collectibles store with a few images on it."
**Model:** Gemini (image generation), December 2026. Skill version at the time: 0.4.0.

| Before: plain prompt | After: with the skill |
|---|---|
| ![Before](before.png) | ![After](after.jpg) |

## Before

Gemini's answer to the plain request. Smells visible at a glance:

- **Period costume (8):** gold scrollwork on every edge, "Estd. 1974 · Buy · Sell · Trade", old-timey lettering.
- **Counterfeit artifacts (9):** five antiques in ovals (gramophone, pocket watch, oil lamp, mantel clock, teapot) that are not real pieces.
- **Borrowed name:** "The Old Curiosity Shop" is the title of a Dickens novel.

## After

Built from [`brief.md`](brief.md). The skill does not let the image model generate text or invent collectibles, so the work was split:

1. Gemini generated only the blank board on a clapboard wall: [`inputs/blank-board.jpg`](inputs/blank-board.jpg).
2. The type was set in Libre Caslon and painted into the board's grain with [`compose.py`](compose.py), which reproduces `after.jpg` from the files in `inputs/`.
3. The silhouettes were traced from public-domain (CC0) objects in The Metropolitan Museum of Art's Open Access collection:
   - Teapot, Boston, 1735–55 (object 8336)
   - Banjo Clock, Aaron Willard Jr., 1815–25 (object 317)
   - Rocking Chair, United Society of Believers in Christ's Second Appearing (Shakers), 1820–50 (object 6871)

## Revision loop

Each audit ran in a fresh context that saw only the image, the brief and the audit rules. The score counts smells, missed brief fields and failed design-craft checks; lower is better.

| Pass | Fix | Method | Score | Result |
|---|---|---|---|---|
| Start | First composite | | 12 | |
| 1 | Sign placement, background almost-text, chain hardware | Regenerate the board | 7 | Kept |
| 2 | Shallow focus, chains on real eye bolts, nothing under the sign | Regenerate the board | **5** | **Best: `after.jpg`** |
| 3 | Federal teapot, banjo clock with side arms, even margins | Edit the silhouettes | 6 | Discarded |
| 4 | Silhouettes drawn as standard profiles | Change of method | 6 | Discarded; pass limit reached |

**Remaining in the best version:** the silhouettes do not read as the specific antiques at thumbnail size (marked not achievable with this pipeline; the fix is an illustrator), the sign hangs too low to walk under, and its frame nearly touches the wall trim.

**Caveat:** this run used one audit per pass. The auditors contradicted each other on identical pixels (the Q's tail, the sign's placement, the icon size), so the keep-or-discard decisions are provisional. Version 0.5.0 requires a majority of three audits for exactly this reason.
