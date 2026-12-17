# Phase 8: AI Engineering

> [← Phase 7](Phase7.md) | [↑ FDE Index](../../README.md) | [Phase 9 →](Phase9.md)

## 8.1 Stage 1 · AI Engineering Foundations (Week 21)

> **Why:** ML literacy is the baseline every AI engagement is measured against - you need honest metrics before an LLM enters.
> **Can ignore:** the math derivations and proofs; intuition for linear algebra, probability and gradient descent is enough.
> **Prerequisite:** Phase 1 · Stages 1–2
> **Core technologies:** Python, NumPy, pandas, scikit-learn, Matplotlib
> **Hands-on deliverable:** Train and evaluate a classical ML baseline (e.g., churn classifier) with proper train/validation/test splits and a metrics report.

- **8.1.1** Math for AI
	- linear algebra (vectors, matrices, dot products, eigenvalues intuition)
	- probability and statistics (distributions, Bayes, expectation, variance)
	- calculus intuition (derivatives, chain rule, gradient descent)
- **8.1.2** Data manipulation
	- NumPy arrays and vectorization
	- pandas: loading, cleaning, joins and group-bys
	- exploratory analysis with Matplotlib/Seaborn
- **8.1.3** ML problem framing
	- supervised vs. unsupervised, classification vs. regression
	- semi-supervised and self-supervised learning
	- features, labels and data leakage
	- when a rule-based system beats ML
- **8.1.4** Classical ML with scikit-learn
	- train/validation/test splits and cross-validation
	- baselines: logistic regression, decision trees, gradient boosting
	- also SVM, k-NN, random forest and k-means clustering
	- time-series forecasting: baselines (naive, moving average), seasonality/trend decomposition, backtesting and horizon-aware metrics
	- metrics: accuracy, precision/recall, F1, ROC-AUC, RMSE
	- overfitting, regularization and hyperparameter search
- **8.1.5** FDE application
	- every AI engagement needs a baseline before an LLM; measure it
	- explainability matters to customers; simple models often win

## 8.2 Stage 2 · Deep Learning and Transformers (Week 22)

> **Why:** you can't debug, defend or price a model choice you don't understand underneath the API.
> **Can ignore:** training large models from scratch; focus on tokenization, attention basics and reading model cards critically.
> **Prerequisite:** Phase 1 · Stage 2; Phase 8 · Stage 1
> **Core technologies:** PyTorch, Hugging Face Transformers, Weights & Biases
> **Hands-on deliverable:** Train and evaluate a small transformer-based text classifier in PyTorch with tracked experiments.

- **8.2.1** Neural network fundamentals
	- tensors, layers, activation functions, loss functions
	- forward pass, backpropagation, optimizers, learning rate
- **8.2.2** Training engineering
	- data loaders, batching, GPU utilization
	- overfitting controls: dropout, early stopping, augmentation
- **8.2.3** Architecture landscape
	- MLPs, CNNs (vision), RNNs/LSTMs (sequence) and why attention won
	- object detection for vision: YOLO-family single-shot detectors, bounding boxes/IoU, and when detection beats classification
	- generative model families: VAEs, GANs, diffusion models and autoregressive transformers
- **8.2.4** Transformers
	- tokenization, embeddings, positional encoding
	- self-attention, multi-head attention, feed-forward blocks
	- encoder vs. decoder vs. encoder–decoder
- **8.2.5** Pretrained model workflows
	- Hugging Face pipelines, model hub and tokenizers
	- transfer learning and embedding extraction
	- model families in practice: Gemma (open-weights Google) alongside Gemini, Llama, Mistral and GPT-class models
	- framework landscape: PyTorch as the default, TensorFlow/Keras as the other major stack (read and port a Keras model, don't maintain both)
- **8.2.6** Experiment tracking
	- Weights & Biases runs, metrics and artifact versioning
- **8.2.7** FDE application
	- read model cards and benchmark claims critically
	- know when to train vs. when to call an API

## 8.3 Stage 3 · Data Ingestion and Cleaning (Week 23)

> **Why:** customer data arrives dirty, in legacy formats, through channels you don't control - everything downstream inherits its quality.
> **Can ignore:** exotic source systems until a customer has one; start with PDF/CSV/HTML plus one CDC source.
> **Prerequisite:** Phase 1 · Stage 5; Phase 2 · Stage 1; Phase 6 · Stage 4; Phase 7 · Stage 4
> **Core technologies:** pandas, Docling, Unstructured
> **Hands-on deliverable:** Build pluggable document adapters triggered by queue events that extract text, mask PII, and store rows.

- **8.3.1** Parsing PDFs/CSVs/HTML and Office documents
	- layout-aware extraction (tables, headers, code blocks, forms)
	- Office docs (Word/Excel/PowerPoint) alongside PDFs; OCR fallback for scanned documents
- **8.3.2** deduplication
	- exact-match hashing and near-duplicate detection
- **8.3.3** regex/NER PII redaction
	- masking vs. tokenization vaults (reversible de-identification)
- **8.3.4** idempotent batch/stream ETL pipelines
	- retries, checkpoints and exactly-once-by-key semantics
- **8.3.5** Metadata extraction
	- source document, section heading, page number, parent chunk ID
	- citation traceability and metadata filtering downstream
- **8.3.6** Incremental sync from customer systems
	- Change Data Capture (CDC) with Debezium
	- SFTP drops, object-storage events and queue-triggered ingestion
- **8.3.7** Data quality
	- schema validation and quarantine of malformed records
	- freshness, completeness and drift checks
- **8.3.8** FDE application
	- customer data arrives dirty, in legacy formats, through channels you do not control
	- adapters must be pluggable per customer and safe under retries
	- every stored row must trace back to its source document

## 8.4 Stage 4 · Data Labeling, Annotation & Active Learning (Week 24)

> **Why:** golden datasets and SME corrections are the only reliable way to measure AI quality.
> **Can ignore:** heavyweight annotation tooling at small volume - spreadsheets work until scale demands Label Studio or Argilla.
> **Prerequisite:** Phase 8 · Stage 3
> **Core technologies:** Label Studio, Argilla, Snorkel
> **Hands-on deliverable:** Set up an SME annotation workflow that captures human corrections on edge-case documents into a versioned dataset.

- **8.4.1** SME annotation guidelines
	- clear label schemas, examples and decision boundaries
- **8.4.2** inter-annotator agreement (Cohen's Kappa)
	- disagreement triage and adjudication
- **8.4.3** programmatic labeling
	- labeling functions and weak supervision
- **8.4.4** active learning feedback loops
	- uncertainty sampling to spend expert time where it matters
- **8.4.5** Golden dataset curation
	- representative samples, edge cases and adversarial examples
	- versioned datasets (Hugging Face datasets, DVC)
- **8.4.6** Annotation quality audits
	- spot-check re-annotation
	- label-schema evolution without breaking history
- **8.4.7** FDE application
	- the customer's domain experts are the labelers; respect their time
	- corrections on edge cases become a versioned data flywheel, not one-off fixes

## 8.5 Stage 5 · LLM APIs, Prompting & Structured Outputs (Week 25)

> **Why:** most FDE work is reliable, provider-agnostic LLM calls returning validated structured output.
> **Can ignore:** provider-specific quirks - the adapter abstracts them; never skip output validation.
> **Prerequisite:** Phase 1 · Stage 5; Phase 3 · Stage 3
> **Core technologies:** OpenAI API, Anthropic API, Google Gemini API, Instructor
> **Hands-on deliverable:** Build a provider-agnostic LLM adapter that classifies tickets and returns guaranteed Pydantic JSON objects.

- **8.5.1** Tokenization
- **8.5.2** context windows
- **8.5.3** temperature
- **8.5.4** system prompts
- **8.5.5** Strategy pattern for multi-LLM routing
- **8.5.6** JSON outputs
- **8.5.7** Foundation model selection
	- OpenAI API, Anthropic API, Google Gemini API (Google AI SDK / Vertex AI) and open-weight families (GPT/Claude/Gemini/Llama/Qwen class)
	- decision axes: task quality on domain data, cost per million tokens, data residency, latency, data retention/privacy commitments
	- provider-agnostic adapter contract: same prompt/schema/tests runnable across OpenAI, Gemini, and Anthropic
- **8.5.8** Prompt engineering
	- few-shot examples, decomposition, chain-of-thought
	- prompt versioning and regression checks
	- vibe coding / spec-driven development: natural-language specs → working prototypes with AI coding agents (Claude Code/Cursor), with review, tests and guardrails so speed does not replace engineering discipline
- **8.5.9** Structured output reliability
	- Pydantic schemas, Instructor, native JSON-schema modes
	- validation, retries and graceful fallback on malformed output
- **8.5.10** Streaming
	- Server-Sent Events (SSE) token streaming
	- incremental parsing of structured streams
- **8.5.11** Operational concerns
	- token accounting and cost estimation
	- rate limits, retries with exponential backoff
- **8.5.12** FDE application
	- model-agnostic adapters from day one; the model that starts an engagement rarely ships
	- the customer may prohibit certain providers; routing must be configurable
	- validate the same Pydantic schema against OpenAI, Gemini, and Anthropic before committing to a provider

## 8.6 Stage 6 · Vector Embeddings and Search (Week 26)

> **Why:** retrieval quality caps most RAG products; hybrid search plus reranking is the highest-return improvement.
> **Can ignore:** vector-store benchmarking at scale - pgvector is the default until a measurement says otherwise.
> **Prerequisite:** Phase 2 · Stages 1, 3; Phase 8 · Stages 3, 5
> **Core technologies:** pgvector, Qdrant, Pinecone (managed), Cohere Rerank
> **Hands-on deliverable:** Add a vector repository adapter in pgvector to run hybrid dense + keyword search with citations.

- **8.6.1** Dense embeddings
	- embedding model selection and domain evaluation
- **8.6.2** semantic chunking
	- 500–1000 tokens per chunk with 10–20% overlap for unstructured text
	- structure-aware chunking for contracts, tables and code
- **8.6.3** cosine similarity
- **8.6.4** HNSW indexing
	- index parameters and the recall/latency trade-off
- **8.6.5** BM25 keyword search
- **8.6.6** reranking
	- cross-encoder: retrieve ~50 candidates, rerank to the top 5
- **8.6.7** Hybrid retrieval
	- parallel dense + keyword search fused with Reciprocal Rank Fusion
- **8.6.8** Metadata filtering and access control
	- per-tenant / per-department filters enforced at query time
- **8.6.9** Retrieval evaluation
	- recall@k, MRR, nDCG on a labeled query set
- **8.6.10** Vector store selection
	- pgvector as the default under ~5M vectors when PostgreSQL already exists
	- Qdrant for latency-critical, metadata-heavy filtering; managed stores when the customer approves SaaS
	- Pinecone as the managed vector-DB option when the customer prefers zero-ops infra (namespace/tenant isolation, metadata filtering, cost vs. control trade-off)
	- library-first and lightweight stores: FAISS (in-process ANN index, no server), Chroma (local/dev-friendly embedded store), Weaviate (schema'd, hybrid search, managed option) — choose by ops model, hybrid-search need and scale
- **8.6.11** FDE application
	- hybrid search and reranking are the highest-return improvements
	- citations back to source chunks are a product requirement, not a nice-to-have
	- choose managed (Pinecone) vs. self-hosted (pgvector/Qdrant) on residency, budget and ops ownership, not novelty

## 8.7 Stage 7 · Tool Calling, MCP & Agent Workflows (Weeks 27–28)

> **Why:** agents are how AI reaches customer systems and takes real actions safely.
> **Can ignore:** heavy agent frameworks for simple chains - earn complexity from the problem.
> **Prerequisite:** Phase 3 · Stage 3; Phase 8 · Stages 5, 6
> **Core technologies:** MCP Python SDK / FastMCP, JSON-RPC, LangGraph, LangChain
> **Hands-on deliverable:** Build a multi-step agent using the State pattern that searches docs, calls SQL tools through an MCP server, and pauses for approval.

- **8.7.1** JSON schema function calling
- **8.7.2** safe read/write tool execution
	- permission boundaries and human approval for destructive writes
- **8.7.3** Model Context Protocol (MCP) server architecture
	- clients vs. servers; stdio and streamable HTTP transports
	- primitives: tools, resources, prompts
	- protocol landscape: MCP (tools/resources) vs. A2A and ACP (agent-to-agent) vs. plain APIs
	- MCP as an AI-connector pattern: expose customer systems as reusable, permissioned connectors/tools (read for data, write for actions)
	- FastMCP (Python) for quickly standing up tool/action servers; low-level MCP SDK when fine-grained transport/session control is needed
- **8.7.4** Tool design for agents
	- narrow, idempotent, well-described tools
	- structured errors the model can recover from
- **8.7.5** Directed cyclic graphs
- **8.7.6** state machines
- **8.7.7** conditional routing
- **8.7.8** reflection loops
- **8.7.9** human-in-the-loop interrupts
- **8.7.10** Durable execution
	- checkpoints and resume after failure
	- long-running jobs with approval gates
- **8.7.11** Memory
	- short-term conversation state vs. long-term episodic memory
	- memory as a retrieval problem
- **8.7.12** Complexity ladder
	- linear chain with tool calls → state machine → multi-agent
	- earn complexity from the problem, not from the framework
- **8.7.13** Agentic AI patterns
	- ReAct loop (reason → act → observe)
	- planning and task decomposition
	- subagents, handoffs and delegation
	- agent skills as reusable capabilities (Skills.md: scoped permissions, token-efficient context)
	- sandboxed code execution
	- computer use: vision-driven browser and desktop automation
	- supervised vs. autonomous operation modes
- **8.7.14** Agent guardrails
	- iteration and budget caps, timeouts, allowed-tool lists
- **8.7.15** Agent evaluation
	- trajectory-level evals: right steps, not just the right answer
- **8.7.16** FDE application
	- framework selection: LangChain/LangGraph for chains and durable stateful graphs, LlamaIndex for data-centric RAG, Pydantic AI for provider-agnostic typed agents, no framework for simple pipelines
	- consuming existing MCP servers (Slack, GitHub, Jira, databases) vs. building custom servers around proprietary customer APIs
	- the customer's audit and approval requirements often decide the architecture
	- design connectors with least-privilege scopes, auditable tool calls, and versioned schemas so they can be reused across agents and Copilot surfaces
	- enterprise connector targets: the same read/write tool pattern applies to workflow platforms (Appian-style), ERP suites, CRM/deal platforms (DealCloud, Backstop CRM-style), data warehouses (Snowflake) and Graph DBs — prefer existing client APIs and minimise custom build

## 8.8 Stage 8 · AI Architecture (Week 29)

> **Why:** architecture decisions get challenged in security reviews and renewals; ADRs are how FDEs defend them.
> **Can ignore:** nothing outright - but deep-dive only the alternatives actually in play for the engagement.
> **Prerequisite:** Phase 7 · Stage 4; Phase 8 · Stages 4–7
> **Core technologies:** Mermaid, Neo4j (GraphRAG), LangGraph
> **Hands-on deliverable:** Draft an AI Architecture Decision Record (ADR) comparing single-agent RAG vs. multi-agent supervisor routing.

- **8.8.1** RAG vs. Fine-Tuning vs. Long-Context matrix
- **8.8.2** Multi-Agent Supervisor/Swarm topologies
- **8.8.3** GraphRAG & knowledge graphs
	- entities/nodes, typed relationships/edges, entity resolution; metadata and semantic modeling (property graphs like Neo4j vs. RDF/triplestores)
	- graph construction/ingestion, traversal queries, semantic search and multi-hop retrieval; GraphRAG vs. vector-RAG trade-offs
	- see [[FDE/Phase8/KnowledgeGraph|Knowledge Graph note]]
- **8.8.4** memory hierarchies
- **8.8.5** Capability escalation ladder
	- prompt engineering → RAG → fine-tuning → distillation
	- escalate only when the cheaper rung has plateaued
- **8.8.6** Model routing and cascading
	- small-to-frontier routing, fallbacks and cost caps
- **8.8.7** Trade-off analysis
	- latency, cost per resolution, data residency, accuracy, operability
- **8.8.8** Build vs. buy
	- AI gateway, vector store, eval platform, observability
- **8.8.9** Knowing when RAG hits a ceiling
- **8.8.10** Hybrid pattern
	- fine-tune for style and format, layer RAG for fresh facts
- **8.8.11** Intent routing: RAG vs. MCP vs. workflow — the defining hybrid-orchestration decision for an agentic platform
	- knowledge/natural-language questions → retrieve from RAG (grounded answers with citations)
	- actions or live/authoritative data → call MCP tools (read and write, with approval gates)
	- deterministic, high-volume or rule-bound requests → a fixed workflow/state machine (no LLM in the hot path)
	- classify intent with a cheap router (rules / embedding classifier / small LLM), use confidence thresholds, and fall back to clarification or human hand-off on low confidence
	- escalate along the ladder (workflow → RAG → tool/action → model) only as needed; do not over-orchestrate — earn complexity from the problem
	- record the routing decision and rationale in the ADR; keep routes configurable per client
- **8.8.12** Intent Resolver pattern (worked example: intent classification)
	- embedding-based routing and semantic-similarity matching over a labeled intent set; extract typed entities into a structured JSON contract (e.g. provider names, specialties, product codes)
	- calibrate confidence thresholds on a held-out set — raw cosine scores are not probabilities; define the abstain/clarify band explicitly
	- small-LLM fallback for low-confidence or ambiguous queries; graceful degradation to a safe default; timeout handling
	- see [[FDE/syllabus/Phase20|Phase 20]] for the healthcare provider-recommendation application
- **8.8.13** Specialty/domain reasoning engine pattern (hybrid deterministic + LLM)
	- deterministic rules grounded in a domain taxonomy as the first, auditable layer; LLM reasoning only for cases the rules cannot resolve
	- multi-class handling and controlled clarification: ask one targeted question instead of guessing when several routes fit
	- structured JSON output contracts, confidence gates and fail-safe responses at every handoff
- **8.8.14** FDE application
	- architecture decisions are written as ADRs with alternatives and rationale
	- every customization proposal first shows RAG and long-context baselines
	- lead architecture across all AI layers (RAG, MCP connectors, orchestration) as the client's primary technical interface; guide offshore AI/ML and data engineers while leveraging existing client APIs to minimise custom build

## 8.9 Stage 9 · Model Customization (Week 30)

> **Why:** when RAG plateaus you need a credible next rung; the ladder prevents premature fine-tuning.
> **Can ignore:** actually training adapters until a project justifies it - the concepts and the eval gate are what matter.
> **Prerequisite:** Phase 1 · Stage 2; Phase 8 · Stages 4–5, 8
> **Core technologies:** Hugging Face PEFT, Unsloth, vLLM
> **Hands-on deliverable:** Fine-tune a small open-weights model (e.g., Llama/Qwen) on your Stage 4 annotated dataset, benchmarking vs. base.

- **8.9.1** Fine-tuning strategy
	- full fine-tuning vs. PEFT; when each is justified
- **8.9.2** LoRA / QLoRA parameter-efficient fine-tuning
	- rank, alpha and target modules; adapters as versioned artifacts
- **8.9.3** Alignment: RLHF vs. DPO
	- RLHF: reward model plus PPO
	- DPO: preference pairs without a separate reward model
- **8.9.4** Synthetic dataset curation
	- deduplication, contamination checks, train/validation/test hygiene
- **8.9.5** Distillation
	- open-weight teacher only; closed-model distillation violates provider terms
- **8.9.6** Evaluation of fine-tuned models
	- benchmark against base on the golden eval set before shipping
	- watch for catastrophic forgetting
- **8.9.7** Quantization and serving
	- 4-bit/8-bit serving, vLLM inference, GPU sizing
	- when self-hosting pays off
- **8.9.8** FDE application
	- fine-tuning is rarely the first move; justify it against cost, data volume and maintenance burden
	- adapters ship behind the same eval gate as prompts

## 8.10 Stage 10 · Agentic AI Concepts (Week 31)

> **Why:** design reviews and customer conversations demand precise vocabulary for what agents can and cannot do.
> **Can ignore:** academic taxonomies and history - keep only what changes a design decision.
> **Prerequisite:** Phase 8 · Stages 5–8
> **Core technologies:** Mermaid, LLM APIs
> **Hands-on deliverable:** Write a one-page agent design brief: for a customer workflow, choose an agent architecture (single vs. multi-agent) and justify it against a fixed pipeline, including a safety and oversight plan.

- **8.10.1** Agentic AI foundations
	- what makes a system agentic: goals, initiative, persistence, adaptation
	- traditional AI vs. autonomous systems vs. agentic AI
	- narrow vs. general AI (weak vs. strong AI); where today's agents sit
	- when an agent beats a fixed pipeline – and when it doesn't
- **8.10.2** Agent concepts and types
	- goals, planning, self-reflection, situatedness
	- agent taxonomies: reactive, deliberative, BDI, hybrid
- **8.10.3** Planning and task decomposition
	- classical planning: state-space search and operator schemas
	- hierarchical task networks (HTN) for decomposition
- **8.10.4** Agent memory
	- memory types: working, episodic, semantic, procedural
	- memory as a retrieval and context-engineering problem
- **8.10.5** Reasoning, uncertainty and meta-cognition
	- symbolic vs. statistical reasoning; hybrid architectures
	- decision-making under uncertainty; confidence estimation and calibration
	- self-reflection and meta-cognition as guardrail inputs
- **8.10.6** Agent architectures
	- Belief-Desire-Intention (BDI)
	- RAG as an agent architecture
	- LLM-based agent frameworks
	- symbolic vs. sub-symbolic trade-offs
	- cognitive architectures (SOAR, ACT-R) as reference models
- **8.10.7** Multi-agent coordination
	- MAS topologies, roles and coordination
	- communication, handoffs and delegation
	- game-theoretic framing of agent interaction
- **8.10.8** Safety, governance and oversight
	- value misalignment and specification gaming
	- interpretability, value learning and corrigibility
	- fairness, bias and transparency requirements
	- oversight and governance of autonomous agents
	- technical risks and mitigation
- **8.10.9** Application domains and decision safety
	- robotics, education and large-scale automation
	- autonomous vehicles and decision safety
	- high-stakes domains (healthcare, finance): deterministic rule gates that override probabilistic reasoning — e.g. red-flag detection on every interaction with emergency routing away from the normal path (see [[FDE/syllabus/Phase20|Phase 20]])
- **8.10.10** FDE application
	- pick the simplest architecture that satisfies the workflow
	- map the safety and oversight topics to the customer's risk review

## 8.11 Stage 11 · AI Agentic Workflows (Week 32)

> **Why:** this is the implementation layer that turns agent concepts into shipped, evaluated workflows.
> **Can ignore:** patterns outside the current project's scope - consult the catalogue per project.
> **Prerequisite:** Phase 8 · Stages 5–10
> **Core technologies:** Python, LLM APIs, MCP Python SDK, LangGraph
> **Hands-on deliverable:** Build a small agentic RAG assistant following the handbook's progression (simple agent → context engineering → MCP tools → multimodal RAG), recording which pattern each iteration implements and an eval result per iteration.

- **8.11.1** Agentic workflows vs. traditional automation
	- RPA and rule-based pipelines: static decision trees, predefined responses
	- agentic workflows: dynamic, multistep and iterative, adapting to real-time data and unexpected conditions
	- pre-planned (AOT) vs. dynamic (JIT) workflows: determinism vs. adaptability
	- when a deterministic pipeline is the right answer
- **8.11.2** The agentic workflow loop
	- understand the problem → execute steps → adaptive tool use → iterate on results → finalize and learn
	- worked example: multi-step IT troubleshooting vs. a rule-based support chatbot
- **8.11.3** Components of agentic workflows
	- LLM core and its parameters (e.g., temperature)
	- tools: external datasets, web search, APIs
	- feedback mechanisms: human-in-the-loop and agent-to-agent
	- prompt engineering: chain-of-thought, few-shot, self-reflection
	- multi-agent collaboration with specialized roles
	- integrations: data integration and orchestration frameworks (LangGraph, LangChain Agents, crewAI, AutoGen, BeeAI)
	- how the multi-agent frameworks differ: LangGraph (graph/state machine), CrewAI (role-based crews), AutoGen (conversational multi-agent), LangChain Agents (tool-driven chains) — pick per problem, not preference
- **8.11.4** The handbook's design-pattern catalogue
	- map each pattern to a concrete implementation
- **8.11.5** Implementation guidelines
	- start from the simplest pattern that works
- **8.11.6** When not to use an agent
	- cost, latency and reliability arguments against agency
- **8.11.7** Context engineering for agents
- **8.11.8** Simple → advanced agentic systems
	- the agentic harness: RAG, orchestration, observability, tools and skills
- **8.11.9** Agentic RAG and multimodal agents
	- multi-agent RAG: router, supervisor and corrective RAG patterns
- **8.11.10** Deploying, monitoring and evaluating agentic systems
	- trajectory evals and production telemetry
- **8.11.11** Agent infrastructure and observability
	- agent gateways, sandboxed execution, queues and scaling
	- scaling agents: infrastructure scaling plus per-agent execution-environment scaling
	- monitoring agents: host and infrastructure telemetry plus the agent's internal execution environment
	- observability: traces and spans, token/cost telemetry, drift and hallucination monitoring
- **8.11.12** FDE application
	- use the pattern catalogue to justify agent architecture choices in ADRs
	- treat the handbook as a conceptual lens; validate its patterns against your Stage 7 implementation and evals

## 8.12 Stage 12 · AI SDLC (Week 33)

> **Why:** the AI lifecycle changes the SDLC - data is a dependency, evals replace unit tests, model upgrades are releases - and FDEs must speak both languages to customers.
> **Can ignore:** org-specific RACI details; what matters is the artifact each phase produces and the gate that blocks promotion.
> **Prerequisite:** Phase 8 · Stages 3–11
> **Core technologies:** GitHub Actions, RAGAS, Docker, ADRs
> **Hands-on deliverable:** Take your Stage 7 agent and write its full AI-SDLC delivery packet: intent spec, eval report, release plan (shadow → canary → rollout) and operational runbook.

- **8.12.1** AI SDLC vs. classic SDLC
	- what changes: data as a dependency, probabilistic outputs, model upgrades as releases
	- evals instead of unit tests; drift instead of bit-rot
- **8.12.2** Lifecycle phases
	- discovery and intent → data → build → evaluate → release → operate → retire
	- gates between phases and who signs each one
- **8.12.3** Artifacts per phase
	- intent spec, data card, model card, ADR, eval report, runbook
- **8.12.4** Eval-driven development
	- golden sets and regression gates; eval-gated CI/CD
- **8.12.5** Release strategy
	- dev/staging/prod; shadow mode → canary → progressive rollout
	- rollback plan for model and prompt changes
- **8.12.6** Responsible AI gates
	- security review, PII handling, bias and fairness checks, governance sign-off
- **8.12.7** Roles and RACI
	- FDE, ML engineer, data engineer, security, customer SME
- **8.12.8** Agentic SDLC
	- agents across the dev lifecycle: spec-driven development, AI IDEs, agent review loops
	- enterprise AI tools in daily delivery: GitHub Copilot / Microsoft 365 Copilot / GenAI platforms for coding, code review, documentation, analysis, and productivity workflows
	- guardrails: human review, secret/PII handling, license/IP checks, and prompt/log retention policies for AI-assisted work
- **8.12.9** The XOps landscape
	- DevOps and DataOps: delivery automation; pipeline reliability, lineage and RAG chunking
	- MLOps and ModelOps: experiment tracking, model registry, drift detection, retraining; cross-team governance and audit
	- LLMOps and GenAIOps (FMOps): prompt versioning, retrieval evals, hallucination checks; multimodal serving, GPU orchestration, content safety
	- AgentOps: trajectory tracing, tool-call telemetry, loop limits, memory state, HITL gates
	- AIOps: log correlation, anomaly detection, root-cause analysis, automated incident remediation
	- AISecOps: prompt-injection defense, PII redaction, jailbreak guardrails, RBAC tool permissions
	- AI FinOps (TokenOps): token tracking, dynamic model routing, caching, quota limits, cost per resolved task
- **8.12.10** How the disciplines stack
	- foundation layer: DevOps, DataOps and AIOps
	- model layer: MLOps, ModelOps, LLMOps and GenAIOps
	- autonomy layer: AgentOps
	- cross-cutting controls: AISecOps and AI FinOps
	- Phase 8 owns this map; Phases 12, 15 and 16 own the security, cost and observability deep-dives
- **8.12.11** Model deployment & MLOps pipeline (hands-on)
	- model registry (MLflow/W&B), prompt/model artifact versioning, eval-gated promotion
	- containerized model/agent serving (Docker/Kubernetes, vLLM/LiteLLM) with rollback
	- deliverable: CI/CD pipeline that versions prompt+model, runs golden/RAGAS evals, deploys to staging → prod, and can roll back
- **8.12.12** DevSecOps: embed security, compliance and governance controls in every SDLC gate
	- shift-left security automation: SAST/DAST, dependency and SBOM scanning, secret scanning, policy-as-code
	- compliance-driven development: evidence and approvals as pipeline gates, linked to the responsible-AI gates (8.12.6) and AISecOps (8.12.9) — see [[FDE/syllabus/Phase12|Phase 12]] and [[FDE/Phase13/DevSecOps|DevSecOps]]
	- no promotion without security, license/IP and governance sign-off
- **8.12.13** Emerging-technology evaluation
	- maintain a tech radar (adopt / trial / assess / hold) for new AI tools, models and frameworks
	- run time-boxed evaluations with explicit success criteria and a publish/decide step; avoid novelty-driven adoption
- **8.12.14** FDE application
	- map your engagement to the customer's SDLC gates: design review, security review, UAT, go-live
	- every AI deliverable needs its eval report and runbook before handover
	- measure AI-adoption impact (cycle time, defect rate, PR lead time) and publish a developer enablement playbook for the customer team
	- mentor teams on AI-assisted development tools, coding copilots, automated testing and intelligent workflow automation

## 8.13 Stage 13 · AI Connectors, Plugins & Copilot Extensions (Week 34)

> **Why:** FDEs are often hired to ship AI connectors and reusable plugins/extensions that bring GenAI into enterprise tools developers already use.
> **Can ignore:** platform-specific marketplace publishing steps until a customer targets that platform; focus on secure contract, auth, and lifecycle.
> **Prerequisite:** Phase 3 · Stage 3; Phase 5 · Stages 1, 5; Phase 8 · Stages 5, 7, 12
> **Core technologies:** MCP Python SDK / FastMCP, GitHub Copilot Extensions/Agent Skills, Microsoft 365 Copilot (Graph connectors/actions/Teams app manifest), OpenAI Actions/Apps SDK, OAuth2/OIDC, Secret Managers
> **Hands-on deliverable:** Build one reusable AI connector (MCP server + REST action) and expose it as a GitHub Copilot extension/skill and a Microsoft 365 Copilot/Teams-compatible action, with OAuth2, audit logs, versioned schema, and an enablement README.

- **8.13.1** Connector & extension concepts
	- AI connector vs. plugin vs. extension vs. agent skill vs. action/tool
	- manifest/schema contract (inputs, outputs, errors, auth, permissions)
	- versioning, backward compatibility, deprecation and tenant configuration
- **8.13.2** Microsoft 365 Copilot & enterprise platform integrations
	- Microsoft 365 Copilot extensibility: Graph connectors, plugins/actions, Teams message extension/agent surfaces
	- grounding on enterprise data (SharePoint/OneDrive/ServiceNow/Jira/SQL) with permission trimming
	- admin consent, tenant policies, data boundary and compliance review
- **8.13.3** GitHub Copilot extensions & developer-tool integrations
	- GitHub Copilot extensions/skills, chat participants, repo/context grounding
	- integrating AI into SDLC workflows: PR review, issue triage, docs generation, test generation, CI failure analysis
	- safe tool use: read-only by default, explicit approval for writes
- **8.13.4** Reusable connector engineering
	- REST/GraphQL/webhook/MCP adapters behind a stable domain interface
	- idempotency, retries, rate limits, pagination, DLQ/replay, schema mapping
	- connector observability: structured logs, traces, usage/cost metrics, health checks
	- FastMCP for rapid Python MCP servers; low-level SDK when custom transports/sessions are needed
	- enterprise connector targets in client estates: workflow platforms (Appian-style), ERP suites, CRM/deal platforms (DealCloud, Backstop CRM-style), data warehouses (Snowflake) and Graph DBs — apply the same auth / schema-mapping / read-vs-write-scope / least-privilege pattern to each, preferring existing APIs over custom build
	- Snowflake as an AI data platform: least-privilege roles/role-transfer, semantic layer and business metadata, structured retrieval and query-backed tools, result-to-context grounding, caching/cost governance; see [[FDE/syllabus/Phase21|Phase 21]]
- **8.13.5** Security & lifecycle management
	- OAuth 2.0/OIDC, scoped tokens, least privilege, secret rotation, workload identity
	- secure credential management (vault-backed secrets, no hardcoded keys, scanning)
	- integration lifecycle: sandbox → pilot → rollout, versioned releases, deprecation, support/runbook
- **8.13.6** FDE application
	- package field-built integrations as reusable core connectors, not one-off scripts
	- provide docs, sample prompts, troubleshooting, and enablement sessions for dev teams adopting the connector

## 8.14 Stage 14 · Real-Time Multimodal & Voice AI (Week 37)

> **Why:** real-time voice and vision are how AI reaches the phone call, the meeting and the camera - latency is the product.
> **Can ignore:** training speech/vision models themselves; integrate providers and focus on the streaming pipeline.
> **Prerequisite:** Phase 8 · Stage 3; Phase 9 · Stage 2
> **Core technologies:** LiveKit / Pipecat, Deepgram, WebSockets
> **Hands-on deliverable:** Build a sub-500ms real-time voice/vision assistant that answers queries over your knowledge base with interruption handling.

- **8.14.1** Low-latency WebSockets / WebRTC
- **8.14.2** streaming Speech-to-Text (STT)
- **8.14.3** Text-to-Speech (TTS)
- **8.14.4** barge-in interruption
- **8.14.5** vision parsing

## Reference

| Sr  | Name                                                                      | Author                       | URL                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --- | ------------------------------------------------------------------------- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | The Agentic AI Handbook: Concepts, Design Patterns, and Future Directions | Kaushik Bar                  | [SSRN paper page](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5980914) |
| 2   | What are agentic workflows? | Anna Gutowska, Cole Stryker | https://www.ibm.com/think/topics/agentic-workflows |
| 3   | Agentic AI concept map (Instagram) | aifolksorg | https://www.instagram.com/p/DanfURUvmS6/ |
| 4   | AI Agents - article series (Medium list) | 0s & 1s - All About Software | https://medium.com/@0s.and.1s/list/agentic-ai-669a20b6e38b |
| 5   | What is artificial intelligence (AI)?                                     | Cole Stryker, Eda Kavlakoglu | https://www.ibm.com/think/topics/artificial-intelligence                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |