# Changelog

## 0.3.0 - 2026-12-08

- New `references/design-craft.md`: professional design checks for image-led work, each written as a rule plus a test. Covers hierarchy, typography, layout and grid, color, imagery and cropping, reduction, a proof list to run before shipping, and handover.
- SKILL.md gains a design mode that builds with the craft checks and reports failed checks after the smell table.
- From the field test: measure tangents instead of eyeballing them (rotated elements reach further than their boxes), knock out the white backdrop around any image placed on a colored background (edge-connected white only) instead of cropping into the image, and choose objects whose own tone suits the background.

## 0.2.0 - 2026-12-08

Changes from the first field test: auditing and replacing a collector forum's AI-generated header banner. The 0.1.0 rubric scored that banner as only mildly smelly and missed its two worst problems, and a human reviewer caught a third in the replacement.

- New smell 9, **Counterfeit artifacts**: invented versions of real kinds of objects (trading cards, coins, maps) shown to an audience that knows the originals. The banner's cards were from sets that never existed.
- Smell 8 renamed from Counterfeit analog to **Period costume** and broadened from photographic effects to any era signal with no cause in the subject, including ornament and typefaces. The banner's ribbons and scrollwork, and the replacement's first italic serif with spaced capitals, were both costume.
- Smell 3 (prompt residue) now counts real text cut mid-word by a crop or overlap.
- Smell 4 (bullseye) marks a centered logo lockup or masthead as `Motivated`.
- The skill now covers image-led graphic design (banners, posters, covers). The brief gains `Type` and `Objects` fields; the prompt rules say to use real, licensed images of real objects instead of generating them.

## 0.1.0 - 2026-12-08

- First public release: long-form guide (eight smells), agent skill (brief, prompt rules, audit rubric), NOTICE, and contributing guide.
- Audit rubric not yet validated against a reference image set.
