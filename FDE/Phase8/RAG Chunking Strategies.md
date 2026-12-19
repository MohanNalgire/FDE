# RAG Chunking Strategies

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.18]].

Chunking is the step where source documents are split into retrievable units. Chunk quality strongly affects retrieval precision, recall, context cost, and final answer quality.

## Why Chunking Matters

- **Too small:** chunks lose context and become ambiguous.
- **Too large:** chunks dilute relevance and waste context window tokens.
- **Bad boundaries:** splits can cut tables, definitions, or code mid-meaning.
- **Good chunking:** improves retrieval relevance, citation quality, and grounding.

## Common Chunking Strategies

| Strategy | How it works | Good for | Trade-off |
|---|---|---|---|
| Fixed-size | Split by fixed token/character count | Simple baselines | Can break meaning boundaries |
| Overlapping fixed-size | Fixed chunks with overlap (e.g., 10-20%) | Preserving context across boundaries | More storage and duplicate retrieval |
| Recursive | Split by separators in order (paragraph → line → sentence → word) | General text/docs | Still not structure-aware for all formats |
| Sentence/window | Sentence units or sliding windows | Precise retrieval with local context | More chunks/index size |
| Document-structure-aware | Split by headings, sections, pages, tables, code blocks | Contracts, manuals, HTML, code, PDFs | Needs parsing/layout logic |
| Semantic chunking | Split when topic/embedding meaning shifts | Mixed-topic long documents | More compute; tuning needed |
| Agentic/LLM-assisted | LLM decides boundaries or chunk labels | Complex/heterogeneous docs | Costly and less deterministic |
| Late chunking | Embed with document context before slicing for retrieval | Preserving broader context | More complex pipeline |

## Practical Defaults

- Start with **recursive/structure-aware chunking**.
- For unstructured text, a common baseline is **~500–1000 tokens** with **10–20% overlap**.
- Keep metadata with every chunk: source, title, section heading, page, chunk index, tenant/access tags.
- For tables/code/contracts, prefer structure-aware rules over plain fixed-size splits.

## Evaluation

- Test chunking with retrieval metrics (`recall@k`, MRR, nDCG) on a labeled query set.
- Inspect failure cases: wrong chunk retrieved, right doc but wrong section, answer missing key context.
- Tune chunk size/overlap per corpus, not by intuition alone.

## FDE Checklist

- Preserve citation traceability (`source + section/page + chunk id`).
- Rechunk/reindex when parsing logic or embedding model changes.
- Keep chunking deterministic and versioned for debugging.

## Related

- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/RAG Indexing|RAG Indexing]]
- [[FDE/Phase8/Data Ingestion and Cleaning|Data Ingestion and Cleaning]]
- [[FDE/Phase8/Vector Embeddings and Search|Vector Embeddings and Search]]

## Sources

- [Meilisearch — 13 RAG chunking strategies](https://www.meilisearch.com/blog/rag-chunking-strategies)
- [Meilisearch — RAG techniques](https://www.meilisearch.com/blog/rag-techniques)
