# RAG Reranking

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.18]].

Reranking is a second-stage retrieval step that re-scores an initial set of retrieved candidates and selects the most relevant context for generation.

## Why Reranking Matters

- First-stage retrieval (vector/BM25/hybrid) is optimized for speed and recall.
- Top-k retrieved chunks may be semantically close but not actually useful.
- Reranking improves precision, which usually improves grounded answer quality.

## How It Works

1. Retrieve a broad candidate set (e.g., top 20–50).
2. Score each candidate against the query using a reranker (cross-encoder or LLM scorer).
3. Sort by reranker score.
4. Send top-n chunks (e.g., top 3–5) to the generator.

## Common Approaches

| Approach | Strength | Trade-off |
|---|---|---|
| Cross-encoder reranker | Strong relevance scoring | Extra latency/cost |
| LLM-based reranking | Flexible, can use instructions | Higher cost, less deterministic |
| Hybrid retrieve + rerank | Good production baseline | More pipeline complexity |

## Practical Pattern

- Use **hybrid retrieval** for candidate recall.
- Use **reranking** for final precision.
- Keep citations tied to the reranked chunks actually sent to the LLM.

## Evaluation

- Measure retrieval quality before/after reranking (`recall@k`, MRR, nDCG).
- Track answer faithfulness and "context used" vs "context retrieved".
- Watch latency and cost budget.

## FDE Checklist

- Log initial scores and rerank scores for debugging.
- Set a relevance threshold to abstain when evidence is weak.
- Rerank after metadata/access filters, not before.

## Related

- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/Vector Embeddings and Search|Vector Embeddings and Search]]
- [[FDE/Phase8/Hybrid Search RAG|Hybrid Search RAG]]
- [[FDE/Phase8/RAG Evaluation|RAG Evaluation]]

## Sources

- [Meilisearch — RAG reranking](https://www.meilisearch.com/blog/rag-reranking)
- [Meilisearch — 9 advanced RAG techniques](https://www.meilisearch.com/blog/rag-techniques)
