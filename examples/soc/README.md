# Example: security operations center

**Request:** "A security operations center with analysts monitoring screens."
**Model:** Gemini (image generation), December 2026. Skill version at the time: 0.4.0.

| Before: plain prompt | After: with the skill |
|---|---|
| ![Before](before.jpg) | ![After](after.jpg) |

## Before

The plain prompt produced the stock SOC: a giant world map with attack lines, banks of screens full of almost-text dashboards, blue LED glow along desks and floor with no source, a glossy floor, and no focal point.

## After

Built from [`brief.md`](brief.md): a night shift at 3 a.m., half the ceiling lights off, one analyst pointing at her monitor while a colleague rolls his chair over with a coffee, a third on the phone, worn carpet, no readable text or logos.

## Revision loop

Each audit ran in a fresh context that saw only the image, the brief and the audit rules. Lower scores are better.

| Pass | Fix | Method | Score | Result |
|---|---|---|---|---|
| Start | Skill-built image, lighting edited once | | 5 | The auditor found an HP-style logo on a monitor that the prompt writer had missed |
| 1 | Camera in a back corner, wall display cut off | Regenerate | Failed | Discarded: only a blurred wall screen, no people |
| 2 | Same, describing the people first | Regenerate | 7 | Discarded: new almost-text and another logo |
| 3 | Remove the logo | Image edit | 4 | Kept |
| 4 | Wall display cut by the top edge, pair left of center | Crop | **3** | **Best: `after.jpg`** |

`after.jpg` is the pass 4 crop (1180 × 664 from the 1600 × 900 capture), scaled to 1600 × 900.

**Remaining in the best version:** the faces are not lit by the monitors' cool light (edit and regeneration both failed; marked not achievable with Gemini), no coffee ring or scuffed chair arms, and a warm overall cast.

**Caveat:** one audit per pass, so the keep-or-discard decisions are provisional. See the 0.5.0 majority-audit rule.
