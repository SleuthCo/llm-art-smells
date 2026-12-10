# LLM Art Smells

A field guide to the recognizable defaults of generated images, plus an agent skill that writes better image prompts and audits the results.

Generated images drift toward the center of their training data: glowing, glossy, centered, saturated, epic. This repository names nine of those defaults ("smells"), explains why models produce them, and gives an agent a procedure to avoid them.

The governing idea comes from cinematography: **motivated lighting**. Every light in the frame needs a plausible source. Generalized: every element of an image should be motivated by the subject, not by the model's priors.

## The nine smells

1. **Unmotivated light:** rim light and god rays with no source
2. **The lacquer:** poreless skin, every material equally glossy
3. **Prompt residue:** almost-text, literal prompt words, ghost signatures
4. **The bullseye:** centered, frontal, background melted into bokeh
5. **Greeble debt:** detail everywhere, hierarchy nowhere
6. **The sunset monoculture:** teal-and-orange, everything saturated
7. **Epic loneliness:** the lone figure facing the vast glowing thing
8. **Period costume:** fake grain, ribbons, and "old-timey" type with no cause in the subject
9. **Counterfeit artifacts:** invented cards, coins, or maps shown to people who know the real ones

## Repository layout

```text
llm-art-smells/SKILL.md     The skill: brief, prompt rules, audit rubric, output format
llm-art-smells/references/design-craft.md
                            Craft checks for image-led design: hierarchy, type, layout,
                            color, cropping, reduction, proofing, handover
docs/LLM_ART_SMELLS.md      The long-form guide for human readers
examples/                   Worked before/after runs with briefs, pass logs and scores
```

## How it works

The skill runs in two places:

- **Before generation (brief).** The agent fills in a short brief (about, light, surfaces, text, type, framing, focus, palette, action, medium, objects) and writes the prompt from it. It refuses the usual incantation tokens (`8k`, `trending on artstation`, `cinematic lighting`, and others) and replaces them with the specific thing they stood for.
- **After generation (audit).** An agent that can see images scores the result against the nine smells: `Clean`, `Smell`, `Motivated`, or `Not visible`, each with evidence that points to a region of the image. It also checks every field of the brief, then gives one biggest fix. A smell is never a smell when the brief asked for it.
- **Revision loop.** Fix one thing per pass and audit again, with the audit run in a fresh context that sees only the image and the brief, so the prompt writer never grades its own work. Keep-or-discard decisions take the majority of three such audits, because single audits disagree with each other. It keeps the best image, discards regressions, and stops when everything passes, after 4 passes, or when the same item fails twice even after a change of method.
- **For designs (craft).** For banners, posters, and covers, the agent also builds and proofs with `references/design-craft.md`: testable checks for hierarchy, typography, layout, color, cropping, and reduction, and a proof list (actual size, in context, small, narrow, squint, grayscale, every word, the file).

## Quick start

- **Claude Code:** copy `llm-art-smells/` into `~/.claude/skills/` (personal) or `.claude/skills/` (project).
- **Claude apps:** zip the `llm-art-smells/` folder and upload it as a skill.
- **Other agent runtimes:** use the folder unchanged if the runtime loads SKILL.md skill folders. Otherwise paste SKILL.md sections 1–5 into the agent's always-applied instructions. Prefer always-loaded instructions over a knowledge index, which can return only excerpts.

The audit needs a model that can see images. Without vision, the skill runs the brief and prompt modes only and says that no audit was done.

## Status and limitations

Version 0.5.0. The guide and the brief/prompt rules are ready to use. The audit is **not yet validated**: there is no reference image set with known verdicts yet, so audit consistency across models is untested.

Some smells should be easier for a vision model to judge than others, though this is untested. Prompt residue (3), the bullseye (4), the sunset monoculture (6), and counterfeit artifacts (9) are local and visible, although (9) needs a model that knows the real objects. Unmotivated light (1) and greeble debt (5) need a judgment about the whole scene and are likely less consistent. Treat audit verdicts on those as prompts for a human look, not as final.

Contributions of reference images with agreed verdicts are the most useful thing you can send. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Text and skill: [CC BY 4.0](LICENSE).

A companion to [LLM UI Smells](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) by birep, which does the same for generated user interfaces. See [NOTICE](NOTICE).
