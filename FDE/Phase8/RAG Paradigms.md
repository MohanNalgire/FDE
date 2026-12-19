# RAG Paradigms

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.19]].

RAG paradigms describe how mature the retrieval-generation workflow is: from a simple retrieve-then-generate pipeline to advanced and modular systems.

## 1) Naive RAG

A basic pipeline: chunk -> embed/index -> retrieve top-k -> prompt LLM.

**Pros**
- Simple to build.
- Good baseline.

**Cons**
- Retrieval misses/noise.
- Weak on complex or multi-step queries.
- Limited control over quality.

## 2) Advanced RAG

Improves retrieval quality before and after retrieval.

**Common techniques**
- Better chunking and metadata.
- Query rewriting/expansion.
- Hybrid search (keyword + vector).
- Reranking.
- Context compression/filtering.

**Pros**
- Better precision/recall and grounding.

**Cons**
- More components and tuning.

## 3) Modular RAG

Builds RAG as composable modules (retrieve, route, rerank, tools, memory, generation, evaluation) that can be rearranged per task.

**Common modules**
- Router (which source/method to use)
- Retriever(s)
- Reranker
- Query rewriter
- Tool/API connectors
- Memory
- Generator
- Evaluator/guardrails

**Pros**
- Flexible and scalable for real products.
- Supports agentic/corrective workflows.

**Cons**
- Higher system complexity and observability needs.

## Quick Comparison

| Paradigm | Complexity | Best for |
|---|---|---|
| Naive RAG | Low | MVPs, simple Q&A |
| Advanced RAG | Medium | Production quality improvement |
| Modular RAG | High | Complex/agentic, multi-source systems |

## Related

- [[FDE/Phase8/What is RAG|What is RAG]]
- [[FDE/Phase8/RAG Pipeline and Optimization|RAG Pipeline and Optimization]]
- [[FDE/Phase8/Types of RAG|Types of RAG]]
- [[FDE/Phase8/RAG|RAG]]

## Sources

- [[FDE/syllabus/Phase8|Phase 8 syllabus]]
- [Meilisearch — RAG types](https://www.meilisearch.com/blog/rag-types)
