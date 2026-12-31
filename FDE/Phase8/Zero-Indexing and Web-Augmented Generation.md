# Zero-Indexing and Web-Augmented Generation

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.5 · Unit 4 (4.4)](../syllabus/Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25).

Zero-Indexing / Web-Augmented Generation retrieves live information at query time (from web search, APIs, or external systems) without building and maintaining a precomputed vector index over that content.

## What It Is

- Instead of indexing documents in advance, the system fetches relevant pages/results when the user asks a question.
- Retrieved content is parsed/cleaned, then injected into the prompt for grounded generation.
- It is a form of retrieval augmentation, but the retrieval source is live and often unindexed by the application.

## How It Works

1. Receive user query.
2. Call web search or external API/tools.
3. Fetch top results/pages.
4. Extract and clean useful text (HTML parsing, boilerplate removal).
5. Optionally chunk/rerank the fetched content.
6. Generate an answer with citations/links to sources.

## When to Use

- Breaking news or fast-changing public information.
- Long-tail questions where building an index is not worth it.
- External sources not owned by the application.
- One-off lookups over unindexed pages.

## Strengths

- No upfront indexing pipeline for that corpus.
- Fresh information at query time.
- Can complement internal RAG for public/external knowledge.

## Trade-offs

- Variable latency (network + fetch + parsing).
- Source quality/noise can be high.
- Rate limits, blocked pages, and scraping/parsing failures.
- Security risk: fetched content may contain prompt-injection instructions.
- Harder reproducibility/auditability than versioned internal indexes.

## Guardrails

- Allowlist trusted domains when possible.
- Treat fetched content as untrusted data.
- Capture source URLs, timestamps, and extracted snippets for audit.
- Apply relevance checks/reranking before generation.
- Fall back to "not found / insufficient evidence" when sources are weak.

## Comparison

| Pattern | Knowledge source | Freshness | Setup cost |
|---|---|---|---|
| RAG | Preindexed internal corpus | Depends on reindexing | Medium |
| CAG | Stable preloaded context/cache | Low (stable by design) | Low/Medium |
| Zero-Indexing / Web-Augmented | Live web/API results | High | Low upfront, variable runtime |

## Related

- [RAG](RAG.md)
- [RAG Comparisons](RAG%20Comparisons.md)
- [RAG Guardrails](RAG%20Guardrails.md)
- [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)

## Sources

- [Meilisearch — RAG types](https://www.meilisearch.com/blog/rag-types)
- [DEV.to — RAG, CAG, KAG and Jev](https://dev.to/leolanese/rag-cag-kag-and-jev-from-rag-to-agentic-ai-systems-49bh)
