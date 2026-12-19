---
title: Summarize a document for a specific reader
use_case: summarization
tested_with: []
tags: [summarization]
created: 2026-12-19
updated: 2026-12-19
---

# Summarize a document for a specific reader

> Writes a summary for a named reader and purpose instead of a generic abstract.

## Variables

| Name | Meaning |
|---|---|
| `{{audience}}` | Who will read the summary, e.g. "an engineering manager with two minutes" |
| `{{purpose}}` | What they need to do with it, e.g. "decide whether to adopt this library" |
| `{{length}}` | Target length, e.g. "5 bullets" |
| `{{document}}` | The text to summarize |

## Prompt

```text
<document>
{{document}}
</document>

Summarize the document above for {{audience}}. They need to {{purpose}}.

Write about {{length}}.
- Lead with the single point that matters most for their purpose.
- Give numbers, dates and names exactly as the document states them.
- Use only information from the document. If it lacks something they would need, say what is missing.
```

## Example

**Input:**

**Output:**

## Notes

- Naming the reader and their purpose decides what the summary keeps. A bare "summarize concisely" has nothing to choose by.
- The document goes first and the instructions after it, which tends to work better with long inputs. The tags keep the document apart from the instructions.
