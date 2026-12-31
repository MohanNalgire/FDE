# Hybrid Search RAG

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.6](../syllabus/Phase8b.md#86-stage-6--rag-systems--vector-search-week-26).

Hybrid search RAG combines lexical retrieval (keyword/BM25/full-text) and semantic retrieval (dense vectors) so the system can match both exact terms and meaning.

## Why Hybrid Search

- **Semantic search** finds meaning even when wording differs.
- **Keyword search** wins for exact IDs, names, codes, rare terms, and compliance strings.
- Real user queries often need both.

## How It Works

1. Run keyword search (e.g., BM25) on the query.
2. Run dense vector search on the query embedding.
3. Fuse results (commonly Reciprocal Rank Fusion, RRF).
4. Optionally rerank top candidates.
5. Pass selected evidence to the LLM for grounded generation.

## When to Use

- Enterprise knowledge bases with mixed natural language and identifiers.
- Customer support/search assistants where users type partial, typo-prone, or domain-specific queries.
- RAG systems where semantic-only retrieval misses exact terms.

## Strengths

- Better recall/precision balance than single-mode retrieval.
- More robust across query styles.
- High-return production baseline.

## Trade-offs

- More infrastructure/components to tune.
- Needs scoring/fusion decisions and evaluation.
- Still requires reranking/guardrails for high-stakes accuracy.

## FDE Checklist

- Start with hybrid + reranking as a default baseline.
- Keep lexical indexes for exact-match fields (IDs, SKUs, policy numbers).
- Evaluate on real domain queries, not generic benchmarks only.

## Related

- [RAG](RAG.md)
- [Vector Embeddings and Search](Vector%20Embeddings%20and%20Search.md)
- [RAG Reranking](RAG%20Reranking.md)
- [Knowledge Graph](KnowledgeGraph.md)

## Sources

- [Meilisearch — Hybrid search RAG](https://www.meilisearch.com/blog/hybrid-search-rag)
- [Meilisearch — RAG techniques](https://www.meilisearch.com/blog/rag-techniques)
