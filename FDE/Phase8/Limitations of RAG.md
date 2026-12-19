# Limitations of RAG

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.19]].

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

- [[FDE/Phase8/Why RAG|Why RAG]]
- [[FDE/Phase8/Benefits of RAG|Benefits of RAG]]
- [[FDE/Phase8/RAG Evaluation|RAG Evaluation]]
- [[FDE/Phase8/RAG Guardrails|RAG Guardrails]]
- [[FDE/Phase8/RAG Pipeline and Optimization|RAG Pipeline and Optimization]]
- [[FDE/Phase8/RAG|RAG]]

## Sources

- [[FDE/syllabus/Phase8|Phase 8 syllabus]]
- [Jagadeesan Ganesh — A Comprehensive Guide to RAG (Medium)](https://medium.com/@jagadeesan.ganesh/a-comprehensive-guide-to-retrieval-augmented-generation-rag-what-it-is-and-how-to-use-it-ebd5a0ca8a83)
