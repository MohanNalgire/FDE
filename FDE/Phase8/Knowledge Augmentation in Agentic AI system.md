# Knowledge Augmentation in Agentic AI System

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.18]].

Knowledge augmentation gives an LLM/agent access to information beyond its model weights: documents, APIs, databases, knowledge graphs, or live web results. In agentic systems, this is what makes answers grounded, current, and auditable.

## Why It Matters

- **Freshness:** model weights go stale; external knowledge can be updated.
- **Grounding:** responses can cite retrieved evidence instead of guessing.
- **Domain specificity:** use private/customer knowledge without retraining.
- **Traceability:** structured sources (KGs, records, cited docs) support explainability.
- **Agent reliability:** agents can decide when to retrieve, verify, or escalate.

## Core Knowledge-Augmentation Patterns

| Pattern | How it works | Best for | Trade-off |
|---|---|---|---|
| [[FDE/Phase8/RAG\|RAG]] | Retrieve relevant chunks at query time and inject into prompt | Large/changing corpora, grounded Q&A | Retrieval/index quality becomes the ceiling |
| [[FDE/Phase8/RAG Comparisons\|CAG (Cache-Augmented Generation)]] | Preload stable corpus into context/KV cache and reuse | Small, stable knowledge; low-latency repeated queries | Context limits; stale if knowledge changes |
| [[FDE/Phase8/RAG Comparisons\|KAG (Knowledge-Augmented Generation)]] | Use structured knowledge (entities/relations/KG) + reasoning | Multi-hop, rule-heavy, traceable domain answers | Higher modeling/curation cost |
| [[FDE/Phase8/KnowledgeGraph\|GraphRAG]] | Retrieve via entity/relationship graph, then synthesize | Thematic/multi-hop questions across linked facts | Graph build/maintenance complexity |
| [[FDE/Phase8/Hybrid Search RAG\|Hybrid RAG]] | Combine keyword/BM25 + dense vector retrieval, fuse/rerank | Mixed queries (exact terms + semantics) | More retrieval components to tune |
| [[FDE/Phase8/Types of RAG\|Agentic / Corrective RAG]] | Agent critiques evidence, rewrites query, retrieves again, uses tools | Ambiguous or high-stakes workflows | More latency/cost/control complexity |
| [[FDE/Phase8/Zero-Indexing and Web-Augmented Generation\|Zero-Indexing / Web-Augmented Generation]] | Fetch live web/API results at query time (no prebuilt index) | Breaking news, external/unindexed sources | Variable latency, source noise, injection risk |

> Note: some sources use "CAG" to mean Context-Augmented Generation. In this syllabus, CAG here means Cache-Augmented Generation.

## How an Agent Uses These Patterns

1. **Understand intent:** what does the user need?
2. **Select source/strategy:** vector index, KG, cache, web/API, or hybrid.
3. **Retrieve evidence:** search/fetch/graph traversal.
4. **Validate evidence:** relevance, coverage, provenance, permissions.
5. **Generate answer/action:** grounded response or tool action.
6. **Loop if needed:** rewrite query, retrieve again, or escalate to human.

## Selection Rule of Thumb

- **Changing/large knowledge** -> RAG.
- **Small/stable knowledge, repeated queries** -> CAG.
- **Relationship-heavy multi-hop domain** -> KAG/GraphRAG.
- **Exact terms + semantic meaning** -> Hybrid RAG.
- **Ambiguous/high-stakes questions** -> Agentic/Corrective RAG.
- **Live external pages/news** -> Zero-Indexing/Web-Augmented.

## Guardrails

- Treat retrieved/web content as untrusted input (prompt-injection risk).
- Enforce access control on retrieved chunks/records.
- Require citations/provenance for high-stakes answers.
- Log retrieval sources, prompts, model, and validation outcomes.
- Fall back safely when evidence is insufficient.

## Related

- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/Types of RAG|Types of RAG]]
- [[FDE/Phase8/RAG Comparisons|RAG Comparisons]]
- [[FDE/Phase8/Hybrid Search RAG|Hybrid Search RAG]]
- [[FDE/Phase8/KnowledgeGraph|KnowledgeGraph]]
- [[FDE/Phase8/Zero-Indexing and Web-Augmented Generation|Zero-Indexing and Web-Augmented Generation]]
- [[FDE/Phase8/Agentic Workflows|Agentic Workflows]]

## Sources

- [DEV.to — RAG, CAG, KAG and Jev: From RAG to Agentic AI Systems](https://dev.to/leolanese/rag-cag-kag-and-jev-from-rag-to-agentic-ai-systems-49bh)
- [Meilisearch — RAG types](https://www.meilisearch.com/blog/rag-types)
- [[FDE/syllabus/Phase8|Phase 8 syllabus]]
