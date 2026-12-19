# RAG Pipeline and Optimization

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.19]].

A RAG pipeline is the end-to-end flow from raw data to grounded answers. Optimization focuses on retrieval quality, latency, cost, and safety.

## Pipeline Stages

1. **Ingest:** load docs/data from sources.
2. **Parse/clean:** extract text, remove noise, preserve structure/metadata.
3. **Chunk:** split into retrieval units ([[FDE/Phase8/RAG Chunking Strategies|Chunking strategies]]).
4. **Embed:** convert chunks to vectors (for dense retrieval).
5. **Index:** store vectors + metadata/keywords ([[FDE/Phase8/RAG Indexing|RAG indexing]]).
6. **Retrieve:** get candidates (dense/keyword/hybrid).
7. **Rerank:** reorder candidates by relevance ([[FDE/Phase8/RAG Reranking|Reranking]]).
8. **Augment prompt:** assemble context + instructions + citations.
9. **Generate:** LLM answers using retrieved evidence.
10. **Evaluate/monitor:** measure quality and regressions ([[FDE/Phase8/RAG Evaluation|RAG evaluation]]).

## Optimization Levers

| Stage | What to optimize |
|---|---|
| Chunking | Chunk size/overlap, structure-aware splitting, metadata |
| Query | [[FDE/Phase8/RAG Query Rewriting|Query rewriting]], expansion, intent routing |
| Retrieval | [[FDE/Phase8/Hybrid Search RAG|Hybrid search]], filters, top-k tuning |
| Ranking | [[FDE/Phase8/RAG Reranking|Reranking]], dedupe, context compression |
| Prompting | Clear grounding instructions, citation format, "not found" fallback |
| Safety | [[FDE/Phase8/RAG Guardrails|Guardrails]], access control, prompt-injection defenses |
| Ops | Caching, latency budgets, token/cost tracking, observability |

## Practical Tuning Order

1. Fix parsing/chunking (bad chunks = bad retrieval).
2. Add hybrid search + metadata filters.
3. Add reranking.
4. Improve prompt/grounding and citations.
5. Add evals and monitor failures.

## Enhanced Techniques

- **Multi-stage retrieval:** coarse retrieval first, then fine reranking/filtering.
- **Feedback loops:** use user/system feedback to improve retrieval and prompts.
- **Domain-specific adaptation:** tune embeddings/indexes/prompts for the domain.
- **Real-time index updates:** keep knowledge fresh for changing sources.
- **Document summarization/compression:** reduce noisy context before generation.

## Related

- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/RAG Chunking Strategies|RAG Chunking Strategies]]
- [[FDE/Phase8/RAG Query Rewriting|RAG Query Rewriting]]
- [[FDE/Phase8/RAG Reranking|RAG Reranking]]
- [[FDE/Phase8/Hybrid Search RAG|Hybrid Search RAG]]
- [[FDE/Phase8/RAG Indexing|RAG Indexing]]
- [[FDE/Phase8/RAG Evaluation|RAG Evaluation]]
- [[FDE/Phase8/RAG Guardrails|RAG Guardrails]]

## Sources

- [[FDE/syllabus/Phase8|Phase 8 syllabus]]
- [Meilisearch — RAG types](https://www.meilisearch.com/blog/rag-types)
- [Jagadeesan Ganesh — A Comprehensive Guide to RAG (Medium)](https://medium.com/@jagadeesan.ganesh/a-comprehensive-guide-to-retrieval-augmented-generation-rag-what-it-is-and-how-to-use-it-ebd5a0ca8a83)
