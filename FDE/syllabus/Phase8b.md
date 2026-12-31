# Phase 8B: LLM Apps, RAG & Architecture

> [â† Phase 8A](Phase8a.md) | [â†‘ Phase 8](Phase8.md) | [â†‘ FDE Index](../../README.md) | [Phase 8C â†’](Phase8c%20%28Hands%20On%20Practical%29.md)

- Part B of [Phase 8: AI Engineering](Phase8.md) (coverage map).
- Stages 8.5â€“8.9: language model & LLM fundamentals, prompting & LLM APIs, knowledge augmentation, RAG & vector search, tool calling/MCP, architecture, and model customization.

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.5 Stage 5 Â· Language Model, LLM, Prompting & Knowledge Augmentation (Week 25)

> **Why:** Required for almost every FDE engagement - understand how LMs and LLMs behave, make reliable provider-agnostic calls with validated structured output, and choose the right knowledge-augmentation strategy.
>
> **Can ignore:** provider-specific quirks - keep an adapter that abstracts them; never skip output validation.
>
> **Prerequisite:** Phase 1 Â· Stage 5; Phase 3 Â· Stage 3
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

------------------------------------------------------------------------
### UNIT 1: Language Model Fundamentals

- **1.1 Language model** â€” [Language model](../Phase8/Language%20Model.md)
	- 1.1.1 What a language model is: next-token prediction and probability distributions over a vocabulary
	- 1.1.2 From statistical / n-gram LMs to neural LMs â€” [Language model](../Phase8/Language%20Model.md)
	- 1.1.3 Parametric knowledge, training cutoff and the hallucination boundary
- **1.2 Conversational AI and chatbots** â€” [AI Chatbots](../Phase8/AI%20Chatbots.md)
	- 1.2.1 Rule-based vs. LLM-powered vs. RAG-based chatbots
	- 1.2.2 Dialogue roles (system/user/assistant), turns, memory and context window
	- 1.2.3 Where a chatbot ends and an agent begins (see [8.8](#88-stage-8--ai-agents--agent-workflows-week-28) and [8.11](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31))

------------------------------------------------------------------------
### UNIT 2: Large Language Models & Model Behavior

- **2.1 [Large language model](../Phase8/LLM.md)**
	- 2.1.1 Video walkthroughs: [LLM video references](#llm-video-references)
- **2.2 [Working of LLM](../Phase8/LLM.md)**
	- 2.2.1 Pretraining â†’ instruction tuning â†’ alignment (SFT / RLHF / DPO)
	- 2.2.2 Inference path: prompt â†’ tokens â†’ logits â†’ sampling â†’ decode
- **2.3 [LLM architecture](../Phase8/LLM%20Architecture.md)**
	- 2.3.1 Transformer building blocks
		- Input data
		- Tokenization
		- Embedding layer
		- Transformer blocks (self-attention, multi-head attention, feed-forward network)
		- Stacking layers
		- Output layer (logits â†’ softmax â†’ decode)
	- 2.3.2 LLM training (pretraining objectives, data, distributed compute)
	- 2.3.3 LLM fine-tuning (SFT, domain/task adaptation; see alignment in 2.2.1)
	- 2.3.4 LLM optimization (loss, backpropagation, gradient descent, mixed precision)
	- 2.3.5 LLM scaling (data/model parallelism, quantization, pruning, distillation)
	- 2.3.6 Model families: hosted API vs. open-weight self-hosting trade-offs
- **2.4 [Tokenization](../Phase8/Tokenization%2C%20Context%20Windows%20and%20Parameters.md)**
	- 2.4.1 Sub-word tokenization and token counting; distinct from search stemming/analyzers (8.6 Â· Unit 2)
- **2.5 [Context windows](../Phase8/Tokenization%2C%20Context%20Windows%20and%20Parameters.md)**
	- 2.5.1 Window limits, context decay, prompt caching and compaction
- **2.6 [Temperature / sampling parameters](../Phase8/Tokenization%2C%20Context%20Windows%20and%20Parameters.md)**
	- 2.6.1 Temperature, top-p/top-k, max tokens, stop sequences; determinism vs. diversity

------------------------------------------------------------------------
### UNIT 3: Prompting, Structured Outputs & LLM APIs

- **3.1 System prompts** â€” [Prompt Engineering and Structured Outputs](../Phase8/Prompt%20Engineering%20and%20Structured%20Outputs.md)
- **3.2 Prompt engineering** â€” [Prompt Engineering and Structured Outputs](../Phase8/Prompt%20Engineering%20and%20Structured%20Outputs.md)
- **3.3 Structured output reliability (JSON/schema/Pydantic/Instructor)** â€” [Prompt Engineering and Structured Outputs](../Phase8/Prompt%20Engineering%20and%20Structured%20Outputs.md)
- **3.4 Streaming (SSE, incremental parsing)** â€” [Prompt Engineering and Structured Outputs](../Phase8/Prompt%20Engineering%20and%20Structured%20Outputs.md)
- **3.5 Generative UI** â€” [Generative UI](../Phase8/Generative%20UI.md)
- **3.6 Operational concerns** â€” [Prompt Engineering and Structured Outputs](../Phase8/Prompt%20Engineering%20and%20Structured%20Outputs.md)
- **3.7 Strategy pattern for multi-LLM routing** â€” [Foundation Model Selection and Multi-LLM Routing](../Phase8/Foundation%20Model%20Selection%20and%20Multi-LLM%20Routing.md)
- **3.8 Foundation model selection** â€” [Foundation Model Selection and Multi-LLM Routing](../Phase8/Foundation%20Model%20Selection%20and%20Multi-LLM%20Routing.md)

------------------------------------------------------------------------
### UNIT 4: Knowledge Augmentation

- **4.1 [Knowledge Augmentation in Agentic AI system](../Phase8/Knowledge%20Augmentation%20in%20Agentic%20AI%20system.md)**
	- 4.1.1 Ref: https://dev.to/leolanese/rag-cag-kag-and-jev-from-rag-to-agentic-ai-systems-49bh
	- 4.1.2 Why augment: stale parametric knowledge, private/tenant data, verifiability and citations
	- 4.1.3 [Augmentation surfaces](../Phase8/Augmentation%20Surfaces.md):
		1) retrieved context (RAG)-- ([RAG](../Phase8/RAG.md), [8.6](#86-stage-6--rag-systems--vector-search-week-26))
		2) cached context (CAG) â€” [RAG Comparisons](../Phase8/RAG%20Comparisons.md)
		3) knowledge-graph context (KAG) â€” [KnowledgeGraph](../Phase8/KnowledgeGraph.md), [RAG Comparisons](../Phase8/RAG%20Comparisons.md)
		4) live web/search (Zero-Indexing) â€” [Zero-Indexing and Web-Augmented Generation](../Phase8/Zero-Indexing%20and%20Web-Augmented%20Generation.md)
		5) tools/MCP â€” [Tool Calling](Tool%20Calling.md), [8.7](#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728)
- **4.2 CAG (Cache-Augmented Generation)** â€” [RAG Comparisons](../Phase8/RAG%20Comparisons.md)
	- 4.2.1 Preload a bounded, stable corpus into the context/cache; skip retrieval when the document set is small and static
	- 4.2.2 Trade-off: simple and low-latency, but limited by window size and corpus churn
- **4.3 KAG (Knowledge-Augmented Generation)** â€” [RAG Comparisons](../Phase8/RAG%20Comparisons.md)
	- 4.3.1 Knowledge-graph and structured grounding for multi-hop, relational questions; see [Knowledge Graph](../Phase8/KnowledgeGraph.md)
	- 4.3.2 Trade-off: graph construction and maintenance cost vs. precision on entity-rich domains
- **4.4 Zero-Indexing / Web-Augmented Generation** â€” [Zero-Indexing and Web-Augmented Generation](../Phase8/Zero-Indexing%20and%20Web-Augmented%20Generation.md)
	- 4.4.1 Search-time grounding from web search, APIs or external systems without owning a precomputed index
	- 4.4.2 Trade-off: freshness and zero indexing ops vs. source control, latency and citations
- **4.5 Choosing an augmentation strategy (FDE decision guide)** â€” [RAG Comparisons](../Phase8/RAG%20Comparisons.md)
	- 4.5.1 RAG vs. CAG vs. KAG vs. Zero-Indexing vs. long context vs. fine-tuning
	- 4.5.2 Decision inputs: corpus size and churn, freshness, source authority, citation requirement, tenant isolation, latency, cost, ops ownership
	- 4.5.3 Combine strategies: RAG (8.6) + tools (8.7) + memory; record the choice and rejected alternatives in the ADR

------------------------------------------------------------------------
### UNIT 5: FDE Application

- **5.1 FDE application**
	- 5.1.1 Model-agnostic adapters from day one; configurable routing
	- 5.1.2 Validate the same Pydantic schema across OpenAI, Gemini, and Anthropic
	- 5.1.3 Justify the knowledge-augmentation choice with measured accuracy, citation quality and cost - not novelty

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.6 Stage 6 Â· RAG Systems & Vector Search (Week 26)

> **Why:** Required for any FDE building RAG - retrieval quality is the usual ceiling, and hybrid search plus reranking is the highest-return fix you must be able to implement and evaluate.
>
> **Can ignore:** large-scale vector-store benchmarking - pgvector is the default until a measurement says otherwise.
>
> **Prerequisite:** Phase 2 Â· Stages 1, 3; Phase 8 Â· Stages 3, 5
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

------------------------------------------------------------------------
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
	- 1.1.6 RAG comparisons and use cases â€” [RAG Comparisons](../Phase8/RAG%20Comparisons.md)
		- RAG vs fine-tuning
		- RAG vs long-context LLMs 
		- RAG vs prompt engineering
		- RAG vs CAG
		- RAG vs KAG 
		- RAG vs MCP (see [8.5 Â· Unit 4](#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25))
	- 1.1.7 **RAG Retrieval Architectures**    
	    - Vector RAG: Semantic similarity-based retrieval.        
	    - GraphRAG: Knowledge graph-based retrieval and relationship-aware reasoning.        
	    - Hybrid RAG: Combining vector search, keyword search and structured filters.        
	    - Structured Data RAG: Retrieval from SQL databases, APIs and structured enterprise data.
	    - Agentic RAG: Agent-driven query planning, retrieval and iterative information gathering.
        
	- 1.1.8 **RAG Use Cases**    
	    - Customer Support RAG: Product documentation, FAQs, support tickets and troubleshooting.        
	    - Enterprise Knowledge RAG: Internal documents, policies, reports, CRM and ERP information. 
	    - Business Intelligence RAG: Business metrics, analytical reports and structured data querying.  
	    - Medical RAG: Clinical guidelines, medical literature and patient-related information with appropriate privacy and validation controls.        
	    - Legal and Compliance RAG: Regulations, contracts, policies and compliance documentation.
        
	- 1.1.9 **Architecture Selection and Trade-offs**    
	    - Retrieval accuracy, relevance and groundedness.        
	    - Latency, scalability and infrastructure costs.        
	    - Data freshness, synchronization and indexing strategies.        
	    - Security, authorization and tenant-level data isolation.        
	    - Citation, traceability and source attribution.
	    - Evaluation metrics and production monitoring.
	- 1.1.10 Refs: https://www.meilisearch.com/blog/tag/ai
	- 1.1.11 Video walkthroughs: [RAG video references](#rag-video-references)

------------------------------------------------------------------------
### UNIT 2: Embeddings, Chunking & Search Foundations

- **2.1 Vectors and embeddings fundamentals** â€” [Vector Embeddings and Search](../Phase8/Vector%20Embeddings%20and%20Search.md)
	- 2.1.1 Vector: text mapped to numeric point in semantic space
	- 2.1.2 Embeddings: semantic similarity â‰ˆ geometric proximity
	- 2.1.3 Dense vs sparse; dimensionality/model choice
	- 2.1.4 Similarity measures (cosine default, dot product, Euclidean; normalization)
- **2.2 Dense embeddings**
	- 2.2.1 Embedding model selection and domain evaluation
- **2.3 Semantic chunking**
	- 2.3.1 500â€“1000 tokens with 10â€“20% overlap (unstructured)
	- 2.3.2 Structure-aware chunking (contracts, tables, code)
- **2.4 Full-text search and inverted indexes**
	- 2.4.1 Inverted index (term â†’ postings list)
	- 2.4.2 Query forms (phrase, wildcard, prefix, fielded, boolean)
	- 2.4.3 Fuzzy search (Levenshtein, n-gram, typo tolerance)
	- 2.4.4 When lexical/fuzzy beats dense retrieval
- **2.5 Stemming and text normalization**
	- 2.5.1 Case folding, Unicode normalization, stop words, stemming, lemmatization
	- 2.5.2 Recall/precision trade-off; analyzers per language/corpus
	- 2.5.3 Distinct from LLM sub-word tokenization (8.5 Â· Unit 2)

------------------------------------------------------------------------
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

------------------------------------------------------------------------
### UNIT 4: Vector Stores

- **4.1 Vector store selection**
	- 4.1.1 pgvector default (~<5M vectors, PostgreSQL already exists)
	- 4.1.2 Qdrant (latency-critical, metadata-heavy filtering)
	- 4.1.3 Pinecone (managed, zero-ops, namespace/tenant isolation)
	- 4.1.4 FAISS / Chroma / Weaviate (library-first / embedded / schema'd hybrid)
	- 4.1.5 Managed vs self-hosted by residency, budget, ops ownership

------------------------------------------------------------------------
### UNIT 5: FDE Application

- **5.1 FDE application**
	- 5.1.1 Hybrid search + reranking = highest-return improvements
	- 5.1.2 Citations back to source chunks are required
	- 5.1.3 Choose vector store by residency/budget/ops, not novelty

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.7 Stage 7 Â· Function Calling (Tool Calling) & MCP (Week 27)

> **Why:** Required for FDEs building action-taking AI - tool calling is how an LLM reaches customer systems, and MCP is the reusable connector standard; you must know how to expose actions safely, auditable and permissioned.
>
> **Can ignore:** building custom MCP transports - use stdio locally and Streamable HTTP for remote servers.
>
> **Prerequisite:** Phase 3 Â· Stage 3; Phase 8 Â· Stages 5, 6
>
> **Core technologies (what is covered in this topic):**
> 1. OpenAI / Anthropic / Gemini tool-calling APIs
>     - function schemas, typed arguments, tool results in loop
> 2. MCP Python / TypeScript SDK v2 (`MCPServer` / `McpServer`; `FastMCP` in v1)
>     - MCP servers, tools/resources/prompts, stateless `_meta`/`server/discover`, transports
> 3. JSON-RPC 2.0
>     - MCP data-layer messaging, `subscriptions/listen` notifications and MRTR
> 4. MCP Inspector
>     - local/contract testing of tools, resources, prompts
>
> **Hands-on deliverable:** Expose a domain service as typed tools, then build a local MCP server (stdio) that offers safe read tools and an approval-gated write tool, and verify it with MCP Inspector.
>
> **Book reference:**
> 1) MCP the illustrated guide book - [MCP book](https://www.rivista.ai/wp-content/uploads/2025/12/1765468370834.pdf)
> 2) Build your first MCP server - https://eliosai.com/blog/what-is-an-mcp-server/build-your-first-mcp-server.pdf
> 3) Chip Huyen, *AI Engineering* - agents, tool use, agent evaluation.

------------------------------------------------------------------------
### UNIT 1: Function calling(Tool Calling) & Tool Design

- **1.1 Tool calling (function calling) fundamentals** â€” [Tool Calling](Tool%20Calling.md)
	- 1.1.1 what is tool calling?
	- Tool schemas, typed arguments, model-chosen calls, tool results in loop
	- 1.1.2 Parallel calls, error results, retry handling
- **1.2 Tool design and safety**
	- 1.2.1 Clear names/descriptions, bounded inputs, idempotent operations
	- 1.2.2 Least privilege, approval gates for writes, audit logging, sandboxing

# UNIT 2: Model Context Protocol (MCP)

## 2.1 Introduction to MCP and Its Scope

**Reference:** Model Context Protocol (MCP)

- **2.1.1** What is Model Context Protocol (MCP)?
- **2.1.2** What capabilities does MCP enable?
- **2.1.3** Why do we need MCP? Problems MCP resolves.
    - 2.1.3.1 N Ã— M integration problem.
    - 2.1.3.2 Standardized protocol between hosts and servers.
    - 2.1.3.3 Simplifying integrations from N Ã— M to N + M.
- **2.1.4** What MCP includes.
    - 2.1.4.1 MCP specification.
    - 2.1.4.2 Official SDKs.
    - 2.1.4.3 Development tools (MCP Inspector).
    - 2.1.4.4 Reference server implementations.
- **2.1.5** What MCP does not dictate.
    - 2.1.5.1 How AI applications use LLMs.
    - 2.1.5.2 How AI applications manage the context provided by MCP.

## 2.2 MCP Core Architecture: Host, Client and Server

**References:** MCP Host, MCP Client, MCP Server

- **2.2.1** MCP Host.
    - 2.2.1.1 Definition and responsibilities of an MCP host.
    - 2.2.1.2 AI application coordinating one or more MCP clients.
    - 2.2.1.3 Host examples: VS Code, Claude Desktop.
    - 2.2.1.4 Host-level orchestration and context management.
- **2.2.2** MCP Client.
    - 2.2.2.1 Definition and responsibilities of an MCP client.
    - 2.2.2.2 Dedicated client connection per MCP server.
    - 2.2.2.3 Communication between host and server through the client.
    - 2.2.2.4 Obtaining and managing context for the host.
- **2.2.3** MCP Server.
    - 2.2.3.1 Definition and responsibilities of an MCP server.
    - 2.2.3.2 Capability provider and server-side execution.
    - 2.2.3.3 Local MCP servers using stdio.
    - 2.2.3.4 Remote MCP servers using Streamable HTTP.
    - 2.2.3.5 Single-client and multi-client deployment considerations.
- **2.2.4** Hostâ€“Clientâ€“Server interaction lifecycle.
    - 2.2.4.1 Host and client relationship.
    - 2.2.4.2 Client and server communication.
    - 2.2.4.3 Capability discovery and execution flow.
    - 2.2.4.4 Context and result propagation to the host.

## 2.3 MCP Protocol Layers, Primitives and Utility Features

**References:** MCP Layers and JSON-RPC, MCP Data Layer, MCP Transport Layer

### 2.3.1 MCP Protocol Layers

#### 2.3.1.1 Data Layer

- 2.3.1.1.1 JSON-RPC 2.0 message structure and semantics.
- 2.3.1.1.2 Protocol-level requests, responses, errors and notifications.
- 2.3.1.1.3 Capability discovery and negotiation.
- 2.3.1.1.4 Server features and client features.
- 2.3.1.1.5 Protocol metadata and request-level `_meta`.

#### 2.3.1.2 Transport Layer

- 2.3.1.2.1 Transport layer responsibilities.
    - Connection establishment.
    - Message framing and delivery.
    - Authorization and transport-level security.
- 2.3.1.2.2 Supported transport mechanisms.
    - stdio transport.
    - Streamable HTTP transport.
- 2.3.1.2.3 Local and remote communication patterns.
- 2.3.1.2.4 Transport selection and deployment considerations.

### 2.3.2 MCP Server Primitives and Features

- **2.3.2.1 Tools**
    - Tool discovery and listing.
    - Tool schemas and input definitions.
    - Tool invocation and execution results.
- **2.3.2.2 Resources**
    - Resource discovery and listing.
    - Resource URIs and content access.
    - Resource reading and subscriptions.
- **2.3.2.3 Prompts**
    - Prompt discovery and listing.
    - Prompt templates and arguments.
    - Prompt retrieval and message construction.
- **2.3.2.4 Logging**
    - Logging capability and message handling.
    - Legacy/deprecated status and migration considerations.

### 2.3.3 MCP Client Primitives and Features

- **2.3.3.1 Elicitation**
    - User input requests.
    - Structured and unstructured elicitation.
    - Model/agent interaction with user-provided input.
    - MRTR and input-required result handling.
- **2.3.3.2 Roots**
    - Root discovery and workspace boundaries.
    - Legacy/deprecated status and replacement considerations.
- **2.3.3.3 Sampling**
    - Server-initiated model interaction.
    - Sampling request and response flow.
    - Legacy/deprecated status and replacement considerations.

### 2.3.4 MCP Utility Features and Notifications

- **2.3.4.1** Protocol metadata (`_meta`).
- **2.3.4.2** Progress reporting and progress notifications.
- **2.3.4.3** Request cancellation.
- **2.3.4.4** Pagination and paginated responses.
- **2.3.4.5** Caching and cache-related metadata.
- **2.3.4.6** Resource subscriptions and notification handling.
- **2.3.4.7** Subscription/listening mechanisms (`subscriptions/listen`).
- **2.3.4.8** Capability and tool-change notifications.
- **2.3.4.9** Tasks extension and long-running operations.

## 2.4 MCP Specification, Statelessness and JSON-RPC Communication

**References:** MCP Layers and JSON-RPC, MCP Statelessness and Discovery, MCP Data Layer Walkthrough

- **2.4.1** MCP Statelessness.
    - 2.4.1.1 Stateless communication principles.
    - 2.4.1.2 Self-contained requests and responses.
    - 2.4.1.3 Per-request `_meta` information.
    - 2.4.1.4 Protocol version information.
    - 2.4.1.5 Client capabilities and client identity.
- **2.4.2** MCP Discovery.
    - 2.4.2.1 Server discovery mechanism (`server/discover`).
    - 2.4.2.2 Supported protocol versions (`supportedVersions`).
    - 2.4.2.3 Server capability discovery (`capabilities`).
    - 2.4.2.4 Server identity information (`serverInfo`).
    - 2.4.2.5 Discovery caching (`ttlMs`, `cacheScope`).
    - 2.4.2.6 Unsupported protocol version handling (`UnsupportedProtocolVersionError`).
- **2.4.3** JSON-RPC 2.0 Communication.
    - 2.4.3.1 JSON-RPC request structure.
    - 2.4.3.2 JSON-RPC response structure.
    - 2.4.3.3 Error responses and error codes.
    - 2.4.3.4 Notifications and notification handling.
    - 2.4.3.5 Request identifiers and correlation.
    - 2.4.3.6 MRTR `InputRequiredResult` handling.
- **2.4.4** MCP Protocol Versioning and Evolution.
    - 2.4.4.1 Legacy initialization flow (`initialize`).
    - 2.4.4.2 Session-based communication (`Mcp-Session-Id`).
    - 2.4.4.3 Stateless protocol model (`2026-07-28`).
    - 2.4.4.4 Backward compatibility and migration considerations.
    - 2.4.4.5 Protocol version negotiation and compatibility.
- **2.4.5** End-to-End MCP Protocol Walkthrough.
    - 2.4.5.1 Server discovery (`server/discover`).
    - 2.4.5.2 Capability and tool discovery (`tools/list`).
    - 2.4.5.3 Tool execution (`tools/call`).
    - 2.4.5.4 Subscription/listening (`subscriptions/listen`).
    - 2.4.5.5 Tool-change notifications (`notifications/tools/list_changed`).
    - 2.4.5.6 Complete request, response and notification lifecycle.

## 2.5 MCP SDKs and Development Toolkit

**References:** MCP SDK and Development Toolkit

### 2.5.1 MCP SDK Overview

- **2.5.1.1** What responsibilities does the MCP SDK handle?
- **2.5.1.2** Official MCP SDK landscape.
- **2.5.1.3** High-level vs. low-level SDK APIs.
- **2.5.1.4** SDK capabilities and abstraction layers.
- **2.5.1.5** FDE SDK version pinning and dependency management.

### 2.5.2 MCP SDK v1 (Legacy)

- **2.5.2.1** Python SDK v1: FastMCP.
- **2.5.2.2** Three-layer client stack.
- **2.5.2.3** TypeScript SDK v1.
- **2.5.2.4** Client and server implementation patterns.
- **2.5.2.5** When and why SDK v1 still matters.

### 2.5.3 MCP SDK v2 (Current)

- **2.5.3.1** Python SDK v2: MCPServer and first-class Client.
- **2.5.3.2** Typed dependencies and error handling.
- **2.5.3.3** TypeScript SDK v2: split packages.
- **2.5.3.4** SDK v2 architecture and implementation patterns.
- **2.5.3.5** Migration checklist: SDK v1 to SDK v2.
- **2.5.3.6** Compatibility, testing and migration validation.

### 2.5.4 MCP Inspector

- **2.5.4.1** MCP Inspector overview and architecture.
- **2.5.4.2** Web mode and interactive server inspection.
- **2.5.4.3** CLI mode and command-line testing.
- **2.5.4.4** TUI and additional capabilities.
- **2.5.4.5** Tool, resource and prompt inspection.
- **2.5.4.6** FDE safety practices and secure secret storage.

### 2.5.5 MCP Reference Servers

- **2.5.5.1** Reference server catalog and available implementations.
- **2.5.5.2** Evaluating and vetting reference servers.
- **2.5.5.3** Version pinning and dependency security.
- **2.5.5.4** Local development workflow (`mcp dev` and `mcp install`).
- **2.5.5.5** Build vs. reuse decision framework.
- **2.5.5.6** Customization and extension of reference servers.

## 2.6 MCP Architecture, Transport and Server Deployment

**Reference:** MCP Transports and Deployment

- **2.6.1** MCP Deployment Architectures.
    - 2.6.1.1 Local MCP server architecture.
    - 2.6.1.2 stdio transport and local process communication.
    - 2.6.1.3 Single-client deployment considerations.
    - 2.6.1.4 Remote MCP server architecture.
    - 2.6.1.5 Streamable HTTP transport.
    - 2.6.1.6 Multi-client deployment considerations.
- **2.6.2** MCP Authentication and Authorization.
    - 2.6.2.1 OAuth 2.1 integration.
    - 2.6.2.2 Bearer token authentication.
    - 2.6.2.3 API key authentication.
    - 2.6.2.4 Custom HTTP headers.
    - 2.6.2.5 Token validation and permission enforcement.
- **2.6.3** MCP Server Development.
    - 2.6.3.1 Server architecture and project structure.
    - 2.6.3.2 Defining and exposing tools.
    - 2.6.3.3 Defining and exposing resources.
    - 2.6.3.4 Defining and exposing prompts.
    - 2.6.3.5 Implementing request handling and error management.
- **2.6.4** MCP Server Testing and Deployment.
    - 2.6.4.1 Local server execution.
    - 2.6.4.2 Development and debugging workflow.
    - 2.6.4.3 Environment and configuration management.
    - 2.6.4.4 Packaging and deployment.
    - 2.6.4.5 Production readiness and operational considerations.

## 2.7 MCP Security, Threats and Limitations

**References:** MCP Security and Limitations, Agent Identity and Delegated Authorization

- **2.7.1** MCP Security Fundamentals.
    - 2.7.1.1 MCP security boundaries and trust model.
    - 2.7.1.2 Host, client and server security responsibilities.
    - 2.7.1.3 Trusted and untrusted data boundaries.
- **2.7.2** Prompt Injection Attacks.
    - 2.7.2.1 Untrusted tool descriptions.
    - 2.7.2.2 Malicious resource content.
    - 2.7.2.3 Malicious tool results and agent-loop injection.
    - 2.7.2.4 Input and output validation strategies.
- **2.7.3** Tool Poisoning and Tool Discovery Threats.
    - 2.7.3.1 Misleading or malicious tool descriptions.
    - 2.7.3.2 Rug-pull attacks through tool catalog updates.
    - 2.7.3.3 Tool shadowing across multiple MCP servers.
    - 2.7.3.4 Tool integrity and discovery validation.
- **2.7.4** Confused Deputy Attacks.
    - 2.7.4.1 Confused deputy security problem.
    - 2.7.4.2 Server access using host or tenant credentials.
    - 2.7.4.3 User intent and authorization boundaries.
    - 2.7.4.4 Elicitation vs. authorization.
- **2.7.5** Secure Token and Secret Management.
    - 2.7.5.1 Scoped OAuth 2.1 tokens.
    - 2.7.5.2 Vault-backed and short-lived secrets.
    - 2.7.5.3 Secure token storage and rotation.
    - 2.7.5.4 Avoiding administrative keys in client configuration.
    - 2.7.5.5 Preventing token and secret leakage in logs.
- **2.7.6** Agent Identity and Delegated Authorization.
    - 2.7.6.1 User identity vs. agent identity.
    - 2.7.6.2 On-behalf-of-user (OBO) token exchange.
    - 2.7.6.3 Delegated authorization and permission boundaries.
    - 2.7.6.4 Per-action user consent and approval.
    - 2.7.6.5 Downstream audit correlation and traceability.
    - 2.7.6.6 Enterprise agent identity integration.
    - Related references: Phase 8.14 Â§2.1.4 and Phase 12.2.

## 2.8 MCP Server Testing, Evaluation and Release Quality Gates

**Reference:** MCP Server Design and Release

- **2.8.1** Local and Contract Testing.
    - 2.8.1.1 MCP Inspector-based testing.
    - 2.8.1.2 Schema validation and JSON-RPC checks.
    - 2.8.1.3 Tool conformance testing.
    - 2.8.1.4 Resource conformance testing.
    - 2.8.1.5 Prompt conformance testing.
    - 2.8.1.6 Client-server compatibility testing.
- **2.8.2** Swarm and Multi-Agent Testing.
    - 2.8.2.1 Testing MCP tools in realistic agent swarms.
    - 2.8.2.2 Multi-agent and multi-step workflow testing.
    - 2.8.2.3 Concurrent tool execution testing.
    - 2.8.2.4 Agent coordination and failure recovery.
- **2.8.3** User Acceptance and Experience Testing.
    - 2.8.3.1 Task completion and success-rate evaluation.
    - 2.8.3.2 Failure recovery and error-handling experience.
    - 2.8.3.3 Approval and human-in-the-loop workflows.
    - 2.8.3.4 User experience and interaction-flow testing.
    - 2.8.3.5 Feedback collection and analysis.
- **2.8.4** MCP Evaluation (Evals).
    - 2.8.4.1 Tool-call correctness and selection accuracy.
    - 2.8.4.2 Tool argument validity and schema compliance.
    - 2.8.4.3 Execution latency and cost evaluation.
    - 2.8.4.4 Security, safety and guardrail test cases.
    - 2.8.4.5 Regression evaluation suites.
    - 2.8.4.6 Reliability and failure-rate evaluation.
- **2.8.5** CI/CD Integration and Release Gates.
    - 2.8.5.1 Automated MCP tests and evaluations in CI/CD pipelines.
    - 2.8.5.2 SDK and dependency version pinning.
    - 2.8.5.3 Schema and protocol compatibility checks.
    - 2.8.5.4 Staged rollout and controlled deployment.
    - 2.8.5.5 Release acceptance criteria and quality gates.
    - 2.8.5.6 Rollback strategy and release recovery.

------------------------------------------------------------------------
### UNIT 3: FDE Application

- **3.1 FDE application**
	- 3.1.1 Every tool call is a security boundary; validate arguments, enforce permissions in code, and log every call
	- 3.1.2 Keep MCP servers thin adapters with least-privilege credentials and read/write separation
	- 3.1.3 Prefer existing MCP servers (Slack, GitHub, Jira, databases) before building custom ones; pin versions and vet third-party servers

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.8 Stage 8 Â· AI Agents & Agent Workflows (Week 28)

> **Why:** Required for FDEs building action-taking AI - agents are how AI reaches customer systems; you must know when to use them and how to keep actions safe, auditable and interruptible.
>
> **Can ignore:** heavy agent frameworks for simple chains - earn complexity from the problem.
>
> **Prerequisite:** Phase 8 Â· Stage 7 (Tool Calling & MCP)
>
> **Core technologies (what is covered in this topic):**
> 1. LangGraph
>     - state machines, cycles, conditional routing, durable execution, HITL interrupts
> 2. LangChain / LlamaIndex / Pydantic AI
>     - framework-selection trade-offs
> 3. ReAct / planning / reflection / subagents
>     - agentic patterns and core agent loop
> 4. trajectory evals
>     - evaluating the steps, not just the answer
>
> **Hands-on deliverable:** Build a multi-step agent using the State pattern that searches docs, calls SQL tools through an MCP server, and pauses for approval. Include a trajectory eval that scores each step, not only the final answer.
>
> **Book reference:**
> 1) Chip Huyen, *AI Engineering* - agents, tool use, agent evaluation.
> 2) Jay Alammar & Maarten Grootendorst, *An Illustrated Guide to AI Agents* - tools, MCP, workflows.

------------------------------------------------------------------------
## UNIT 1: Agent Workflows and State Machines

### 3.1 Foundations of Agent Workflows

-   3.1.1 Definition and characteristics of an agent workflow
-   3.1.2 Difference between chains, workflows, and autonomous agents
-   3.1.3 Deterministic workflows versus dynamic agent-driven workflows
-   3.1.4 Workflow orchestration, control flow, and data flow
-   3.1.5 Common agent workflow patterns and application scenarios

### 3.2 State and Execution Models

-   3.2.1 State representation and schema design
-   3.2.2 Shared state, local state, and message-based state
-   3.2.3 State updates, reducers, and merge strategies
-   3.2.4 Checkpointing, persistence, and state recovery
-   3.2.5 State validation, versioning, and migration

### 3.3 Graph-Based Workflows with LangGraph

-   3.3.1 Graph concepts: state graphs, nodes, and edges
-   3.3.2 Defining graph state and typed state schemas
-   3.3.3 Creating nodes and implementing node functions
-   3.3.4 Connecting nodes with edges
-   3.3.5 Entry points, finish points, and graph compilation
-   3.3.6 Sequential and branching graph execution
-   3.3.7 Cycles, loops, and iterative execution
-   3.3.8 Conditional routing and dynamic edge selection
-   3.3.9 Parallel execution and fan-out/fan-in patterns
-   3.3.10 Subgraphs and reusable workflow components
-   3.3.11 Streaming graph execution and intermediate state
-   3.3.12 Runtime configuration and context passing

### 3.4 Durable Execution and Recovery

-   3.4.1 Durable execution principles
-   3.4.2 Checkpointers and checkpoint lifecycle
-   3.4.3 Thread identifiers and conversation continuity
-   3.4.4 Resuming interrupted workflows
-   3.4.5 Fault recovery, retries, and idempotent node design
-   3.4.6 Long-running workflows and background execution
-   3.4.7 Persistence backends and operational considerations

### 3.5 Human-in-the-Loop Workflow Control

-   3.5.1 Human-in-the-loop (HITL) concepts and use cases
-   3.5.2 Interrupting graph execution for human input
-   3.5.3 Approval, rejection, and edit workflows
-   3.5.4 Resuming execution with human-provided decisions
-   3.5.5 Tool-call approval and sensitive-action gating
-   3.5.6 Audit trails and accountability for human decisions

### 3.6 Workflow Reliability, Testing, and Operations

-   3.6.1 Node-level and graph-level testing
-   3.6.2 Mocking models, tools, and external services
-   3.6.3 Testing branches, cycles, and failure paths
-   3.6.4 Timeouts, retries, fallbacks, and error propagation
-   3.6.5 Workflow observability: traces, logs, and state inspection
-   3.6.6 Performance, concurrency, and resource management
-   3.6.7 Security and state-data handling
-   3.6.8 Deploying and operating production agent workflows

------------------------------------------------------------------------

------------------------------------------------------------------------
## UNIT 2: Agent Frameworks and Framework Selection

### 4.1 Overview of Agent Frameworks

-   4.1.1 Purpose and responsibilities of an agent framework
-   4.1.2 Core framework capabilities: models, tools, memory, and
    orchestration
-   4.1.3 Framework abstractions and execution models
-   4.1.4 Declarative versus code-first agent development
-   4.1.5 Framework ecosystem, integrations, and extensibility

### 4.2 LangGraph

-   4.2.1 Architecture and core abstractions
-   4.2.2 State-driven graph orchestration
-   4.2.3 Cyclic workflows, conditional routing, and subgraphs
-   4.2.4 Persistence, checkpointing, and durable execution
-   4.2.5 Human-in-the-loop controls and streaming
-   4.2.6 Strengths, limitations, and suitable use cases

### 4.3 CrewAI

-   4.3.1 Architecture and core concepts
-   4.3.2 Agents, roles, goals, and backstories
-   4.3.3 Tasks, crews, and processes
-   4.3.4 Sequential and hierarchical task execution
-   4.3.5 Tools, memory, delegation, and collaboration
-   4.3.6 Flows, state management, and event-driven execution
-   4.3.7 Strengths, limitations, and suitable use cases

### 4.4 AutoGen

-   4.4.1 Architecture and core concepts
-   4.4.2 Conversable agents and agent-to-agent messaging
-   4.4.3 Group chat and multi-agent conversation patterns
-   4.4.4 Assistant agents, user proxies, and tool execution
-   4.4.5 Termination conditions and human participation
-   4.4.6 AutoGen runtime and distributed agent execution
-   4.4.7 Strengths, limitations, and suitable use cases

### 4.5 LangChain Agents

-   4.5.1 LangChain agent architecture and abstractions
-   4.5.2 Models, prompts, tools, and tool binding
-   4.5.3 Agent construction and execution
-   4.5.4 Tool-calling agents and structured outputs
-   4.5.5 Agent middleware, callbacks, and runtime controls
-   4.5.6 Relationship between LangChain agents and LangGraph
-   4.5.7 Strengths, limitations, and suitable use cases

### 4.6 Pydantic AI

-   4.6.1 Architecture and design principles
-   4.6.2 Typed agents and dependency injection
-   4.6.3 System prompts, instructions, and model configuration
-   4.6.4 Tools, toolsets, and tool execution
-   4.6.5 Pydantic validation and structured output
-   4.6.6 Usage limits, retries, and output validation
-   4.6.7 Graph-based orchestration and multi-agent patterns
-   4.6.8 Strengths, limitations, and suitable use cases

### 4.7 Comparative Framework Analysis

-   4.7.1 LangGraph versus CrewAI
-   4.7.2 LangGraph versus AutoGen
-   4.7.3 LangChain Agents versus LangGraph
-   4.7.4 Pydantic AI versus LangChain Agents
-   4.7.5 Comparison of state, memory, and orchestration models
-   4.7.6 Comparison of multi-agent collaboration capabilities
-   4.7.7 Comparison of persistence, observability, and deployment
-   4.7.8 Ecosystem maturity, community, and maintenance considerations

### 4.8 Framework Selection and Architecture Decisions

-   4.8.1 Mapping business requirements to framework capabilities
-   4.8.2 Selecting frameworks by workflow complexity and control needs
-   4.8.3 Single-agent versus multi-agent framework considerations
-   4.8.4 Type safety, developer experience, and testability
-   4.8.5 Latency, scalability, reliability, and cost trade-offs
-   4.8.6 Vendor lock-in, portability, and interoperability
-   4.8.7 Build-versus-adopt decisions and custom orchestration
-   4.8.8 Hybrid architectures and combining frameworks
-   4.8.9 Framework evaluation through proof of concept and benchmarks
-   4.8.10 Framework versioning, compatibility, and upgrade strategy

------------------------------------------------------------------------

------------------------------------------------------------------------
## UNIT 3: Agent Core Loop, Reasoning Patterns, and Evaluation

### 5.1 Agentic Systems and the Core Agent Loop

-   5.1.1 Definition and characteristics of agentic systems
-   5.1.2 Core loop: perceive â†’ reason/decide â†’ act â†’ observe â†’ repeat
-   5.1.3 Input perception, context construction, and task
    interpretation
-   5.1.4 Reasoning, decision-making, and action selection
-   5.1.5 Tool invocation and action execution
-   5.1.6 Observation processing and state updates
-   5.1.7 Feedback loops and iterative task completion
-   5.1.8 Agent loop implementation and orchestration

### 5.2 Agent Planning and Reasoning Patterns

-   5.2.1 ReAct: reasoning and acting
-   5.2.2 Plan-and-execute architecture
-   5.2.3 Plan-and-replan and adaptive planning
-   5.2.4 Reflection and self-critique patterns
-   5.2.5 Self-refinement and iterative improvement
-   5.2.6 Tool-use and routing patterns
-   5.2.7 Retrieval-augmented agent patterns
-   5.2.8 Delegation and subagent orchestration
-   5.2.9 Hierarchical planning and task decomposition
-   5.2.10 Parallel agent execution and result aggregation
-   5.2.11 Memory-assisted reasoning and learning from feedback

### 5.3 Agent Memory and Context Management

-   5.3.1 Working memory and conversation context
-   5.3.2 Short-term and long-term memory
-   5.3.3 Episodic, semantic, and procedural memory
-   5.3.4 Memory retrieval, update, and consolidation
-   5.3.5 Context-window management and summarization
-   5.3.6 Relevance filtering and context prioritization
-   5.3.7 Memory privacy, retention, and access control

### 5.4 Tool Execution and Action Management

-   5.4.1 Tool selection and action planning
-   5.4.2 Tool schemas and argument generation
-   5.4.3 Tool-call validation and result interpretation
-   5.4.4 Sequential and parallel tool calls
-   5.4.5 Tool errors, retries, and fallback strategies
-   5.4.6 Idempotency and side-effect management
-   5.4.7 Tool permissions and least-privilege execution
-   5.4.8 Untrusted tool outputs and prompt-injection risks

### 5.5 Stopping Conditions and Execution Governance

-   5.5.1 Final-answer and task-completion conditions
-   5.5.2 Maximum-step and iteration limits
-   5.5.3 Timeouts and deadline-based termination
-   5.5.4 Token, compute, and cost-budget limits
-   5.5.5 Approval gates and human authorization
-   5.5.6 Unrecoverable errors and safe termination
-   5.5.7 Repeated-action and infinite-loop detection
-   5.5.8 Partial completion, handoff, and escalation
-   5.5.9 Cancellation, interruption, and graceful shutdown

### 5.6 Agent Reliability, Safety, and Guardrails

-   5.6.1 Input and output validation
-   5.6.2 Policy constraints and safety checks
-   5.6.3 Goal alignment and scope enforcement
-   5.6.4 Tool authorization and action-risk classification
-   5.6.5 Prompt injection and indirect instruction attacks
-   5.6.6 Sensitive-data protection and data minimization
-   5.6.7 Human oversight for high-impact actions
-   5.6.8 Failure containment and recovery strategies

### 5.7 Trajectory Evaluation and Agent Observability

-   5.7.1 Definition and structure of an agent trajectory
-   5.7.2 Evaluating execution steps, not only the final answer
-   5.7.3 Goal completion and task-success metrics
-   5.7.4 Reasoning and decision-quality evaluation
-   5.7.5 Tool-selection and tool-call accuracy
-   5.7.6 Tool-argument correctness and execution success
-   5.7.7 Observation quality and state-transition correctness
-   5.7.8 Step count, latency, token usage, and execution cost
-   5.7.9 Error, retry, and recovery analysis
-   5.7.10 Safety, policy-compliance, and approval metrics
-   5.7.11 Trace-based debugging and trajectory visualization
-   5.7.12 Human evaluation and expert review

### 5.8 Agent Evaluation Methods and Optimization

-   5.8.1 Offline evaluation and benchmark datasets
-   5.8.2 Online evaluation and production monitoring
-   5.8.3 Golden tasks, test cases, and regression suites
-   5.8.4 LLM-as-a-judge and rubric-based evaluation
-   5.8.5 Deterministic checks and programmatic graders
-   5.8.6 Simulation, replay, and adversarial testing
-   5.8.7 Ablation studies and prompt or tool comparisons
-   5.8.8 Quality-cost-latency trade-off analysis
-   5.8.9 Continuous evaluation and release gates

------------------------------------------------------------------------

------------------------------------------------------------------------
## UNIT 4: Agentic AI Protocol Landscape and Interoperability

### 6.1 Agentic AI Protocols: Landscape and Layering

-   6.1.1 Purpose of protocols in agentic AI systems
-   6.1.2 Protocols versus APIs, SDKs, and framework abstractions
-   6.1.3 Protocol layers and communication boundaries
-   6.1.4 Tool and data layer: MCP, function calling, and UTCP
-   6.1.5 Agent-to-agent layer: A2A, ACP, and ANP
-   6.1.6 Agent-to-UI layer: AG-UI and A2UI
-   6.1.7 Payment and commerce layer: AP2 and agentic commerce protocols
-   6.1.8 Protocol composition and end-to-end agent interactions
-   6.1.9 Choosing protocols by boundary, capability, and trust model
-   6.1.10 Protocol maturity, adoption, governance, and version pinning

### 6.2 Model Context Protocol (MCP) and Tool-Integration Alternatives

-   6.2.1 MCP architecture, participants, and lifecycle
-   6.2.2 MCP hosts, clients, and servers
-   6.2.3 Tools, resources, and prompts
-   6.2.4 Discovery, capability negotiation, and invocation
-   6.2.5 Transports, sessions, and message exchange
-   6.2.6 Authentication, authorization, and trust boundaries
-   6.2.7 MCP security, consent, and tool-output handling
-   6.2.8 Function calling and native tool interfaces
-   6.2.9 Universal Tool Calling Protocol (UTCP)
-   6.2.10 MCP versus function calling versus UTCP
-   6.2.11 Selecting a tool-integration approach

### 6.3 Agent2Agent Protocol (A2A)

-   6.3.1 A2A goals, architecture, and design principles
-   6.3.2 Agent discovery and Agent Cards
-   6.3.3 Agent capabilities, skills, and endpoint descriptions
-   6.3.4 Tasks, messages, artifacts, and task states
-   6.3.5 Synchronous and asynchronous task interactions
-   6.3.6 Streaming updates and long-running task management
-   6.3.7 Multi-turn collaboration and task lifecycle
-   6.3.8 Authentication, authorization, and identity propagation
-   6.3.9 A2A trust boundaries and cross-agent authentication
-   6.3.10 Security, delegation, and data-sharing controls
-   6.3.11 A2A integration patterns and implementation considerations

### 6.4 Agent Communication Protocol (ACP)

-   6.4.1 ACP purpose, scope, and architectural model
-   6.4.2 Agent registration and discovery
-   6.4.3 Message structure and communication patterns
-   6.4.4 Synchronous and asynchronous interactions
-   6.4.5 Task delegation and response handling
-   6.4.6 Identity, authentication, and authorization
-   6.4.7 ACP implementation and interoperability considerations
-   6.4.8 ACP versus A2A: scope and design differences
-   6.4.9 ACP naming disambiguation and project/version identification

### 6.5 Agent Network Protocol (ANP)

-   6.5.1 ANP objectives and network architecture
-   6.5.2 Agent identity and decentralized discovery
-   6.5.3 Agent descriptions and capability representation
-   6.5.4 Secure agent-to-agent communication
-   6.5.5 Trust, identity verification, and authorization
-   6.5.6 Interoperability and decentralized coordination
-   6.5.7 ANP compared with A2A and ACP

### 6.6 Agent-to-User-Interface Protocols

-   6.6.1 Agent-to-UI communication requirements
-   6.6.2 AG-UI architecture and event-driven interaction
-   6.6.3 AG-UI event types and lifecycle
-   6.6.4 Streaming agent state and tool activity to interfaces
-   6.6.5 Human input, approvals, and interaction control
-   6.6.6 A2UI concepts and declarative UI representation
-   6.6.7 Rendering agent-generated UI safely
-   6.6.8 AG-UI versus A2UI: responsibilities and use cases
-   6.6.9 UI security, validation, and user-consent boundaries

### 6.7 Agentic Payments and Commerce Protocols

-   6.7.1 Agentic commerce architecture and payment lifecycle
-   6.7.2 Agent Payments Protocol (AP2): goals and core concepts
-   6.7.3 User intent, mandates, and authorization
-   6.7.4 Payment credentials, delegation, and transaction approval
-   6.7.5 Merchant, payment, and agent interactions
-   6.7.6 Transaction integrity, auditability, and dispute handling
-   6.7.7 Fraud prevention, risk controls, and compliance considerations
-   6.7.8 Secure agent-initiated purchasing workflows
-   6.7.9 Human confirmation and spending-limit enforcement

### 6.8 Protocol Security, Trust, and Governance

-   6.8.1 Trust models across tool, agent, and UI boundaries
-   6.8.2 Agent identity, authentication, and authorization
-   6.8.3 Cross-agent authentication and credential delegation
-   6.8.4 Capability-based access control and least privilege
-   6.8.5 Data confidentiality, integrity, and provenance
-   6.8.6 Prompt injection and malicious protocol payloads
-   6.8.7 Replay protection, request signing, and session security
-   6.8.8 Consent, human approval, and revocation
-   6.8.9 Audit logging, traceability, and accountability
-   6.8.10 Version compatibility, schema evolution, and deprecation

### 6.9 Protocol Comparison and Architecture Selection

-   6.9.1 MCP versus function calling versus UTCP
-   6.9.2 A2A versus ACP versus ANP
-   6.9.3 AG-UI versus A2UI
-   6.9.4 AP2 and payment-specific protocol requirements
-   6.9.5 Selecting protocols by communication boundary
-   6.9.6 Selecting protocols by trust and security requirements
-   6.9.7 Interoperability, extensibility, and ecosystem considerations
-   6.9.8 Protocol version pinning and compatibility strategy
-   6.9.9 Reference architectures for multi-protocol agent systems

### 6.10 Practical Protocol Integration and Deployment

-   6.10.1 Building an MCP-enabled tool integration
-   6.10.2 Connecting agents through A2A-style task exchange
-   6.10.3 Integrating agent workflows with UI event streams
-   6.10.4 Designing secure cross-agent authentication
-   6.10.5 Combining MCP, A2A, and UI protocols in one solution
-   6.10.6 Protocol gateways, adapters, and interoperability layers
-   6.10.7 Testing protocol conformance and failure scenarios
-   6.10.8 Monitoring protocol traffic, latency, and errors
-   6.10.9 Deploying, versioning, and maintaining protocol integrations

------------------------------------------------------------------------
## UNIT 5: FDE Application

- **5.1 FDE application**
	- 5.1.1 Earn complexity: fixed workflow until an agent is justified; use the simplest pattern that works
	- 5.1.2 Every tool call is a security boundary; approval, audit, rollback, and step/cost budgets
	- 5.1.3 Evaluate trajectories and tool-call correctness, not just final answers; gate releases on evals

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.9 Stage 9 Â· AI Architecture (Week 29)

> **Why:** Required for senior/lead FDEs - architecture choices are challenged in security reviews and renewals, and ADRs are how you defend them; depth needed is the ability to compare alternatives and justify the chosen route.
>
> **Can ignore:** nothing outright in the decision framework - deep-dive only the alternatives actually in play for the engagement.
>
> **Prerequisite:** Phase 7 Â· Stage 4; Phase 8 Â· Stages 4â€“7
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

------------------------------------------------------------------------
### UNIT 1: Architecture Choices & Trade-offs

- **1.1 RAG vs. Fine-Tuning vs. Long-Context matrix**
	- 1.1.1 Decision axes: freshness, data volume, style/format, latency, cost
- **1.2 Multi-agent supervisor/swarm topologies and orchestration**
	- 1.2.1 Supervisor routes to specialists; peer swarm handoffs; choose by coordination overhead
	- 1.2.2 Orchestration styles: centralized, decentralized, hierarchical, federated (architecture choice)
- **1.3 GraphRAG & knowledge graphs** â€” [KnowledgeGraph](../Phase8/KnowledgeGraph.md)
	- 1.3.1 Entities/nodes, typed relationships/edges, entity resolution
	- 1.3.2 Graph construction, traversal, semantic/multi-hop retrieval
	- 1.3.3 GraphRAG vs vector-RAG trade-offs
- **1.4 Memory hierarchies**
	- 1.4.1 In-context â†’ short-term â†’ long-term/episodic â†’ external knowledge
- **1.5 Capability escalation ladder**
	- 1.5.1 Prompt engineering â†’ RAG â†’ fine-tuning â†’ distillation
- **1.6 Model routing and cascading**
	- 1.6.1 Small-to-frontier routing, fallbacks, cost caps
- **1.7 Trade-off analysis**
	- 1.7.1 Latency, cost per resolution, data residency, accuracy, operability
- **1.8 Build vs. buy**
	- 1.8.1 AI gateway, vector store, eval platform, observability

------------------------------------------------------------------------
### UNIT 2: Grounding, Routing & Decision Patterns

- **2.1 Grounding and hallucination control** â€” [RAG](../Phase8/RAG.md)
	- 2.1.1 Hallucination causes and grounding techniques
	- 2.1.2 Faithfulness/groundedness metrics; release gates
- **2.2 Knowing when RAG hits a ceiling**
	- 2.2.1 Symptoms and escalation trigger
- **2.3 Hybrid pattern**
	- 2.3.1 Fine-tune for style/format, RAG for fresh facts
- **2.4 Intent routing: RAG vs. MCP vs. workflow** â€” [Intent Routing](../Phase8/Intent%20Routing.md)
	- 2.4.1 Knowledge questions â†’ RAG; actions/live data â†’ MCP tools; deterministic/high-volume â†’ workflow
	- 2.4.2 Cheap router + confidence thresholds + clarify/handoff fallback
	- 2.4.3 Record routing decision/rationale in ADR; keep configurable per client
- **2.5 Intent Resolver pattern (worked example)**
	- 2.5.1 Embedding/rule routing, typed entity extraction, confidence calibration, safe fallback
- **2.6 Specialty/domain reasoning engine pattern**
	- 2.6.1 Deterministic rules first; LLM only for unresolved cases; confidence gates/fail-safe

------------------------------------------------------------------------
### UNIT 3: FDE Application

- **3.1 FDE application**
	- 3.1.1 ADRs with alternatives/rationale; baseline RAG/long-context before customization
	- 3.1.2 Lead architecture across RAG, MCP connectors, orchestration

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.10 Stage 10 Â· Model Customization (Week 30)

> **Why:** Conditionally required for FDEs - you may not fine-tune on every engagement, but you must know when RAG has plateaued and be able to justify or reject customization.
>
> **Can ignore:** actually training adapters until a project justifies it - the concepts and the eval gate are what matter.
>
> **Prerequisite:** Phase 1 Â· Stage 2; Phase 8 Â· Stages 4â€“5, 8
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

------------------------------------------------------------------------
### UNIT 1: Customization Methods

- **1.1 Model training lifecycle fundamentals** â€” [Fine-Tuning and Model Customization](../Phase8/Fine-Tuning%20and%20Model%20Customization.md)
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

------------------------------------------------------------------------
### UNIT 2: Data, Evaluation & Serving

- **2.1 Synthetic dataset curation**
	- 2.1.1 Deduplication, contamination checks, train/val/test hygiene
- **2.2 Evaluation of fine-tuned models**
	- 2.2.1 Benchmark against base on golden eval set; watch catastrophic forgetting
- **2.3 Quantization and serving**
	- 2.3.1 4-bit/8-bit serving, vLLM inference, GPU sizing
	- 2.3.2 When self-hosting pays off

------------------------------------------------------------------------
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
| 2 | *An Illustrated Guide to AI Agents* | Jay Alammar, Maarten Grootendorst | 2026 | O'Reilly Media | 2026 agentic patterns, reasoning LLMs, memory, Model Context Protocol (MCP), test-time compute, planning, reflection, multi-agent systems, coding agents (visual + code). Limitation: assumes basic LLM familiarity. | [O'Reilly](https://www.oreilly.com/library/view/an-illustrated-guide/9798341662681/) Â· [O'Reilly Radar](https://www.oreilly.com/radar/beyond-the-book-an-illustrated-guide-to-ai-agents/) |
| 3 | *Build a Large Language Model (From Scratch)* | Sebastian Raschka | 2024 | Manning | Transformer internals, attention, tokenization, pretraining, fine-tuning and alignment in PyTorch; coding a GPT-style model step by step. Limitation: model architecture/training, not cloud deployment/RAG/multi-agent. | [Google Books/knowledge panel](https://www.google.com/search?q=Build+a+Large+Language+Model+From+Scratch+Sebastian+Raschka) |
| 4 | *Artificial Intelligence: A Modern Approach* (4th Edition) | Stuart J. Russell, Peter Norvig | 2020 / 4e | Pearson | Academic breadth: search, logic, probabilistic reasoning, planning, robotics, machine learning and NLP; standard comprehensive textbook for full-field CS fundamentals. Limitation: no post-2020 generative-AI workflows, RAG or modern agent frameworks. | [Google Books/knowledge panel](https://www.google.com/search?q=Artificial+Intelligence+A+Modern+Approach+4th+edition) |
| 5 | *Speech and Language Processing* (3rd Edition Draft, continuously updated) | Daniel Jurafsky, James H. Martin | 3e draft (updates through 2026) | Freely available online (Stanford authors) | Linguistic and algorithmic NLP foundations, transformers and LLMs; rigorous NLP/LLM theory. Limitation: academic style with heavier math and fewer production/cloud patterns. | [Online draft](https://web.stanford.edu/~jurafsky/slp3/) |

### Supporting references already integrated into the syllabus

|  Sr | Name                                                                      | Author(s) / source           | URL                                                                                              |
| --: | ------------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------ |
|   6 | The Agentic AI Handbook: Concepts, Design Patterns, and Future Directions | Kaushik Bar                  | [SSRN paper page](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5980914)                   |
|   7 | What are agentic workflows?                                               | Anna Gutowska, Cole Stryker  | https://www.ibm.com/think/topics/agentic-workflows                                               |
|   8 | Agentic AI concept map (Instagram)                                        | aifolksorg                   | https://www.instagram.com/p/DanfURUvmS6/                                                         |
|   9 | AI Agents â€” article series (Medium list)                                  | 0s & 1s â€” All About Software | https://medium.com/@0s.and.1s/list/agentic-ai-669a20b6e38b                                       |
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
| 4 | Beginner | Complete intuition: tokens â†’ embeddings â†’ attention â†’ sampling | [How LLMs Actually Work? \| Tokens, Attention & Transformers \| FDE Full Course #2](https://www.youtube.com/watch?v=vZRE_jhA3Qc) | Coder Army |
| 5 | Beginner | 13-minute simple explanation of the transformer stack | [Large Language Models Explained Simply (In 13 Minutes)](https://www.youtube.com/watch?v=UgvrrHc5BRY) | The Gradient Descent |
| 6 | Intermediate | The current model landscape: GPT, Claude, Gemini, Llama, Qwen and more | [Every Large Language Model Explained in 17 Minutes!](https://www.youtube.com/watch?v=9UpLmjlDgPg) | Codist |
| 7 | Hands-on | Build GPT from scratch in code | [Let's build GPT: from scratch, in code, spelled out.](https://www.youtube.com/watch?v=kCc8FmEb1nY) | Andrej Karpathy |
| 8 | Hands-on | Long-form Python course building an LLM from scratch | [Create a Large Language Model from Scratch with Python â€“ Tutorial](https://www.youtube.com/watch?v=UU1WVnMk4E8) | freeCodeCamp.org |
| 9 | Hands-on | Coding attention mechanisms chapter by chapter | [Build an LLM from Scratch 3: Coding attention mechanisms](https://www.youtube.com/watch?v=-Ll8DtpNtvk) | Sebastian Raschka |
| 10 | Hands-on | Full transformer implementation in PyTorch, training and inference | [Coding a Transformer from scratch on PyTorch, with full explanation, training and inference.](https://www.youtube.com/watch?v=ISNdQcPhsts) | Umar Jamil |
| 11 | Fine-tuning | SFT â†’ RLHF â†’ DPO concepts with a worked DPO example | [Fine-tuning LLMs on Human Feedback (RLHF + DPO)](https://www.youtube.com/watch?v=bbVoDXoPrPM) | Shaw Talebi |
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
| 4 | Hands-on | Ingestion â†’ vector DB pipeline | [Build RAG Pipeline From Scratch - Data Ingestion to Vector DB Pipeline - Part 1](https://www.youtube.com/watch?v=MykcjWPJ6T4) | Krish Naik |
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


> Agentic, agent-orchestration and asset-promotion references for Stages 8.10â€“8.15 live in [Phase 8C References](Phase8c%20%28Hands%20On%20Practical%29.md#references).
