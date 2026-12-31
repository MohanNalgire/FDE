# RAG

> [← LLM](LLM.md) | [↑ FDE Index](../README.md) | [AI Chatbots →](AI%20Chatbots.md)

> Companion note for [Phase 8.6](../syllabus/Phase8b.md#86-stage-6--rag-systems--vector-search-week-26).

Retrieval-Augmented Generation (RAG) is a pattern where a model retrieves relevant information from external sources at query time and uses that retrieved context to generate a grounded response. Instead of relying only on parametric knowledge baked into model weights, RAG connects generation to a knowledge base (documents, databases, APIs, or search indexes).

## What is RAG

- **Retrieve:** turn the user query into a search query (keyword, vector, or hybrid), then fetch the most relevant chunks from an external source.
- **Augment:** add the retrieved evidence to the prompt/context window with instructions (for example, "answer only from context").
- **Generate:** the [LLM](LLM.md) produces the answer conditioned on the question plus retrieved context.
- **Optional post-steps:** cite sources, verify faithfulness, retry retrieval, or route to tools/workflows when retrieval is insufficient.

RAG is an architecture pattern, not a single product. The retriever, index, reranker, prompt, and generator can all be swapped.

## Why RAG

- **Knowledge cutoff / staleness:** base models do not know new or private data; RAG can retrieve current documents.
- **Domain specificity:** customer policies, contracts, runbooks, and product docs live outside the model.
- **Grounding:** answers can be tied to evidence, reducing unsupported claims.
- **Cost and speed vs. retraining:** updating a corpus/index is usually cheaper and faster than [fine-tuning](Fine-Tuning%20and%20Model%20Customization.md) for new facts.
- **Auditability:** retrieved chunks provide citations and a trace back to source documents.
- **Access control:** retrieval can enforce per-tenant/per-document filters before context reaches the model.

RAG does **not** remove the need for evaluation. Bad retrieval, stale indexes, or weak prompts can still produce confident wrong answers.

## How It Works

1. **Ingest/index (offline):** load sources, clean them, chunk them, extract metadata, and store searchable representations (see [Data Ingestion and Cleaning](Data%20Ingestion%20and%20Cleaning.md)).
2. **Embed/index:** create dense vectors and/or lexical indexes for chunks (see [Vector Embeddings and Search](Vector%20Embeddings%20and%20Search.md)).
3. **Query:** a user asks a question.
4. **Retrieve:** find relevant chunks via semantic search, keyword search, or hybrid search.
5. **Rerank/filter:** optionally rerank candidates and apply metadata/access-control filters.
6. **Augment prompt:** assemble context, citations, instructions, and the user question.
7. **Generate:** the LLM answers using the supplied context.
8. **Evaluate/observe:** log retrieval and answer quality (faithfulness, relevance, latency, cost).

```
User question
    -> query rewrite/embed
    -> retrieve top-k chunks (vector/BM25/hybrid)
    -> rerank + filter
    -> prompt = instructions + context + question
    -> LLM answer + citations
```

## Benefits

- More up-to-date and domain-specific answers than a standalone model.
- Better grounding and usually fewer hallucinations when retrieval is relevant and the model is constrained to evidence.
- Source citations and traceability ("why did the model say this?").
- Lower-cost knowledge updates: refresh the index instead of retraining the model.
- Works with private enterprise data when access controls are enforced at retrieval time.
- Composable with tools/agents: RAG can be one capability inside a larger workflow.

## Applications

- **Enterprise Q&A / knowledge assistants:** answer questions over policies, wikis, tickets, and internal docs.
- **Customer support:** draft responses grounded in product docs and known issues.
- **Legal / compliance research:** retrieve clauses and cite source passages.
- **Healthcare / clinical support:** surface guideline passages with strict grounding and human review (high-stakes).
- **Code and engineering assistants:** retrieve API docs, runbooks, and codebase context.
- **Sales / CRM copilots:** retrieve account notes, product specs, and deal history.
- **Education/tutoring:** answer from course materials and cite the relevant lesson.
- **Search + chat interfaces:** combine traditional search relevance with natural-language synthesis.

## RAG Paradigms

The syllabus frames RAG maturity as three paradigms:

| Paradigm | How it works | Strengths | Limits |
|---|---|---|---|
| **Naive RAG** | Single-pass: embed query -> retrieve top chunks -> stuff prompt -> generate. | Simple, fast, cheap to build. | Sensitive to chunking/retrieval quality; no query refinement; weak on complex questions. |
| **Advanced RAG** | Adds pre-retrieval and post-retrieval optimizations: query rewriting, better chunking, hybrid search, reranking, context compression, citation/faithfulness checks. | Much better retrieval precision/recall; production-friendly. | More components and tuning; higher latency/cost than naive. |
| **Modular RAG** | Composes RAG as configurable modules (router, retriever(s), reranker, memory, tools, evaluator, generator) that can be rearranged per task. | Flexible; supports agentic, multimodal, and domain-specific pipelines. | Highest design/ops complexity; needs clear interfaces and evals. |

These paradigms are a useful maturity model. In practice, real systems also use specialized patterns (Self-RAG, Corrective RAG, Graph RAG, Agentic RAG, HyDE, etc.). See [Types of RAG](Types%20of%20RAG.md) for a detailed catalogue.

## Design Choices That Matter

- **Chunking:** size, overlap, and structure-aware boundaries determine what can be retrieved.
- **Retrieval mode:** dense, sparse (BM25), or hybrid; hybrid + reranking is often the highest-return baseline.
- **Metadata:** source, section, page, tenant, timestamp, permissions.
- **Prompt contract:** instruct the model to use context, cite sources, and abstain when evidence is missing.
- **Evaluation:** measure retrieval (`recall@k`, MRR, nDCG) and generation (faithfulness/groundedness, answer relevance).
- **Freshness:** incremental sync/reindexing when source documents change.

## RAG Pipeline and Optimization Topics

- **Chunking strategies:** fixed-size, recursive, semantic, document-structure-aware, sentence/window-based, agentic or late chunking; choose by document type and retrieval granularity.
- **Query rewriting:** rewrite/expand/decompose the user query before retrieval to improve recall for vague or multi-part questions.
- **Reranking:** retrieve broadly (e.g., top 50), then rerank with a cross-encoder/LLM scorer to keep the best evidence (e.g., top 5).
- **Hybrid search RAG:** combine lexical (BM25/full-text) and dense semantic retrieval (often fused with RRF) for better precision + recall.
- **RAG indexing:** how chunks, embeddings, metadata, and hierarchical structures are stored/updated for retrieval; indexing quality drives answer quality.
- **RAG evaluation:** measure retrieval and generation separately (context relevance/recall, faithfulness, answer relevance, latency, cost).
- **RAG guardrails:** input/output filters, grounding constraints, citation checks, PII/access controls, and fallback/abstain behavior for safe production use.

## RAG Comparisons and Decision Topics

- **RAG vs fine-tuning:** RAG for fresh/factual/domain knowledge; fine-tuning for behavior/style/format. Often combined.
- **RAG vs long-context LLMs:** long context can fit small corpora; RAG scales to large/changing knowledge and gives explicit retrieval control.
- **RAG vs prompt engineering:** prompting shapes behavior; RAG supplies external evidence. Most production systems need both.
- **RAG vs CAG (cache-augmented generation):** cache stable context for speed/cost; use RAG when knowledge is large, changing, or access-controlled.
- **RAG vs MCP:** RAG retrieves knowledge; MCP connects models to tools/data sources/actions. They are complementary (see [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)).
- **GraphRAG vs Vector RAG:** vector RAG for semantic similarity over chunks; GraphRAG for entity/relationship-heavy multi-hop questions.
- **Naive RAG vs Advanced RAG:** baseline single-pass vs optimized pipeline (query rewrite, hybrid retrieval, reranking, evals).

## Knowledge Augmentation Patterns

- **RAG (Retrieval-Augmented Generation):** retrieve relevant external chunks on demand, augment prompt, generate.
- **CAG (Cache-Augmented Generation):** preload stable knowledge into context and reuse cached model state (e.g., KV cache) for fast repeated queries; best for small, stable corpora. (Note: some sources use “CAG” for Context-Augmented Generation.)
- **KAG (Knowledge-Augmented Generation):** retrieve/reason over structured knowledge (entities/relations, often knowledge graphs) for multi-hop, traceable answers.
- **GraphRAG:** map entities/relationships into a graph for thematic/multi-hop retrieval and synthesis.
- **Hybrid RAG:** combine lexical (BM25/keyword) and dense vector retrieval, then fuse/rerank.
- **Agentic / Corrective RAG:** use a loop/router to critique evidence, rewrite queries, retrieve again, or fall back to tools/web search.
- **Zero-Indexing / Web-Augmented Generation:** fetch and parse live web/API results at query time without a prebuilt vector index; useful for breaking/news or unindexed sources.

**Rule of thumb:** changing/large knowledge -> RAG; small stable knowledge -> CAG; relationship-heavy multi-hop domain -> KAG/GraphRAG; exact terms + semantics -> Hybrid RAG; ambiguous/high-stakes queries -> Agentic/Corrective RAG; live external pages -> Web-Augmented.

## Related RAG Topics (Meilisearch)

- [What is RAG?](https://www.meilisearch.com/blog/what-is-rag)
- [14 types of RAG](https://www.meilisearch.com/blog/rag-types)
- [RAPTOR RAG](https://www.meilisearch.com/blog/raptor-rag)
- [RAG chunking strategies](https://www.meilisearch.com/blog/rag-chunking-strategies)
- [Query rewriting for RAG](https://www.meilisearch.com/blog/query-rewrite-rag)
- [RAG reranking](https://www.meilisearch.com/blog/rag-reranking)
- [Hybrid search RAG](https://www.meilisearch.com/blog/hybrid-search-rag)
- [RAG indexing](https://www.meilisearch.com/blog/rag-indexing)
- [RAG evaluation](https://www.meilisearch.com/blog/rag-evaluation)
- [RAG guardrails](https://www.meilisearch.com/blog/rag-guardrails)
- [RAG vs fine-tuning](https://www.meilisearch.com/blog/fine-tuning-vs-rag)
- [RAG vs long-context LLMs](https://www.meilisearch.com/blog/rag-vs-long-context-llms)
- [RAG vs prompt engineering](https://www.meilisearch.com/blog/rag-vs-prompt-engineering)
- [RAG vs CAG](https://www.meilisearch.com/blog/rag-vs-cag)
- [RAG vs MCP](https://www.meilisearch.com/blog/rag-vs-mcp)
- [GraphRAG vs Vector RAG](https://www.meilisearch.com/blog/graph-rag-vs-vector-rag)

## Limits and Failure Modes

- **Retrieval miss:** the right document is not retrieved, so generation guesses.
- **Retrieval noise:** irrelevant chunks crowd out useful context.
- **Stale index:** source changed but embeddings/index did not.
- **Context overflow:** too much or poorly ordered context degrades answers.
- **Citation theater:** answer cites chunks that do not actually support the claim.
- **Security:** prompt injection in retrieved content; data leakage across tenants without filters.

Mitigations include hybrid retrieval, reranking, metadata filters, strict grounding prompts, citation checks, and eval gates (see [AI Architecture](AI%20Architecture.md) and [AI SDLC and Evals](AI%20SDLC%20and%20Evals.md)).

## FDE Application

- Start with a measurable baseline: Naive/Advanced RAG before proposing fine-tuning or agentic complexity.
- Retrieval quality is usually the ceiling; fix chunking, hybrid search, and reranking before changing models.
- Citations back to source chunks are a product requirement, not a nice-to-have.
- Enforce tenant/permission filters at query time; never rely on the prompt for access control.
- Log the question, retrieved chunk IDs, prompt version, model, and answer for debugging and audits.

## Related

- [Types of RAG](Types%20of%20RAG.md)
- [Vector Embeddings and Search](Vector%20Embeddings%20and%20Search.md)
- [Data Ingestion and Cleaning](Data%20Ingestion%20and%20Cleaning.md)
- [AI Architecture](AI%20Architecture.md)
- [Agentic Workflows](Agentic%20Workflows.md)
- [Prompt Engineering and Structured Outputs](Prompt%20Engineering%20and%20Structured%20Outputs.md)
- [LLM](LLM.md)
- [Knowledge Graph](KnowledgeGraph.md)

## Sources

- OWASP GenAI Security Project, [Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) ([2026 edition](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)) — LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure (PII leakage), LLM07 Misinformation, LLM09 Vector and Embedding Weaknesses; supports [8.10 §1.3.2](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31).
- Chip Huyen, [*AI Engineering*](https://www.oreilly.com/library/view/ai-engineering/9781098166298/), [Chapter 6: RAG and Agents](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch06.html) — RAG architecture, retrieval algorithms and retrieval optimization; supports [8.10 §1.3.1](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31).
- [Meilisearch - 14 types of RAG](https://www.meilisearch.com/blog/rag-types)
- [DEV.to - RAG, CAG, KAG and Jev](https://dev.to/leolanese/rag-cag-kag-and-jev-from-rag-to-agentic-ai-systems-49bh)
- [Jagadeesan Ganesh — A Comprehensive Guide to RAG (Medium)](https://medium.com/@jagadeesan.ganesh/a-comprehensive-guide-to-retrieval-augmented-generation-rag-what-it-is-and-how-to-use-it-ebd5a0ca8a83)
- [Phase 8 syllabus](../syllabus/Phase8.md)

---
> [← LLM](LLM.md) | [↑ FDE Index](../README.md) | [AI Chatbots →](AI%20Chatbots.md)
