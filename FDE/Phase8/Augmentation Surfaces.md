# Augmentation Surfaces

> [← Knowledge Augmentation in Agentic AI System](Knowledge%20Augmentation%20in%20Agentic%20AI%20system.md) | [↑ Phase 8](../syllabus/Phase8.md)

> Companion note for [Phase 8.5 — Unit 4 (4.1)](../syllabus/Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25).

An **augmentation surface** is a source an LLM/agent can draw on at runtime to go beyond what is baked into model weights. Choosing the right surface (or combination) determines freshness, grounding, latency, cost, and operational risk.

## Why Augment

- **Stale parametric knowledge:** model weights have a training cutoff and drift from reality.
- **Private/tenant data:** customer knowledge is not in the base model and must not leak across tenants.
- **Verifiability and citations:** high-stakes answers need evidence that can be traced to a source.

## Overview

| Surface | What it provides | Typical mechanism | Best for | Key trade-off |
|---|---|---|---|---|
| Retrieved context ([RAG](RAG.md), [8.6](../syllabus/Phase8b.md#86-stage-6--rag-systems--vector-search-week-26)) | Relevant chunks from an indexed corpus | Embed → retrieve → rerank → inject into prompt | Large or changing corpora; grounded Q&A with citations | Retrieval/index quality caps answer quality |
| Cached context (CAG) | Stable corpus preloaded into context / KV cache | Context or prompt-cache preload, reused across requests | Small, stable knowledge; low-latency repeated queries | Context-window limits; goes stale when knowledge changes |
| Knowledge-graph context (KAG) | Structured entities, relations, and graph paths | Graph query/traversal + synthesis | Multi-hop, entity-rich, rule-heavy domains needing traceability | Graph construction and maintenance cost |
| Live web/search (Zero-Indexing) | Fresh external pages or API results fetched at query time | Search/fetch APIs, no prebuilt index owned by you | Breaking news, external/unindexed sources | Variable latency, source noise, prompt-injection risk |
| Tools/MCP ([8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728)) | Live system state and actions (DB, CRM, ticketing, internal APIs) | Tool calling / [MCP](MCP.md) servers with typed schemas | Authoritative operational data; actions with audit trails | Auth/safety boundary; every call needs least privilege and logging |

## 1. Retrieved Context (RAG)

**What it is:** Retrieve relevant chunks from an indexed corpus at query time and inject them into the prompt so the model answers from evidence.

**How it works:**
1. Ingest and chunk documents, generate embeddings, store in an index/vector store.
2. At query time, retrieve top-k relevant chunks (keyword, dense, or hybrid).
3. Rerank/compress context if needed.
4. Generate an answer grounded in retrieved evidence with citations.

**Best for:** large or changing corpora, private/domain knowledge, grounded Q&A where citations matter.

**Trade-offs:** retrieval quality is the ceiling; requires ingestion, indexing, access control, and evals.

**See:** [RAG](RAG.md), [RAG Pipeline and Optimization](RAG%20Pipeline%20and%20Optimization.md), [Hybrid Search RAG](Hybrid%20Search%20RAG.md), [RAG Guardrails](RAG%20Guardrails.md).

## 2. Cached Context (CAG)

**What it is:** Cache-Augmented Generation preloads a bounded, stable corpus into the model context (or KV/prompt cache) and reuses it across requests instead of retrieving per query.

**How it works:**
1. Select a stable, bounded knowledge set (handbook, policy, product spec).
2. Load it into the prompt/context or warm a prompt/KV cache.
3. Reuse the cached context for repeated queries.
4. Refresh the cache when the source knowledge changes.

**Best for:** small, stable knowledge; low-latency repeated queries; simple deployments where retrieval ops are unnecessary.

**Trade-offs:** limited by context window size; stale when knowledge changes; weak fit for per-request access-controlled data.

**Rule of thumb:** CAG for stable shared context; RAG for dynamic or large knowledge bases.

**See:** [RAG Comparisons](RAG%20Comparisons.md).

## 3. Knowledge-Graph Context (KAG)

**What it is:** Knowledge-Augmented Generation uses structured knowledge (entities, relations, knowledge graphs) and reasons over it for grounded, traceable answers.

**How it works:**
1. Extract entities/relations from sources (or use an existing KG).
2. Store/query them in a graph structure.
3. Traverse relevant paths/subgraphs for a question (often multi-hop).
4. Synthesize an answer with traceable entity/relationship evidence (sometimes combined with retrieved text chunks).

**Best for:** multi-hop, relationship-heavy, rule-heavy domains (legal, medical, finance, operations) where "how things connect" matters.

**Trade-offs:** stronger traceability over relationships, but requires knowledge extraction, graph construction, schema design, and ongoing maintenance.

**Rule of thumb:** use KAG/GraphRAG when questions connect many facts/relationships; use RAG when relevant passages are enough.

**See:** [KnowledgeGraph](KnowledgeGraph.md), [RAG Comparisons](RAG%20Comparisons.md).

## 4. Live Web/Search (Zero-Indexing)

**What it is:** Zero-Indexing / Web-Augmented Generation fetches live information at query time (web search, APIs, external systems) without building and maintaining a precomputed index over that content.

**How it works:**
1. Receive the user query.
2. Call web search or external API/tools.
3. Fetch top results/pages.
4. Extract and clean useful text (HTML parsing, boilerplate removal).
5. Optionally chunk/rerank the fetched content.
6. Generate an answer with citations/links to sources.

**Best for:** breaking news, fast-changing public information, long-tail lookups, external sources not owned by the application.

**Trade-offs:** variable latency (network + fetch + parsing), noisy sources, rate limits/blocked pages, prompt-injection risk, harder reproducibility than versioned internal indexes.

**Guardrails:** allowlist trusted domains where possible, treat fetched content as untrusted data, capture source URLs/timestamps/snippets for audit, and fall back to "insufficient evidence" when sources are weak.

**See:** [Zero-Indexing and Web-Augmented Generation](Zero-Indexing%20and%20Web-Augmented%20Generation.md), [RAG Guardrails](RAG%20Guardrails.md).

## 5. Tools / MCP

**What it is:** Use tool calling (including [MCP](MCP.md)) to give the model live access to authoritative systems and actions — databases, CRMs, ticketing, internal APIs, file systems, or workflows.

**How it works:**
1. Expose capabilities as typed tools/resources (schemas, auth, permissions).
2. Model selects a tool call with structured arguments.
3. Host/client executes the tool with least privilege and logs the action.
4. Tool result is returned to the model as evidence for the next step.
5. For writes/high-risk actions, require approval and audit.

**Best for:** live operational data, authoritative system-of-record answers, actions (create/update/ticket/deploy), and integrations where freshness and correctness come from the source system.

**Trade-offs:** every tool call is a security boundary; needs auth, scoped credentials, idempotency, rate limits, observability, and human approval for risky actions.

**Rule of thumb:** use tools/MCP when the answer depends on live state or requires an action; combine with RAG when you also need document grounding.

**See:** [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md), [MCP](MCP.md), [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md).

## How Surfaces Combine

Real systems usually combine surfaces rather than picking one:

- **RAG + tools/MCP:** retrieve policy/docs, then call tools for live status or to take an action.
- **RAG + KAG (GraphRAG):** vector retrieval for breadth, graph traversal for multi-hop precision.
- **CAG + RAG:** cache a stable handbook, retrieve the changing long tail.
- **Zero-Indexing + RAG:** internal corpus via RAG, external freshness via web/search.
- **Any surface + memory:** persist decisions/preferences across turns (see [Agentic Workflows](Agentic%20Workflows.md)).

Record the chosen combination and rejected alternatives in the ADR (see [8.8](../syllabus/Phase8b.md#88-stage-8--ai-architecture-week-29)).

## Selection Inputs

- Corpus size and churn rate
- Freshness requirement
- Source authority and citation requirement
- Tenant isolation / access control
- Latency and cost budget
- Operational ownership (who maintains index/graph/cache/connectors)

## Guardrails

- Treat retrieved, web, and tool-returned content as **untrusted input** (prompt-injection risk).
- Enforce access control at the surface (per-tenant filters, scoped tool credentials).
- Require citations/provenance for high-stakes answers.
- Log source, query, model/prompt version, and validation outcome.
- Fail safe when evidence is missing or conflicting; do not guess.

## Related

- [Knowledge Augmentation in Agentic AI System](Knowledge%20Augmentation%20in%20Agentic%20AI%20system.md)
- [RAG](RAG.md)
- [RAG Comparisons](RAG%20Comparisons.md)
- [KnowledgeGraph](KnowledgeGraph.md)
- [Zero-Indexing and Web-Augmented Generation](Zero-Indexing%20and%20Web-Augmented%20Generation.md)
- [MCP](MCP.md)
- [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)
- [Agentic Workflows](Agentic%20Workflows.md)

## Sources

- [DEV.to — RAG, CAG, KAG and Jev: From RAG to Agentic AI Systems](https://dev.to/leolanese/rag-cag-kag-and-jev-from-rag-to-agentic-ai-systems-49bh)
- [Meilisearch — RAG types](https://www.meilisearch.com/blog/rag-types)
- [Meilisearch — RAG vs CAG](https://www.meilisearch.com/blog/rag-vs-cag)
- [Meilisearch — RAG vs MCP](https://www.meilisearch.com/blog/rag-vs-mcp)