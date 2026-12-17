# Data Ingestion and Cleaning

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.3 Stage 3 · Data Ingestion and Cleaning (Week 23)|Phase 8.3]].

Customer data arrives dirty, in legacy formats, through channels you don't control - everything downstream inherits its quality.

## Ingestion sources

- Files: PDFs, CSVs, HTML, Office documents (Word/Excel/PowerPoint); OCR fallback for scanned documents.
- Systems: SFTP drops, object-storage events, queue-triggered ingestion and Change Data Capture (CDC, e.g. Debezium).

## Cleaning pipeline

1. **Parse** with layout-aware extraction (tables, headers, code blocks, forms) using tools such as Docling or Unstructured.
2. **Deduplicate:** exact-match hashing and near-duplicate detection.
3. **Redact PII:** regex/NER; masking vs. reversible tokenization vaults.
4. **Transform idempotently:** retries, checkpoints and exactly-once-by-key semantics for batch/stream ETL.
5. **Extract metadata:** source document, section heading, page number, parent chunk ID - for citation traceability and downstream filtering.
6. **Sync incrementally** from customer systems instead of re-ingesting everything.
7. **Check quality:** schema validation, quarantine of malformed records, freshness/completeness/drift checks.

## FDE framing

- Adapters must be pluggable per customer and safe under retries.
- Every stored row must trace back to its source document.

## Related

- [[FDE/Phase8/DataOps|DataOps]]
- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/Vector Embeddings and Search|Vector Embeddings and Search]]
- [[FDE/Phase21/Data Engineering|Data Engineering]]
- [[FDE/syllabus/Phase21|Phase 21 · Data Engineering & Business Analytics]]
