# What is RAG

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.19]].

**RAG (Retrieval-Augmented Generation)** is an AI pattern where a system retrieves relevant external information at query time and gives it to an LLM as context before generating a response.

## Simple Definition

- **Retrieve:** find relevant chunks/documents from a knowledge source.
- **Augment:** add those chunks to the prompt/context.
- **Generate:** LLM produces an answer grounded in that context.

## Why It Exists

LLMs are strong at language but can hallucinate, be outdated, or lack private/domain knowledge. RAG adds a retrieval step so answers can be based on real sources.

## Core Components

| Component | Role |
|---|---|
| Knowledge source | Docs, wiki, PDFs, DB records, APIs |
| Chunking + indexing | Prepares content for retrieval |
| Retriever | Finds top relevant chunks (vector/keyword/hybrid) |
| Prompt builder | Combines question + retrieved context + instructions |
| LLM | Generates the final answer |
| Citations/evaluation (optional but recommended) | Shows sources and measures quality |

## Basic Flow

1. **User query:** user asks a question.
2. **Embedding/query preparation:** convert the query for retrieval (e.g., embedding or search query).
3. **Retrieval:** fetch the most relevant documents/chunks from an external knowledge base.
4. **Augmentation:** inject retrieved context into the prompt.
5. **Generation:** LLM generates a grounded answer (ideally with citations).

## Related

- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/Why RAG, Benefits and Applications|Why RAG, Benefits and Applications]]
- [[FDE/Phase8/RAG Paradigms|RAG Paradigms]]
- [[FDE/Phase8/RAG Pipeline and Optimization|RAG Pipeline and Optimization]]
- [[FDE/Phase8/Types of RAG|Types of RAG]]

## Sources

- [[FDE/syllabus/Phase8|Phase 8 syllabus]]
- [Meilisearch — RAG types](https://www.meilisearch.com/blog/rag-types)
- [Jagadeesan Ganesh — A Comprehensive Guide to RAG (Medium)](https://medium.com/@jagadeesan.ganesh/a-comprehensive-guide-to-retrieval-augmented-generation-rag-what-it-is-and-how-to-use-it-ebd5a0ca8a83)
