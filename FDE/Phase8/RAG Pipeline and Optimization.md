# RAG Pipeline and Optimization

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.6](../syllabus/Phase8b.md#86-stage-6--rag-systems--vector-search-week-26).

A RAG pipeline is the end-to-end flow from raw data to grounded answers. Optimization focuses on retrieval quality, latency, cost, and safety.

## Pipeline Stages

1. **Ingest:** load docs/data from sources.
2. **Parse/clean:** extract text, remove noise, preserve structure/metadata.
3. **Chunk:** split into retrieval units ([Chunking strategies](RAG%20Chunking%20Strategies.md)).
4. **Embed:** convert chunks to vectors (for dense retrieval).
5. **Index:** store vectors + metadata/keywords ([RAG indexing](RAG%20Indexing.md)).
6. **Retrieve:** get candidates (dense/keyword/hybrid).
7. **Rerank:** reorder candidates by relevance ([Reranking](RAG%20Reranking.md)).
8. **Augment prompt:** assemble context + instructions + citations.
9. **Generate:** LLM answers using retrieved evidence.
10. **Evaluate/monitor:** measure quality and regressions ([RAG evaluation](RAG%20Evaluation.md)).

## Optimization Levers

| Stage | What to optimize |
|---|---|
| Chunking | Chunk size/overlap, structure-aware splitting, metadata |
| Query | [Query rewriting](RAG%20Query%20Rewriting.md), expansion, intent routing |
| Retrieval | [Hybrid search](Hybrid%20Search%20RAG.md), filters, top-k tuning |
| Ranking | [Reranking](RAG%20Reranking.md), dedupe, context compression |
| Prompting | Clear grounding instructions, citation format, "not found" fallback |
| Safety | [Guardrails](RAG%20Guardrails.md), access control, prompt-injection defenses |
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

- [RAG](RAG.md)
- [RAG Chunking Strategies](RAG%20Chunking%20Strategies.md)
- [RAG Query Rewriting](RAG%20Query%20Rewriting.md)
- [RAG Reranking](RAG%20Reranking.md)
- [Hybrid Search RAG](Hybrid%20Search%20RAG.md)
- [RAG Indexing](RAG%20Indexing.md)
- [RAG Evaluation](RAG%20Evaluation.md)
- [RAG Guardrails](RAG%20Guardrails.md)

## Sources

- [Phase 8 syllabus](../syllabus/Phase8.md)
- [Meilisearch — RAG types](https://www.meilisearch.com/blog/rag-types)
- [Jagadeesan Ganesh — A Comprehensive Guide to RAG (Medium)](https://medium.com/@jagadeesan.ganesh/a-comprehensive-guide-to-retrieval-augmented-generation-rag-what-it-is-and-how-to-use-it-ebd5a0ca8a83)
