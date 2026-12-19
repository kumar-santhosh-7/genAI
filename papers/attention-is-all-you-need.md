---
title: Attention Is All You Need
authors: Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, Illia Polosukhin
year: 2017
venue: NeurIPS 2017
link: https://arxiv.org/abs/1706.03762
tags: [transformer, attention, architecture]
created: 2026-12-19
updated: 2026-12-19
---

# Attention Is All You Need

**TL;DR:** Introduces the Transformer, a sequence model built entirely from attention, with no recurrence and no convolution. It trained faster and translated better than the models of its time, and it became the architecture behind essentially every modern LLM.

## Problem

Recurrent sequence models process tokens one at a time. That limits parallel training and makes long-range dependencies hard to learn.

## Method

- **Self-attention**: every position computes a query, a key and a value. Its output is a weighted sum of the values, with weights `softmax(QKᵀ / √d_k)`.
- **Multi-head attention**: several attention heads run in parallel, and each can learn a different kind of relation.
- **Positional encodings**: sinusoidal encodings are added to the embeddings, because attention by itself ignores word order.
- **Encoder–decoder stack**: residual connections, layer normalization and position-wise feed-forward layers. The decoder masks future positions.

## Results

New state of the art on WMT 2014 English→German and English→French translation, at a fraction of the training cost of the previous best models.

## Why it matters

- Training in parallel over whole sequences made large-scale training practical.
- Both families descend from it: decoder-only models (the GPT line and most chat LLMs) and encoder-only models (BERT).
- Attention's cost grows quadratically with sequence length, which drove much later work on long context.

## My notes

## Related

- [Glossary](../concepts/glossary.md): attention, transformer
