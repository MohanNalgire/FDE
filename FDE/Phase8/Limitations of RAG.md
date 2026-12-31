# Limitations of RAG

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.6](../syllabus/Phase8b.md#86-stage-6--rag-systems--vector-search-week-26).

RAG improves grounding, but it does not guarantee correct answers. Quality depends on data, retrieval, and system design.

## Key Limitations

| Limitation | Why it happens | Mitigation |
|---|---|---|
| Data quality dependency | Bad/outdated/incomplete sources lead to bad answers | Source curation, freshness checks, metadata |
| Retrieval misses | Relevant chunk not retrieved (chunking/query/index issues) | Better chunking, hybrid search, query rewriting |
| Irrelevant/noisy context | Retrieved chunks don't match intent | Reranking, filters, context compression |
| Retrieval latency | Extra retrieval/reranking adds delay | Caching, smaller top-k, fast indexes |
| Context window limits | Too much/too little context hurts answers | Chunk sizing, reranking, summarization |
| Hallucination still possible | Model may ignore or misread context | Grounding prompts, citations, faithfulness evals |
| Infra/maintenance overhead | Indexing, embeddings, sync, monitoring required | Automation, observability, incremental updates |
| Security risks | Prompt injection or data leakage via retrieved content | Access control, sanitization, guardrails |

## Practical Takeaway

Use RAG when external knowledge is needed, but treat retrieval quality, evaluation, and guardrails as core product requirements.

## Related

- [Why RAG](Why%20RAG.md)
- [Benefits of RAG](Benefits%20of%20RAG.md)
- [RAG Evaluation](RAG%20Evaluation.md)
- [RAG Guardrails](RAG%20Guardrails.md)
- [RAG Pipeline and Optimization](RAG%20Pipeline%20and%20Optimization.md)
- [RAG](RAG.md)

## Sources

- [Phase 8 syllabus](../syllabus/Phase8.md)
- [Jagadeesan Ganesh — A Comprehensive Guide to RAG (Medium)](https://medium.com/@jagadeesan.ganesh/a-comprehensive-guide-to-retrieval-augmented-generation-rag-what-it-is-and-how-to-use-it-ebd5a0ca8a83)
