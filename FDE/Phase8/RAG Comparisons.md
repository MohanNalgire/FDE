# RAG Comparisons

> [← RAG](RAG.md) | [↑ Phase 8](../syllabus/Phase8.md)

> Companion note for [Phase 8.5 — Unit 4 (4.2, 4.3, 4.5); 8.6 — Unit 1 (1.1.6)](../syllabus/Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25).

RAG is one pattern in a larger AI design space. The right choice depends on freshness, data size, control, cost, latency, and risk.

## Quick Comparison

| Option | Best when | Not enough when |
|---|---|---|
| RAG | You need fresh/private/domain facts with citations | You need new model behavior/style |
| Fine-tuning | You need consistent behavior, format, or domain adaptation | Facts change frequently |
| Long context | Corpus is small and can fit in prompt | Large/changing corpus, cost/latency constraints |
| Prompt engineering | Task can be solved by instructions/examples | Model lacks required external knowledge |
| CAG (cache-augmented) | Stable context reused often | Knowledge changes often or is access-controlled per request |
| KAG / GraphRAG | Questions need multi-hop reasoning over entities/relationships | Simple passage lookup is enough; graph maintenance is not justified |
| MCP/tool use | You need live actions or authoritative system data | You need broad document grounding/citations |

## RAG vs Fine-Tuning

| Topic | RAG | Fine-tuning |
|---|---|---|
| What changes | Adds external knowledge at query time | Changes model behavior/weights |
| Best for | Fresh facts, private/domain knowledge, citations | Consistent style, format, task behavior, domain adaptation |
| Knowledge freshness | Good for frequently changing knowledge (update index/docs) | Poor for fast-changing facts (needs retraining/new adapter) |
| Data requirement | Curated docs/index + retrieval pipeline | Labeled/high-quality training examples |
| Cost profile | Indexing + retrieval + prompt/context cost per query | Training/tuning cost + evaluation + serving/versioning |
| Latency/complexity | Retrieval adds runtime steps | No retrieval step, but model lifecycle is heavier |
| Explainability | Can cite retrieved sources | Harder to point to a source document |
| Typical failure mode | Bad retrieval/chunking/ranking | Overfitting, stale knowledge, catastrophic forgetting |
| Use together | Use RAG for fresh knowledge | Use fine-tuning for behavior/format; combine when needed |

## RAG vs Long-Context LLMs

| Topic | RAG | Long-context LLM |
|---|---|---|
| How context is provided | Retrieve only relevant chunks per query | Put documents directly into the prompt/context window |
| Best for | Large, evolving, permissioned corpora | Small, bounded corpus that fits comfortably in context |
| Scale | Scales to large corpora | Limited by context window and prompt size |
| Cost/latency | Lower prompt size when retrieval is good; adds retrieval step | Can be expensive/noisy with large prompts |
| Precision | Depends on retrieval quality | Model must find relevant signal inside long prompt ("needle in haystack" risk) |
| Freshness | Update index/incremental sync | Update prompt/context source; still bounded by window |
| Access control | Can filter by tenant/permissions at retrieval time | Must carefully assemble allowed context per request |
| Typical failure mode | Missed/wrong retrieval | High cost, distraction/noise, context overflow |
| Rule of thumb | Default for large/dynamic knowledge | Use when corpus is small and simplicity matters |

## RAG vs Prompt Engineering

| Topic | RAG | Prompt engineering |
|---|---|---|
| What it provides | External evidence/knowledge | Instructions, examples, output contract, role/constraints |
| Best for | Questions needing facts not reliably in model/context | Tasks solvable by better instructions and formatting |
| Knowledge source | Retrieved documents/data | Model parametric knowledge + provided prompt |
| Freshness/private data | Strong fit (if corpus is indexed) | Weak fit unless data is manually included |
| Control | Controls evidence supplied to model | Controls how model should behave/respond |
| Typical failure mode | Wrong/missing evidence | Ambiguous instructions, weak schema/guardrails |
| Production reality | Needs good prompts too | Needs RAG/tools when external knowledge is required |
| Use together | Provide grounded evidence | Tell the model how to use evidence and format output |

## RAG vs CAG (Cache-Augmented Generation)

| Topic | RAG | CAG |
|---|---|---|
| How context is supplied | Fetch relevant context per query | Preload/cache stable context for reuse |
| Best for | Dynamic, large, or frequently updated knowledge bases | Stable, bounded, shared context reused often |
| Freshness | Good when index is refreshed | Low freshness by design; stale when knowledge changes |
| Latency | Retrieval + generation | Usually lower after cache warm-up (no retrieval step) |
| Setup/ops | Needs ingestion, indexing, retrieval tuning | Needs context/cache preparation and invalidation |
| Access control | Easier per-request filtering | Harder for per-request/per-tenant dynamic access |
| Context limit | Handles large corpora via selective retrieval | Limited by context window/cache size |
| Typical failure mode | Retrieval misses | Stale cache or context overflow |
| Rule of thumb | Use for changing/large knowledge | Use for small stable knowledge with repeated queries |

## RAG vs KAG (Knowledge-Augmented Generation)

| Topic | RAG | KAG / GraphRAG-style |
|---|---|---|
| Knowledge form | Retrieved text chunks/documents | Structured entities, relations, knowledge graph + reasoning |
| Retrieval method | Vector/keyword/hybrid search over chunks | Graph query/traversal/subgraph retrieval (often plus text evidence) |
| Best for | Questions answerable from relevant passages | Multi-hop questions over connected entities/relationships |
| Traceability | Citations to source chunks/documents | Traceable through entities/relations/paths (plus sources) |
| Reasoning style | Grounded synthesis from retrieved passages | Structured relational/multi-hop reasoning |
| Setup cost | Chunking + embeddings + index + evals | Entity/relation extraction + graph schema + graph maintenance |
| Maintenance | Reindex/update documents | Update graph/entities/relations as facts change |
| Typical failure mode | Missed chunks, weak ranking | Bad extraction/graph gaps, schema drift, maintenance burden |
| Use together | Good default baseline | Add KAG/GraphRAG when relationship reasoning is required |

## RAG vs MCP (Tool Use)

| Topic                | RAG                                                                 | MCP / tool use                                                                                   |
| -------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Primary purpose      | Ground answers in retrieved content                                 | Give model structured access to <br>1)tools<br>2)resources<br>3)actions                          |
| Best for             | Document/question grounding with citations                          | Live actions or authoritative system-of-record data                                              |
| Data shape           | 1) Unstructured<br>2) Semi-structured <br>3) documents<br>4) chunks | 1) APIs, <br>2) DB queries, <br>3) SaaS actions, <br>4) files,<br>5) resources, <br>6) workflows |
| Freshness            | Depends on index freshness                                          | Live at call time (source system)                                                                |
| Action capability    | Read/answer oriented                                                | Can read and also perform actions (with controls)                                                |
| Safety boundary      | Retrieval scope/access filters                                      | Tool auth, least privilege, approvals, audit logging                                             |
| Typical failure mode | Irrelevant/insufficient retrieved context                           | Wrong/unsafe tool call, auth failure, side effects                                               |
| Use together         | Provide document grounding                                          | Use MCP tool to fetch live data or execute approved actions                                      |

## GraphRAG vs Vector RAG

| Topic | Vector RAG | GraphRAG |
|---|---|---|
| Core structure | Embedding space over chunks | Entity/relation graph (+ often vector/text retrieval) |
| Retrieval signal | Semantic similarity | Graph relationships/paths + semantic signals |
| Best for | Most Q&A over document corpora | Relationship-heavy, multi-hop, "how connected" questions |
| Setup complexity | Moderate | Higher (entity extraction, linking, graph modeling) |
| Explainability | Source chunk citations | Relationship paths plus supporting evidence |
| Maintenance | Re-embed/reindex changed docs | Maintain graph correctness as entities/relations evolve |
| Performance profile | Strong default, simpler ops | Better on relational queries; more moving parts |
| Typical failure mode | Similar but wrong chunk | Missing/wrong edges or entity resolution errors |
| Use together | Baseline retrieval | Add graph layer for structured multi-hop needs |

## Decision Rule (Knowledge Augmentation)

- Docs change often / large corpus -> **RAG**
- Small, stable knowledge that fits context -> **CAG**
- Questions connect many facts / relationships -> **KAG / GraphRAG**
- Need live actions or authoritative system operations -> **MCP/tool use**
- Need better evidence quality before generation -> **rerank + confidence/evidence gate**

## FDE Decision Rule

Start with the simplest baseline that can be evaluated:
1. Prompt engineering
2. RAG (hybrid + reranking)
3. Tool/MCP integration for live actions
4. Fine-tuning when behavior gaps remain

Record the choice in an ADR with cost, latency, freshness, residency, and evaluation evidence.

## Related

- [RAG](RAG.md)
- [Augmentation Surfaces](Augmentation%20Surfaces.md)
- [Types of RAG](Types%20of%20RAG.md)
- [AI Architecture](AI%20Architecture.md)
- [Fine-Tuning and Model Customization](Fine-Tuning%20and%20Model%20Customization.md)
- [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)
- [Knowledge Graph](KnowledgeGraph.md)

## Sources

- [Meilisearch — RAG vs fine-tuning](https://www.meilisearch.com/blog/fine-tuning-vs-rag)
- [Meilisearch — RAG vs long-context LLMs](https://www.meilisearch.com/blog/rag-vs-long-context-llms)
- [Meilisearch — RAG vs prompt engineering](https://www.meilisearch.com/blog/rag-vs-prompt-engineering)
- [Meilisearch — RAG vs CAG](https://www.meilisearch.com/blog/rag-vs-cag)
- [Meilisearch — RAG vs MCP](https://www.meilisearch.com/blog/rag-vs-mcp)
- [Meilisearch — GraphRAG vs Vector RAG](https://www.meilisearch.com/blog/graph-rag-vs-vector-rag)
- [DEV.to — RAG, CAG, KAG and Jev](https://dev.to/leolanese/rag-cag-kag-and-jev-from-rag-to-agentic-ai-systems-49bh)
