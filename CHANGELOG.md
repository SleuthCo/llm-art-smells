# Changelog

## 0.5.0 - 2026-12-10

From the antiques-sign field test, where independent auditors contradicted each other on identical pixels and three small silhouettes never passed:

- **Majority audit:** every keep-or-discard is decided by the majority of three independent audits. A three-way split counts as failed. A single-audit run must say its decisions are provisional.
- **Fix order:** a local fix applied as a repeatable post step (a compositing script) can come before structural fixes, since it can be reapplied to any regenerated image.
- **One emblem:** the brief and the craft checks now prefer one large emblem over several small icons when objects must read from a distance, with a 25% test.
- **Report:** anything marked not achievable names the kind of help that could achieve it.

## 0.4.0 - 2026-12-08

- The single revision pass becomes a bounded **revision loop** (SKILL.md section 5): fix one thing per pass, choose edit or regenerate by whether the fix is local or structural, discard regressions, keep the best-scoring image, and stop when everything passes, after 4 passes, or when the same item fails twice even after a change of method.
- Audits run in an **independent context** that sees only the image, the brief, and the audit rules, so the prompt writer never grades its own work.
- From the first loop run: structural fixes before local ones (regeneration discards local edits); a crop counts as a framing fix; describe the subject first when regenerating; decide regressions by the independent audit, not the prompt writer's impression; re-audit and take the majority when verdicts flip between near-identical images.
- New **brief check** in the audit output. Field test: a skill-built image passed every smell but missed the brief's lighting and camera position.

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
