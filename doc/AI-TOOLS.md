# AI tools used

The organisers ask every team to list the AI tools it used. **Team: please add any other tools you used** (for example for research, images, video editing or translation) before the final submission.

| Tool | What we used it for |
|---|---|
| **Claude** (Anthropic) | Brainstorming features; designing and writing the prototype code (`index.html`); the rule-based recommendation logic; Modern Standard Arabic and English copy; the project plan and documentation in this repository; researching existing solutions and drive times. |
| **Figma** | Early screen designs for the first prototype (created through Claude's Figma connection). |
| *(add others)* | |

## AI inside the product

The current TripMate prototype does **not** call an AI model at run time. TripMate's recommendations come from a transparent, rule-based model that runs in the browser (see [MODELS-DATA-ASSUMPTIONS.md](MODELS-DATA-ASSUMPTIONS.md)). A language model for free-text conversation is planned after the hackathon.

## How we checked AI output

- Every screen and flow was clicked through and tested in English and Arabic, on desktop and mobile sizes.
- Facts used in the product (drive times, the paved road to Moreeb Dune) were checked against published sources, listed in [MODELS-DATA-ASSUMPTIONS.md](MODELS-DATA-ASSUMPTIONS.md).
- All business data is labelled as sample data in the interface.
