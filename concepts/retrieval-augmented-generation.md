---
title: Retrieval-augmented generation (RAG)
tags: [rag, retrieval, embeddings]
created: 2026-12-19
updated: 2026-12-19
sources:
  - https://arxiv.org/abs/2005.11401
---

# Retrieval-augmented generation (RAG)

> At query time, fetch the documents relevant to the question and put them in the prompt, so the model answers from that content rather than from memory alone.

## How it works

**Indexing (done ahead of time)**

1. Load the documents and clean them: strip boilerplate, keep structure such as headings.
2. Split them into chunks, often a few hundred tokens each with some overlap.
3. Embed each chunk, then store the vector, the text and its metadata in a vector index.

**Answering (for each query)**

1. Embed the query, optionally after rewriting it.
2. Retrieve the top-k chunks by similarity. Retrieval is often combined with keyword search (BM25), which is called hybrid search.
3. Optionally rerank the candidates with a cross-encoder or an LLM, and keep the best few.
4. Put those chunks in the prompt, with instructions to answer only from them and to cite them.

## When to use it

- The model needs knowledge it was never trained on (private documents, recent data) and fine-tuning is not wanted.
- Answers should cite their sources.
- The knowledge changes often. Updating it only takes re-indexing.

Consider an alternative when:

- The whole corpus fits in the context window. Then you can put all of it in the prompt and use prompt caching.
- You need a change of style, format or behaviour rather than new knowledge. Then use fine-tuning or better prompting.
- You need fresh public information. Then give the model a web search tool.

## Design choices

| Choice | Trade-off |
|---|---|
| Chunk size | Small chunks match precisely but lose context; large chunks carry context but retrieve more noise |
| Dense, keyword or hybrid search | Dense search handles paraphrases; keyword search handles exact names, codes and IDs; hybrid search gets both |
| Reranking | Better precision, at extra latency and cost |
| top-k | More recall, but more noise and more tokens |
| Metadata filters | Narrow by date, source or permissions before the similarity search |

## Pitfalls

- Most failures are retrieval failures. Check what was retrieved before you blame the model.
- Chunks can lose their context ("it", "the table above"). Prepend the document title and section heading to each chunk.
- The index goes stale when the source documents change.
- Retrieved text can carry prompt injection, so treat it as data, never as instructions.
- Access control matters: never retrieve what the user isn't allowed to see.

## Evaluating

- **Retrieval**: recall@k or hit rate, on a set of questions whose source passages are known.
- **Generation**: faithfulness (is every claim supported by the retrieved context?) and answer relevance.

## Related

- [Glossary](glossary.md): embedding, chunking, reranker, vector database

## Sources

- Lewis et al., 2020, *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*: https://arxiv.org/abs/2005.11401
