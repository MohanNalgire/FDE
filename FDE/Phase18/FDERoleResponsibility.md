# FDE Role & Responsibilities

> [← FDE](../FDE.md) | [↑ FDE Index](../README.md) | [FDE Syllabus →](../README.md)

A **Forward Deployed Engineer (FDE)** owns the technical outcome of a customer engagement end-to-end: discovery, design, build, deploy, and handover. This note summarizes what the role is responsible for and what it is not.

## Role Summary

- **Field-facing engineer:** embedded with the customer, not behind a ticket queue.
- **Full-stack owner:** writes, integrates, deploys, and operates the solution.
- **Translator:** turns vague business pain into scoped, measurable technical work.
- **Product bridge:** feeds field patterns back into the core platform.

## Core Responsibilities

| Area | Responsibility | Typical Output |
|---|---|---|
| Customer discovery | Interview users, map workflows, find the real problem | Discovery brief, KPIs/SLAs |
| Scoping | Cut scope to a deliverable MVP, estimate effort, agree success criteria | Scope doc, roadmap |
| Solution design | Choose architecture, data model, integration approach | ADRs, architecture diagram |
| Engineering | Build services, UIs, data pipelines, integrations | Working software |
| Data integration | Ingest and clean customer data, map schemas, handle legacy sources | ETL jobs, adapters |
| AI/LLM work | RAG, agents, evals, prompts, guardrails | AI feature with eval suite |
| Security & compliance | Auth, RBAC, PII handling, audit trails | Hardened deployment |
| Deployment & ops | Containerize, provision, CI/CD, monitor, on-call fixes | Running environment, runbook |
| Validation | Tests, evals, UAT with the customer | Test/eval reports, sign-off |
| Communication | Demo, status updates, exec storytelling, pushback | Demos, decks, written updates |
| Handover | Train the customer team, document, transfer ownership | Runbook, training |
| Productization | Generalize one-off work into reusable modules | RFC, reusable connector |

## Responsibilities Across an Engagement

| Engagement phase | FDE responsibility | Artifact |
|---|---|---|
| Pre-engagement | Qualify the problem, assess data access, risks | Problem statement |
| Discovery | Understand users, systems, constraints | Discovery package |
| Design | Architecture, integration and security design | ADRs and diagrams |
| Build | Implement, integrate, test iteratively | Working increments |
| Validate | Evals, UAT, shadow mode, acceptance | Eval/UAT results |
| Deploy | Infrastructure, rollout, observability | Production deployment |
| Operate | Support, fix, iterate on feedback | Runbook and fixes |
| Handover | Training, docs, ownership transfer | Ops runbook |
| Productize | Extract reusable patterns | Product RFC |

## What an FDE Owns vs. Does Not Own

| Owns | Does not own (usually) |
|---|---|
| Technical delivery for the customer | Commercial pricing and contracts |
| Solution architecture and code quality | Core platform roadmap |
| Data integration and deployment | Corporate IT policy |
| Customer technical communication | Headcount and team structure |
| Generalizing field learnings | Product marketing and positioning |

## Key Skills

- Software engineering: [[SDLC]], system design, testing
- Architecture: [[Software Architecture]], [[Enterprise Software Architecture]]
- Integration: [[API]], [[API Architectures]], microservices
- Data: SQL, pipelines, [[DataOps]]
- Cloud and ops: [[Cloud]], [[DevOps]], containers, CI/CD
- AI: [[AI]], [[LLM]], [[RAG]], AI agents
- Communication: solution design, demos, executive storytelling ([Solution Engineer](Solution%20Engineer.md))
- Security: auth, RBAC, data governance

## Master FDE Syllabus: Sequential Tracks, Job Roles, SDLC & AI-SDLC

The 46-stage syllabus mapped to learning tracks, the job roles each track serves, and how each stage maps to classic SDLC and AI-SDLC work side by side.

> Stage numbers follow this table's sequential P1–P20 order and can differ from the global stage numbers used in the syllabus files.

| Track | Phase & Stage | Focus Area | SDLC Alignment | AI-SDLC Alignment | Core Technologies & Deliverable | Job Roles |
|---|---|---|---|---|---|---|
| Track 1: Foundations | P1 · Stage 1<br>Core Foundations | Terminal and Version Control | Environment & SCM Setup: Repo branching, SSH, CI branch protection | Agentic Repo Setup: Versioned specs (intent.md), repo rules (CLAUDE.md) | Linux CLI, Bash, Git, GitHub — Multi-branch repo setup. | Software Engineer, Data Engineer, DB Developer |
|  | P1 · Stage 2<br>Core Foundations | Core Python Programming | Implementation: OOP, async/await, type hints, data validation | Agent Runtime Base: Async tool execution, Pydantic structured schemas | Python 3.12+, pydantic, uv — Async CLI JSON parser. |  |
|  | P1 · Stage 3<br>Core Foundations | DSA and Live Debugging | Coding & Maintenance: Algorithmic efficiency, memory/CPU profiling | Pipeline Forensics: Debugging async agent loops, token/memory leaks | cProfile, pdb, LeetCode — 30 DSA problems + live bug patch. |  |
|  | P1 · Stage 4<br>Core Foundations | Coding Principles | Low-Level Design: SOLID, DRY, KISS, Separation of Concerns | Modular AI Code: Decoupling prompts, tools, and business rules via Protocol | Python abc, Protocol, typing — SOLID parser refactor. |  |
|  | P1 · Stage 5<br>Core Foundations | Coding Design Patterns | Design Patterns: Strategy, Factory, Adapter, Repository, DI | Pluggable AI Abstractions: Multi-LLM Strategy, Vector Repository, Cache Decorator | abc, dependency-injector — Pluggable storage/parser layer. |  |
|  | P2 · Stage 6<br>Database Eng. | Relational SQL | Data Layer: Joins, CTEs, window functions, query plan tuning | Metadata & Telemetry Queries: Pre-filtering ACLs, token/cost SQL analytics | SQL — 15 analytical reporting SQL queries. |  |
|  | P2 · Stage 7<br>Database Eng. | PostgreSQL Database Design | Database Design: 3NF schemas, B-tree/GIN indexes, ACID, migrations | Unified Operational + Vector Store: Hybrid relational + pgvector state tables | PostgreSQL, Alembic — Multi-tenant schema + migrations. |  |
|  | P2 · Stage 8<br>Database Eng. | Database Types and Selection | Data Architecture: CAP theorem, RDBMS vs. Document, KV, Columnar | AI Memory & Retrieval Stores: Vector DBs, GraphRAG stores, Redis semantic cache | PostgreSQL, MongoDB, Redis, Neo4j, ClickHouse — Polyglot ADR. |  |
| Track 2: App Dev | P3 · Stage 9<br>Backend Eng. | Software Design (LLD) | Detailed Design: DDD aggregates, DTOs, domain exception hierarchies | Agent Domain Modeling: State objects, tool input/output DTO contracts | Python, UML / Mermaid — LLD doc + Domain/Repository layer. | Backend, Frontend, Full-Stack, Integration Eng. |
|  | P3 · Stage 10<br>Backend Eng. | Backend Enterprise Patterns | Service Layer: Unit of Work, Outbox, Idempotency keys, CQRS | Reliable Agent Actions: Idempotent tool calls, transactional state checkpoints | Python, SQLAlchemy, PostgreSQL — Unit of Work + Outbox table. |  |
|  | P3 · Stage 11<br>Backend Eng. | RESTful Backend APIs | API Implementation: REST routing, middleware, OpenAPI/Swagger | AI Service Endpoints: Streaming SSE endpoints, OpenAPI specs for tool calling | FastAPI, Uvicorn, Postman — CRUD REST API + Swagger docs. |  |
|  | P4 · Stage 12<br>Frontend Eng. | Interactive Frontend UI | UI Implementation: Component state, REST integration, responsive tables | Generative & Agentic UI: Token SSE streaming, reasoning traces, source citations | React + TypeScript or Streamlit — Streaming citation web UI. |  |
|  | P5 · Stage 13<br>Legacy Integration | Legacy & Enterprise Integration | System Integration: GraphQL, gRPC, SOAP/XML, SFTP, Anti-Corruption Layer | Enterprise Context Connectors: Feeding legacy ERP/CRM data into RAG & MCP tools | Strawberry, gRPC, Paramiko, XML — ACL legacy adapter. |  |
| Track 3: Architecture | P6 · Stage 14<br>System Arch. | Software Architecture (App HLD) | Application Architecture: Hexagonal (Ports & Adapters), Clean Architecture | Framework-Agnostic AI Core: Isolating domain logic from LangGraph/LLM SDKs | Mermaid, Eraser.io, FastAPI — Hexagonal backend refactor. | Software, Solution, Enterprise, Cloud Architect |
|  | P6 · Stage 15<br>System Arch. | Distributed System Design | Scalability Design: Load balancing, replication, sharding, backpressure | High-Throughput Inference Scale: Queueing long agent runs, read-replica vector search | Nginx, HAProxy, Postgres Replicas — 10k req/s scaling plan. |  |
|  | P6 · Stage 16<br>System Arch. | Microservices Architecture | Service Decomposition: Bounded contexts, Database-per-Service, Saga pattern | Decoupled AI Services: Separating async ingestion workers from real-time inference APIs | FastAPI, OpenAPI, Consul / Envoy — Split ingestion/query services. |  |
|  | P6 · Stage 17<br>System Arch. | Event-Driven Messaging | Async Integration: Kafka/RabbitMQ topics, consumer groups, DLQs | Real-Time Knowledge Sync: Event-driven document re-indexing on source updates | Apache Kafka or RabbitMQ — Outbox-to-Kafka event pipeline. |  |
|  | P6 · Stage 18<br>System Arch. | Enterprise System Architecture | Network & Infrastructure: API Gateways, VPCs, PrivateLink, failover | Zero-Trust AI Perimeter: Private VPC model endpoints, air-gapped ERP connectivity | Kong / API Gateway, VPC, Cloudflare — Hybrid network topology. |  |
|  | P6 · Stage 19<br>System Arch. | Multi-Tenancy Design Structures | Tenant Isolation: Silo, Bridge, and Pool (Row-Level Security) models | Cross-Tenant AI Isolation: Preventing vector leakage and noisy-neighbor token throttling | PostgreSQL RLS, Redis — Multi-tenant RLS + rate quotas. |  |
|  | P7 · Stage 20<br>Multi-Cloud Arch. | Primary Cloud Architecture | Cloud Infrastructure: IAM trust boundaries, Serverless vs. Containers | Cloud AI Stack Design: Choosing managed AI services vs. container compute | AWS (Well-Architected) or Azure — Cloud reference architecture. |  |
|  | P7 · Stage 21<br>Multi-Cloud Arch. | Multi-Cloud & Portability Architecture | Cloud-Agnostic Design: AWS/Azure/GCP parity, SDK Adapter isolation | Portable Enterprise AI: Deploying identical AI stacks inside any client's cloud | AWS, Azure, GCP, MinIO — Cloud-agnostic storage/secrets adapter. |  |
| Track 4: AI & Security | P8 · Stage 22<br>Applied AI | Data Ingestion and Cleaning | ETL Data Pipelines: File parsing, schema normalization, deduplication | Unstructured RAG Prep: Layout-aware PDF chunking, metadata extraction, PII masking | pandas, Docling, Unstructured — Queue-driven PDF ETL pipeline. | AI Eng., ML Eng., Applied Scientist, AI Sec. |
|  | P8 · Stage 23<br>Applied AI | Data Labeling & Active Learning | QA Data Curation: Ground-truth test data management | Human-in-the-Loop Data Flywheel: SME annotation, Cohen's Kappa, active learning | Label Studio, Argilla, Snorkel — SME annotation workflow. |  |
|  | P8 · Stage 24<br>Applied AI | LLM APIs and Structured Outputs | External API Integration: JSON schema contracts, deterministic parsing | Foundation Model Control: Tokenization, system prompts, guaranteed Pydantic outputs | OpenAI API, Anthropic API, Instructor — JSON ticket classifier. |  |
|  | P8 · Stage 25<br>Applied AI | Vector Embeddings and Search | Search & Indexing: Full-text keyword indexing (BM25), query ranking | Hybrid Semantic Retrieval: Dense embeddings, HNSW indexing, cross-encoder reranking | pgvector, Qdrant, Cohere Rerank — Hybrid search with citations. |  |
|  | P8 · Stage 26<br>Applied AI | Tool Calling and MCP Servers | RPC & Service Contracts: JSON-RPC interfaces, permissioned API execution | Agentic Context & Actions: Model Context Protocol (MCP) servers for live DB/API access | MCP Python SDK, JSON-RPC — Local MCP server over domain services. |  |
|  | P8 · Stage 27<br>Applied AI | Stateful Agent Workflows | Workflow Orchestration: Finite state machines, durable execution checkpoints | Autonomous Agent Loops: Cyclic graphs, conditional routing, HITL approval interrupts | LangGraph — Multi-step research & SQL agent with HITL pause. |  |
|  | P8 · Stage 28<br>Applied AI | AI Architecture (System-Level) | Solution Architecture: Trade-off analysis across system components | Compound AI Topology: RAG vs. Fine-Tuning vs. Long-Context, Supervisor swarms, GraphRAG | Mermaid, LangGraph, Neo4j — AI Architecture Decision Record. |  |
|  | P8 · Stage 29<br>Applied AI | Fine-Tuning & Model Customization | Component Optimization: Domain-specific specialization | Model Adaptation: LoRA/QLoRA fine-tuning, DPO alignment, synthetic data training | Hugging Face PEFT, Unsloth — Fine-tuned domain extraction model. |  |
|  | P9 · Stage 30<br>Rapid Prototyping | Zero-to-One Rapid Prototyping Sprints | Agile Prototyping: Time-boxed spikes, MVP scope cutting | Spec-Driven AI Sprints: 48-hour client POCs using intent.md, CLAUDE.md, and AI IDEs | Cursor, Claude Code, SQLite, FastAPI — 48-hr end-to-end POC. |  |
|  | P10 · Stage 31<br>Multimodal AI | Real-Time Multimodal & Voice AI | Real-Time Streaming: Full-duplex WebSockets/WebRTC low-latency transport | Sub-500ms Voice & Vision Agents: Streaming STT/TTS, barge-in interruption, vision parsing | LiveKit / Pipecat, Deepgram, WebSockets — Real-time voice agent. |  |
|  | P11 · Stage 32<br>Verification | Automated Testing and Evals | Quality Assurance (QA): Unit, integration (Testcontainers), regression CI gates | Continuous AI Evals: Golden Q&A datasets, RAGAS faithfulness/recall, LLM-as-a-Judge | Pytest, Testcontainers, RAGAS, LangSmith — 50-case CI eval suite. |  |
|  | P12 · Stage 33<br>Resilience | Caching and Fault Tolerance | Reliability Engineering: Cache-aside, rate limits, retries, circuit breakers | Inference Resilience: Vector semantic caching, token rate limits, multi-model fallback | Redis, Tenacity — Semantic cache Decorator + fallback routing. |  |
|  | P13 · Stage 34<br>Security & Gov. | Data Governance & Compliance | InfoSec & Compliance: KMS envelope encryption, audit trails, GDPR/HIPAA | AI Data Privacy: Pre-LLM PII tokenization vaults, Zero-Data-Retention (ZDR) headers | AWS KMS, Azure Key Vault, Presidio — PII vault + audit log. |  |
|  | P13 · Stage 35<br>Security & Gov. | Authentication and RBAC | Identity & Access (IAM): OAuth2/JWT, SSO/SAML federation | Permission-Aware RAG & Guardrails: Document-level vector ACLs, input/output shields | OAuth2, JWT, NeMo Guardrails — Role-filtered pgvector search. |  |
|  | P13 · Stage 36<br>Security & Gov. | AI Red-Teaming & Adversarial Security | Penetration Testing: OWASP Top 10 security audits | Adversarial AI Defense: Jailbreak probes, indirect RAG prompt injection, tool escalation tests | Garak, PyRIT, Promptfoo — Automated LLM red-team audit suite. |  |
| Track 5: Ops & FinOps | P14 · Stage 37<br>Cloud Deployment | Docker Containerization | Packaging & Build: Multi-stage Dockerfiles, docker-compose networking | Reproducible AI Environments: Packaging app, pgvector, Redis, and Kafka locally | Docker, Docker Compose — Full multi-service compose stack. | DevOps, Platform, MLOps, SRE, FinOps Eng. |
|  | P14 · Stage 38<br>Cloud Deployment | Multi-Cloud Kubernetes | Container Orchestration: Pods, Services, Ingress, HPA, Helm across EKS/AKS/GKE | GPU & Inference Orchestration: GPU node pools, autoscaling model/agent workers | Kubernetes, Helm — Portable Helm charts + HPA autoscaling. |  |
|  | P14 · Stage 39<br>Cloud Deployment | Multi-Cloud IaC and CI/CD | Infrastructure & Release: Modular Terraform, OIDC auth, automated CI/CD | Automated Eval-Gated CD: Blocking deployments when RAGAS accuracy drops in CI | Terraform / OpenTofu, GitHub Actions — Multi-cloud IaC + CI/CD. |  |
|  | P14 · Stage 40<br>Cloud Deployment | Multi-Cloud AI Deployment Structures | Hybrid Deployment Topologies: Private VPC endpoints, air-gapped networks | Enterprise Model Serving: Bedrock/Azure/Vertex endpoints, vLLM GPU clusters, AI Gateways | Bedrock, Azure OpenAI, Vertex AI, vLLM, LiteLLM — AI Gateway. |  |
|  | P15 · Stage 41<br>Rollouts | Shadow Mode & Progressive Rollouts | Release Management: Feature flags, canary traffic splitting, UAT sign-off | Risk-Free AI Validation: Silent shadow mode running AI alongside human operators | LaunchDarkly / Unleash, Argo Rollouts — Shadow traffic splitter. |  |
|  | P16 · Stage 42<br>FinOps | AI FinOps & Unit Economics | Cloud Cost Optimization: Resource right-sizing, reserved capacity | Token Economics: Model cascading (small-to-frontier), prefix caching, Batch APIs | LiteLLM, Redis, SQL — Model router cutting token spend by 60%. |  |
|  | P17 · Stage 43<br>Observability | Production Observability | APM & SRE Monitoring: Distributed traces, latency SLAs, error alerting | AIOps & Drift Telemetry: Span-level agent traces, token cost-per-query, hallucination drift | OpenTelemetry, Grafana, Prometheus — End-to-end OTel dashboard. |  |
| Track 6: FDE Field | P18 · Stage 44<br>Client Execution | FDE Customer Discovery & Scoping | Requirements Engineering: Stakeholder interviews, legacy ERP mapping, SLAs | AI Feasibility & Intent Specs: LLM vs. rules fit, ROI modeling, machine-readable intent.md | Miro, Notion, Claude Code, ADRs — Discovery & architecture brief. | Forward Deployed Eng., Solutions Eng., Field CTO |
|  | P19 · Stage 45<br>Communication | Executive Storytelling & Change Management | Stakeholder Management: Scope-creep pushback, executive status reporting | AI Adoption & Trust: Translating evals/ROI for C-suite, overcoming floor resistance | Slide Decks, Demo Scripts — Recorded 10-min executive ROI pitch. |  |
|  | P20 · Stage 46<br>Productization | Handover & Core Productization | Operations Handover: Runbooks, sustaining team training | Field-to-Product Loop: Generalizing custom client connectors into core platform RFCs | Confluence, Swagger, RFCs — Ops runbook + Core Product RFC. |  |

## Related

- [FDE](../FDE.md)
- [FDE Syllabus](../README.md)
- [Solution Engineer](Solution%20Engineer.md)
- [Software Engineer](../Phase1/Software%20Engineer.md)
- [Platform Engineer](../Phase14/Platform%20Engineer.md)
- [Software Product Engineer](../Phase3/Software%20Product%20Engineer.md)
- [SDLC](../Phase1/SDLC.md)

---

> [← FDE](../FDE.md) | [↑ FDE Index](../README.md) | [FDE Syllabus →](../README.md)
