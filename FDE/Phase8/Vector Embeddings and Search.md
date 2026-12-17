# Vector Embeddings and Search

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.6 Stage 6 · Vector Embeddings and Search (Week 26)|Phase 8.6]].

Retrieval quality caps most RAG products; hybrid search plus reranking is usually the highest-return improvement.

## Embeddings and chunking

- **Dense embeddings:** choose an embedding model by evaluating it on domain queries.
- **Semantic chunking:** ~500–1000 tokens per chunk with 10–20% overlap for unstructured text; structure-aware chunking for contracts, tables and code.
- **Similarity:** cosine similarity in embedding space.

## Indexing and retrieval

- **HNSW** approximate nearest-neighbor indexing; tune parameters against the recall/latency trade-off.
- **BM25** keyword search for exact terms, IDs and rare tokens.
- **Reranking:** cross-encoder retrieve ~50 candidates, rerank to the top 5.
- **Hybrid retrieval:** parallel dense + keyword results fused with Reciprocal Rank Fusion (RRF).
- **Metadata filtering and access control:** per-tenant / per-department filters enforced at query time.

## Evaluation

- **recall@k, MRR, nDCG** on a labeled query set; evaluate retrieval before blaming the generator.

## Vector store selection

- **pgvector** default under ~5M vectors when PostgreSQL already exists.
- **Qdrant** for latency-critical, metadata-heavy filtering; **Pinecone** when the customer prefers zero-ops SaaS (namespace isolation, cost vs. control trade-off).
- **FAISS** (in-process ANN), **Chroma** (local/dev), **Weaviate** (schema'd hybrid search, managed option) - choose by ops model, hybrid-search need and scale.

## FDE framing

- Citations back to source chunks are a product requirement, not a nice-to-have.
- Choose managed vs. self-hosted on residency, budget and ops ownership, not novelty.

## Related

- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/KnowledgeGraph|Knowledge Graph]]
- [[FDE/Phase8/Data Ingestion and Cleaning|Data Ingestion and Cleaning]]
- [[FDE/syllabus/Phase8#8.8 Stage 8 · AI Architecture (Week 29)|Phase 8.8 · AI Architecture]]
