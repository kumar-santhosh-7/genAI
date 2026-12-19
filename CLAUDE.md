# CLAUDE.md

This repo is a Markdown knowledge base about generative AI. It has no code to build or test. [README.md](README.md) describes the layout.

## Where things go

| Kind | Folder | Template |
|---|---|---|
| An idea or technique that outlives any one product | `concepts/` | `templates/concept.md` |
| A model or model family | `models/` | `templates/model.md` |
| Something you install, call or sign up for | `tools/` | `templates/tool.md` |
| A reusable prompt | `prompts/` | `templates/prompt.md` |
| A research paper | `papers/` | `templates/paper.md` |
| A link worth following | `resources/README.md` | none, one line per link |
| News or a release | `updates/YYYY-MM.md` | none, one bullet per item |
| A short definition | `concepts/glossary.md` | none, keep alphabetical |

## When asked to add or update something

1. Look for an existing note first: check the folder's `README.md` index and grep the titles. Update the note you find instead of creating a duplicate.
2. Start each new note from its template. Name the file in kebab-case, with no date in the name (files in `updates/` are the exception).
3. Set `created` on a new note, and change `updated` to today's date on every edit.
4. Add or refresh the note's row in its folder's `README.md` index. Keep the rows alphabetical.
5. When a note introduces jargon, add the term to `concepts/glossary.md` and link it to the note.
6. For news, add one bullet to `updates/YYYY-MM.md` (newest first, with a source link). Create the month's file if it doesn't exist, and update the related model or tool note.

## Accuracy

- Look up facts that go stale (pricing, context or output limits, release dates, benchmark scores, versions, availability) in official docs or with a web search. Don't rely on memory for them. Give each one a source link and update `last_verified`.
- If a fact can't be verified, write `unverified`. Never guess it.
- Give every benchmark number with the benchmark's name and the source that reported it.
- Never invent citations, arXiv IDs, URLs or author lists.
- Keep the user's own observations under "My evaluations" or "My notes", apart from the facts that come from sources.

## Style

- Use plain Markdown with `#` headings and relative links between notes.
- Start each note with a one- or two-sentence summary. Prefer short sections and tables to long prose.
- Write tags in lowercase kebab-case.
