# RAG Query Rewriting

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.6](../syllabus/Phase8b.md#86-stage-6--rag-systems--vector-search-week-26).

Query rewriting transforms a user's raw question into a retrieval-friendly query. It improves retrieval when the original query is vague, short, conversational, or missing keywords.

## Why It Helps

- Users ask follow-ups ("what about pricing?") that lack context.
- Queries may use different words than the source documents.
- Complex questions may need decomposition into sub-queries.
- Better queries usually improve retrieval recall before generation.

## Common Techniques

| Technique | What it does | Example use |
|---|---|---|
| Rewrite | Rephrase query clearly and explicitly | Conversational chat follow-ups |
| Expansion | Add synonyms/related terms | Sparse keyword mismatch |
| Decomposition | Split into sub-questions | Multi-part questions |
| HyDE-style query transform | Generate hypothetical answer, embed it | Vague semantic queries |
| Step-back prompting | Ask a more general question first | Missing background context |

## Workflow

1. Receive user query (+ conversation context).
2. Detect if rewrite is needed (short/ambiguous/follow-up).
3. Rewrite/expand/decompose into one or more retrieval queries.
4. Retrieve candidates for each query.
5. Merge/deduplicate/rerank results.
6. Generate answer with citations.

## Guardrails

- Keep the original user intent; do not add facts.
- Log original query and rewritten query for debugging.
- Cap number of rewrites/sub-queries for latency/cost.
- Fall back to original query when rewrite confidence is low.

## Evaluation

- Compare retrieval metrics with and without rewriting.
- Track failure cases: over-broad rewrite, intent drift, unnecessary latency.

## Related

- [RAG](RAG.md)
- [RAG Reranking](RAG%20Reranking.md)
- [Types of RAG](Types%20of%20RAG.md)
- [Prompt Engineering and Structured Outputs](Prompt%20Engineering%20and%20Structured%20Outputs.md)

## Sources

- [Meilisearch — Query rewriting for RAG](https://www.meilisearch.com/blog/query-rewrite-rag)
- [Meilisearch — RAG techniques](https://www.meilisearch.com/blog/rag-techniques)
