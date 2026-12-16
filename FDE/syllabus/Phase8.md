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
	- generative model families: VAEs, GANs, diffusion models and autoregressive transformers
- **8.2.4** Transformers
	- tokenization, embeddings, positional encoding
	- self-attention, multi-head attention, feed-forward blocks
	- encoder vs. decoder vs. encoder–decoder
- **8.2.5** Pretrained model workflows
	- Hugging Face pipelines, model hub and tokenizers
	- transfer learning and embedding extraction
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

- **8.3.1** Parsing PDFs/CSVs/HTML
	- layout-aware extraction (tables, headers, code blocks, forms)
	- OCR fallback for scanned documents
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
> **Core technologies:** OpenAI API, Anthropic API, Instructor
> **Hands-on deliverable:** Build a provider-agnostic LLM adapter that classifies tickets and returns guaranteed Pydantic JSON objects.

- **8.5.1** Tokenization
- **8.5.2** context windows
- **8.5.3** temperature
- **8.5.4** system prompts
- **8.5.5** Strategy pattern for multi-LLM routing
- **8.5.6** JSON outputs
- **8.5.7** Foundation model selection
	- GPT-class, Claude-class, Gemini-class and open-weight families
	- decision axes: task quality on domain data, cost per million tokens, data residency, latency
- **8.5.8** Prompt engineering
	- few-shot examples, decomposition, chain-of-thought
	- prompt versioning and regression checks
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

## 8.6 Stage 6 · Vector Embeddings and Search (Week 26)

> **Why:** retrieval quality caps most RAG products; hybrid search plus reranking is the highest-return improvement.
> **Can ignore:** vector-store benchmarking at scale - pgvector is the default until a measurement says otherwise.
> **Prerequisite:** Phase 2 · Stages 1, 3; Phase 8 · Stages 3, 5
> **Core technologies:** pgvector, Qdrant, Cohere Rerank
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
- **8.6.11** FDE application
	- hybrid search and reranking are the highest-return improvements
	- citations back to source chunks are a product requirement, not a nice-to-have

## 8.7 Stage 7 · Tool Calling, MCP & Agent Workflows (Weeks 27–28)

> **Why:** agents are how AI reaches customer systems and takes real actions safely.
> **Can ignore:** heavy agent frameworks for simple chains - earn complexity from the problem.
> **Prerequisite:** Phase 3 · Stage 3; Phase 8 · Stages 5, 6
> **Core technologies:** MCP Python SDK, JSON-RPC, LangGraph
> **Hands-on deliverable:** Build a multi-step agent using the State pattern that searches docs, calls SQL tools through an MCP server, and pauses for approval.

- **8.7.1** JSON schema function calling
- **8.7.2** safe read/write tool execution
	- permission boundaries and human approval for destructive writes
- **8.7.3** Model Context Protocol (MCP) server architecture
	- clients vs. servers; stdio and streamable HTTP transports
	- primitives: tools, resources, prompts
	- protocol landscape: MCP (tools/resources) vs. A2A and ACP (agent-to-agent) vs. plain APIs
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
	- framework selection: LangGraph for durable stateful graphs, LlamaIndex for data-centric RAG, Pydantic AI for provider-agnostic typed agents, no framework for simple pipelines
	- consuming existing MCP servers (Slack, GitHub, Jira, databases) vs. building custom servers around proprietary customer APIs
	- the customer's audit and approval requirements often decide the architecture

## 8.8 Stage 8 · AI Architecture (Week 29)

> **Why:** architecture decisions get challenged in security reviews and renewals; ADRs are how FDEs defend them.
> **Can ignore:** nothing outright - but deep-dive only the alternatives actually in play for the engagement.
> **Prerequisite:** Phase 7 · Stage 4; Phase 8 · Stages 4–7
> **Core technologies:** Mermaid, Neo4j (GraphRAG), LangGraph
> **Hands-on deliverable:** Draft an AI Architecture Decision Record (ADR) comparing single-agent RAG vs. multi-agent supervisor routing.

- **8.8.1** RAG vs. Fine-Tuning vs. Long-Context matrix
- **8.8.2** Multi-Agent Supervisor/Swarm topologies
- **8.8.3** GraphRAG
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
- **8.8.11** FDE application
	- architecture decisions are written as ADRs with alternatives and rationale
	- every customization proposal first shows RAG and long-context baselines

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
	- integrations: data integration and orchestration frameworks (LangGraph, crewAI, BeeAI)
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
	- Phase 8 owns this map; Phases 13, 16 and 17 own the security, cost and observability deep-dives
- **8.12.11** FDE application
	- map your engagement to the customer's SDLC gates: design review, security review, UAT, go-live
	- every AI deliverable needs its eval report and runbook before handover

## Reference

| Sr  | Name                                                                      | Author                       | URL                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --- | ------------------------------------------------------------------------- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | The Agentic AI Handbook: Concepts, Design Patterns, and Future Directions | Kaushik Bar                  | [SSRN paper page](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5980914) |
| 2   | What are agentic workflows? | Anna Gutowska, Cole Stryker | https://www.ibm.com/think/topics/agentic-workflows |
| 3   | Agentic AI concept map (Instagram) | aifolksorg | https://www.instagram.com/p/DanfURUvmS6/ |
| 4   | AI Agents - article series (Medium list) | 0s & 1s - All About Software | https://medium.com/@0s.and.1s/list/agentic-ai-669a20b6e38b |
| 5   | What is artificial intelligence (AI)?                                     | Cole Stryker, Eda Kavlakoglu | https://www.ibm.com/think/topics/artificial-intelligence                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |