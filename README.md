# FDE Syllabus

> [← FDE](FDE/FDE.md) | [↑ FDE Index](README_old.md) | [Foundation & learn languages →](FDE/Phase1/Foundation%20%26%20learn%20languages.md)

This is the definitive **8-Phase, 46-Stage Forward Deployed Engineer (FDE) Master Syllabus**. It covers field execution, annotation, adversarial security, and stakeholder communication in strict prerequisite order.

## How to use this syllabus
- Follow the phases in order — each stage lists a **prerequisite check**.
- Treat each **hands-on build deliverable** as the graduation gate for that stage.
- Mark stages you have already completed, then build a compressed schedule for the remaining ones.

## Table of contents at glance

- [Phase 1: Core Software Foundations](#phase-1-core-software-foundations-weeks-15)
- [Phase 2: Database Engineering](#phase-2-database-engineering)
- [Phase 3: Backend Engineering](#phase-3-backend-engineering-weeks-911)
- [Phase 4: Frontend Engineering](#phase-4-frontend-engineering)
- [Phase 5: Legacy Integration](#phase-5-legacy-integration-week-12)
- [Phase 6: Distributed Systems](#phase-6-distributed-systems)
- [Phase 7: Multi-Cloud Architecture](#phase-7-multi-cloud-architecture)
- [Phase 8: Applied AI](#phase-8-applied-ai)
- [Phase 9: Rapid Prototyping](#phase-9-rapid-prototyping)
- [Phase 10: Multimodal](#phase-10-multimodal)
- [Phase 11: Verification](#phase-11-verification)
- [Phase 12: Resilience](#phase-12-resilience)
- [Phase 13: Security and Governance](#phase-13-security-and-governance)
- [Phase 14: Cloud-Native Deployment](#phase-14-cloud-native-deployment)
- [Phase 15: Rollouts](#phase-15-rollouts)
- [Phase 16: FinOps](#phase-16-finops)
- [Phase 17: Observability](#phase-17-observability)
- [Phase 18: Client Execution](#phase-18-client-execution)
- [Phase 19: Communication](#phase-19-communication)
- [Phase 20: Productization](#phase-20-productization)

## Master FDE Syllabus: Sequential Tracks, Job Roles, SDLC & AI-SDLC

> Stage numbers in this table follow the sequential P1–P20 order and can differ from the global stage numbers used in the phase tables below (where Frontend topics are F1–F5).

| Track | Phase & Stage | Singular Focus Area | SDLC Alignment | AI-SDLC Alignment | Core Technologies & Deliverable | Job Roles |
|---|---|---|---|---|---|---|
|**Track 1: Foundations**|**P1 · Stage 1** · _Core Foundations_|**Terminal and Version Control**|**Environment & SCM Setup:** Repo branching, SSH, CI branch protection|**Agentic Repo Setup:** Versioned specs (`intent.md`), repo rules (`CLAUDE.md`)|`Linux CLI`, `Bash`, `Git`, `GitHub` — Multi-branch repo setup.|Software Engineer, Data Engineer, DB Developer|
|**Track 1: Foundations**|**P1 · Stage 2** · _Core Foundations_|**Core Python Programming**|**Implementation:** OOP, `async/await`, type hints, data validation|**Agent Runtime Base:** Async tool execution, Pydantic structured schemas|`Python 3.12+`, `pydantic`, `uv` — Async CLI JSON parser.|Software Engineer, Data Engineer, DB Developer|
|**Track 1: Foundations**|**P1 · Stage 3** · _Core Foundations_|**DSA and Live Debugging**|**Coding & Maintenance:** Algorithmic efficiency, memory/CPU profiling|**Pipeline Forensics:** Debugging async agent loops, token/memory leaks|`cProfile`, `pdb`, LeetCode — 30 DSA problems + live bug patch.|Software Engineer, Data Engineer, DB Developer|
|**Track 1: Foundations**|**P1 · Stage 4** · _Core Foundations_|**Coding Principles**|**Low-Level Design:** SOLID, DRY, KISS, Separation of Concerns|**Modular AI Code:** Decoupling prompts, tools, and business rules via `Protocol`|`Python abc`, `Protocol`, `typing` — SOLID parser refactor.|Software Engineer, Data Engineer, DB Developer|
|**Track 1: Foundations**|**P1 · Stage 5** · _Core Foundations_|**Coding Design Patterns**|**Design Patterns:** Strategy, Factory, Adapter, Repository, DI|**Pluggable AI Abstractions:** Multi-LLM Strategy, Vector Repository, Cache Decorator|`abc`, `dependency-injector` — Pluggable storage/parser layer.|Software Engineer, Data Engineer, DB Developer|
|**Track 1: Foundations**|**P2 · Stage 6** · _Database Eng._|**Relational SQL**|**Data Layer:** Joins, CTEs, window functions, query plan tuning|**Metadata & Telemetry Queries:** Pre-filtering ACLs, token/cost SQL analytics|`SQL` — 15 analytical reporting SQL queries.|Software Engineer, Data Engineer, DB Developer|
|**Track 1: Foundations**|**P2 · Stage 7** · _Database Eng._|**PostgreSQL Database Design**|**Database Design:** 3NF schemas, B-tree/GIN indexes, ACID, migrations|**Unified Operational + Vector Store:** Hybrid relational + `pgvector` state tables|`PostgreSQL`, `Alembic` — Multi-tenant schema + migrations.|Software Engineer, Data Engineer, DB Developer|
|**Track 1: Foundations**|**P2 · Stage 8** · _Database Eng._|**Database Types and Selection**|**Data Architecture:** CAP theorem, RDBMS vs. Document, KV, Columnar|**AI Memory & Retrieval Stores:** Vector DBs, GraphRAG stores, Redis semantic cache|`PostgreSQL`, `MongoDB`, `Redis`, `Neo4j`, `ClickHouse` — Polyglot ADR.|Software Engineer, Data Engineer, DB Developer|
|**Track 2: App Dev**|**P3 · Stage 9** · _Backend Eng._|**Software Design (LLD)**|**Detailed Design:** DDD aggregates, DTOs, domain exception hierarchies|**Agent Domain Modeling:** State objects, tool input/output DTO contracts|`Python`, `UML / Mermaid` — LLD doc + Domain/Repository layer.|Backend, Frontend, Full-Stack, Integration Eng.|
|**Track 2: App Dev**|**P3 · Stage 10** · _Backend Eng._|**Backend Enterprise Patterns**|**Service Layer:** Unit of Work, Outbox, Idempotency keys, CQRS|**Reliable Agent Actions:** Idempotent tool calls, transactional state checkpoints|`Python`, `SQLAlchemy`, `PostgreSQL` — Unit of Work + Outbox table.|Backend, Frontend, Full-Stack, Integration Eng.|
|**Track 2: App Dev**|**P3 · Stage 11** · _Backend Eng._|**RESTful Backend APIs**|**API Implementation:** REST routing, middleware, OpenAPI/Swagger|**AI Service Endpoints:** Streaming SSE endpoints, OpenAPI specs for tool calling|`FastAPI`, `Uvicorn`, Postman — CRUD REST API + Swagger docs.|Backend, Frontend, Full-Stack, Integration Eng.|
|**Track 2: App Dev**|**P4 · Stage 12** · _Frontend Eng._|**Interactive Frontend UI**|**UI Implementation:** Component state, REST integration, responsive tables|**Generative & Agentic UI:** Token SSE streaming, reasoning traces, source citations|`React` + `TypeScript` or `Streamlit` — Streaming citation web UI.|Backend, Frontend, Full-Stack, Integration Eng.|
|**Track 2: App Dev**|**P5 · Stage 13** · _Legacy Integration_|**Legacy & Enterprise Integration**|**System Integration:** GraphQL, gRPC, SOAP/XML, SFTP, Anti-Corruption Layer|**Enterprise Context Connectors:** Feeding legacy ERP/CRM data into RAG & MCP tools|`Strawberry`, `gRPC`, `Paramiko`, `XML` — ACL legacy adapter.|Backend, Frontend, Full-Stack, Integration Eng.|
|**Track 3: Architecture**|**P6 · Stage 14** · _System Arch._|**Software Architecture (App HLD)**|**Application Architecture:** Hexagonal (Ports & Adapters), Clean Architecture|**Framework-Agnostic AI Core:** Isolating domain logic from LangGraph/LLM SDKs|`Mermaid`, `Eraser.io`, `FastAPI` — Hexagonal backend refactor.|Software, Solution, Enterprise, Cloud Architect|
|**Track 3: Architecture**|**P6 · Stage 15** · _System Arch._|**Distributed System Design**|**Scalability Design:** Load balancing, replication, sharding, backpressure|**High-Throughput Inference Scale:** Queueing long agent runs, read-replica vector search|`Nginx`, `HAProxy`, `Postgres Replicas` — 10k req/s scaling plan.|Software, Solution, Enterprise, Cloud Architect|
|**Track 3: Architecture**|**P6 · Stage 16** · _System Arch._|**Microservices Architecture**|**Service Decomposition:** Bounded contexts, Database-per-Service, Saga pattern|**Decoupled AI Services:** Separating async ingestion workers from real-time inference APIs|`FastAPI`, `OpenAPI`, `Consul / Envoy` — Split ingestion/query services.|Software, Solution, Enterprise, Cloud Architect|
|**Track 3: Architecture**|**P6 · Stage 17** · _System Arch._|**Event-Driven Messaging**|**Async Integration:** Kafka/RabbitMQ topics, consumer groups, DLQs|**Real-Time Knowledge Sync:** Event-driven document re-indexing on source updates|`Apache Kafka` or `RabbitMQ` — Outbox-to-Kafka event pipeline.|Software, Solution, Enterprise, Cloud Architect|
|**Track 3: Architecture**|**P6 · Stage 18** · _System Arch._|**Enterprise System Architecture**|**Network & Infrastructure:** API Gateways, VPCs, PrivateLink, failover|**Zero-Trust AI Perimeter:** Private VPC model endpoints, air-gapped ERP connectivity|`Kong / API Gateway`, `VPC`, `Cloudflare` — Hybrid network topology.|Software, Solution, Enterprise, Cloud Architect|
|**Track 3: Architecture**|**P6 · Stage 19** · _System Arch._|**Multi-Tenancy Design Structures**|**Tenant Isolation:** Silo, Bridge, and Pool (Row-Level Security) models|**Cross-Tenant AI Isolation:** Preventing vector leakage and noisy-neighbor token throttling|`PostgreSQL RLS`, `Redis` — Multi-tenant RLS + rate quotas.|Software, Solution, Enterprise, Cloud Architect|
|**Track 3: Architecture**|**P7 · Stage 20** · _Multi-Cloud Arch._|**Primary Cloud Architecture**|**Cloud Infrastructure:** IAM trust boundaries, Serverless vs. Containers|**Cloud AI Stack Design:** Choosing managed AI services vs. container compute|`AWS` (Well-Architected) or `Azure` — Cloud reference architecture.|Software, Solution, Enterprise, Cloud Architect|
|**Track 3: Architecture**|**P7 · Stage 21** · _Multi-Cloud Arch._|**Multi-Cloud & Portability Architecture**|**Cloud-Agnostic Design:** AWS/Azure/GCP parity, SDK Adapter isolation|**Portable Enterprise AI:** Deploying identical AI stacks inside any client's cloud|`AWS`, `Azure`, `GCP`, `MinIO` — Cloud-agnostic storage/secrets adapter.|Software, Solution, Enterprise, Cloud Architect|
|**Track 4: AI & Security**|**P8 · Stage 22** · _Applied AI_|**Data Ingestion and Cleaning**|**ETL Data Pipelines:** File parsing, schema normalization, deduplication|**Unstructured RAG Prep:** Layout-aware PDF chunking, metadata extraction, PII masking|`pandas`, `Docling`, `Unstructured` — Queue-driven PDF ETL pipeline.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P8 · Stage 23** · _Applied AI_|**Data Labeling & Active Learning**|**QA Data Curation:** Ground-truth test data management|**Human-in-the-Loop Data Flywheel:** SME annotation, Cohen's Kappa, active learning|`Label Studio`, `Argilla`, `Snorkel` — SME annotation workflow.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P8 · Stage 24** · _Applied AI_|**LLM APIs and Structured Outputs**|**External API Integration:** JSON schema contracts, deterministic parsing|**Foundation Model Control:** Tokenization, system prompts, guaranteed Pydantic outputs|`OpenAI API`, `Anthropic API`, `Instructor` — JSON ticket classifier.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P8 · Stage 25** · _Applied AI_|**Vector Embeddings and Search**|**Search & Indexing:** Full-text keyword indexing (BM25), query ranking|**Hybrid Semantic Retrieval:** Dense embeddings, HNSW indexing, cross-encoder reranking|`pgvector`, `Qdrant`, `Cohere Rerank` — Hybrid search with citations.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P8 · Stage 26** · _Applied AI_|**Tool Calling and MCP Servers**|**RPC & Service Contracts:** JSON-RPC interfaces, permissioned API execution|**Agentic Context & Actions:** Model Context Protocol (MCP) servers for live DB/API access|`MCP Python SDK`, `JSON-RPC` — Local MCP server over domain services.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P8 · Stage 27** · _Applied AI_|**Stateful Agent Workflows**|**Workflow Orchestration:** Finite state machines, durable execution checkpoints|**Autonomous Agent Loops:** Cyclic graphs, conditional routing, HITL approval interrupts|`LangGraph` — Multi-step research & SQL agent with HITL pause.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P8 · Stage 28** · _Applied AI_|**AI Architecture (System-Level)**|**Solution Architecture:** Trade-off analysis across system components|**Compound AI Topology:** RAG vs. Fine-Tuning vs. Long-Context, Supervisor swarms, GraphRAG|`Mermaid`, `LangGraph`, `Neo4j` — AI Architecture Decision Record.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P8 · Stage 29** · _Applied AI_|**Fine-Tuning & Model Customization**|**Component Optimization:** Domain-specific specialization|**Model Adaptation:** LoRA/QLoRA fine-tuning, DPO alignment, synthetic data training|`Hugging Face PEFT`, `Unsloth` — Fine-tuned domain extraction model.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P9 · Stage 30** · _Rapid Prototyping_|**Zero-to-One Rapid Prototyping Sprints**|**Agile Prototyping:** Time-boxed spikes, MVP scope cutting|**Spec-Driven AI Sprints:** 48-hour client POCs using `intent.md`, `CLAUDE.md`, and AI IDEs|`Cursor`, `Claude Code`, `SQLite`, `FastAPI` — 48-hr end-to-end POC.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P10 · Stage 31** · _Multimodal AI_|**Real-Time Multimodal & Voice AI**|**Real-Time Streaming:** Full-duplex WebSockets/WebRTC low-latency transport|**Sub-500ms Voice & Vision Agents:** Streaming STT/TTS, barge-in interruption, vision parsing|`LiveKit / Pipecat`, `Deepgram`, `WebSockets` — Real-time voice agent.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P11 · Stage 32** · _Verification_|**Automated Testing and Evals**|**Quality Assurance (QA):** Unit, integration (`Testcontainers`), regression CI gates|**Continuous AI Evals:** Golden Q&A datasets, RAGAS faithfulness/recall, LLM-as-a-Judge|`Pytest`, `Testcontainers`, `RAGAS`, `LangSmith` — 50-case CI eval suite.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P12 · Stage 33** · _Resilience_|**Caching and Fault Tolerance**|**Reliability Engineering:** Cache-aside, rate limits, retries, circuit breakers|**Inference Resilience:** Vector semantic caching, token rate limits, multi-model fallback|`Redis`, `Tenacity` — Semantic cache Decorator + fallback routing.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P13 · Stage 34** · _Security & Gov._|**Data Governance & Compliance**|**InfoSec & Compliance:** KMS envelope encryption, audit trails, GDPR/HIPAA|**AI Data Privacy:** Pre-LLM PII tokenization vaults, Zero-Data-Retention (ZDR) headers|`AWS KMS`, `Azure Key Vault`, `Presidio` — PII vault + audit log.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P13 · Stage 35** · _Security & Gov._|**Authentication and RBAC**|**Identity & Access (IAM):** OAuth2/JWT, SSO/SAML federation|**Permission-Aware RAG & Guardrails:** Document-level vector ACLs, input/output shields|`OAuth2`, `JWT`, `NeMo Guardrails` — Role-filtered `pgvector` search.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 4: AI & Security**|**P13 · Stage 36** · _Security & Gov._|**AI Red-Teaming & Adversarial Security**|**Penetration Testing:** OWASP Top 10 security audits|**Adversarial AI Defense:** Jailbreak probes, indirect RAG prompt injection, tool escalation tests|`Garak`, `PyRIT`, `Promptfoo` — Automated LLM red-team audit suite.|AI Eng., ML Eng., Applied Scientist, AI Sec.|
|**Track 5: Ops & FinOps**|**P14 · Stage 37** · _Cloud Deployment_|**Docker Containerization**|**Packaging & Build:** Multi-stage `Dockerfile`s, `docker-compose` networking|**Reproducible AI Environments:** Packaging app, `pgvector`, Redis, and Kafka locally|`Docker`, `Docker Compose` — Full multi-service compose stack.|DevOps, Platform, MLOps, SRE, FinOps Eng.|
|**Track 5: Ops & FinOps**|**P14 · Stage 38** · _Cloud Deployment_|**Multi-Cloud Kubernetes**|**Container Orchestration:** Pods, Services, Ingress, HPA, Helm across EKS/AKS/GKE|**GPU & Inference Orchestration:** GPU node pools, autoscaling model/agent workers|`Kubernetes`, `Helm` — Portable Helm charts + HPA autoscaling.|DevOps, Platform, MLOps, SRE, FinOps Eng.|
|**Track 5: Ops & FinOps**|**P14 · Stage 39** · _Cloud Deployment_|**Multi-Cloud IaC and CI/CD**|**Infrastructure & Release:** Modular Terraform, OIDC auth, automated CI/CD|**Automated Eval-Gated CD:** Blocking deployments when RAGAS accuracy drops in CI|`Terraform / OpenTofu`, `GitHub Actions` — Multi-cloud IaC + CI/CD.|DevOps, Platform, MLOps, SRE, FinOps Eng.|
|**Track 5: Ops & FinOps**|**P14 · Stage 40** · _Cloud Deployment_|**Multi-Cloud AI Deployment Structures**|**Hybrid Deployment Topologies:** Private VPC endpoints, air-gapped networks|**Enterprise Model Serving:** Bedrock/Azure/Vertex endpoints, `vLLM` GPU clusters, AI Gateways|`Bedrock`, `Azure OpenAI`, `Vertex AI`, `vLLM`, `LiteLLM` — AI Gateway.|DevOps, Platform, MLOps, SRE, FinOps Eng.|
|**Track 5: Ops & FinOps**|**P15 · Stage 41** · _Rollouts_|**Shadow Mode & Progressive Rollouts**|**Release Management:** Feature flags, canary traffic splitting, UAT sign-off|**Risk-Free AI Validation:** Silent shadow mode running AI alongside human operators|`LaunchDarkly / Unleash`, `Argo Rollouts` — Shadow traffic splitter.|DevOps, Platform, MLOps, SRE, FinOps Eng.|
|**Track 5: Ops & FinOps**|**P16 · Stage 42** · _FinOps_|**AI FinOps & Unit Economics**|**Cloud Cost Optimization:** Resource right-sizing, reserved capacity|**Token Economics:** Model cascading (small-to-frontier), prefix caching, Batch APIs|`LiteLLM`, `Redis`, `SQL` — Model router cutting token spend by 60%.|DevOps, Platform, MLOps, SRE, FinOps Eng.|
|**Track 5: Ops & FinOps**|**P17 · Stage 43** · _Observability_|**Production Observability**|**APM & SRE Monitoring:** Distributed traces, latency SLAs, error alerting|**AIOps & Drift Telemetry:** Span-level agent traces, token cost-per-query, hallucination drift|`OpenTelemetry`, `Grafana`, `Prometheus` — End-to-end OTel dashboard.|DevOps, Platform, MLOps, SRE, FinOps Eng.|
|**Track 6: FDE Field**|**P18 · Stage 44** · _Client Execution_|**FDE Customer Discovery & Scoping**|**Requirements Engineering:** Stakeholder interviews, legacy ERP mapping, SLAs|**AI Feasibility & Intent Specs:** LLM vs. rules fit, ROI modeling, machine-readable `intent.md`|`Miro`, `Notion`, `Claude Code`, `ADRs` — Discovery & architecture brief.|Forward Deployed Eng., Solutions Eng., Field CTO|
|**Track 6: FDE Field**|**P19 · Stage 45** · _Communication_|**Executive Storytelling & Change Management**|**Stakeholder Management:** Scope-creep pushback, executive status reporting|**AI Adoption & Trust:** Translating evals/ROI for C-suite, overcoming floor resistance|`Slide Decks`, `Demo Scripts` — Recorded 10-min executive ROI pitch.|Forward Deployed Eng., Solutions Eng., Field CTO|
|**Track 6: FDE Field**|**P20 · Stage 46** · _Productization_|**Handover & Core Productization**|**Operations Handover:** Runbooks, sustaining team training|**Field-to-Product Loop:** Generalizing custom client connectors into core platform RFCs|`Confluence`, `Swagger`, `RFCs` — Ops runbook + Core Product RFC.|Forward Deployed Eng., Solutions Eng., Field CTO|

## Phase Overview (46 Stages)

### [Phase 1: Core Software Foundations (Weeks 1–5)](FDE/syllabus/Phase1.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 1 | Terminal | Days 1–4 | Set up a professional dev environment and use the shell and Git confidently. | Configure a clean dev environment and push a multi-branch repo with a .gitignore and README. | [Phase1.md](FDE/syllabus/Phase1.md) |
| 2 | Python Programming | Weeks 1–2 | Write clean, typed, asynchronous Python with proper packaging. | Build an asynchronous CLI file-parser that validates messy JSON records using Pydantic models. | [Phase1.md](FDE/syllabus/Phase1.md) |
| 3 | DSA and Live Debugging | Week 3 | Solve core algorithmic problems and diagnose bugs in unfamiliar code. | Solve 30 core DSA problems and diagnose/patch injected memory leaks and race conditions in a sample repo. | [Phase1.md](FDE/syllabus/Phase1.md) |
| 4 | Coding Principles | Week 4 | Apply SOLID and core design principles to keep code maintainable. | Refactor your Stage 2 parser into clean, single-responsibility classes using Python Protocol interfaces. | [Phase1.md](FDE/syllabus/Phase1.md) |
| 5 | Coding Design Patterns | Week 5 | Choose and implement design patterns without over-engineering. | Implement a pluggable storage and parser layer using Factory and Strategy patterns to switch formats. | [Phase1.md](FDE/syllabus/Phase1.md) |

### [Phase 2: Database Engineering](FDE/syllabus/Phase2.md)

| Stage | Name                         | Duration | Core Objective                                                   | Graduation Milestone                                                                                        | Phase Page                          |
| ----- | ---------------------------- | -------- | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| 6     | Database Types and Selection | Week 6   | Match enterprise workloads to the right database engine.         | Write a polyglot data architecture decision doc mapping 5 enterprise workloads to optimal database engines. | [Phase2.md](FDE/syllabus/Phase2.md) |
| 7     | Relational SQL               | Week 7   | Write correct, efficient analytical SQL.                         | Write 15 analytical SQL queries solving multi-table business reporting problems.                            | [Phase2.md](FDE/syllabus/Phase2.md) |
| 8     | PostgreSQL Database Design   | Week 8   | Model normalized, indexed, multi-tenant schemas with migrations. | Design a multi-tenant database schema with users, roles, documents, and versioned migrations.               | [Phase2.md](FDE/syllabus/Phase2.md) |

### [Phase 3: Backend Engineering (Weeks 9–11)](FDE/syllabus/Phase3.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 9 | Software Design (LLD) | Week 9 | Design modules and domain models before writing code. | Write a Low-Level Design document and implement the Domain + Repository layer for your database. | [Phase3.md](FDE/syllabus/Phase3.md) |
| 10 | Backend Enterprise Patterns | Week 10 | Implement transactional, idempotent backend flows. | Implement atomic transactions using Unit of Work and an Outbox table to prevent dual-write failures. | [Phase3.md](FDE/syllabus/Phase3.md) |
| 11 | RESTful Backend APIs | Week 11 | Build well-documented, validated HTTP APIs. | Build a CRUD REST API wired cleanly to your Unit of Work layer with auto-generated Swagger docs. | [Phase3.md](FDE/syllabus/Phase3.md) |

### [Phase 4: Frontend Engineering](FDE/syllabus/Phase4.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| F1 | HTML & CSS foundations | Week 6 | Structure and style responsive pages. | Build a responsive multi-page static site (semantic HTML, Flexbox/Grid). | [Phase4.md](FDE/syllabus/Phase4.md) |
| F2 | JavaScript & TypeScript | Week 6 | Make pages interactive with typed JavaScript. | Implement a typed todo app with DOM events, modules and fetch. | [Phase4.md](FDE/syllabus/Phase4.md) |
| F3 | Frontend framework (React) | Week 7 | Build component-based UIs. | Rebuild the todo app in React with components, props and hooks. | [Phase4.md](FDE/syllabus/Phase4.md) |
| F4 | State, forms & API integration | Week 7 | Manage client/server state and validate forms. | Consume your FastAPI service with loading/error states and form validation. | [Phase4.md](FDE/syllabus/Phase4.md) |
| F5 | Quality & delivery | Week 7 | Ship accessible, tested, fast frontends. | Add a11y checks, Vitest/Playwright tests and a Vite production build. | [Phase4.md](FDE/syllabus/Phase4.md) |

### [Phase 5: Legacy Integration (Week 12)](FDE/syllabus/Phase5.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 12 | Legacy & Enterprise Integration | Week 12 | Integrate messy client systems behind clean boundaries. | Build an Anti-Corruption Layer adapter that ingests legacy XML/SFTP data into clean internal domain models. | [Phase5.md](FDE/syllabus/Phase5.md) |

### [Phase 6: Distributed Systems](FDE/syllabus/Phase6.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 13 | Software Architecture (App HLD) | Week 13 | Structure an application around its domain. | Restructure your backend into Hexagonal Architecture so core domain logic has zero framework dependencies. | [Phase6.md](FDE/syllabus/Phase6.md) |
| 14 | Distributed System Design | Week 14 | Reason about scale, replication and capacity. | Write a capacity estimation & scaling blueprint handling 10k concurrent requests with read replicas. | [Phase6.md](FDE/syllabus/Phase6.md) |
| 15 | Microservices Architecture | Week 15 | Split a system into independently deployable services. | Split an ingestion service from your core query service with independent databases and a Saga workflow. | [Phase6.md](FDE/syllabus/Phase6.md) |
| 16 | Event-Driven Messaging | Week 16 | Decouple services with reliable asynchronous messaging. | Connect your Transactional Outbox to Kafka/RabbitMQ to trigger asynchronous document processing events. | [Phase6.md](FDE/syllabus/Phase6.md) |

### [Phase 7: Multi-Cloud Architecture](FDE/syllabus/Phase7.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 17 | Enterprise System Architecture | Week 17 | Connect cloud and on-prem enterprise networks securely. | Design an enterprise network topology connecting a cloud backend to a client's private on-prem network. | [Phase7.md](FDE/syllabus/Phase7.md) |
| 18 | Multi-Tenancy Design Structures | Week 18 | Isolate tenants safely in shared systems. | Implement PostgreSQL Row-Level Security (Pool model) with per-tenant rate quotas in your API. | [Phase7.md](FDE/syllabus/Phase7.md) |
| 19 | Primary Cloud Architecture | Week 19 | Design a well-architected primary cloud environment. | Design a primary cloud reference architecture contrasting serverless workers vs. containers for cost/scale. | [Phase7.md](FDE/syllabus/Phase7.md) |
| 20 | Multi-Cloud & Portability Architecture | Week 20 | Keep workloads portable across clouds. | Build a cloud-agnostic Object Storage & Secrets Adapter that switches between AWS S3, Azure Blob, and GCS. | [Phase7.md](FDE/syllabus/Phase7.md) |

### [Phase 8: Applied AI](FDE/syllabus/Phase8.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 21 | Data Ingestion and Cleaning | Week 21 | Turn raw documents into clean, safe data. | Build pluggable document adapters triggered by queue events that extract text, mask PII, and store rows. | [Phase8.md](FDE/syllabus/Phase8.md) |
| 22 | Data Labeling, Annotation & Active Learning | Week 22 | Build human feedback loops into versioned datasets. | Set up an SME annotation workflow that captures human corrections on edge-case documents into a versioned dataset. | [Phase8.md](FDE/syllabus/Phase8.md) |
| 23 | LLM APIs and Structured Outputs | Week 23 | Call LLMs reliably and get typed, validated outputs. | Build a provider-agnostic LLM adapter that classifies tickets and returns guaranteed Pydantic JSON objects. | [Phase8.md](FDE/syllabus/Phase8.md) |
| 24 | Vector Embeddings and Search | Week 24 | Implement hybrid retrieval with citations. | Add a vector repository adapter in pgvector to run hybrid dense + keyword search with citations. | [Phase8.md](FDE/syllabus/Phase8.md) |
| 25 | Tool Calling and MCP Servers | Week 25 | Expose domain capabilities to models safely. | Build a local MCP server exposing your domain services as callable tools for an LLM. | [Phase8.md](FDE/syllabus/Phase8.md) |
| 26 | Stateful Agent Workflows | Weeks 26–27 | Orchestrate multi-step agents with human control. | Build a multi-step agent using the State pattern that searches docs, calls SQL tools, and pauses for approval. | [Phase8.md](FDE/syllabus/Phase8.md) |
| 27 | AI Architecture (System-Level) | Week 28 | Choose the right AI architecture for each problem. | Draft an AI Architecture Decision Record (ADR) comparing single-agent RAG vs. multi-agent supervisor routing. | [Phase8.md](FDE/syllabus/Phase8.md) |
| 28 | Fine-Tuning & Model Customization | Week 29 | Adapt models when RAG is not enough. | Fine-tune a small open-weights model (e.g., Llama/Qwen) on your Stage 22 annotated dataset and benchmark vs. base. | [Phase8.md](FDE/syllabus/Phase8.md) |

### [Phase 9: Rapid Prototyping](FDE/syllabus/Phase9.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 29 | Zero-to-One Rapid Prototyping Sprints | Week 30 | Ship a working POC under time pressure. | Complete a timed 48-hour hackathon sprint delivering a working end-to-end POC from a raw client sample dataset. | [Phase9.md](FDE/syllabus/Phase9.md) |
| 30 | Interactive Frontend UI | Week 31 | Stream AI output into a usable interface. | Build a web interface that streams agent reasoning steps in real time and links to cited chunks. | [Phase9.md](FDE/syllabus/Phase9.md) |

### [Phase 10: Multimodal](FDE/syllabus/Phase10.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 31 | Real-Time Multimodal & Voice AI | Week 32 | Build low-latency voice and vision experiences. | Build a sub-500ms real-time voice/vision assistant that answers queries over your knowledge base with interruption handling. | [Phase10.md](FDE/syllabus/Phase10.md) |

### [Phase 11: Verification](FDE/syllabus/Phase11.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 32 | Automated Testing and Evals | Week 33 | Gate changes with tests and AI evals. | Create a 50-question golden test suite that fails CI if retrieval recall or faithfulness drops. | [Phase11.md](FDE/syllabus/Phase11.md) |

### [Phase 12: Resilience](FDE/syllabus/Phase12.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 33 | Caching and Fault Tolerance | Week 34 | Keep systems fast and resilient under failure. | Wrap your LLM adapter with a Redis semantic cache Decorator and circuit-breaker fallback routing. | [Phase12.md](FDE/syllabus/Phase12.md) |

### [Phase 13: Security and Governance](FDE/syllabus/Phase13.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 34 | Data Governance & Compliance | Week 35 | Handle PII and audit requirements properly. | Implement a cloud-portable PII scrubbing vault and immutable audit log before prompts leave private networks. | [Phase13.md](FDE/syllabus/Phase13.md) |
| 35 | Authentication and RBAC | Week 36 | Enforce identity and document-level access. | Enforce metadata filtering in pgvector so users only retrieve documents matching their department role. | [Phase13.md](FDE/syllabus/Phase13.md) |
| 36 | AI Red-Teaming & Adversarial Security | Week 37 | Find and fix LLM-specific attack paths. | Run an automated red-team suite against your agent to block indirect prompt injections and cross-tenant leaks. | [Phase13.md](FDE/syllabus/Phase13.md) |

### [Phase 14: Cloud-Native Deployment](FDE/syllabus/Phase14.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 37 | Docker Containerization | Week 38 | Package the whole stack reproducibly. | Package microservices, Postgres (pgvector), Redis, Kafka, and UI into one docker-compose up stack. | [Phase14.md](FDE/syllabus/Phase14.md) |
| 38 | Multi-Cloud Kubernetes | Week 39 | Run workloads portably on Kubernetes. | Write portable Helm charts and deploy your multi-service stack onto Kubernetes with HPA autoscaling. | [Phase14.md](FDE/syllabus/Phase14.md) |
| 39 | Multi-Cloud IaC and CI/CD | Week 40 | Provision and ship automatically with code. | Write modular Terraform scripts (for AWS/Azure/GCP) and a GitHub Actions workflow running Pytest/RAGAS. | [Phase14.md](FDE/syllabus/Phase14.md) |

### [Phase 15: Rollouts](FDE/syllabus/Phase15.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 40 | Shadow Mode & Progressive Rollouts | Week 41 | Release safely with flags and shadow traffic. | Configure a shadow-mode traffic splitter that logs AI vs. human responses silently before enabling user rollout. | [Phase15.md](FDE/syllabus/Phase15.md) |
| 41 | Multi-Cloud AI Deployment Structures | Week 42 | Route across cloud AI providers with failover. | Deploy an AI Gateway (LiteLLM) routing seamlessly across Bedrock, Azure OpenAI, and Vertex AI with failover. | [Phase15.md](FDE/syllabus/Phase15.md) |

### [Phase 16: FinOps](FDE/syllabus/Phase16.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 42 | AI FinOps & Unit Economics | Week 43 | Control and measure AI cost. | Configure model cascading so simple queries route to a lightweight model, cutting simulated token spend by 60%. | [Phase16.md](FDE/syllabus/Phase16.md) |

### [Phase 17: Observability](FDE/syllabus/Phase17.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 43 | Production Observability | Week 44 | Trace, alert and diagnose production systems. | Instrument end-to-end OTel traces across API Gateway, Kafka, vector DB, and multi-cloud LLMs. | [Phase17.md](FDE/syllabus/Phase17.md) |

### [Phase 18: Client Execution](FDE/syllabus/Phase18.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 44 | FDE Customer Discovery & Scoping | Week 45 | Turn vague pain into scoped, measurable work. | Write a complete FDE discovery package: client problem brief, SLA targets, and multi-cloud architecture blueprint. | [Phase18.md](FDE/syllabus/Phase18.md) |

### [Phase 19: Communication](FDE/syllabus/Phase19.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 45 | Executive Storytelling & Change Management | Week 46 | Align executives and drive adoption. | Deliver a recorded 10-minute executive pitch translating technical architecture into business ROI and adoption steps. | [Phase19.md](FDE/syllabus/Phase19.md) |

### [Phase 20: Productization](FDE/syllabus/Phase20.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 46 | Handover & Core Productization | Week 47 | Transfer ownership and turn field work into product. | Deliver an ops runbook plus a Productization RFC extracting your custom client connector into a reusable core feature. | [Phase20.md](FDE/syllabus/Phase20.md) |

## Related
- [FDE](FDE/FDE.md)
- [Foundation & learn languages](FDE/Phase1/Foundation%20%26%20learn%20languages.md)
- [Python](FDE/Phase1/Python.md) · [Data Structure](FDE/Phase1/Data%20Structure.md) · [System Design](FDE/Phase6/System%20Design.md)
- [API](FDE/Phase3/API.md) · [Microservices](FDE/Phase6/Microservices.md) · [Cloud](FDE/Phase7/Cloud.md) · [DevOps](FDE/Phase14/DevOps.md)
- [Artificial Intelligence](FDE/Phase8/AI.md) · [RAG](FDE/Phase8/RAG.md) · [AI Agents](FDE/Phase8/AI%20Agents.md)

---

> [← FDE](FDE/FDE.md) | [↑ FDE Index](README_old.md) | [Foundation & learn languages →](FDE/Phase1/Foundation%20%26%20learn%20languages.md)
