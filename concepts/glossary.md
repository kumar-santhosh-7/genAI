# Glossary

Short definitions, kept alphabetical. When a term gets its own note, link the term to it.

## A

- **Agent**: A system in which an LLM works in a loop: it plans, calls tools, reads their results and decides the next step until the goal is met.
- **Alignment**: Making a model's behaviour match intended goals and values. Techniques include RLHF and other preference training.
- **Attention**: The mechanism that lets each token weigh every other token in the context when computing its representation. It is the core of the transformer.

## C

- **Chain-of-thought (CoT)**: Getting a model to write out intermediate reasoning before its final answer, by prompting or by training.
- **Chunking**: Splitting documents into pieces sized for embedding and retrieval.
- **Context window**: The maximum number of tokens, prompt plus output, that a model can handle in one request.

## D

- **Decoding / sampling**: How the next token is picked from the model's probability distribution: greedy, temperature, top-k or top-p.
- **Diffusion model**: A generative model that learns to reverse a gradual noising process. It is the dominant approach for image, video and audio generation.
- **Distillation**: Training a smaller "student" model to imitate a larger "teacher" model.

## E

- **Embedding**: A dense vector that represents text, an image or audio, placed so that similar meanings end up close together.
- **Evals**: Test sets and scoring methods used to measure the quality of a model or an application.

## F

- **Few-shot / zero-shot**: Giving a model a few worked examples in the prompt (few-shot), or none (zero-shot).
- **Fine-tuning**: Continuing to train a pretrained model on task-specific data to change its behaviour, style or format.
- **Foundation model**: A large model pretrained on broad data and adapted to many downstream tasks.

## G

- **Guardrails**: Checks around a model's inputs and outputs that enforce policy, format or safety.

## H

- **Hallucination**: Fluent output that is not supported by the input or by fact.

## I

- **In-context learning**: A model picking up a task from the instructions or examples in its prompt, without any weight updates.
- **Inference**: Running a trained model to produce outputs.

## L

- **LLM (large language model)**: A transformer trained on large text corpora to predict the next token, then usually tuned to follow instructions.
- **LoRA (low-rank adaptation)**: Fine-tuning by training small low-rank matrices added to frozen weights. It is cheap to train, and adapters are easy to swap. LoRA is the best-known PEFT method.

## M

- **MCP (Model Context Protocol)**: An open protocol for connecting AI applications to tools and data sources through a standard server interface.
- **Mixture of experts (MoE)**: An architecture where a router sends each token to a few of many expert sub-networks, so only part of the parameters is active per token.
- **Multimodal**: Handling more than one kind of input or output, such as text, images, audio or video.

## P

- **Parameters**: A model's learned weights. Model size is often quoted as a parameter count, for example 7B.
- **PEFT (parameter-efficient fine-tuning)**: Fine-tuning methods that train only a small number of added or selected parameters, such as LoRA and adapters.
- **Pretraining**: The initial large-scale self-supervised training on broad data.
- **Prompt caching**: Reusing the already-processed prefix of a prompt across requests to cut latency and cost.
- **Prompt engineering**: Designing instructions, examples and context so a model gives reliable outputs.
- **Prompt injection**: An attack where untrusted content in a model's input carries instructions that hijack its behaviour.

## Q

- **Quantization**: Storing weights at lower precision, such as 8-bit or 4-bit, to cut memory use and speed up inference at some cost in accuracy.

## R

- **[RAG (retrieval-augmented generation)](retrieval-augmented-generation.md)**: Retrieving relevant documents at query time and putting them in the prompt, so answers are grounded in that content.
- **Reasoning model / extended thinking**: A model that spends extra tokens reasoning before it answers, trading latency and cost for accuracy on hard problems.
- **Reranker**: A model that scores retrieved candidates against the query to reorder them before generation.
- **RLHF (reinforcement learning from human feedback)**: Training a reward model on human preference comparisons, then optimizing the LLM against that reward model.

## S

- **[Skill (Agent Skill)](../tools/claude-code-skills.md)**: A folder with a `SKILL.md` file of instructions, sometimes with scripts and resources, that an agent loads when a task calls for it. Until then, only the skill's name and description sit in the context.
- **Structured output**: Constraining a model's output to a schema, such as JSON.
- **System prompt**: Instructions placed before the conversation that set the model's role, rules and context.

## T

- **Temperature**: A sampling parameter. Higher values flatten the distribution and give more varied output; values near 0 favour the most likely token.
- **Token**: The unit of text a model reads and writes, often a piece of a word. In English, a token is roughly 3–4 characters on average, depending on the tokenizer.
- **Tool use / function calling**: The model emits a structured request to call a function defined by the developer, the application runs it, and the result goes back to the model.
- **Top-p (nucleus sampling)**: Sampling only from the smallest set of tokens whose combined probability reaches p.
- **[Transformer](../papers/attention-is-all-you-need.md)**: The neural-network architecture built on self-attention (Vaswani et al., 2017). It is the basis of modern LLMs.

## V

- **Vector database**: A store built for similarity search over embeddings, usually by approximate nearest-neighbour search.
