# genAI

A personal knowledge base for generative AI: concepts, models, tools, prompts, papers and news. Everything is plain Markdown, so it is easy to search, diff and grow.

## Layout

| Folder | What goes there |
|---|---|
| [concepts/](concepts/) | Ideas and techniques (RAG, fine-tuning, agents…) and the [glossary](concepts/glossary.md) |
| [models/](models/) | One note per model or model family, plus a comparison table |
| [tools/](tools/) | Frameworks, libraries, APIs, vector databases and apps |
| [prompts/](prompts/) | Reusable prompts and prompt patterns that worked |
| [papers/](papers/) | Reading notes on research papers |
| [resources/](resources/) | Courses, blogs, newsletters, talks and repos worth following |
| [updates/](updates/) | A dated log of AI news and releases, one file per month |
| [templates/](templates/) | Starting points for each kind of note |

## Adding a note

1. Copy the matching file from [templates/](templates/) into its folder and give it a kebab-case name (`concepts/retrieval-augmented-generation.md`).
2. Fill in the front matter and the sections. Delete any section that doesn't apply.
3. Add a row for the note to that folder's `README.md` index.
4. New term? Add it to the [glossary](concepts/glossary.md).
5. News or a release? Add a line to this month's file in [updates/](updates/), and update the model or tool note if there is one.

## Conventions

- Dates are ISO: `2026-12-19`.
- Facts that go stale (pricing, context windows, benchmark scores, versions, availability) get a source link and a `last_verified` date.
- Link between notes with relative links.
- Tags are lowercase kebab-case: `rag`, `fine-tuning`, `open-weights`.
