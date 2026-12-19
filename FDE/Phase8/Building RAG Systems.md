# Building RAG Systems

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.19]].

A practical RAG build starts simple (naive RAG), then improves retrieval, grounding, and evaluation.

## Build Steps

1. **Define scope**
   - Use case, users, data sources, answer quality bar, latency/cost limits.
2. **Collect and ingest data**
   - Load docs/DB/API content; clean and normalize (see [[FDE/Phase8/Data Ingestion and Cleaning|Data Ingestion and Cleaning]]).
3. **Chunk and enrich metadata**
   - Split content into retrievable units; keep source/title/section/permissions metadata (see [[FDE/Phase8/RAG Chunking Strategies|RAG Chunking Strategies]]).
4. **Create embeddings and index**
   - Store vectors + lexical index/metadata for retrieval (see [[FDE/Phase8/RAG Indexing|RAG Indexing]], [[FDE/Phase8/Vector Embeddings and Search|Vector Embeddings and Search]]).
5. **Build retrieval**
   - Start with vector or hybrid search; add filters and top-k tuning (see [[FDE/Phase8/Hybrid Search RAG|Hybrid Search RAG]]).
6. **Add reranking (optional but high ROI)**
   - Retrieve broad, rerank to best evidence (see [[FDE/Phase8/RAG Reranking|RAG Reranking]]).
7. **Prompt and generation**
   - Assemble context + instructions; require citations / "not found" fallback (see [[FDE/Phase8/Prompt Engineering and Structured Outputs|Prompt Engineering and Structured Outputs]]).
8. **Evaluate**
   - Test retrieval and answer quality with golden questions (see [[FDE/Phase8/RAG Evaluation|RAG Evaluation]]).
9. **Add guardrails and observability**
   - Access control, prompt-injection defenses, logging, cost/latency monitoring (see [[FDE/Phase8/RAG Guardrails|RAG Guardrails]]).
10. **Deploy and iterate**
    - Monitor failures, refresh index on data changes, tune chunking/retrieval/prompts.

## Minimal MVP Stack

- Document loader/parser
- Chunker
- Embedding model
- Vector index (or hybrid search)
- LLM
- Eval set + logs

## Related

- [[FDE/Phase8/What is RAG|What is RAG]]
- [[FDE/Phase8/RAG Pipeline and Optimization|RAG Pipeline and Optimization]]
- [[FDE/Phase8/RAG Evaluation|RAG Evaluation]]
- [[FDE/Phase8/RAG Guardrails|RAG Guardrails]]
- [[FDE/Phase8/RAG|RAG]]

## Sources

- [[FDE/syllabus/Phase8|Phase 8 syllabus]]
- [Jagadeesan Ganesh — A Comprehensive Guide to RAG (Medium)](https://medium.com/@jagadeesan.ganesh/a-comprehensive-guide-to-retrieval-augmented-generation-rag-what-it-is-and-how-to-use-it-ebd5a0ca8a83)
