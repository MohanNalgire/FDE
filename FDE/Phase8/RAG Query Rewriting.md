# RAG Query Rewriting

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.18]].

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

- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/RAG Reranking|RAG Reranking]]
- [[FDE/Phase8/Types of RAG|Types of RAG]]
- [[FDE/Phase8/Prompt Engineering and Structured Outputs|Prompt Engineering and Structured Outputs]]

## Sources

- [Meilisearch — Query rewriting for RAG](https://www.meilisearch.com/blog/query-rewrite-rag)
- [Meilisearch — RAG techniques](https://www.meilisearch.com/blog/rag-techniques)
