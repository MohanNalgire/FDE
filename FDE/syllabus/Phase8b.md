# Phase 8B: LLM Apps, RAG, Agents & Production

> [← Phase 8A](Phase8a.md) | [↑ FDE Index](../../README.md) | [Phase 9 →](Phase9.md)

- Part B of [Phase 8: AI Engineering](Phase8.md) (coverage map).
- Stages 8.5–8.15: LLM APIs, RAG/vector search, tool calling/MCP, architecture, customization, agentic systems, AI SDLC, connectors, multimodal, and production RAG capstone.

## 8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)

> **Why:** Required for almost every FDE engagement - reliable, provider-agnostic LLM calls with validated structured output are the basic unit of AI feature work.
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
> **Hands-on deliverable:** Build a provider-agnostic LLM adapter that classifies tickets and returns guaranteed Pydantic JSON objects.
>
> **Book reference:** Chip Huyen, *AI Engineering* - prompt engineering, model selection, sampling, structured outputs, defensive prompting.

### UNIT 1: LM/LLM Fundamentals & Model Behavior

- **1.1 Language model** — [Language model](../Phase8/Language Model.md)
- **1.2 Large language model** — [LLM](../Phase8/LLM.md)
	- 1.2.1 Video walkthroughs: [LLM video references](#llm-video-references)
- **1.3 Conversational AI and chatbots** — [AI Chatbots](../Phase8/AI Chatbots.md)
- **1.4 Working of LLM** — [LLM](../Phase8/LLM.md)
- **1.5 LLM architecture** — [LLM](../Phase8/LLM.md)
- **1.6 Tokenization** — [Tokenization, Context Windows and Parameters](../Phase8/Tokenization, Context Windows and Parameters.md)
- **1.7 Context windows** — [Tokenization, Context Windows and Parameters](../Phase8/Tokenization, Context Windows and Parameters.md)
- **1.8 Temperature / sampling parameters** — [Tokenization, Context Windows and Parameters](../Phase8/Tokenization, Context Windows and Parameters.md)

### UNIT 2: Prompting, Structured Outputs & LLM APIs

- **2.1 System prompts** — [Prompt Engineering and Structured Outputs](../Phase8/Prompt Engineering and Structured Outputs.md)
- **2.2 Prompt engineering** — [Prompt Engineering and Structured Outputs](../Phase8/Prompt Engineering and Structured Outputs.md)
- **2.3 Structured output reliability (JSON/schema/Pydantic/Instructor)** — [Prompt Engineering and Structured Outputs](../Phase8/Prompt Engineering and Structured Outputs.md)
- **2.4 Streaming (SSE, incremental parsing)** — [Prompt Engineering and Structured Outputs](../Phase8/Prompt Engineering and Structured Outputs.md)
- **2.5 Generative UI** — [Generative UI](../Phase8/Generative UI.md)
- **2.6 Operational concerns** — [Prompt Engineering and Structured Outputs](../Phase8/Prompt Engineering and Structured Outputs.md)
- **2.7 Strategy pattern for multi-LLM routing** — [Foundation Model Selection and Multi-LLM Routing](../Phase8/Foundation Model Selection and Multi-LLM Routing.md)
- **2.8 Foundation model selection** — [Foundation Model Selection and Multi-LLM Routing](../Phase8/Foundation Model Selection and Multi-LLM Routing.md)

### UNIT 3: Knowledge Augmentation & RAG Concepts

- **3.1 [Knowledge Augmentation in Agentic AI system](../Phase8/Knowledge Augmentation in Agentic AI system.md)
	- 3.1.1 Ref: https://dev.to/leolanese/rag-cag-kag-and-jev-from-rag-to-agentic-ai-systems-49bh
- **3.2 [RAG](../Phase8/RAG.md)
	- 3.2.1 [What is RAG](../Phase8/What is RAG.md), 
		- [Why RAG](../Phase8/Why RAG.md), 
		- [Benefits of RAG](../Phase8/Benefits of RAG.md), 
		- [Limitations of RAG](../Phase8/Limitations of RAG.md), 
		- [Applications of RAG](../Phase8/Applications of RAG.md)
	- 3.2.2 [Building RAG Systems](../Phase8/Building RAG Systems.md)
	- 3.2.3 [RAG Paradigms](../Phase8/RAG Paradigms.md)
		- Naive, 
		- Advanced, 
		- Modular
	- 3.2.4 [Types of RAG](../Phase8/Types of RAG.md)
	- 3.2.5 [RAG Pipeline and Optimization](../Phase8/RAG Pipeline and Optimization.md)
		- [Chunking strategies](../Phase8/RAG Chunking Strategies.md)
		- [Query rewriting](../Phase8/RAG Query Rewriting.md)
		- [Reranking](../Phase8/RAG Reranking.md)
		- [Hybrid search RAG](../Phase8/Hybrid Search RAG.md)
		- [RAG indexing](../Phase8/RAG Indexing.md)
		- [RAG evaluation](../Phase8/RAG Evaluation.md)
		- [RAG guardrails and grounding](../Phase8/RAG Guardrails.md)
	- 3.2.6 RAG comparisons and use cases — [RAG Comparisons](../Phase8/RAG Comparisons.md)
		- RAG vs fine-tuning / long-context LLMs / prompt engineering
		- RAG vs CAG / KAG / MCP
		- GraphRAG vs Vector RAG
		- RAG for structured data / customer support / business / medical data
	- 3.2.7 Refs: https://www.meilisearch.com/blog/tag/ai
	- 3.2.8 Video walkthroughs: [RAG video references](#rag-video-references)
- **3.3 CAG (Cache-Augmented Generation)** — [RAG Comparisons](../Phase8/RAG Comparisons.md)
- **3.4 KAG (Knowledge-Augmented Generation)** — [RAG Comparisons](../Phase8/RAG Comparisons.md)
- **3.5 FDE application**
	- 3.5.1 Model-agnostic adapters from day one; configurable routing
	- 3.5.2 Validate the same Pydantic schema across OpenAI, Gemini, and Anthropic

## 8.6 Stage 6 · Building RAG Systems & Vector Search (Week 26)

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
> 6. recall@k, MRR, nDCG
>     - labeled retrieval evaluation
>
> **Hands-on deliverable:** Add a vector repository adapter in pgvector to run hybrid dense + keyword search with citations.
>
> **Book reference:** Chip Huyen, *AI Engineering* - RAG architecture, retrieval algorithms, chunking, reranking; Jurafsky & Martin, *SLP3* - embeddings, vector semantics, information retrieval.

### UNIT 1: Embeddings, Chunking & Search Foundations

- **1.1 Vectors and embeddings fundamentals** — [Vector Embeddings and Search](../Phase8/Vector Embeddings and Search.md)
	- 1.1.1 Vector: text mapped to numeric point in semantic space
	- 1.1.2 Embeddings: semantic similarity ≈ geometric proximity
	- 1.1.3 Dense vs sparse; dimensionality/model choice
	- 1.1.4 Similarity measures (cosine default, dot product, Euclidean; normalization)
- **1.2 Dense embeddings**
	- 1.2.1 Embedding model selection and domain evaluation
- **1.3 Semantic chunking**
	- 1.3.1 500–1000 tokens with 10–20% overlap (unstructured)
	- 1.3.2 Structure-aware chunking (contracts, tables, code)
- **1.4 Full-text search and inverted indexes**
	- 1.4.1 Inverted index (term → postings list)
	- 1.4.2 Query forms (phrase, wildcard, prefix, fielded, boolean)
	- 1.4.3 Fuzzy search (Levenshtein, n-gram, typo tolerance)
	- 1.4.4 When lexical/fuzzy beats dense retrieval
- **1.5 Stemming and text normalization**
	- 1.5.1 Case folding, Unicode normalization, stop words, stemming, lemmatization
	- 1.5.2 Recall/precision trade-off; analyzers per language/corpus
	- 1.5.3 Distinct from LLM sub-word tokenization (8.5.6)

### UNIT 2: Retrieval, Indexing & Reranking

- **2.1 BM25 keyword search**
	- 2.1.1 Lexical term-frequency/IDF matching for exact/rare terms
- **2.2 Cosine similarity**
	- 2.2.1 Default similarity measure for dense retrieval
- **2.3 HNSW indexing**
	- 2.3.1 Index parameters and recall/latency trade-off
- **2.4 Reranking**
	- 2.4.1 Cross-encoder: retrieve ~50, rerank to top 5
- **2.5 Hybrid retrieval**
	- 2.5.1 Dense + keyword search fused with Reciprocal Rank Fusion
- **2.6 Metadata filtering and access control**
	- 2.6.1 Per-tenant/per-department filters enforced at query time
- **2.7 Retrieval evaluation**
	- 2.7.1 recall@k, MRR, nDCG on labeled query set

### UNIT 3: Vector Stores & FDE Use

- **3.1 Vector store selection**
	- 3.1.1 pgvector default (~<5M vectors, PostgreSQL already exists)
	- 3.1.2 Qdrant (latency-critical, metadata-heavy filtering)
	- 3.1.3 Pinecone (managed, zero-ops, namespace/tenant isolation)
	- 3.1.4 FAISS / Chroma / Weaviate (library-first / embedded / schema'd hybrid)
	- 3.1.5 Managed vs self-hosted by residency, budget, ops ownership
- **3.2 FDE application**
	- 3.2.1 Hybrid search + reranking = highest-return improvements
	- 3.2.2 Citations back to source chunks are required
	- 3.2.3 Choose vector store by residency/budget/ops, not novelty

## 8.7 Stage 7 · Tool Calling, MCP & Agent Workflows (Weeks 27–28)

> **Why:** Required for FDEs building action-taking AI - agents are how AI reaches customer systems; you must know when to use them and how to keep actions safe, auditable and interruptible.
>
> **Can ignore:** heavy agent frameworks for simple chains - earn complexity from the problem.
>
> **Prerequisite:** Phase 3 · Stage 3; Phase 8 · Stages 5, 6
>
> **Core technologies (what is covered in this topic):**
> 1. MCP Python SDK / FastMCP
>     - MCP servers, tools/resources/prompts, transports
> 2. JSON-RPC
>     - MCP protocol messaging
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

- **1.1 Tool calling (function calling) fundamentals** — [Tool Calling and MCP](../Phase8/Tool Calling and MCP.md)
	- 1.1.1 Tool schemas, typed arguments, model-chosen calls, tool results in loop
	- 1.1.2 Parallel calls, error results, retry handling
- **1.2 Tool design and safety**
	- 1.2.1 Clear names/descriptions, bounded inputs, idempotent operations
	- 1.2.2 Least privilege, approval gates for writes, audit logging, sandboxing

### UNIT 2: MCP Protocol

- **2.1 About MCP**
	- 2.1.1 N×M integration problem; one protocol between hosts and servers
	- 2.1.2 Standardized discovery of tools, resources and prompts
- **2.2 MCP concepts: host, client, server**
	- 2.2.1 Host, client (one per server), server primitives
- **2.3 MCP layers and primitives**
	- 2.3.1 Data layer (JSON-RPC 2.0) over transport (stdio, streamable HTTP)
	- 2.3.2 Primitives: tools/resources/prompts (server); sampling/roots/elicitation (client)
- **2.4 MCP specification and JSON-RPC**
	- 2.4.1 Initialize handshake, capability negotiation, lifecycle
	- 2.4.2 Requests, responses, notifications; versioning
- **2.5 MCP SDK and development toolkit**
	- 2.5.1 Python SDK / FastMCP and TypeScript SDK
	- 2.5.2 MCP Inspector and reference servers
- **2.6 MCP architecture and servers**
	- 2.6.1 Local (stdio) vs remote (HTTP); auth and deployment
	- 2.6.2 Writing, testing, shipping a first MCP server
- **2.7 MCP security and limitations** - [MCP Security and Limitations](../Phase8/MCP Security and Limitations.md)
	- 2.7.1 Prompt injection, tool poisoning, confused deputy, token handling
- **2.8 MCP server testing and release quality gates**
	- 2.8.1 Local/contract testing (MCP Inspector, schema/JSON-RPC checks, tool/resource/prompt conformance)
	- 2.8.2 Swarm/multi-agent testing (exercise MCP tools in realistic agent swarms and multi-step workflows)
	- 2.8.3 User testing (task success, failure recovery, approval/UX flows, feedback capture)
	- 2.8.4 Evals (tool-call correctness, argument validity, latency/cost, safety/guardrail cases, regression suites)
	- 2.8.5 CI/CD integration (automated MCP tests/evals in pipeline, version pinning, staged rollout, rollback gates)

### UNIT 3: Agent Workflows, Frameworks & Core Loop

- **3.1 Agent workflows and state machines (LangGraph)**
	- 3.1.1 Nodes/edges, cycles, conditional routing, durable execution, HITL interrupts
- **3.2 Agent frameworks**
	- 3.2.1 LangGraph vs CrewAI vs AutoGen vs LangChain Agents vs Pydantic AI
	- 3.2.2 Framework-selection trade-offs
- **3.3 Agentic patterns and core agent loop**
	- 3.3.1 Core loop: perceive → reason/decide → act (tool call) → observe → repeat
	- 3.3.2 ReAct, plan-and-execute, reflection/self-critique, subagents
	- 3.3.3 Stopping conditions: final answer, max steps/timeout/cost budget, approval gate, unrecoverable error
- **3.4 Trajectory evaluation**
	- 3.4.1 Evaluate steps, not just answer; tool-call accuracy and cost

### UNIT 4: Agentic AI Protocol Landscape & FDE Application

- **4.1 Agentic AI protocols and MCP alternatives** — [MCP Alternatives and Protocol Landscape](../Phase8/MCP Alternatives and Protocol Landscape.md)
	- 4.1.1 Layers: tool/data (MCP, function calling, UTCP), agent↔agent (A2A/ACP/ANP), agent↔UI (AG-UI/A2UI), payments (AP2/commerce)
	- 4.1.2 Choose by boundary/trust model; ACP naming disambiguation; pin versions
- **4.2 FDE application**
	- 4.2.1 Every tool call is a security boundary; approval, audit, rollback
	- 4.2.2 Keep MCP servers thin adapters with least-privilege credentials
	- 4.2.3 Earn complexity: fixed workflow until an agent is justified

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
- **2.4 Intent routing: RAG vs. MCP vs. workflow** — [Intent Routing](../Phase8/Intent Routing.md)
	- 2.4.1 Knowledge questions → RAG; actions/live data → MCP tools; deterministic/high-volume → workflow
	- 2.4.2 Cheap router + confidence thresholds + clarify/handoff fallback
	- 2.4.3 Record routing decision/rationale in ADR; keep configurable per client
- **2.5 Intent Resolver pattern (worked example)**
	- 2.5.1 Embedding/rule routing, typed entity extraction, confidence calibration, safe fallback
- **2.6 Specialty/domain reasoning engine pattern**
	- 2.6.1 Deterministic rules first; LLM only for unresolved cases; confidence gates/fail-safe
- **2.7 FDE application**
	- 2.7.1 ADRs with alternatives/rationale; baseline RAG/long-context before customization
	- 2.7.2 Lead architecture across RAG, MCP connectors, orchestration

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

- **1.1 Model training lifecycle fundamentals** — [Fine-Tuning and Model Customization](../Phase8/Fine-Tuning and Model Customization.md)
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

### UNIT 2: Data, Evaluation, Serving & FDE Decisions

- **2.1 Synthetic dataset curation**
	- 2.1.1 Deduplication, contamination checks, train/val/test hygiene
- **2.2 Evaluation of fine-tuned models**
	- 2.2.1 Benchmark against base on golden eval set; watch catastrophic forgetting
- **2.3 Quantization and serving**
	- 2.3.1 4-bit/8-bit serving, vLLM inference, GPU sizing
	- 2.3.2 When self-hosting pays off
- **2.4 FDE application**
	- 2.4.1 Fine-tuning is rarely first move; justify cost/data/maintenance
	- 2.4.2 Adapters ship behind same eval gate as prompts
	- 2.4.3 Federated learning is constraint-driven, not default

## 8.10 Stage 10 · Agentic AI Concepts (Week 31)

> **Why:** Required for FDEs in design reviews and customer conversations - precise agent vocabulary is needed to say what an agent can/cannot do and to justify the chosen architecture.
>
> **Can ignore:** academic taxonomies and history - keep only what changes a design decision.
>
> **Prerequisite:** Phase 8 · Stages 5–8
>
> **Core technologies (what is covered in this topic):**
> 1. Mermaid
>     - agent topology and oversight diagrams
> 2. LLM APIs
>     - reasoning loop, tool calling, reflection, model fallbacks
> 3. embedding search / vector stores
>     - agent memory as retrieval
> 4. confidence calibration tools
>     - uncertainty, abstain, escalation gates
> 5. deterministic rule engines
>     - safety overrides in high-stakes domains
>
> **Hands-on deliverable:** Write a one-page agent design brief: for a customer workflow, choose an agent architecture (single vs. multi-agent) and justify it against a fixed pipeline, including a safety and oversight plan.
>
> **Book reference:** Jay Alammar & Maarten Grootendorst, *An Illustrated Guide to AI Agents* - reasoning models, memory, planning, multi-agent systems; AIMA (Russell & Norvig) - intelligent agents, search, planning, uncertainty, multi-agent foundations.

### UNIT 1: Agentic AI & AI Agent Fundamentals

- **1.1 Agentic AI foundations** — [Agentic AI](../Phase8/Agentic AI.md), [Agency](../Phase8/Agency.md)
	- 1.1.1 What makes a system agentic (goals, initiative, persistence, adaptation)
	- 1.1.2 Traditional AI vs autonomous systems vs agentic AI — [Automation](../Phase8/Automation.md)
	- 1.1.3 Narrow/General AI context (weak/strong, AGI/ASI aspirational) — [Narrow AI](../Phase8/Narrow AI.md), [AGI](../Phase8/AGI.md), [ASI](../Phase8/ASI.md)
	- 1.1.4 When an agent beats a fixed pipeline (and when it doesn't)
- **1.2 AI agent concepts and types** — [AI Agents](../Phase8/AI Agents.md)
	- 1.2.1 AI agent definition (perceive, reason, use tools, act toward goal)
	- 1.2.2 Goals, planning, self-reflection, situatedness
	- 1.2.3 Taxonomies: reactive, deliberative, BDI, hybrid
- **1.3 Agent systems**
	- 1.3.1 Single-agent system (default)
	- 1.3.2 Multi-agent system (specialized roles, shared environment, orchestration)
	- 1.3.3 FDE rule: start single; add agents only when justified

### UNIT 2: Memory, Reasoning, Planning & Architectures

- **2.1 Planning and task decomposition**
	- 2.1.1 Classical planning (state-space search, operator schemas)
	- 2.1.2 Hierarchical task networks (HTN)
- **2.2 Agent memory**
	- 2.2.1 Memory types: working, episodic, semantic, procedural
	- 2.2.2 Memory as retrieval/context-engineering problem
- **2.3 Reasoning, uncertainty and meta-cognition**
	- 2.3.1 Symbolic vs statistical reasoning; hybrid architectures
	- 2.3.2 Decision-making under uncertainty; confidence calibration
	- 2.3.3 Self-reflection/meta-cognition as guardrail inputs
- **2.4 Agentic AI architectures** — [Agentic AI Concepts](../Phase8/Agentic AI Concepts.md)
	- 2.4.1 BDI
	- 2.4.2 RAG as an agent architecture
	- 2.4.3 LLM-based frameworks (tool-using LLM, planner-executor, supervisor/worker)
	- 2.4.4 Symbolic vs sub-symbolic trade-offs
	- 2.4.5 Cognitive architectures (SOAR, ACT-R) as reference models
- **2.5 Cognitive computing**
	- 2.5.1 Meaning and link to agent/cognitive architectures
	- 2.5.2 FDE use: translate vague "cognitive" asks into concrete capabilities

### UNIT 3: Agent Orchestration

- **3.1 Agent orchestration fundamentals** — [Agent Orchestration](../Phase8/Agent Orchestration.md)
	- 3.1.1 Orchestrator role: task assignment, workflow sequencing, routing, monitoring/fallback
	- 3.1.2 AI orchestration vs agent orchestration vs multi-agent orchestration
	- 3.1.3 Orchestration styles: centralized, decentralized, hierarchical, federated
	- 3.1.4 Selection criteria: control, scalability, resilience, privacy/data boundary
	- 3.1.5 Operational challenges: coordination, fault tolerance, observability, security, adaptability
	- 3.1.6 Ref: https://www.ibm.com/think/topics/ai-agent-orchestration

### UNIT 4: Agentic AI Orchestration & Multi-Agent Coordination

- **4.1 Agentic AI orchestration** — [Agentic Orchestration](../Phase8/Agentic Orchestration.md)
	- 4.1.1 Agentic orchestration in LLM/tool-using systems (dynamic task decomposition, tool routing, context sharing)
	- 4.1.2 Supervisor/worker, hierarchical, and swarm patterns for agentic workflows
	- 4.1.3 Human-in-the-loop checkpoints, escalation, and guardrails in orchestrated flows
	- 4.1.4 Orchestrating agents (app layer) vs agentic orchestration (workflow/control-plane layer): deterministic control around nondeterministic steps
	- 4.1.5 Ref: https://kestra.io/resources/ai/agentic-orchestration-vs-orchestrating-agents
- **4.2 Multi-agent coordination**
	- 4.2.1 MAS topologies, roles, communication, handoffs and delegation
	- 4.2.2 Shared state/memory and conflict resolution across agents
	- 4.2.3 Game-theoretic framing of agent interaction

### UNIT 5: Safety, Governance & Domain Use

- **5.1 Safety, governance and oversight**
	- 5.1.1 Value misalignment and specification gaming
	- 5.1.2 Interpretability, value learning, corrigibility
	- 5.1.3 Fairness, bias, transparency
	- 5.1.4 Oversight/governance and technical risk mitigation
- **5.2 Application domains and decision safety**
	- 5.2.1 Domains: robotics, education, automation, autonomous vehicles, healthcare, finance
	- 5.2.2 High-stakes rule: deterministic rule gates override probabilistic reasoning
- **5.3 Domain applications: finance, healthcare and retail**
	- 5.3.1 Finance (fraud, credit scoring, AML/KYC, docs)
	- 5.3.2 Healthcare (CDS, imaging, triage, records)
	- 5.3.3 Retail (recommendation, forecasting, personalization, support, inventory)
	- 5.3.4 Cross-cutting: sensitive data, approvals, human oversight
- **5.4 FDE application**
	- 5.4.1 Pick simplest architecture that satisfies workflow
	- 5.4.2 Map safety/oversight topics to customer risk review

## 8.11 Stage 11 · AI Agentic Workflows (Week 32)

> **Why:** Required for FDEs who ship agentic features - this is the implementation layer that turns concepts into working, evaluated workflows; depth needed per project, not exhaustive mastery of every pattern.
>
> **Can ignore:** patterns outside the current project's scope - consult the catalogue per project.
>
> **Prerequisite:** Phase 8 · Stages 5–10
>
> **Core technologies (what is covered in this topic):**
> 1. Python + LLM APIs
>     - workflow loop, prompting, tool use, context engineering
> 2. MCP Python SDK
>     - MCP tools in the workflow
> 3. LangGraph / CrewAI / AutoGen / LangChain Agents
>     - orchestration framework trade-offs
> 4. RAG + rerankers
>     - agentic RAG, router/supervisor/corrective patterns
> 5. tracing / telemetry stacks
>     - trajectory evals, token/cost telemetry, drift monitoring
>
> **Hands-on deliverable:** Build a small agentic RAG assistant following the handbook's progression (simple agent → context engineering → MCP tools → multimodal RAG), recording which pattern each iteration implements and an eval result per iteration.
>
> **Book reference:** Jay Alammar & Maarten Grootendorst, *An Illustrated Guide to AI Agents* - end-to-end agent patterns, memory, MCP, multi-agent, coding agents; Chip Huyen, *AI Engineering* - agent evaluation and production considerations.

### UNIT 1: Agentic Workflow Fundamentals & Core Loop

- **1.1 Agentic workflows vs. traditional automation** — [Agentic Workflows](../Phase8/Agentic Workflows.md)
	- 1.1.1 RPA/rule-based pipelines vs agentic workflows
	- 1.1.2 Pre-planned (AOT) vs dynamic (JIT)
	- 1.1.3 When a deterministic pipeline is the right answer
- **1.2 The agentic workflow loop (core agent loop)**
	- 1.2.1 Core loop: perceive → reason/decide → act → observe → repeat
	- 1.2.2 Understand → plan/decompose → execute → adapt tool use → iterate → finalize/learn
	- 1.2.3 Stopping/bounding: final answer, max iterations, timeout/cost budget, human-approval gate, unrecoverable error
	- 1.2.4 Worked example: multi-step IT troubleshooting vs rule-based support chatbot

### UNIT 2: Components, Patterns & Context/Memory

- **2.1 Components of agentic workflows**
	- 2.1.1 LLM core and parameters
	- 2.1.2 Tools (function/tool calling)
	- 2.1.3 Memory and context (working/episodic/semantic/procedural; state/checkpoints)
	- 2.1.4 Feedback mechanisms (human-in-the-loop, agent-to-agent)
	- 2.1.5 Prompt engineering (CoT, few-shot, self-reflection)
	- 2.1.6 Multi-agent collaboration and orchestration frameworks (LangGraph, CrewAI, AutoGen, LangChain Agents)
- **2.2 The handbook's design-pattern catalogue**
	- 2.2.1 Map each pattern to a concrete implementation
- **2.3 Implementation guidelines**
	- 2.3.1 Start from the simplest pattern that works
- **2.4 When not to use an agent**
	- 2.4.1 Cost, latency and reliability arguments against agency
- **2.5 Context engineering for agents**
	- 2.5.1 Curate/prioritize/compact/trim context (task state, retrieved facts, tool schemas, memory, instructions)

### UNIT 3: Agent Harness, Agentic RAG, Deployment & Observability

- **3.1 Simple → advanced agentic systems and the agent harness**
	- 3.1.1 Agent harness definition: runtime/scaffolding around model (loop, tools/MCP, context mgmt, state/checkpoints, permissions/guardrails, logging/tracing)
	- 3.1.2 Harness responsibilities: gather context → take action → verify work → repeat; compaction, retries, stop conditions, subagents, handoffs
	- 3.1.3 Progression: simple agent → tool-using → RAG agent → multi-agent
	- 3.1.4 Long-running harness pattern (initializer/setup + incremental worker, durable artifacts)
- **3.2 Agentic RAG and multimodal agents**
	- 3.2.1 Multi-agent RAG: router, supervisor, corrective RAG patterns
- **3.3 Deploying, monitoring and evaluating agentic systems**
	- 3.3.1 Trajectory evals and production telemetry
- **3.4 Agent infrastructure and observability**
	- 3.4.1 Agent gateways, sandboxed execution, queues/scaling
	- 3.4.2 Managed agent platforms vs self-hosted orchestration
	- 3.4.3 Traces/spans, token/cost telemetry, drift/hallucination monitoring
- **3.5 FDE application**
	- 3.5.1 Use pattern catalogue to justify architecture choices in ADRs
	- 3.5.2 Validate patterns against implementation and evals

## 8.12 Stage 12 · AI SDLC (Week 33)

> **Why:** Required for every FDE — the AI lifecycle changes the SDLC (data as dependency, evals as gates, model upgrades as releases) and FDEs must speak both languages to customers.
>
> **Can ignore:** org-specific RACI details — what matters is the artifact each phase produces and the gate that blocks promotion.
>
> **Prerequisite:** Phase 8 · Stages 3–11
>
> **Core technologies (what is covered in this topic):**
> 1. GitHub Actions
>     - eval-gated CI/CD, rollout gates
> 2. RAGAS / golden sets / LLM-as-judge
>     - evaluation gates
> 3. Docker + Kubernetes + vLLM/LiteLLM
>     - served model/agent artifacts with rollback
> 4. MLflow / W&B
>     - model registry and prompt/model versioning
> 5. Kubeflow Pipelines
>     - portable, containerized ML workflows on Kubernetes
> 6. ADRs + runbooks
>     - design and handover artifacts
>
> **Hands-on deliverable:** Take your Stage 7 agent and write its full AI-SDLC delivery packet: intent spec, eval report, release plan (shadow → canary → rollout) and operational runbook.
>
> **Book reference:** Chip Huyen, *AI Engineering* — evaluation methodology, AI-as-judge, inference optimization, observability, feedback loops, and AI system design.

### UNIT 1: AI SDLC Foundations & Lifecycle

- **1.1 AI SDLC vs. classic SDLC** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.1.1 what changes: data as a dependency, probabilistic outputs, model upgrades as releases
	- 1.1.2 evals instead of unit tests; drift instead of bit-rot
- **1.2 Lifecycle phases** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.2.1 discovery and intent → data → build → evaluate → release → operate → retire
	- 1.2.2 gates between phases and who signs each one
- **1.3 Artifacts per phase** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.3.1 intent spec, data card, model card, ADR, eval report, runbook
- **1.4 Eval-driven development** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.4.1 golden sets and regression gates; eval-gated CI/CD
- **1.5 Release strategy** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.5.1 dev/staging/prod; shadow mode → canary → progressive rollout
	- 1.5.2 rollback plan for model and prompt changes
- **1.6 Responsible AI gates** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.6.1 security review, PII handling, bias and fairness checks, governance sign-off
- **1.7 Roles and RACI** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.7.1 FDE, ML engineer, data engineer, security, customer SME

### UNIT 2: Agentic SDLC & AI-Assisted Delivery

- **2.1 Agentic SDLC** — [AI Workflow](../Phase8/AI Workflow.md)
	- 2.1.1 agents across the dev lifecycle: spec-driven development, AI IDEs, agent review loops
	- 2.1.2 enterprise AI tools in daily delivery: GitHub Copilot / Microsoft 365 Copilot / GenAI platforms for coding, code review, documentation, analysis, and productivity workflows
	- 2.1.3 guardrails: human review, secret/PII handling, license/IP checks, and prompt/log retention policies for AI-assisted work

### UNIT 3: XOps Landscape & Operating Models

- **3.1 The XOps landscape** — [Data, AI and Specialized Domain Ops](../Phase8/Data, AI and Specialized Domain Ops.md)
	- 3.1.1 DevOps: application delivery automation — detailed in 3.2
	- 3.1.2 MLOps and ModelOps: model lifecycle and governance — detailed in 3.3
	- 3.1.3 AIOps: operations intelligence for IT incidents — detailed in 3.4
	- 3.1.4 Agentic AIOps: autonomous detection-to-resolution — detailed in 3.5
	- 3.1.5 LLMOps: LLM application runtime operations — detailed in 3.6
	- 3.1.6 GenAIOps (FMOps): generative-AI governance and multimodal operations — detailed in 3.7
	- 3.1.7 AgentOps:
		- trajectory tracing,
		- tool-call telemetry,
		- loop limits, memory state,
		- HITL gates — detailed in 3.8
	- 3.1.8 DataOps:
		- pipeline reliability,
		- lineage and RAG chunking;
	- 3.1.9 AISecOps:
		- prompt-injection defense,
		- PII redaction,
		- jailbreak guardrails,
		- RBAC tool permissions;
	- 3.1.10 AI FinOps (TokenOps):
		- token tracking,
		- dynamic model routing,
		- caching,
		- quota limits,
		- cost per resolved task
	- 3.1.11 framing: these are parallel problem spaces for different teams, not stages on one maturity curve — LogicMonitor, *Ops Explained: AIOps vs. DevOps vs. MLOps vs. Agentic AIOps*: https://www.logicmonitor.com/blog/aiops-devops-mlops-and-agentic-aiops
- **3.2 DevOps** — [DevOps](../Phase13/DevOps.md)
	- 3.2.1 what it is: cultural and technical movement joining software development and operations to build, test and deploy code reliably; CI/CD, Infrastructure as Code (IaC) and container orchestration replaced slow manual release processes
	- 3.2.2 focus area: application delivery automation; primary users: developers and DevOps engineers; core purpose: automate and accelerate code releases
	- 3.2.3 key tools: Jenkins, GitLab CI/CD, Terraform, Kubernetes
	- 3.2.4 why it matters:
		- automates the build-and-release cycle,
		- reduces errors,
		- accelerates deployments and lets teams ship with confidence and consistency
	- 3.2.5 interacts with other Ops:
		- MLOps adapts DevOps principles (CI/CD, versioning) to model workflows;
		- AIOps consumes the telemetry (metrics, events, logs, traces) that DevOps pipelines generate — but DevOps itself does not run ML workflows or manage IT incidents
	- 3.2.6 FDE lens: application-delivery automation is the baseline; AI work adds model and prompt artifacts on top of it, not a replacement for it
- **3.3 MLOps** — [MLOps](../Phase8/MLOps.md)
	- 3.3.1 what it is: disciplined build/deploy/maintain loop for custom ML models trained on the customer's own data; focus area: ML lifecycle management; primary users: ML engineers and data scientists; core purpose: deploy, monitor and retrain models
	- 3.3.2 core use cases: fraud detection, recommendation engines, demand forecasting, computer-vision quality control
	- 3.3.3 workflow: define business objective → gather structured/unstructured data → clean and transform → feature engineering → select algorithm → train and tune → deploy → monitor and retrain → scale and automate
	- 3.3.4 key components: data versioning and lineage (DVC), experiment tracking (MLflow, Weights & Biases), feature stores for consistent transforms, model registry, A/B testing for gradual rollout, drift detection with retraining triggers; typical toolchain also includes Kubeflow, TFX and SageMaker
	- 3.3.5 why it matters: keeps models accurate, stable and useful over time by making a one-off ad hoc process governed, repeatable and production-ready
	- 3.3.6 interacts with other Ops: adapts DevOps principles such as pipeline automation and versioning; supplies trained models that AIOps uses for anomaly detection — but is neither an extension of DevOps nor a prerequisite for AIOps (LogicMonitor)
	- 3.3.7 when NOT to use: API-based or pretrained-LLM work needs no feature-engineering or training infrastructure — forcing MLOps there adds weeks of needless complexity
	- 3.3.8 implementation roadmap: data versioning → experiment tracking → reproducible training pipelines → registry and deployment automation → drift/performance monitoring
	- 3.3.9 FDE lens: use it for genuine trained-model work, not by default for prompting/RAG engagements
- **3.4 AIOps** — [AIOps](../Phase16/AIOps.md)
	- 3.4.1 what it is: software platforms applying machine learning and analytics to IT operations data — focus area: IT operations and incident intelligence; primary users: IT operations, SREs and NOC teams; core purpose: reduce alert fatigue, detect anomalies and predict outages — see [Ops landscape](../Phase8/Data, AI and Specialized Domain Ops.md)
	- 3.4.2 mindset shift: from "monitor everything" to "understand what matters"; surfaces the problem and accelerates root-cause analysis, but often stops short of action — a human still decides what to do
	- 3.4.3 primary applications: anomaly detection across distributed systems, predictive maintenance, automated root-cause analysis, intelligent alert correlation/noise reduction, capacity planning and resource optimisation
	- 3.4.4 pipeline: define scope → ingest logs/metrics → preprocess/clean/normalise → select algorithm → build models → anomaly detection and RCA → automate remediation → deploy and monitor → optimise continuously
	- 3.4.5 key capabilities: correlation engines, real-time telemetry stream processing, unsupervised learning for unknown failure patterns, time-series forecasting for capacity, natural-language incident summarisation, integration with existing monitoring stacks
	- 3.4.6 AI-system signals: logs, metrics and traces from LLM calls, tools, queues and serving infrastructure; tie latency/cost/error spikes to the release or prompt version that caused them
	- 3.4.7 interacts with other Ops: ingests telemetry from DevOps-managed environments but operates independently of DevOps workflows; may use built-in, third-party or homegrown ML models without requiring an internal MLOps process
	- 3.4.8 value: cuts alert fatigue and mean time to resolution (the Medium guide reports large MTTR and false-positive reductions); enable auto-remediation gradually with human oversight
	- 3.4.9 feed incidents back into eval gates and drift monitoring
	- 3.4.10 implementation roadmap: integrate with current monitoring → baseline normal behaviour → anomaly detection on critical metrics → alert correlation → gradual auto-remediation
	- 3.4.11 FDE lens: without AIOps the customer reports the AI incident before the delivery team sees it
- **3.5 Agentic AIOps** — [AIOps](../Phase16/AIOps.md)
	- 3.5.1 what it is: the next evolution inside IT operations — context-aware, goal-driven AI agents that move from insight to autonomous action, closing the loop between detection and resolution rather than running rule-based scripts or rigid automations
	- 3.5.2 focus area: autonomous incident response; primary users: IT operations, platform teams, SREs and NOC; core purpose: automate real-time resolution and enable self-managing systems
	- 3.5.3 key capabilities: intelligent automation, safe autonomy and policy-driven guardrails
	- 3.5.4 example actions: scale resources during a traffic spike, isolate a failing microservice, rebalance workloads to optimise cost — before users notice an issue
	- 3.5.5 interacts with other Ops: extends AIOps by acting on its insights; operates on telemetry from DevOps-managed environments; may incorporate homegrown, third-party or built-in ML models — an extension of the AIOps category, not a convergence of DevOps, MLOps and AIOps
	- 3.5.6 distinct from AgentOps (3.8): Agentic AIOps automates operation of the customer's IT environment; AgentOps operates the autonomous AI product being delivered
	- 3.5.7 human role: removes repetitive low-value toil rather than replacing teams, so they spend less time firefighting and more time architecting, scaling and innovating
	- 3.5.8 FDE lens: propose guarded autonomy — scope, policy guardrails, approval gates and rollback — before letting agents act on production infrastructure
- **3.6 LLMOps** — [LLMOps](../Phase8/LLMOps.md)
	- 3.6.1 what it is: practices and tools for deploying, monitoring and maintaining LLM-powered applications — the LLM application runtime: prompts, retrieval, tokens and feedback loops
	- 3.6.2 core concerns: prompt management and evaluation, RAG pipeline quality, latency/cost/token usage, hallucination and safety guardrails, observability and feedback loops
	- 3.6.3 use cases: domain chatbots, document analysis/extraction, code assistance, semantic search
	- 3.6.4 workflow: define task → choose hosted or open-weights model → prepare context documents → prompt engineering and optional fine-tuning → integrate RAG/tools → test accuracy and bias → deploy → monitor quality and cost → detect drift and response-quality issues → iterate
	- 3.6.5 essential components: prompt versioning and A/B tests, RAG pipelines, vector database management, hallucination/factuality checks, token and cost monitoring, response-quality metrics with human feedback
	- 3.6.6 cost dimension: costs accumulate per API call — a 2,000-token prompt can cost roughly four times a 500-token one; track token patterns, compress prompts and cache aggressively
	- 3.6.7 differentiators from MLOps: no training infrastructure, prompts replace feature engineering, evaluation is partly qualitative, latency and cost per request are first-class metrics, versioning covers prompts and context rather than weights
	- 3.6.8 implementation roadmap: prompt versioning/testing → cost and token monitoring → eval framework with test cases → RAG for domain knowledge → feedback loops
	- 3.6.9 relation to GenAIOps (3.7): LLMOps owns the LLM application runtime; GenAIOps adds the wider generative surface (multimodal outputs, content safety, governance and compliance)
	- 3.6.10 FDE lens: the unit of release is prompt + retrieval + model + tools, not just code; even "simple" chatbots need this discipline from day one
- **3.7 GenAIOps (FMOps)** — [GenAIOps](../Phase8/GenAIOps.md)
	- 3.7.1 what it is: operating and governing generative-AI applications in production — the broader discipline around LLM and foundation-model applications, including multimodal output and the compliance surface
	- 3.7.2 focus areas: prompt and model versioning, evaluation and quality monitoring, safety/guardrails/compliance, cost and latency optimisation
	- 3.7.3 use cases: content-generation pipelines, multimodal generation (text, image, audio, video), enterprise generative assistants
	- 3.7.4 production concerns: multimodal serving, GPU orchestration, content-safety and moderation layers, output validation, license/IP and PII controls
	- 3.7.5 governance: quality gates before release, audit trails of prompts/models/context, regulatory and customer-policy sign-off — tied to responsible-AI gates (1.6) and AISecOps (3.1)
	- 3.7.6 differentiators from LLMOps (3.6): LLMOps centres on the LLM runtime and its feedback loops; GenAIOps centres on governing generative output at scale — moderation, provenance, multimodal serving and compliance
	- 3.7.7 implementation roadmap: eval framework with test cases → safety filters and output validation → quality monitoring → cost and latency optimisation → governance sign-off gates
	- 3.7.8 FDE lens: treat generative output as a governed artifact — version it, evaluate it, moderate it and prove compliance before release
- **3.8 AgentOps** — [Agentic Workflows](../Phase8/Agentic Workflows.md)
	- 3.8.1 what it is: operating autonomous, multi-step AI systems that choose tools and actions at runtime
	- 3.8.2 emerging applications: research agents, DevOps remediation agents, sales qualification, data-analysis agents, multi-step personal assistants
	- 3.8.3 framework: define goal → design architecture → select tools and LLM → develop logic → prompt templates and function calls → test/debug → accuracy and bias gates → deploy → monitor execution traces → trace/log and evaluate results → iterate
	- 3.8.4 unique challenges: monitoring reasoning chains and decision paths, tool-usage and failure patterns, state across long interactions, evaluating complex tasks, debugging emergent behaviour, autonomy vs. human oversight
	- 3.8.5 observability gap: conventional monitoring shows what happened, not why — AgentOps needs full execution traces (tools considered, facts retrieved, strategy changes)
	- 3.8.6 reality check: most teams do not need AgentOps yet; it becomes necessary with dynamic tool selection, unscripted multi-step planning, self-correction/retries or ambiguous goals — otherwise LLMOps is enough
	- 3.8.7 implementation roadmap: clear task boundaries and success criteria → execution tracing → HITL approval workflows → agent-specific eval metrics → rollback and recovery procedures
	- 3.8.8 FDE lens: master LLMOps before adding agency; earn AgentOps complexity from the workflow
- **3.9 Choosing the ops stack (decision framework)** — [Data, AI and Specialized Domain Ops](../Phase8/Data, AI and Specialized Domain Ops.md)
	- 3.9.1 decision tree: training a model from scratch on your own data → MLOps; using AI to manage infrastructure/operations → AIOps or Agentic AIOps if the goal is autonomous resolution; building on existing LLMs → LLMOps; governing generative/multimodal output at scale → GenAIOps; autonomous multi-step product behaviour → AgentOps
	- 3.9.2 common mismatches: applying MLOps to LLM projects (feature pipelines and training infra for API calls — weeks of waste); skipping LLMOps for "simple" chatbots (degraded answers, spiralling cost, unchecked hallucination); rushing to AgentOps before LLMOps maturity; treating the Ops areas as a maturity ladder to "graduate" through (LogicMonitor)
	- 3.9.3 evolution path: MLOps (custom prediction models) → LLMOps (LLM integration) → GenAIOps (generative governance) → AIOps (AI-managed infrastructure) → Agentic AIOps (autonomous resolution) → AgentOps (autonomous agents) — a useful investment sequence, but each area still solves a distinct problem for a distinct team
	- 3.9.4 questions to ask: what is the AI actually doing; is it training, adapting or calling a model; what are today's operational pain points; what capability is genuinely needed
	- 3.9.5 FDE lens: record the choice in the ADR and show why the simpler stack is insufficient before promoting
- **3.10 How the disciplines stack** — [Data, AI and Specialized Domain Ops](../Phase8/Data, AI and Specialized Domain Ops.md)
	- 3.10.1 foundation layer: DevOps, DataOps and AIOps; agentic extension of that layer: Agentic AIOps
	- 3.10.2 model layer: MLOps, ModelOps, LLMOps and GenAIOps
	- 3.10.3 autonomy layer: AgentOps
	- 3.10.4 cross-cutting controls: AISecOps and AI FinOps
	- 3.10.5 caveat: this stack view is a teaching aid — in practice (LogicMonitor) these are parallel problem spaces for different teams, not layers to be climbed in order
	- 3.10.6 Phase 8 owns this map; Phases 12, 15 and 16 own the security, cost and observability deep-dives

### UNIT 4: Deployment, Pipelines & DevSecOps

- **4.1 Model deployment & MLOps pipeline (hands-on)** — [MLOps](../Phase8/MLOps.md)
	- 4.1.1 model registry (MLflow/W&B), prompt/model artifact versioning, eval-gated promotion
	- 4.1.2 containerized model/agent serving (Docker/Kubernetes, vLLM/LiteLLM) with rollback
	- 4.1.3 deliverable: CI/CD pipeline that versions prompt+model, runs golden/RAGAS evals, deploys to staging → prod, and can roll back
- **4.2 Kubeflow and portable ML pipelines** — [MLOps](../Phase8/MLOps.md)
	- 4.2.1 Kubeflow Pipelines: declarative, containerized ML workflows on Kubernetes; each step is a reusable component with typed inputs/outputs
	- 4.2.2 artifacts, caching and reproducibility; lineage across data prep, training, evaluation and deployment
	- 4.2.3 related tooling: KServe for model serving, Katib for hyperparameter tuning, feature stores for reusable features
	- 4.2.4 Kubeflow vs. generic CI/CD (GitHub Actions): use a dedicated ML pipeline platform when the customer has the Kubernetes estate and MLOps maturity; avoid platform sprawl
	- 4.2.5 FDE lens: portable pipelines make handover and re-runs reproducible across client environments
- **4.3 DevSecOps** — [DevSecOps](../Phase13/DevSecOps.md)
	- 4.3.1 embed security, compliance and governance controls in every SDLC gate
	- 4.3.2 shift-left security automation: SAST/DAST, dependency and SBOM scanning, secret scanning, policy-as-code
	- 4.3.3 compliance-driven development: evidence and approvals as pipeline gates, linked to the responsible-AI gates (1.6) and AISecOps (3.1) — see [Phase 12](Phase12.md)
	- 4.3.4 no promotion without security, license/IP and governance sign-off

### UNIT 5: Emerging Tech Evaluation & FDE Application

- **5.1 Emerging-technology evaluation** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 5.1.1 maintain a tech radar (adopt / trial / assess / hold) for new AI tools, models and frameworks
	- 5.1.2 run time-boxed evaluations with explicit success criteria and a publish/decide step; avoid novelty-driven adoption
- **5.2 FDE application** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 5.2.1 map your engagement to the customer's SDLC gates: design review, security review, UAT, go-live
	- 5.2.2 every AI deliverable needs its eval report and runbook before handover
	- 5.2.3 measure AI-adoption impact (cycle time, defect rate, PR lead time) and publish a developer enablement playbook for the customer team
	- 5.2.4 mentor teams on AI-assisted development tools, coding copilots, automated testing and intelligent workflow automation

## 8.13 Stage 13 · AI Connectors, Plugins & Copilot Extensions (Week 34)

> **Why:** Highly required for FDEs - connectors/plugins are a common deliverable, bringing GenAI into the enterprise tools developers already use; depth needed is secure contract, auth and lifecycle, not every platform's marketplace steps.
>
> **Can ignore:** platform-specific marketplace publishing steps until a customer targets that platform.
>
> **Prerequisite:** Phase 3 · Stage 3; Phase 5 · Stages 1, 5; Phase 8 · Stages 5, 7, 12
>
> **Core technologies (what is covered in this topic):**
> 1. MCP Python SDK / FastMCP
>     - MCP connectors and tool/action servers
> 2. GitHub Copilot Extensions / Agent Skills
>     - developer-tool integrations
> 3. Microsoft 365 Copilot
>     - Graph connectors, actions, Teams manifests
> 4. OpenAI Actions / Apps SDK
>     - action/tool contracts
> 5. OAuth2/OIDC + Secret Managers
>     - scoped auth, least privilege, secret rotation
> 6. REST/GraphQL/webhooks
>     - adapter patterns behind a stable interface
>
> **Hands-on deliverable:** Build one reusable AI connector (MCP server + REST action) and expose it as a GitHub Copilot extension/skill and a Microsoft 365 Copilot/Teams-compatible action, with OAuth2, audit logs, versioned schema, and an enablement README.
>
> **Book reference:** Chip Huyen, *AI Engineering* - tool use and agent interfaces; Jay Alammar & Maarten Grootendorst, *An Illustrated Guide to AI Agents* - MCP and tool-use patterns.

### UNIT 1: Connector Fundamentals & Platform Integrations

- **1.1 Connector and extension concepts**
	- 1.1.1 AI connector vs plugin vs extension vs agent skill vs action/tool
	- 1.1.2 Manifest/schema contract (inputs, outputs, errors, auth, permissions)
	- 1.1.3 Versioning, backward compatibility, deprecation and tenant configuration
- **1.2 Microsoft 365 Copilot and enterprise platform integrations**
	- 1.2.1 M365 Copilot extensibility: Graph connectors, plugins/actions, Teams message extension/agent surfaces
	- 1.2.2 Grounding on enterprise data (SharePoint/OneDrive/ServiceNow/Jira/SQL) with permission trimming
	- 1.2.3 Admin consent, tenant policies, data boundary and compliance review
- **1.3 GitHub Copilot extensions and developer-tool integrations**
	- 1.3.1 GitHub Copilot extensions/skills, chat participants, repo/context grounding
	- 1.3.2 SDLC workflows: PR review, issue triage, docs generation, test generation, CI failure analysis
	- 1.3.3 Safe tool use: read-only by default, explicit approval for writes
- **1.4 Reusable connector engineering**
	- 1.4.1 REST/GraphQL/webhook/MCP adapters behind a stable domain interface
	- 1.4.2 Idempotency, retries, rate limits, pagination, DLQ/replay, schema mapping
	- 1.4.3 Observability: structured logs, traces, usage/cost metrics, health checks
	- 1.4.4 FastMCP for rapid Python MCP servers; low-level SDK for custom transports/sessions
	- 1.4.5 Enterprise connector targets (workflow platforms, ERP/CRM suites, Snowflake, graph DBs) — same auth/schema/read-vs-write/least-privilege pattern
	- 1.4.6 Snowflake as AI data platform (roles/role-transfer, semantic layer, query-backed tools, grounding, caching/cost governance) — see [Phase 21](Phase21.md)

### UNIT 2: Security, Lifecycle & FDE Application

- **2.1 Security and credential management**
	- 2.1.1 OAuth 2.0/OIDC, scoped tokens, least privilege, secret rotation, workload identity
	- 2.1.2 Vault-backed secrets, no hardcoded keys, scanning
	- 2.1.3 MCP server supply chain (vet, pin, scope credentials, audit tool calls) — [MCP Security and Limitations](../Phase8/MCP Security and Limitations.md)
- **2.2 Integration lifecycle management**
	- 2.2.1 Sandbox → pilot → rollout, versioned releases, deprecation, support/runbook
- **2.3 FDE application**
	- 2.3.1 Package field-built integrations as reusable core connectors, not one-off scripts
	- 2.3.2 Provide docs, sample prompts, troubleshooting, and enablement sessions for dev teams

## 8.14 Stage 14 · Real-Time Multimodal & Voice AI (Week 37)

> **Why:** Conditionally required for FDEs on multimodal/voice engagements - low-latency voice/vision is the product there; depth needed is streaming integration, not model training.
>
> **Can ignore:** training speech/vision models themselves - integrate providers and focus on the sub-500ms streaming pipeline.
>
> **Prerequisite:** Phase 8 · Stage 3; Phase 9 · Stage 2
>
> **Core technologies (what is covered in this topic):**
> 1. LiveKit / Pipecat
>     - real-time media transport and agent orchestration
> 2. Deepgram
>     - streaming Speech-to-Text
> 3. TTS providers
>     - low-latency speech synthesis
> 4. WebSockets / WebRTC
>     - real-time transport
> 5. barge-in logic
>     - interruption handling in the voice loop
>
> **Hands-on deliverable:** Build a sub-500ms real-time voice/vision assistant that answers queries over your knowledge base with interruption handling.
>
> **Book reference:** Chip Huyen, *AI Engineering* - multimodal and production latency considerations; Jurafsky & Martin, *SLP3* - speech, ASR/TTS, dialogue systems.

### UNIT 1: Multimodal & Voice Fundamentals

- **1.1 Multimodal AI fundamentals**
	- 1.1.1 Modalities: text, speech/audio, images/video; real-time = streaming + low latency
	- 1.1.2 Voice pipeline: STT → LLM → TTS, with barge-in and feedback loops
	- 1.1.3 Vision in the loop: frames/images parsed and grounded into LLM context
	- 1.1.4 Latency budgets (turn-taking, time-to-first-token/byte)
	- 1.1.5 FDE scope: integrate providers/orchestrate pipeline; do not train speech/vision models
- **1.2 Low-latency WebSockets / WebRTC**
	- 1.2.1 Duplex transport for streaming audio/video; backpressure, reconnection, jitter handling
- **1.3 Streaming Speech-to-Text (STT)**
	- 1.3.1 Partial transcripts, endpointing, provider latency vs accuracy trade-offs
- **1.4 Text-to-Speech (TTS)**
	- 1.4.1 Streaming synthesis, voice consistency, time-to-first-byte budget
- **1.5 Barge-in interruption**
	- 1.5.1 Detect user speech during playback, cancel in-flight TTS, re-plan the turn

### UNIT 2: Vision, Agentic Video & FDE Application

- **2.1 Vision parsing**
	- 2.1.1 Frame/screen capture, OCR and object parsing in the live loop
	- 2.1.2 Frame sampling vs streaming video models; temporal context and event detection — [Computer Vision](../Phase8/Computer Vision.md)
- **2.2 Agentic video understanding**
	- 2.2.1 Video as sampled frames/clips; agent decides when to sample/inspect/act
	- 2.2.2 Temporal reasoning across frames (sequence, changes, anomalies)
	- 2.2.3 Latency, bandwidth and privacy trade-offs; blur/redact by default; log only what needed
	- 2.2.4 Use cases (live monitoring, visual QA, remote assistance) and when a fixed rule beats an agent
- **2.3 FDE application**
	- 2.3.1 Integrate provider STT/TTS; measure end-to-end latency
	- 2.3.2 Handle interruption safely; ground answers in enterprise data

## 8.15 Stage 15 · Production RAG Systems Engineering (Capstone)

> **Why:** End-to-end production RAG requires combining ingestion, retrieval, generation, evaluation, security, and deployment into one reliable system.
>
> **Prerequisite:** Phase 8 · Stages 3, 5, 6, 7, 10, 11
>
> **See also:** [Building RAG Systems](../Phase8/Building RAG Systems.md), [RAG Pipeline and Optimization](../Phase8/RAG Pipeline and Optimization.md), [Data Ingestion and Cleaning](../Phase8/Data Ingestion and Cleaning.md), [Vector Embeddings and Search](../Phase8/Vector Embeddings and Search.md), [LLMOps](../Phase8/LLMOps.md), [RAG Guardrails](../Phase8/RAG Guardrails.md)

### UNIT 1: Foundations of Retrieval-Augmented Generation & Data Ingestion

- **1.1 RAG Architecture Fundamentals**
	- 1.1.1 Parametric vs. Non-Parametric Memory
	- 1.1.2 Fine-Tuning vs. RAG vs. Long-Context Windows (Trade-offs & Cost Analysis)
	- 1.1.3 End-to-End RAG Lifecycle (Offline Ingestion Pipeline vs. Online Inference Pipeline)
- **1.2 Document Parsing & Unstructured Data Extraction**
	- 1.2.1 File Format Challenges (Native PDFs, Scanned PDFs, DOCX, HTML, Markdown, CSV/JSON)
	- 1.2.2 Layout-Aware Parsing & Table Extraction (Docling, Unstructured.io, LlamaParse, PyMuPDF)
	- 1.2.3 Optical Character Recognition (OCR) & Vision-Language Model (VLM) Parsing
- **1.3 Chunking & Text Segmentation Strategies**
	- 1.3.1 Tokenization & Context Window Budgeting
	- 1.3.2 Fixed-Size & Recursive Character Splitting with Overlap
	- 1.3.3 Document-Structure-Aware Chunking (Markdown Headers, HTML Tags, Code ASTs)
	- 1.3.4 Semantic Chunking & Late Chunking
	- 1.3.5 Hierarchical Indexing: Parent-Child (Small-to-Big) & Sentence-Window Retrieval
- **1.4 Metadata Engineering**
	- 1.4.1 Structural Metadata (Source URI, Page Numbers, Section Headers, Timestamps)
	- 1.4.2 LLM-Generated Metadata (Automated Summaries, Keywords, Entity Extraction)
- **1.5 Practical Lab 1:** Building a Multi-Format Document Ingestion & Metadata Tagging Pipeline

### UNIT 2: Vector Representations, Embeddings & Vector Databases

- **2.1 Vector Space & Embedding Models**
	- 2.1.1 Dense Embeddings vs. Sparse Vectors
	- 2.1.2 Similarity Metrics: Cosine Similarity, Dot Product, and Euclidean Distance (L2)
	- 2.1.3 Embedding Model Selection & Benchmarking (MTEB Leaderboard, Dimensionality, Matryoshka Embeddings)
	- 2.1.4 Proprietary vs. Open-Weight Embeddings (OpenAI text-embedding-3, Cohere embed-v3, BGE-M3, E5)
- **2.2 Vector Indexing Algorithms**
	- 2.2.1 Exact Search (Flat / KNN) vs. Approximate Nearest Neighbor (ANN)
	- 2.2.2 Graph-Based Indexing: HNSW (Hierarchical Navigable Small World)
	- 2.2.3 Partition-Based & Compression Indexing: IVF (Inverted File Index) & Product Quantization (PQ)
- **2.3 Vector Storage Systems**
	- 2.3.1 Dedicated Vector Databases (Qdrant, Pinecone, Weaviate, Milvus)
	- 2.3.2 Relational & Hybrid Extensions (PostgreSQL + pgvector, MongoDB Atlas, Elasticsearch/OpenSearch)
	- 2.3.3 Local & Embedded Stores (ChromaDB, FAISS, LanceDB)
	- 2.3.4 Metadata Filtering Mechanics (Pre-Filtering vs. Post-Filtering)
- **2.4 Practical Lab 2:** Deploying a Vector Store with HNSW Indexing & Metadata Pre-Filtering

### UNIT 3: Advanced Retrieval & Query Optimization

- **3.1 Hybrid Search Architecture**
	- 3.1.1 Lexical / Keyword Search Mechanics (TF-IDF, BM25, SPLADE)
	- 3.1.2 Combining Dense & Sparse Results via Reciprocal Rank Fusion (RRF)
- **3.2 Query Transformation & Routing**
	- 3.2.1 Query Rewriting & Decomposition (Sub-Query Generation)
	- 3.2.2 Multi-Query Expansion
	- 3.2.3 Hypothetical Document Embeddings (HyDE) & Step-Back Prompting
	- 3.2.4 Semantic & Logical Query Routing (Vector Store vs. SQL vs. Web Search)
- **3.3 Post-Retrieval Processing & Reranking**
	- 3.3.1 Bi-Encoders vs. Cross-Encoders (Two-Stage Retrieval Architecture)
	- 3.3.2 Reranking Models & APIs (Cohere Rerank, BGE-Reranker, FlashRank)
	- 3.3.3 Context Compression & Lost-in-the-Middle Mitigation
- **3.4 GraphRAG (Knowledge Graph + Vector Retrieval)**
	- 3.4.1 Entity-Relationship Extraction & Graph Construction (Neo4j, Microsoft GraphRAG)
	- 3.4.2 Multi-Hop Reasoning over Subgraphs + Vector Chunks
- **3.5 Practical Lab 3:** Implementing Hybrid Search (BM25 + Dense) with Cross-Encoder Reranking

### UNIT 4: Orchestration Frameworks, Generation & Agentic RAG

- **4.1 RAG Orchestration Frameworks**
	- 4.1.1 Data-Centric Orchestration (LlamaIndex)
	- 4.1.2 Chain & Graph-Based Workflows (LangChain, LangGraph, Haystack)
	- 4.1.3 Full-Stack TypeScript / Web Integration (Vercel AI SDK, LangChain.js)
	- 4.1.4 Raw SDK Implementation (Building Zero-Dependency Pipelines)
- **4.2 Grounded Generation & Prompt Engineering**
	- 4.2.1 System Prompting for Strict Context Adherence & Hallucination Prevention
	- 4.2.2 Inline Source Citations & Verifiable Attribution
	- 4.2.3 Handling Unanswerable Queries & Abstention Logic
	- 4.2.4 Structured Outputs (JSON Schema / Pydantic Enforcement)
- **4.3 Conversational Memory & State Management**
	- 4.3.1 Contextualizing Follow-Up Questions (History-Aware Retrievers)
	- 4.3.2 Short-Term Session Memory vs. Long-Term User Memory
- **4.4 Agentic RAG Patterns**
	- 4.4.1 Tool-Calling Retrievers & Multi-Source Federation
	- 4.4.2 Self-Reflective RAG (Self-RAG) & Corrective RAG (CRAG)
	- 4.4.3 Human-in-the-Loop (HITL) Verification Workflows
- **4.5 Practical Lab 4:** Building a Stateful, Citation-Backed Agentic RAG Pipeline with Corrective Fallback

### UNIT 5: Evaluation, Benchmarking & LLMOps Observability

- **5.1 Evaluation Dataset Engineering**
	- 5.1.1 Curating Golden Datasets (Question, Ground-Truth Context, Ground-Truth Answer)
	- 5.1.2 Automated Synthetic Test Data Generation
- **5.2 Quantitative RAG Evaluation Metrics**
	- 5.2.1 Retrieval Metrics: Hit Rate, MRR (Mean Reciprocal Rank), NDCG, Context Precision, Context Recall
	- 5.2.2 Generation Metrics: Faithfulness (Groundedness), Answer Relevance, Answer Correctness
	- 5.2.3 LLM-as-a-Judge Frameworks (Ragas, DeepEval, TruLens)
- **5.3 Production Tracing & Observability**
	- 5.3.1 Distributed Tracing of Retrieval & Generation Spans
	- 5.3.2 Monitoring Token Usage, Cost per Query, and Time-to-First-Token (TTFT)
	- 5.3.3 Observability Platforms (Langfuse, LangSmith, Arize Phoenix, OpenTelemetry)
- **5.4 Practical Lab 5:** Setting Up Automated Ragas Evaluation & End-to-End Query Tracing

### UNIT 6: Enterprise Security, Governance & Guardrails

- **6.1 Identity & Access Control**
	- 6.1.1 Document-Level Role-Based Access Control (RBAC) & Attribute-Based Access Control (ABAC)
	- 6.1.2 Syncing Enterprise Permissions (Okta / Active Directory) into Vector Metadata
- **6.2 Data Privacy & Compliance**
	- 6.2.1 PII Detection & Redaction Pipelines (Microsoft Presidio, AWS Comprehend)
	- 6.2.2 Encryption at Rest and in Transit; Zero-Data-Retention (ZDR) LLM Endpoints
- **6.3 AI Safety & Guardrails**
	- 6.3.1 Defending Against Direct & Indirect Prompt Injection in Retrieved Documents
	- 6.3.2 Topical Guardrails & Output Moderation (NeMo Guardrails, Guardrails AI, Llama Guard)
- **6.4 Practical Lab 6:** Enforcing Multi-Tenant RBAC Filtering & Prompt Injection Guardrails

### UNIT 7: Cloud Architecture, Scaling & Production Deployment

- **7.1 Backend API & Asynchronous Ingestion Architecture**
	- 7.1.1 Streaming APIs via Server-Sent Events (SSE) (FastAPI, NestJS)
	- 7.1.2 Event-Driven Document Ingestion Workers (Celery, BullMQ, Kafka, AWS SQS)
	- 7.1.3 Change Data Capture (CDC), File Hashing (SHA-256), and Incremental Upserts/Deletions
- **7.2 Performance & Cost Optimization (FinOps)**
	- 7.2.1 Semantic Caching (Redis / GPTCache)
	- 7.2.2 Prompt Caching & Model Routing (Small Models for Routing/Grading, Large Models for Synthesis)
	- 7.2.3 Vector Quantization & Storage Tiering
- **7.3 Cloud-Native RAG Reference Architectures**
	- 7.3.1 AWS Stack: Amazon Bedrock (Models & Knowledge Bases), OpenSearch Serverless / Aurora pgvector, ECS Fargate, S3 Event Notifications
	- 7.3.2 Azure Stack: Azure AI Foundry, Azure AI Search (Hybrid + Semantic Ranker), Azure Container Apps, Blob Storage
	- 7.3.3 GCP Stack: Vertex AI, AlloyDB (pgvector) / Vertex AI Search, Cloud Run, Cloud Storage
	- 7.3.4 Self-Hosted / Private Cloud Stack: vLLM / Ollama, Qdrant, PostgreSQL, Kubernetes
- **7.4 Practical Lab 7:** Containerizing & Deploying a Full-Stack Cloud RAG Service with Semantic Caching and Async Ingestion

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

Curated video walkthroughs for the RAG material in this phase (8.5.19, 8.6 and 8.11). Titles and channels were checked against YouTube's oEmbed metadata.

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

### Agent orchestration references

- IBM — What is AI agent orchestration?: https://www.ibm.com/think/topics/ai-agent-orchestration
- Kestra — Agentic Orchestration vs Orchestrating Agents: What's the Difference?: https://kestra.io/resources/ai/agentic-orchestration-vs-orchestrating-agents

