# Contributing to LLM Art Smells

Contributions from artists, art directors, photographers, and agent builders are welcome.

## Before you open an issue or pull request

- **Only attach images you have the right to share.** Generated images you made are fine. Do not attach other people's artwork, photographs of real people without consent, or images of known characters or brands.
- Describe one problem per issue.

## Types of change

1. **New smell.** Describe the pattern, why models produce it, and the fix. Give a prompt that reliably produces it and, if you can, a generated example. Explain why an existing smell does not cover it. A smell is a matter of taste that makes images generic; a correctness failure (hands, object logic) is out of scope.
2. **Audit rubric change (SKILL.md section 4).** State the false positive or false negative the change prevents, with the image or a description of it, the incorrect verdict, and the correct verdict.
3. **Prompt rule change (SKILL.md section 3).** Show a before-and-after prompt and the difference it made, on a named model.
4. **Craft check change (`references/design-craft.md`).** Every check needs a rule and a way to test it. State the design failure it catches; a rule with no test, or a matter of personal taste, will not be merged.
5. **Model failure report.** Name the model and platform, the brief or prompt, and what the skill got wrong.

## Versioning

When you change the skill, update `metadata.version` in SKILL.md and add an entry to CHANGELOG.md.
