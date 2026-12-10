# Examples

Each example is a real run. It shows the plain-prompt image, the image made with the skill, the brief, and a log of every revision pass with its independent-audit score.

| Example | Kind | First audit | Best | Not achievable |
|---|---|---|---|---|
| [Antiques shop sign](antiques-sign/) | Design (sign with type and images) | 12 | 5 | Recognizable antique silhouettes |
| [Security operations center](soc/) | Photograph-style scene | 5 | 3 | Monitor light on the faces |

Both runs used version 0.4.0 with one audit per pass. They are the reason 0.5.0 decides each keep-or-discard by a majority of three audits.

The images were generated with Gemini in December 2026. The silhouettes in the sign trace CC0 objects from The Metropolitan Museum of Art's Open Access collection. The write-ups and the compositing script are CC BY 4.0, like the rest of the repository. The generated images are also subject to Gemini's terms of use.
