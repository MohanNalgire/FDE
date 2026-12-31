# RAG Indexing

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.6](../syllabus/Phase8b.md#86-stage-6--rag-systems--vector-search-week-26).

RAG indexing is the process of preparing and storing knowledge so it can be retrieved efficiently and accurately at query time. Indexing quality is a major driver of RAG quality.

## What Gets Indexed

- **Chunk text:** the retrievable content.
- **Embeddings:** dense vectors for semantic search.
- **Lexical index:** inverted index/BM25 terms for keyword search.
- **Metadata:** source, section, page, timestamps, tenant, permissions, document type.
- **Graph/hierarchy (optional):** entity links or tree structures (e.g., GraphRAG/RAPTOR).

## Indexing Pipeline

1. Ingest and parse documents.
2. Clean/normalize text.
3. Chunk content.
4. Extract metadata and access-control fields.
5. Generate embeddings.
6. Write to vector/lexical indexes.
7. Store document-chunk lineage for citations.
8. Refresh incrementally when sources change.

## Key Decisions

- **Chunking strategy:** affects what can be retrieved.
- **Embedding model:** affects semantic match quality and cost.
- **Index type:** HNSW/vector DB, BM25/full-text, hybrid.
- **Update strategy:** full rebuild vs incremental sync/CDC.
- **Metadata schema:** enables filtering, routing, and auditability.

## Common Failure Modes

- Stale index after source updates.
- Missing metadata for filters/citations.
- Duplicate chunks causing noisy retrieval.
- Index/model mismatch (new model, old embeddings).

## FDE Checklist

- Make indexing idempotent and retry-safe.
- Version chunking/parsing/embedding configs.
- Track lineage: chunk -> source document/section/page.
- Reindex when embedding model or chunking rules change.

## Related

- [RAG](RAG.md)
- [RAG Chunking Strategies](RAG%20Chunking%20Strategies.md)
- [Data Ingestion and Cleaning](Data%20Ingestion%20and%20Cleaning.md)
- [Vector Embeddings and Search](Vector%20Embeddings%20and%20Search.md)

## Sources

- [Meilisearch — RAG indexing](https://www.meilisearch.com/blog/rag-indexing)
- [Meilisearch — What is RAG?](https://www.meilisearch.com/blog/what-is-rag)
