# Phase 8B: LLM Apps, RAG & Architecture

> [← Phase 8A](Phase8a.md) | [↑ Phase 8](Phase8.md) | [↑ FDE Index](../../README.md) | [Phase 8C →](Phase8c%20%28Hands%20On%20Practical%29.md)

- Part B of [Phase 8: AI Engineering](Phase8.md) (coverage map).
- Stages 8.5–8.9: language model & LLM fundamentals, prompting & LLM APIs, knowledge augmentation, RAG & vector search, tool calling/MCP, architecture, and model customization.

## 8.5 Stage 5 · Language Model, LLM, Prompting & Knowledge Augmentation (Week 25)

> **Why:** Required for almost every FDE engagement - understand how LMs and LLMs behave, make reliable provider-agnostic calls with validated structured output, and choose the right knowledge-augmentation strategy.
>
> **Can ignore:** provider-specific quirks - keep an adapter that abstracts them; never skip output validation.
>
> **Prerequisite:** Phase 1 · Stage 5; Phase 3 · Stage 3
>
> **Core technologies (what is covered in this topic):**
> 1. OpenAI API / Anthropic API / Google Gemini API
>     - model calls, prompts, sampling parameters
> 2. Strategy pattern
>     - swappable provider adapters
> 3. Pydantic + Instructor
>     - guaranteed JSON-schema outputs and validation/retries
> 4. SSE
>     - token streaming and incremental structured parsing
>
> **Hands-on deliverable:** Build a provider-agnostic LLM adapter that classifies tickets and returns guaranteed Pydantic JSON objects, then select and justify a knowledge-augmentation strategy for the ticket corpus.
>
> **Book reference:** Chip Huyen, *AI Engineering* - language models, prompt engineering, model selection, sampling, structured outputs, defensive prompting.

### UNIT 1: Language Model Fundamentals

- **1.1 Language model** — [Language model](../Phase8/Language%20Model.md)
	- 1.1.1 What a language model is: next-token prediction and probability distributions over a vocabulary
	- 1.1.2 From statistical / n-gram LMs to neural LMs — [Language model](../Phase8/Language%20Model.md)
	- 1.1.3 Parametric knowledge, training cutoff and the hallucination boundary
- **1.2 Conversational AI and chatbots** — [AI Chatbots](../Phase8/AI%20Chatbots.md)
	- 1.2.1 Rule-based vs. LLM-powered vs. RAG-based chatbots
	- 1.2.2 Dialogue roles (system/user/assistant), turns, memory and context window
	- 1.2.3 Where a chatbot ends and an agent begins (see [8.7](#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728) and [8.10](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31))

### UNIT 2: Large Language Models & Model Behavior

- **2.1 [Large language model](../Phase8/LLM.md)**
	- 2.1.1 Video walkthroughs: [LLM video references](#llm-video-references)
- **2.2 [Working of LLM](../Phase8/LLM.md)**
	- 2.2.1 Pretraining → instruction tuning → alignment (SFT / RLHF / DPO)
	- 2.2.2 Inference path: prompt → tokens → logits → sampling → decode
- **2.3 [LLM architecture](../Phase8/LLM%20Architecture.md)**
	- 2.3.1 Transformer building blocks
		- Input data
		- Tokenization
		- Embedding layer
		- Transformer blocks (self-attention, multi-head attention, feed-forward network)
		- Stacking layers
		- Output layer (logits → softmax → decode)
	- 2.3.2 LLM training (pretraining objectives, data, distributed compute)
	- 2.3.3 LLM fine-tuning (SFT, domain/task adaptation; see alignment in 2.2.1)
	- 2.3.4 LLM optimization (loss, backpropagation, gradient descent, mixed precision)
	- 2.3.5 LLM scaling (data/model parallelism, quantization, pruning, distillation)
	- 2.3.6 Model families: hosted API vs. open-weight self-hosting trade-offs
- **2.4 [Tokenization](../Phase8/Tokenization%2C%20Context%20Windows%20and%20Parameters.md)**
	- 2.4.1 Sub-word tokenization and token counting; distinct from search stemming/analyzers (8.6 · Unit 2)
- **2.5 [Context windows](../Phase8/Tokenization%2C%20Context%20Windows%20and%20Parameters.md)**
	- 2.5.1 Window limits, context decay, prompt caching and compaction
- **2.6 [Temperature / sampling parameters](../Phase8/Tokenization%2C%20Context%20Windows%20and%20Parameters.md)**
	- 2.6.1 Temperature, top-p/top-k, max tokens, stop sequences; determinism vs. diversity

### UNIT 3: Prompting, Structured Outputs & LLM APIs

- **3.1 System prompts** — [Prompt Engineering and Structured Outputs](../Phase8/Prompt%20Engineering%20and%20Structured%20Outputs.md)
- **3.2 Prompt engineering** — [Prompt Engineering and Structured Outputs](../Phase8/Prompt%20Engineering%20and%20Structured%20Outputs.md)
- **3.3 Structured output reliability (JSON/schema/Pydantic/Instructor)** — [Prompt Engineering and Structured Outputs](../Phase8/Prompt%20Engineering%20and%20Structured%20Outputs.md)
- **3.4 Streaming (SSE, incremental parsing)** — [Prompt Engineering and Structured Outputs](../Phase8/Prompt%20Engineering%20and%20Structured%20Outputs.md)
- **3.5 Generative UI** — [Generative UI](../Phase8/Generative%20UI.md)
- **3.6 Operational concerns** — [Prompt Engineering and Structured Outputs](../Phase8/Prompt%20Engineering%20and%20Structured%20Outputs.md)
- **3.7 Strategy pattern for multi-LLM routing** — [Foundation Model Selection and Multi-LLM Routing](../Phase8/Foundation%20Model%20Selection%20and%20Multi-LLM%20Routing.md)
- **3.8 Foundation model selection** — [Foundation Model Selection and Multi-LLM Routing](../Phase8/Foundation%20Model%20Selection%20and%20Multi-LLM%20Routing.md)

### UNIT 4: Knowledge Augmentation

- **4.1 [Knowledge Augmentation in Agentic AI system](../Phase8/Knowledge%20Augmentation%20in%20Agentic%20AI%20system.md)**
	- 4.1.1 Ref: https://dev.to/leolanese/rag-cag-kag-and-jev-from-rag-to-agentic-ai-systems-49bh
	- 4.1.2 Why augment: stale parametric knowledge, private/tenant data, verifiability and citations
	- 4.1.3 [Augmentation surfaces](../Phase8/Augmentation%20Surfaces.md):
		1) retrieved context (RAG)-- ([RAG](../Phase8/RAG.md), [8.6](#86-stage-6--rag-systems--vector-search-week-26))
		2) cached context (CAG) — [RAG Comparisons](../Phase8/RAG%20Comparisons.md)
		3) knowledge-graph context (KAG) — [KnowledgeGraph](../Phase8/KnowledgeGraph.md), [RAG Comparisons](../Phase8/RAG%20Comparisons.md)
		4) live web/search (Zero-Indexing) — [Zero-Indexing and Web-Augmented Generation](../Phase8/Zero-Indexing%20and%20Web-Augmented%20Generation.md)
		5) tools/MCP — [Tool Calling and MCP](../Phase8/Tool%20Calling%20and%20MCP.md), [8.7](#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728)
- **4.2 CAG (Cache-Augmented Generation)** — [RAG Comparisons](../Phase8/RAG%20Comparisons.md)
	- 4.2.1 Preload a bounded, stable corpus into the context/cache; skip retrieval when the document set is small and static
	- 4.2.2 Trade-off: simple and low-latency, but limited by window size and corpus churn
- **4.3 KAG (Knowledge-Augmented Generation)** — [RAG Comparisons](../Phase8/RAG%20Comparisons.md)
	- 4.3.1 Knowledge-graph and structured grounding for multi-hop, relational questions; see [Knowledge Graph](../Phase8/KnowledgeGraph.md)
	- 4.3.2 Trade-off: graph construction and maintenance cost vs. precision on entity-rich domains
- **4.4 Zero-Indexing / Web-Augmented Generation** — [Zero-Indexing and Web-Augmented Generation](../Phase8/Zero-Indexing%20and%20Web-Augmented%20Generation.md)
	- 4.4.1 Search-time grounding from web search, APIs or external systems without owning a precomputed index
	- 4.4.2 Trade-off: freshness and zero indexing ops vs. source control, latency and citations
- **4.5 Choosing an augmentation strategy (FDE decision guide)** — [RAG Comparisons](../Phase8/RAG%20Comparisons.md)
	- 4.5.1 RAG vs. CAG vs. KAG vs. Zero-Indexing vs. long context vs. fine-tuning
	- 4.5.2 Decision inputs: corpus size and churn, freshness, source authority, citation requirement, tenant isolation, latency, cost, ops ownership
	- 4.5.3 Combine strategies: RAG (8.6) + tools (8.7) + memory; record the choice and rejected alternatives in the ADR

### UNIT 5: FDE Application

- **5.1 FDE application**
	- 5.1.1 Model-agnostic adapters from day one; configurable routing
	- 5.1.2 Validate the same Pydantic schema across OpenAI, Gemini, and Anthropic
	- 5.1.3 Justify the knowledge-augmentation choice with measured accuracy, citation quality and cost - not novelty

## 8.6 Stage 6 · RAG Systems & Vector Search (Week 26)

> **Why:** Required for any FDE building RAG - retrieval quality is the usual ceiling, and hybrid search plus reranking is the highest-return fix you must be able to implement and evaluate.
>
> **Can ignore:** large-scale vector-store benchmarking - pgvector is the default until a measurement says otherwise.
>
> **Prerequisite:** Phase 2 · Stages 1, 3; Phase 8 · Stages 3, 5
>
> **Core technologies (what is covered in this topic):**
> 1. pgvector
>     - default vector storage, HNSW indexing, metadata filtering
> 2. Qdrant / Pinecone / FAISS / Chroma / Weaviate
>     - alternative store trade-offs
> 3. Cohere Rerank / cross-encoders
>     - reranking retrieved candidates
> 4. BM25 + dense embeddings + Reciprocal Rank Fusion
>     - hybrid retrieval
> 5. Full-text search engines (PostgreSQL FTS / Elasticsearch / Tantivy)
>     - inverted indexes, stemming/lemmatization and fuzzy matching
> 6. Information retrieval
>	- Metrics to Evaluate Information Retrieval Systems
>		1. recall@k, 
>		2. precision@k, 
>		3. MRR, 
>		4. nDCG
>     - labeled retrieval evaluation
>	Ref - https://web.stanford.edu/class/cs276/handouts/EvaluationNew-handout-1-per.pdf
> **Hands-on deliverable:** Add a vector repository adapter in pgvector to run hybrid dense + keyword search with citations.
>
> **Book reference:** Chip Huyen, *AI Engineering* - RAG architecture, retrieval algorithms, chunking, reranking; Jurafsky & Martin, *SLP3* - embeddings, vector semantics, information retrieval.

### UNIT 1: RAG Concepts, Paradigms & Pipeline

- **1.1 [RAG](../Phase8/RAG.md)**
	- 1.1.1 [What is RAG](../Phase8/What%20is%20RAG.md), 
		- [Why RAG](../Phase8/Why%20RAG.md), 
		- [Benefits of RAG](../Phase8/Benefits%20of%20RAG.md), 
		- [Limitations of RAG](../Phase8/Limitations%20of%20RAG.md), 
		- [Applications of RAG](../Phase8/Applications%20of%20RAG.md)
	- 1.1.2 [Building RAG Systems](../Phase8/Building%20RAG%20Systems.md)
	- 1.1.3 [RAG Paradigms](../Phase8/RAG%20Paradigms.md)
		- Naive, 
		- Advanced, 
		- Modular
	- 1.1.4 [Types of RAG](../Phase8/Types%20of%20RAG.md)
	- 1.1.5 [RAG Pipeline and Optimization](../Phase8/RAG%20Pipeline%20and%20Optimization.md)
		- [Chunking strategies](../Phase8/RAG%20Chunking%20Strategies.md)
		- [Query rewriting](../Phase8/RAG%20Query%20Rewriting.md)
		- [Reranking](../Phase8/RAG%20Reranking.md)
		- [Hybrid search RAG](../Phase8/Hybrid%20Search%20RAG.md)
		- [RAG indexing](../Phase8/RAG%20Indexing.md)
		- [RAG evaluation](../Phase8/RAG%20Evaluation.md)
		- [RAG guardrails and grounding](../Phase8/RAG%20Guardrails.md)
	- 1.1.6 RAG comparisons and use cases — [RAG Comparisons](../Phase8/RAG%20Comparisons.md)
		- RAG vs fine-tuning / long-context LLMs / prompt engineering
		- RAG vs CAG / KAG / MCP (see [8.5 · Unit 4](#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25))
		- GraphRAG vs Vector RAG
		- RAG for structured data / customer support / business / medical data
	- 1.1.7 Refs: https://www.meilisearch.com/blog/tag/ai
	- 1.1.8 Video walkthroughs: [RAG video references](#rag-video-references)

### UNIT 2: Embeddings, Chunking & Search Foundations

- **2.1 Vectors and embeddings fundamentals** — [Vector Embeddings and Search](../Phase8/Vector%20Embeddings%20and%20Search.md)
	- 2.1.1 Vector: text mapped to numeric point in semantic space
	- 2.1.2 Embeddings: semantic similarity ≈ geometric proximity
	- 2.1.3 Dense vs sparse; dimensionality/model choice
	- 2.1.4 Similarity measures (cosine default, dot product, Euclidean; normalization)
- **2.2 Dense embeddings**
	- 2.2.1 Embedding model selection and domain evaluation
- **2.3 Semantic chunking**
	- 2.3.1 500–1000 tokens with 10–20% overlap (unstructured)
	- 2.3.2 Structure-aware chunking (contracts, tables, code)
- **2.4 Full-text search and inverted indexes**
	- 2.4.1 Inverted index (term → postings list)
	- 2.4.2 Query forms (phrase, wildcard, prefix, fielded, boolean)
	- 2.4.3 Fuzzy search (Levenshtein, n-gram, typo tolerance)
	- 2.4.4 When lexical/fuzzy beats dense retrieval
- **2.5 Stemming and text normalization**
	- 2.5.1 Case folding, Unicode normalization, stop words, stemming, lemmatization
	- 2.5.2 Recall/precision trade-off; analyzers per language/corpus
	- 2.5.3 Distinct from LLM sub-word tokenization (8.5 · Unit 2)

### UNIT 3: Retrieval, Indexing & Reranking

- **3.1 BM25 keyword search**
	- 3.1.1 Lexical term-frequency/IDF matching for exact/rare terms
- **3.2 Cosine similarity**
	- 3.2.1 Default similarity measure for dense retrieval
- **3.3 HNSW indexing**
	- 3.3.1 Index parameters and recall/latency trade-off
- **3.4 Reranking**
	- 3.4.1 Cross-encoder: retrieve ~50, rerank to top 5
- **3.5 Hybrid retrieval**
	- 3.5.1 Dense + keyword search fused with Reciprocal Rank Fusion
- **3.6 Metadata filtering and access control**
	- 3.6.1 Per-tenant/per-department filters enforced at query time
- **3.7 Retrieval evaluation**
	- 3.7.1 recall@k, MRR, nDCG on labeled query set

### UNIT 4: Vector Stores

- **4.1 Vector store selection**
	- 4.1.1 pgvector default (~<5M vectors, PostgreSQL already exists)
	- 4.1.2 Qdrant (latency-critical, metadata-heavy filtering)
	- 4.1.3 Pinecone (managed, zero-ops, namespace/tenant isolation)
	- 4.1.4 FAISS / Chroma / Weaviate (library-first / embedded / schema'd hybrid)
	- 4.1.5 Managed vs self-hosted by residency, budget, ops ownership

### UNIT 5: FDE Application

- **5.1 FDE application**
	- 5.1.1 Hybrid search + reranking = highest-return improvements
	- 5.1.2 Citations back to source chunks are required
	- 5.1.3 Choose vector store by residency/budget/ops, not novelty

## 8.7 Stage 7 · Tool Calling, MCP & Agent Workflows (Weeks 27–28)

> **Why:** Required for FDEs building action-taking AI - agents are how AI reaches customer systems; you must know when to use them and how to keep actions safe, auditable and interruptible.
>
> **Can ignore:** heavy agent frameworks for simple chains - earn complexity from the problem.
>
> **Prerequisite:** Phase 3 · Stage 3; Phase 8 · Stages 5, 6
>
> **Core technologies (what is covered in this topic):**
> 1. MCP Python / TypeScript SDK v2 (`MCPServer` / `McpServer`; `FastMCP` in v1)
>     - MCP servers, tools/resources/prompts, stateless `_meta`/`server/discover`, transports
> 2. JSON-RPC 2.0
>     - MCP data-layer messaging, `subscriptions/listen` notifications and MRTR
> 3. LangGraph
>     - state machines, cycles, conditional routing, durable execution, HITL interrupts
> 4. LangChain / LlamaIndex / Pydantic AI
>     - framework-selection trade-offs
> 5. ReAct / planning / reflection / subagents
>     - agentic patterns
> 6. trajectory evals
>     - evaluating the steps, not just the answer
>
> **Hands-on deliverable:** Build a multi-step agent using the State pattern that searches docs, calls SQL tools through an MCP server, and pauses for approval. Include a trajectory eval that scores each step, not only the final answer.
>
> **Book reference:**
> 1) MCP the illustrated guide book - [MCP book](https://www.rivista.ai/wp-content/uploads/2025/12/1765468370834.pdf)
> 2) Build your first MCP server - https://eliosai.com/blog/what-is-an-mcp-server/build-your-first-mcp-server.pdf
> 3) Chip Huyen, *AI Engineering* - agents, tool use, agent evaluation; Jay Alammar & Maarten Grootendorst, *An Illustrated Guide to AI Agents* - tools, MCP, workflows.

### UNIT 1: Tool Calling & Tool Design

- **1.1 Tool calling (function calling) fundamentals** — [Tool Calling and MCP](../Phase8/Tool%20Calling%20and%20MCP.md)
	- 1.1.1 Tool schemas, typed arguments, model-chosen calls, tool results in loop
	- 1.1.2 Parallel calls, error results, retry handling
- **1.2 Tool design and safety**
	- 1.2.1 Clear names/descriptions, bounded inputs, idempotent operations
	- 1.2.2 Least privilege, approval gates for writes, audit logging, sandboxing

### UNIT 2: MCP Protocol

- **2.1 About MCP & scope** — [Model Context Protocol (MCP)](../Phase8/MCP.md)
	- 2.1.1 What is Model Context Protocol(MCP)?
	- 2.1.2 What can MCP enables?
	- 2.1.3 Why we need MCP? / Which problems MCP resolves?
		- N×M integration problem; one protocol between hosts and servers (N+M)
	- 2.1.4 What MCP includes: specification, SDKs, development tools (MCP Inspector), reference server implementations
	- 2.1.3 What MCP does not dictate: how AI applications use LLMs or manage provided context
- **2.2 MCP concepts: host, client, server** — [MCP Host](../Phase8/MCP%20Host.md)
	- 2.2.1 MCP host: AI application coordinating one or more clients (e.g. VS Code, Claude Desktop) — [MCP Host](../Phase8/MCP%20Host.md)
	- 2.2.2 MCP client: one per server, dedicated connection; obtains context for the host — [MCP Client](../Phase8/MCP%20Client.md)
	- 2.2.3 MCP server: capability provider, local (stdio, typically single client) or remote (Streamable HTTP, many clients) — [MCP Server](../Phase8/MCP%20Server.md)
- **2.3 MCP layers and primitives** — [MCP Layers and JSON-RPC](../Phase8/MCP%20Layers%20and%20JSON-RPC.md)
	- **2.3.1 MCP layers** — [MCP Layers and JSON-RPC](../Phase8/MCP%20Layers%20and%20JSON-RPC.md)
		- **2.3.1.1 Data layer** — [MCP Data Layer](../Phase8/MCP%20Data%20Layer.md): JSON-RPC 2.0 message structure and semantics
			1) Discovery — [MCP Statelessness and Discovery](../Phase8/MCP%20Statelessness%20and%20Discovery.md): `server/discover`, protocol versions, capabilities, identity, per-request `_meta`
			2) Server features — [MCP Data Layer](../Phase8/MCP%20Data%20Layer.md): tools, resources, prompts (`*/list`, `tools/call`, `resources/read`, `prompts/get`)
			3) Client features — [MCP Elicitation and Client Primitives](../Phase8/MCP%20Elicitation%20and%20Client%20Primitives.md): elicitation via MRTR; deprecated roots/sampling and replacements
			4) Utility features — [MCP Notifications and Subscriptions](../Phase8/MCP%20Notifications%20and%20Subscriptions.md): notifications, progress, cancellation, pagination, caching, `_meta`, Tasks extension
		- 2.3.1.2 Transport layer — [MCP Transport Layer](../Phase8/MCP%20Transport%20Layer.md): 
			- what it will handle?
				- connection establishment, 
				- message framing and
				- authorization over 
			- MCP supports 2 transport mechanism
				1) stdio 
				2) Streamable HTTP
	- 2.3.2 MCP primitives:
		- server features 
			1) tools, 
			2) resources, 
			3) prompts
			4) logging  - deprecated now as per 2026-07-28
		- client feature 
			1) elicitation
			2) roots - deprecated now as per 2026-07-28
			3) sampling - deprecated now as per 2026-07-28
	- 2.3.3 Utility features and notifications: `_meta`, progress, cancellation, pagination, caching, `subscriptions/listen`, Tasks extension
- **2.4 MCP specification, statelessness and JSON-RPC** — [MCP Layers and JSON-RPC](../Phase8/MCP%20Layers%20and%20JSON-RPC.md)
	- 2.4.1 Statelessness: every request self-contained; per-request `_meta` carries `protocolVersion`, `clientCapabilities`, `clientInfo` — [MCP Statelessness and Discovery](../Phase8/MCP%20Statelessness%20and%20Discovery.md)
	- 2.4.2 Discovery: mandatory `server/discover` (`supportedVersions`, `capabilities`, `serverInfo`, `ttlMs`, `cacheScope`); `UnsupportedProtocolVersionError` — [MCP Statelessness and Discovery](../Phase8/MCP%20Statelessness%20and%20Discovery.md)
	- 2.4.3 JSON-RPC 2.0 requests, responses, errors and notifications; MRTR `InputRequiredResult`
	- 2.4.4 Versioning: legacy `initialize` / `Mcp-Session-Id` vs stateless `2026-07-28`
	- 2.4.5 End-to-end walkthrough: `server/discover` → `tools/list` → `tools/call` → `subscriptions/listen` / `notifications/tools/list_changed` — [MCP Data Layer Walkthrough](../Phase8/MCP%20Data%20Layer%20Walkthrough.md)
- **2.5.1 MCP SDK (overview)** — [MCP SDK and Development Toolkit](../Phase8/MCP%20SDK%20and%20Development%20Toolkit.md)
	- 2.5.1.1 What the SDK owns
	- 2.5.1.2 Official SDK landscape
	- 2.5.1.3 High-level vs. low-level API
	- 2.5.1.4 FDE pinning rule
- **2.5.2 MCP SDK v1 (legacy)** — [MCP SDK v1](../Phase8/MCP%20SDK%20v1.md)
	- 2.5.2.1 Python v1: FastMCP
	- 2.5.2.2 Three-layer client stack
	- 2.5.2.3 TypeScript v1
	- 2.5.2.4 When v1 still matters
- **2.5.3 MCP SDK v2 (current)** — [MCP SDK v2](../Phase8/MCP%20SDK%20v2.md)
	- 2.5.3.1 Python v2: MCPServer and first-class Client
	- 2.5.3.2 Typed dependencies and errors
	- 2.5.3.3 TypeScript v2: split packages
	- 2.5.3.4 Migration checklist (v1 → v2)
- **2.5.4 MCP Inspector** — [MCP Inspector](../Phase8/MCP%20Inspector.md)
	- 2.5.4.1 Web mode
	- 2.5.4.2 CLI mode
	- 2.5.4.3 TUI and extras
	- 2.5.4.4 FDE safety and secret storage
- **2.5.5 MCP reference servers** — [MCP Reference Servers](../Phase8/MCP%20Reference%20Servers.md)
	- 2.5.5.1 Catalog
	- 2.5.5.2 Vetting and pinning
	- 2.5.5.3 Local workflow: mcp dev and mcp install
	- 2.5.5.4 Build vs reuse decision
- **2.6 MCP architecture and servers** — [MCP Transports and Deployment](../Phase8/MCP%20Transports%20and%20Deployment.md)
	- 2.6.1 Local (stdio, single client) vs remote (Streamable HTTP, many clients); OAuth 2.1, bearer tokens, API keys, custom headers — [MCP Transports and Deployment](../Phase8/MCP%20Transports%20and%20Deployment.md)
	- 2.6.2 Writing, testing, shipping a first MCP server — [MCP Server Design and Release](../Phase8/MCP%20Server%20Design%20and%20Release.md)
- **2.7 MCP security and limitations** — [MCP Security and Limitations](../Phase8/MCP%20Security%20and%20Limitations.md)
	- 2.7.1 Prompt injection: untrusted tool descriptions, resource text and tool results carried into the agent loop
	- 2.7.2 Tool poisoning: misleading descriptions, rug-pull catalog updates and tool shadowing across servers
	- 2.7.3 Confused deputy: server acting with host/tenant credentials beyond user intent; elicitation is not authorization
	- 2.7.4 Token handling: scoped OAuth 2.1, vault-backed short-lived secrets, no admin keys in client config or logs
	- 2.7.5 Agent identity and delegated authorization — [Agent Identity and Delegated Authorization](../Phase8/Agent%20Identity%20and%20Delegated%20Authorization.md): on-behalf-of-user (OBO) token exchange, user vs. agent identity, per-action consent, downstream audit correlation; see 8.13 §2.1.4 and [Phase 12.2](Phase12.md#122-stage-2--authentication-rbac--credentials-week-41)
- **2.8 MCP server testing and release quality gates** — [MCP Server Design and Release](../Phase8/MCP%20Server%20Design%20and%20Release.md)
	- 2.8.1 Local/contract testing (MCP Inspector, schema/JSON-RPC checks, tool/resource/prompt conformance)
	- 2.8.2 Swarm/multi-agent testing (exercise MCP tools in realistic agent swarms and multi-step workflows)
	- 2.8.3 User testing: task success, failure recovery, approval/UX flows, feedback capture
	- 2.8.4 Evals: tool-call correctness, argument validity, latency/cost, safety/guardrail cases, regression suites
	- 2.8.5 CI/CD integration: automated MCP tests/evals in pipeline, version pinning, staged rollout, rollback gates

### UNIT 3: Agent Workflows

- **3.1 Agent workflows and state machines (LangGraph)**
	- 3.1.1 Nodes/edges, cycles, conditional routing, durable execution, HITL interrupts

### UNIT 4: Agent Frameworks

- **4.1 Agent frameworks**
	- 4.1.1 LangGraph vs CrewAI vs AutoGen vs LangChain Agents vs Pydantic AI
	- 4.1.2 Framework-selection trade-offs

### UNIT 5: Agent Core Loop

- **5.1 Agentic patterns and core agent loop**
	- 5.1.1 Core loop: perceive → reason/decide → act (tool call) → observe → repeat
	- 5.1.2 ReAct, plan-and-execute, reflection/self-critique, subagents
	- 5.1.3 Stopping conditions: final answer, max steps/timeout/cost budget, approval gate, unrecoverable error
- **5.2 Trajectory evaluation**
	- 5.2.1 Evaluate steps, not just answer; tool-call accuracy and cost

### UNIT 6: Agentic AI Protocol Landscape

- **6.1 Agentic AI protocols and MCP alternatives** — [MCP Alternatives and Protocol Landscape](../Phase8/MCP%20Alternatives%20and%20Protocol%20Landscape.md)
	- 6.1.1 Layers: tool/data (MCP, function calling, UTCP), agent↔agent (A2A/ACP/ANP), agent↔UI (AG-UI/A2UI), payments (AP2/commerce)
	- 6.1.2 Choose by boundary/trust model; ACP naming disambiguation; pin versions
	- 6.1.3 Protocol deep-dives: [Agent2Agent Protocol](../Phase8/Agent2Agent%20Protocol.md), [Agent Communication Protocol](../Phase8/Agent%20Communication%20Protocol.md), [Universal Tool Calling Protocol](../Phase8/Universal%20Tool%20Calling%20Protocol.md); A2A trust boundaries and cross-agent auth

### UNIT 7: FDE Application

- **7.1 FDE application**
	- 7.1.1 Every tool call is a security boundary; approval, audit, rollback
	- 7.1.2 Keep MCP servers thin adapters with least-privilege credentials
	- 7.1.3 Earn complexity: fixed workflow until an agent is justified

## 8.8 Stage 8 · AI Architecture (Week 29)

> **Why:** Required for senior/lead FDEs - architecture choices are challenged in security reviews and renewals, and ADRs are how you defend them; depth needed is the ability to compare alternatives and justify the chosen route.
>
> **Can ignore:** nothing outright in the decision framework - deep-dive only the alternatives actually in play for the engagement.
>
> **Prerequisite:** Phase 7 · Stage 4; Phase 8 · Stages 4–7
>
> **Core technologies (what is covered in this topic):**
> 1. Mermaid
>     - drawing and defending architectures/ADRs
> 2. Neo4j
>     - GraphRAG, knowledge graphs, entity/relationship modeling
> 3. LangGraph
>     - multi-agent supervisor/swarm topologies and routing
> 4. embedding routers / small LLMs
>     - intent classification, confidence thresholds, fallbacks
> 5. ADRs
>     - documented alternatives, trade-offs and rationale
>
> **Hands-on deliverable:** Draft an AI Architecture Decision Record (ADR) comparing single-agent RAG vs. multi-agent supervisor routing.
>
> **Book reference:** Chip Huyen, *AI Engineering* - evaluation, RAG vs finetuning, inference optimization, architecture trade-offs; AIMA (Russell & Norvig) - search, planning, knowledge representation, reasoning.

### UNIT 1: Architecture Choices & Trade-offs

- **1.1 RAG vs. Fine-Tuning vs. Long-Context matrix**
	- 1.1.1 Decision axes: freshness, data volume, style/format, latency, cost
- **1.2 Multi-agent supervisor/swarm topologies and orchestration**
	- 1.2.1 Supervisor routes to specialists; peer swarm handoffs; choose by coordination overhead
	- 1.2.2 Orchestration styles: centralized, decentralized, hierarchical, federated (architecture choice)
- **1.3 GraphRAG & knowledge graphs** — [KnowledgeGraph](../Phase8/KnowledgeGraph.md)
	- 1.3.1 Entities/nodes, typed relationships/edges, entity resolution
	- 1.3.2 Graph construction, traversal, semantic/multi-hop retrieval
	- 1.3.3 GraphRAG vs vector-RAG trade-offs
- **1.4 Memory hierarchies**
	- 1.4.1 In-context → short-term → long-term/episodic → external knowledge
- **1.5 Capability escalation ladder**
	- 1.5.1 Prompt engineering → RAG → fine-tuning → distillation
- **1.6 Model routing and cascading**
	- 1.6.1 Small-to-frontier routing, fallbacks, cost caps
- **1.7 Trade-off analysis**
	- 1.7.1 Latency, cost per resolution, data residency, accuracy, operability
- **1.8 Build vs. buy**
	- 1.8.1 AI gateway, vector store, eval platform, observability

### UNIT 2: Grounding, Routing & Decision Patterns

- **2.1 Grounding and hallucination control** — [RAG](../Phase8/RAG.md)
	- 2.1.1 Hallucination causes and grounding techniques
	- 2.1.2 Faithfulness/groundedness metrics; release gates
- **2.2 Knowing when RAG hits a ceiling**
	- 2.2.1 Symptoms and escalation trigger
- **2.3 Hybrid pattern**
	- 2.3.1 Fine-tune for style/format, RAG for fresh facts
- **2.4 Intent routing: RAG vs. MCP vs. workflow** — [Intent Routing](../Phase8/Intent%20Routing.md)
	- 2.4.1 Knowledge questions → RAG; actions/live data → MCP tools; deterministic/high-volume → workflow
	- 2.4.2 Cheap router + confidence thresholds + clarify/handoff fallback
	- 2.4.3 Record routing decision/rationale in ADR; keep configurable per client
- **2.5 Intent Resolver pattern (worked example)**
	- 2.5.1 Embedding/rule routing, typed entity extraction, confidence calibration, safe fallback
- **2.6 Specialty/domain reasoning engine pattern**
	- 2.6.1 Deterministic rules first; LLM only for unresolved cases; confidence gates/fail-safe

### UNIT 3: FDE Application

- **3.1 FDE application**
	- 3.1.1 ADRs with alternatives/rationale; baseline RAG/long-context before customization
	- 3.1.2 Lead architecture across RAG, MCP connectors, orchestration

## 8.9 Stage 9 · Model Customization (Week 30)

> **Why:** Conditionally required for FDEs - you may not fine-tune on every engagement, but you must know when RAG has plateaued and be able to justify or reject customization.
>
> **Can ignore:** actually training adapters until a project justifies it - the concepts and the eval gate are what matter.
>
> **Prerequisite:** Phase 1 · Stage 2; Phase 8 · Stages 4–5, 8
>
> **Core technologies (what is covered in this topic):**
> 1. Hugging Face PEFT
>     - LoRA/QLoRA adapters, rank/alpha, versioned artifacts
> 2. Unsloth
>     - memory-efficient fine-tuning runs
> 3. vLLM
>     - inference/serving of customized models
> 4. PPO / DPO tooling
>     - RLHF vs. DPO alignment concepts
> 5. Flower / TensorFlow Federated
>     - training across data silos without centralizing customer data
> 6. golden eval sets
>     - benchmark-then-ship gate for fine-tuned models
>
> **Hands-on deliverable:** Fine-tune a small open-weights model (e.g., Llama/Qwen) on your Stage 4 annotated dataset, benchmarking vs. base.
>
> **Book reference:** Chip Huyen, *AI Engineering* - finetuning, dataset engineering, inference optimization; Sebastian Raschka, *Build a Large Language Model (From Scratch)* - pretraining, finetuning, preference alignment (SFT/DPO/RLHF concepts).

### UNIT 1: Customization Methods

- **1.1 Model training lifecycle fundamentals** — [Fine-Tuning and Model Customization](../Phase8/Fine-Tuning%20and%20Model%20Customization.md)
	- 1.1.1 Pretraining vs adaptation; SFT; alignment (RLHF/DPO)
	- 1.1.2 Checkpoints/weights/adapters; versioned artifacts
	- 1.1.3 When adaptation is justified; eval gate before replacing baseline
- **1.2 Fine-tuning strategy**
	- 1.2.1 Full fine-tuning vs PEFT
- **1.3 LoRA / QLoRA parameter-efficient fine-tuning**
	- 1.3.1 Rank, alpha, target modules; adapters as versioned artifacts
- **1.4 Alignment: RLHF vs. DPO**
	- 1.4.1 RLHF (reward model + PPO) vs DPO (preference pairs)
- **1.5 Federated learning and privacy-preserving customization**
	- 1.5.1 Local updates; aggregate weights (not raw data); FedAvg/secure aggregation/DP
	- 1.5.2 Cross-device vs cross-silo; non-IID/straggler trade-offs
- **1.6 Distillation**
	- 1.6.1 Open-weight teacher only; closed-model terms constraint

### UNIT 2: Data, Evaluation & Serving

- **2.1 Synthetic dataset curation**
	- 2.1.1 Deduplication, contamination checks, train/val/test hygiene
- **2.2 Evaluation of fine-tuned models**
	- 2.2.1 Benchmark against base on golden eval set; watch catastrophic forgetting
- **2.3 Quantization and serving**
	- 2.3.1 4-bit/8-bit serving, vLLM inference, GPU sizing
	- 2.3.2 When self-hosting pays off

### UNIT 3: FDE Application

- **3.1 FDE application**
	- 3.1.1 Fine-tuning is rarely first move; justify cost/data/maintenance
	- 3.1.2 Adapters ship behind same eval gate as prompts
	- 3.1.3 Federated learning is constraint-driven, not default

## References

### Core books used to define this syllabus

| Sr | Book | Author(s) | Year / edition | Publisher | Focus / best for | URL |
|---:|---|---|---|---|---|---|
| 1 | *AI Engineering: Building Applications with Foundation Models* | Chip Huyen | 2024 | O'Reilly Media | Primary guide: end-to-end modern AI systems, LLMs, RAG, fine-tuning, evaluation, inference optimization; production trade-offs such as latency, cost, AI-as-judge. Limitation: not low-level neural-net math or training from scratch. | [O'Reilly](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) |
| 2 | *An Illustrated Guide to AI Agents* | Jay Alammar, Maarten Grootendorst | 2026 | O'Reilly Media | 2026 agentic patterns, reasoning LLMs, memory, Model Context Protocol (MCP), test-time compute, planning, reflection, multi-agent systems, coding agents (visual + code). Limitation: assumes basic LLM familiarity. | [O'Reilly](https://www.oreilly.com/library/view/an-illustrated-guide/9798341662681/) · [O'Reilly Radar](https://www.oreilly.com/radar/beyond-the-book-an-illustrated-guide-to-ai-agents/) |
| 3 | *Build a Large Language Model (From Scratch)* | Sebastian Raschka | 2024 | Manning | Transformer internals, attention, tokenization, pretraining, fine-tuning and alignment in PyTorch; coding a GPT-style model step by step. Limitation: model architecture/training, not cloud deployment/RAG/multi-agent. | [Google Books/knowledge panel](https://www.google.com/search?q=Build+a+Large+Language+Model+From+Scratch+Sebastian+Raschka) |
| 4 | *Artificial Intelligence: A Modern Approach* (4th Edition) | Stuart J. Russell, Peter Norvig | 2020 / 4e | Pearson | Academic breadth: search, logic, probabilistic reasoning, planning, robotics, machine learning and NLP; standard comprehensive textbook for full-field CS fundamentals. Limitation: no post-2020 generative-AI workflows, RAG or modern agent frameworks. | [Google Books/knowledge panel](https://www.google.com/search?q=Artificial+Intelligence+A+Modern+Approach+4th+edition) |
| 5 | *Speech and Language Processing* (3rd Edition Draft, continuously updated) | Daniel Jurafsky, James H. Martin | 3e draft (updates through 2026) | Freely available online (Stanford authors) | Linguistic and algorithmic NLP foundations, transformers and LLMs; rigorous NLP/LLM theory. Limitation: academic style with heavier math and fewer production/cloud patterns. | [Online draft](https://web.stanford.edu/~jurafsky/slp3/) |

### Supporting references already integrated into the syllabus

|  Sr | Name                                                                      | Author(s) / source           | URL                                                                                              |
| --: | ------------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------ |
|   6 | The Agentic AI Handbook: Concepts, Design Patterns, and Future Directions | Kaushik Bar                  | [SSRN paper page](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5980914)                   |
|   7 | What are agentic workflows?                                               | Anna Gutowska, Cole Stryker  | https://www.ibm.com/think/topics/agentic-workflows                                               |
|   8 | Agentic AI concept map (Instagram)                                        | aifolksorg                   | https://www.instagram.com/p/DanfURUvmS6/                                                         |
|   9 | AI Agents — article series (Medium list)                                  | 0s & 1s — All About Software | https://medium.com/@0s.and.1s/list/agentic-ai-669a20b6e38b                                       |
|  10 | What is artificial intelligence (AI)?                                     | Cole Stryker, Eda Kavlakoglu | https://www.ibm.com/think/topics/artificial-intelligence                                         |
|  11 | Guide to multi-agent systems (MAS)                                        | Google Cloud                 | https://cloud.google.com/discover/what-is-a-multi-agent-system                                   |
|  12 | The Complete Guide to MLOps, AIOps, LLMOps and AgentOps                   | nraman.n6 (Medium)           | https://medium.com/@nraman.n6/the-complete-guide-to-mlops-aiops-llmops-and-agentops-544ff89e5ee1 |
|  13 | Ops Explained: AIOps vs. DevOps vs. MLOps vs. Agentic AIOps               | Margo Poda, LogicMonitor     | https://www.logicmonitor.com/blog/aiops-devops-mlops-and-agentic-aiops                           |
|  14 | Hands-On Large Language Models                                            | Jay Alammar, Maarten Grootendorst | https://rexresearch1.com/LargeLanguageModelsLibrary/HandsOn%20Large%20Language%20Models%20LanguageAlammar.pdf |
|  15 | LLM Course                                                                | Hugging Face                 | https://huggingface.co/learn/llm-course/chapter1/1                                                |
|  16 | MCP Alternatives Landscape Analysis                                       | Kord Campbell (LinkedIn)     | https://www.linkedin.com/pulse/mcp-alternatives-landscape-analysis-kord-campbell-xdigc/           |

### LLM video references


| Sr | Level | Focus | Video (click to watch) | Channel |
|---:|---|---|---|---|
| 1 | Beginner | Visual intuition: chatbots, pretraining, RLHF and attention | [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs) | 3Blue1Brown |
| 2 | Beginner | LLM concepts, use cases, prompting and fine-tuning overview | [Introduction to Large Language Models](https://www.youtube.com/watch?v=RBzXsQHjptQ) | Google Cloud |
| 3 | Beginner | Tokens, context, sampling, training and fine-tuning end to end | [How Large Language Models (LLMs) Work - Full Explanation \| Chapter 04](https://www.youtube.com/watch?v=FCMNnOQiG-k) | Ease With Data |
| 4 | Beginner | Complete intuition: tokens → embeddings → attention → sampling | [How LLMs Actually Work? \| Tokens, Attention & Transformers \| FDE Full Course #2](https://www.youtube.com/watch?v=vZRE_jhA3Qc) | Coder Army |
| 5 | Beginner | 13-minute simple explanation of the transformer stack | [Large Language Models Explained Simply (In 13 Minutes)](https://www.youtube.com/watch?v=UgvrrHc5BRY) | The Gradient Descent |
| 6 | Intermediate | The current model landscape: GPT, Claude, Gemini, Llama, Qwen and more | [Every Large Language Model Explained in 17 Minutes!](https://www.youtube.com/watch?v=9UpLmjlDgPg) | Codist |
| 7 | Hands-on | Build GPT from scratch in code | [Let's build GPT: from scratch, in code, spelled out.](https://www.youtube.com/watch?v=kCc8FmEb1nY) | Andrej Karpathy |
| 8 | Hands-on | Long-form Python course building an LLM from scratch | [Create a Large Language Model from Scratch with Python – Tutorial](https://www.youtube.com/watch?v=UU1WVnMk4E8) | freeCodeCamp.org |
| 9 | Hands-on | Coding attention mechanisms chapter by chapter | [Build an LLM from Scratch 3: Coding attention mechanisms](https://www.youtube.com/watch?v=-Ll8DtpNtvk) | Sebastian Raschka |
| 10 | Hands-on | Full transformer implementation in PyTorch, training and inference | [Coding a Transformer from scratch on PyTorch, with full explanation, training and inference.](https://www.youtube.com/watch?v=ISNdQcPhsts) | Umar Jamil |
| 11 | Fine-tuning | SFT → RLHF → DPO concepts with a worked DPO example | [Fine-tuning LLMs on Human Feedback (RLHF + DPO)](https://www.youtube.com/watch?v=bbVoDXoPrPM) | Shaw Talebi |
| 12 | Fine-tuning | LoRA fine-tune a small model on one GPU, then evaluate it | [Fine-Tuning LLM on Custom Dataset with Single GPU (Complete Tutorial) \| Sentiment Analysis](https://www.youtube.com/watch?v=jftzWenANnw) | Venelin Valkov |
| 13 | Fine-tuning | Unsloth/Transformers fine-tuning across Gemma, Qwen, Llama, Phi and Mistral with vLLM evals | [Fine tune Gemma 3, Qwen3, Llama 4, Phi 4 and Mistral Small with Unsloth and Transformers](https://www.youtube.com/watch?v=Ik6nbAjxLk4) | Trelis Research |
| 14 | Evaluation | Unit tests, human/model evals, LLM-as-a-judge and A/B testing | [How to Systematically Setup LLM Evals (Metrics, Unit Tests, LLM-as-a-Judge)](https://www.youtube.com/watch?v=a3SMraZWNNs) | Dave Ebbelaar |

### RAG video references

Curated video walkthroughs for the RAG material in this phase (8.6, 8.5 Unit 2 and 8.11). Titles and channels were checked against YouTube's oEmbed metadata.

| Sr | Level | Focus | Video (click to watch) | Channel |
|---:|---|---|---|---|
| 1 | Beginner | RAG end-to-end with LangChain | [RAG Explained for Beginners \| Complete Flow from Documents to AI Answers \| LangChain Tutorial](https://www.youtube.com/watch?v=OiY8M_sVszY) | Durga Software Solutions |
| 2 | Beginner | RAG concepts in one sitting | [RAG Explained For Beginners](https://www.youtube.com/watch?v=_HQ2H_0Ayy0) | KodeKloud |
| 3 | Beginner | Hands-on RAG crash course with labs | [RAG Crash Course for Beginners](https://www.youtube.com/watch?v=swvzKSOEluc) | KodeKloud |
| 4 | Hands-on | Ingestion → vector DB pipeline | [Build RAG Pipeline From Scratch - Data Ingestion to Vector DB Pipeline - Part 1](https://www.youtube.com/watch?v=MykcjWPJ6T4) | Krish Naik |
| 5 | Hands-on | Full LangChain RAG build | [Retrieval Augmented Generation (RAG) with Langchain: A Complete Tutorial](https://www.youtube.com/watch?v=YLPNA1j7kmQ) | Kody Simpson |
| 6 | Hands-on | RAG over CSV/PDF with citations, hybrid search and Azure AI Search | [Python + AI: Retrieval Augmented Generation](https://www.youtube.com/watch?v=DHebceyjCbk) | Microsoft Reactor |
| 7 | Hands-on | Full RAG course for data engineers | [RAG Tutorial For Data Engineers (From ZERO To PRO)](https://www.youtube.com/watch?v=71MW5WeHdz8) | Ansh Lamba |
| 8 | Intermediate | Sparse vs. dense vs. hybrid retrieval | [Top 3 RAG Retrieval Strategies: Sparse, Dense, & Hybrid Explained](https://www.youtube.com/watch?v=r0Dciuq0knU) | IBM Technology |
| 9 | Intermediate | Survey of RAG strategies (reranking, contextual retrieval, query expansion) | [Every RAG Strategy Explained in 13 Minutes (No Fluff)](https://www.youtube.com/watch?v=tLMViADvSNE) | Cole Medin |
| 10 | Advanced | Academic tour: chunking, HNSW, BM25/DPR, rerankers, Self-RAG/CRAG | [RAG Explained: From BM25 to Agentic RAG \| Stanford CS329Z Lecture 3 with Diyi Yang](https://www.youtube.com/watch?v=psLc-46GqY0) | Stanford Online |
| 11 | Agentic | What agentic RAG adds | [What is Agentic RAG?](https://www.youtube.com/watch?v=0z9_MhcYvcY) | IBM Technology |
| 12 | Agentic | Build an agentic RAG pipeline with LangGraph + ChromaDB | [Build an Agentic RAG Pipeline with LangGraph + ChromaDB (Step-by-Step Tutorial)](https://www.youtube.com/watch?v=oo4OeE3yVBI) | AI Bites |
| 13 | Agentic | Agentic RAG + knowledge graphs template | [Introducing RAG 2.0: Agentic RAG + Knowledge Graphs (FREE Template)](https://www.youtube.com/watch?v=p0FERNkpyHE) | Cole Medin |
| 14 | Evaluation | RAGAS metrics and workflow | [RAGAS: How to Evaluate a RAG Application Like a Pro for Beginners](https://www.youtube.com/watch?v=5fp6e5nhJRk) | Mervin Praison |
| 15 | Evaluation | RAGAS on a LangChain agent | [AI Agent Evaluation with RAGAS](https://www.youtube.com/watch?v=-_52DIIOsCE) | James Briggs |
| 16 | Production | Production RAG on Google Cloud (pgvector, Beam, Cloud Run) | [How to Build a production-ready RAG AI agent](https://www.youtube.com/watch?v=Ni1P8TITtE8) | Google Cloud Tech |
| 17 | Infrastructure | RAG with OpenSearch (hybrid search, HNSW) | [RAG with OpenSearch: A Crash Course for Building RAG Applications](https://www.youtube.com/watch?v=5gNpCdqAA9I) | BigData Boutique |


> Agentic, agent-orchestration and asset-promotion references for Stages 8.10–8.15 live in [Phase 8C References](Phase8c%20%28Hands%20On%20Practical%29.md#references).
