# RAG Comparisons

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.18]].

RAG is one pattern in a larger AI design space. The right choice depends on freshness, data size, control, cost, latency, and risk.

## Quick Comparison

| Option | Best when | Not enough when |
|---|---|---|
| RAG | You need fresh/private/domain facts with citations | You need new model behavior/style |
| Fine-tuning | You need consistent behavior, format, or domain adaptation | Facts change frequently |
| Long context | Corpus is small and can fit in prompt | Large/changing corpus, cost/latency constraints |
| Prompt engineering | Task can be solved by instructions/examples | Model lacks required external knowledge |
| CAG (cache-augmented) | Stable context reused often | Knowledge changes often or is access-controlled per request |
| MCP/tool use | You need live actions or authoritative system data | You need broad document grounding/citations |

## RAG vs Fine-Tuning

- **RAG:** retrieves external knowledge at query time; good for changing facts and citations.
- **Fine-tuning:** changes model behavior/weights; good for style, format, and repeated task patterns.
- **Use together:** fine-tune for behavior, RAG for fresh knowledge.

## RAG vs Long-Context LLMs

- **Long context:** put documents directly in the prompt; simple for small, bounded corpora.
- **RAG:** retrieve only relevant chunks; better for large, evolving, permissioned corpora.
- **Trade-off:** long context can be expensive/noisy; RAG adds retrieval complexity but scales better.

## RAG vs Prompt Engineering

- **Prompt engineering:** instructions, examples, output contracts.
- **RAG:** supplies evidence the prompt can use.
- **Reality:** production systems usually need both (good prompt + good retrieval).

## RAG vs CAG

- **CAG:** preload/cache stable context for reuse (fast when context is fixed).
- **RAG:** fetch relevant context per query.
- **Rule of thumb:** CAG for stable shared context; RAG for dynamic or large knowledge bases.

## RAG vs KAG (Knowledge-Augmented Generation)

- **KAG:** builds/uses structured knowledge (often a knowledge graph of entities and relations) and reasons over it step by step for grounded, traceable answers.
- **RAG:** retrieves relevant chunks/documents (often via vector/keyword/hybrid search) and generates from retrieved text.
- **Use KAG/GraphRAG when:** questions need multi-hop reasoning over entities/relationships (expert domains like legal, medical, finance).
- **Use RAG when:** answers can be grounded by retrieving relevant passages.
- **Trade-off:** KAG gives stronger traceability over relationships but requires knowledge extraction/graph construction and maintenance.

## Decision Rule (Knowledge Augmentation)

- Docs change often / large corpus -> **RAG**
- Small, stable knowledge that fits context -> **CAG**
- Questions connect many facts / relationships -> **KAG / GraphRAG**
- Need live actions or authoritative system operations -> **MCP/tool use**
- Need better evidence quality before generation -> **rerank + confidence/evidence gate**

## RAG vs MCP

- **RAG:** answers grounded in retrieved content.
- **MCP:** standard way to expose tools/resources to models.
- **Use together:** MCP tool can fetch authoritative/live data; RAG can provide document grounding.

## GraphRAG vs Vector RAG

- **Vector RAG:** semantic similarity over chunks; strong default for most Q&A.
- **GraphRAG:** entity/relation traversal for multi-hop, relationship-heavy questions.
- **Use together:** graph for structure + vector/text for evidence.

## FDE Decision Rule

Start with the simplest baseline that can be evaluated:
1. Prompt engineering
2. RAG (hybrid + reranking)
3. Tool/MCP integration for live actions
4. Fine-tuning when behavior gaps remain

Record the choice in an ADR with cost, latency, freshness, residency, and evaluation evidence.

## Related

- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/Types of RAG|Types of RAG]]
- [[FDE/Phase8/AI Architecture|AI Architecture]]
- [[FDE/Phase8/Fine-Tuning and Model Customization|Fine-Tuning and Model Customization]]
- [[FDE/Phase8/Tool Calling and MCP|Tool Calling and MCP]]
- [[FDE/Phase8/KnowledgeGraph|Knowledge Graph]]

## Sources

- [Meilisearch — RAG vs fine-tuning](https://www.meilisearch.com/blog/fine-tuning-vs-rag)
- [Meilisearch — RAG vs long-context LLMs](https://www.meilisearch.com/blog/rag-vs-long-context-llms)
- [Meilisearch — RAG vs prompt engineering](https://www.meilisearch.com/blog/rag-vs-prompt-engineering)
- [Meilisearch — RAG vs CAG](https://www.meilisearch.com/blog/rag-vs-cag)
- [Meilisearch — RAG vs MCP](https://www.meilisearch.com/blog/rag-vs-mcp)
- [Meilisearch — GraphRAG vs Vector RAG](https://www.meilisearch.com/blog/graph-rag-vs-vector-rag)
- [DEV.to — RAG, CAG, KAG and Jev](https://dev.to/leolanese/rag-cag-kag-and-jev-from-rag-to-agentic-ai-systems-49bh)
