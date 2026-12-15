# FDE Syllabus

> [← FDE](FDE/FDE.md) | [↑ FDE Index](README_old.md) | [Foundation & learn languages →](FDE/Foundation%20%26%20learn%20languages.md)

This is the definitive **8-Phase, 46-Stage Forward Deployed Engineer (FDE) Master Syllabus**. It covers field execution, annotation, adversarial security, and stakeholder communication in strict prerequisite order.

## How to use this syllabus
- Follow the phases in order — each stage lists a **prerequisite check**.
- Treat each **hands-on build deliverable** as the graduation gate for that stage.
- Mark stages you have already completed, then build a compressed schedule for the remaining ones.
- Use the [FDE Index](README_old.md) topic notes as supporting reference while you work through each stage.

## Table of contents at glance

- [Phase 1: Core Software Foundations (Weeks 1–5)](#phase-1-core-software-foundations-weeks-15)
- [Phase 2: Polyglot Persistence](#phase-2-polyglot-persistence)
- [Phase 3: Data Engineering](#phase-3-data-engineering)
- [Phase 4: Backend Engineering & Legacy Integration (Weeks 9–12)](#phase-4-backend-engineering--legacy-integration-weeks-912)
- [Phase 5: Distributed Systems](#phase-5-distributed-systems)
- [Phase 6: Multi-Cloud Architecture](#phase-6-multi-cloud-architecture)
- [Phase 7: Applied AI](#phase-7-applied-ai)
- [Phase 8: Rapid Prototyping](#phase-8-rapid-prototyping)
- [Phase 9: Multimodal](#phase-9-multimodal)
- [Phase 10: Verification](#phase-10-verification)
- [Phase 11: Resilience](#phase-11-resilience)
- [Phase 12: Security and Governance](#phase-12-security-and-governance)
- [Phase 13: Cloud-Native Deployment](#phase-13-cloud-native-deployment)
- [Phase 14: Rollouts](#phase-14-rollouts)
- [Phase 15: FinOps](#phase-15-finops)
- [Phase 16: Observability](#phase-16-observability)
- [Phase 17: Client Execution](#phase-17-client-execution)
- [Phase 18: Communication](#phase-18-communication)
- [Phase 19: Productization](#phase-19-productization)

## 8-Phase Macro Overview (46 Stages)

### [Phase 1: Core Software Foundations (Weeks 1–5)](FDE/syllabus/Phase1.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 1 | Terminal | Days 1–4 | Set up a professional dev environment and use the shell and Git confidently. | Configure a clean dev environment and push a multi-branch repo with a .gitignore and README. | [Phase1.md](FDE/syllabus/Phase1.md) |
| 2 | Python Programming | Weeks 1–2 | Write clean, typed, asynchronous Python with proper packaging. | Build an asynchronous CLI file-parser that validates messy JSON records using Pydantic models. | [Phase1.md](FDE/syllabus/Phase1.md) |
| 3 | DSA and Live Debugging | Week 3 | Solve core algorithmic problems and diagnose bugs in unfamiliar code. | Solve 30 core DSA problems and diagnose/patch injected memory leaks and race conditions in a sample repo. | [Phase1.md](FDE/syllabus/Phase1.md) |
| 4 | Coding Principles | Week 4 | Apply SOLID and core design principles to keep code maintainable. | Refactor your Stage 2 parser into clean, single-responsibility classes using Python Protocol interfaces. | [Phase1.md](FDE/syllabus/Phase1.md) |
| 5 | Coding Design Patterns | Week 5 | Choose and implement design patterns without over-engineering. | Implement a pluggable storage and parser layer using Factory and Strategy patterns to switch formats. | [Phase1.md](FDE/syllabus/Phase1.md) |

### [Phase 2: Polyglot Persistence](FDE/syllabus/Phase2.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 6 | Database Types and Selection | Week 6 | Match enterprise workloads to the right database engine. | Write a polyglot data architecture decision doc mapping 5 enterprise workloads to optimal database engines. | [Phase2.md](FDE/syllabus/Phase2.md) |

### [Phase 3: Data Engineering](FDE/syllabus/Phase3.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 7 | Relational SQL | Week 7 | Write correct, efficient analytical SQL. | Write 15 analytical SQL queries solving multi-table business reporting problems. | [Phase3.md](FDE/syllabus/Phase3.md) |
| 8 | PostgreSQL Database Design | Week 8 | Model normalized, indexed, multi-tenant schemas with migrations. | Design a multi-tenant database schema with users, roles, documents, and versioned migrations. | [Phase3.md](FDE/syllabus/Phase3.md) |

### [Phase 4: Backend Engineering & Legacy Integration (Weeks 9–12)](FDE/syllabus/Phase4.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 9 | Software Design (LLD) | Week 9 | Design modules and domain models before writing code. | Write a Low-Level Design document and implement the Domain + Repository layer for your database. | [Phase4.md](FDE/syllabus/Phase4.md) |
| 10 | Backend Enterprise Patterns | Week 10 | Implement transactional, idempotent backend flows. | Implement atomic transactions using Unit of Work and an Outbox table to prevent dual-write failures. | [Phase4.md](FDE/syllabus/Phase4.md) |
| 11 | RESTful Backend APIs | Week 11 | Build well-documented, validated HTTP APIs. | Build a CRUD REST API wired cleanly to your Unit of Work layer with auto-generated Swagger docs. | [Phase4.md](FDE/syllabus/Phase4.md) |
| 12 | Legacy & Enterprise Integration | Week 12 | Integrate messy client systems behind clean boundaries. | Build an Anti-Corruption Layer adapter that ingests legacy XML/SFTP data into clean internal domain models. | [Phase4.md](FDE/syllabus/Phase4.md) |

### [Phase 5: Distributed Systems](FDE/syllabus/Phase5.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 13 | Software Architecture (App HLD) | Week 13 | Structure an application around its domain. | Restructure your backend into Hexagonal Architecture so core domain logic has zero framework dependencies. | [Phase5.md](FDE/syllabus/Phase5.md) |
| 14 | Distributed System Design | Week 14 | Reason about scale, replication and capacity. | Write a capacity estimation & scaling blueprint handling 10k concurrent requests with read replicas. | [Phase5.md](FDE/syllabus/Phase5.md) |
| 15 | Microservices Architecture | Week 15 | Split a system into independently deployable services. | Split an ingestion service from your core query service with independent databases and a Saga workflow. | [Phase5.md](FDE/syllabus/Phase5.md) |
| 16 | Event-Driven Messaging | Week 16 | Decouple services with reliable asynchronous messaging. | Connect your Transactional Outbox to Kafka/RabbitMQ to trigger asynchronous document processing events. | [Phase5.md](FDE/syllabus/Phase5.md) |

### [Phase 6: Multi-Cloud Architecture](FDE/syllabus/Phase6.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 17 | Enterprise System Architecture | Week 17 | Connect cloud and on-prem enterprise networks securely. | Design an enterprise network topology connecting a cloud backend to a client's private on-prem network. | [Phase6.md](FDE/syllabus/Phase6.md) |
| 18 | Multi-Tenancy Design Structures | Week 18 | Isolate tenants safely in shared systems. | Implement PostgreSQL Row-Level Security (Pool model) with per-tenant rate quotas in your API. | [Phase6.md](FDE/syllabus/Phase6.md) |
| 19 | Primary Cloud Architecture | Week 19 | Design a well-architected primary cloud environment. | Design a primary cloud reference architecture contrasting serverless workers vs. containers for cost/scale. | [Phase6.md](FDE/syllabus/Phase6.md) |
| 20 | Multi-Cloud & Portability Architecture | Week 20 | Keep workloads portable across clouds. | Build a cloud-agnostic Object Storage & Secrets Adapter that switches between AWS S3, Azure Blob, and GCS. | [Phase6.md](FDE/syllabus/Phase6.md) |

### [Phase 7: Applied AI](FDE/syllabus/Phase7.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 21 | Data Ingestion and Cleaning | Week 21 | Turn raw documents into clean, safe data. | Build pluggable document adapters triggered by queue events that extract text, mask PII, and store rows. | [Phase7.md](FDE/syllabus/Phase7.md) |
| 22 | Data Labeling, Annotation & Active Learning | Week 22 | Build human feedback loops into versioned datasets. | Set up an SME annotation workflow that captures human corrections on edge-case documents into a versioned dataset. | [Phase7.md](FDE/syllabus/Phase7.md) |
| 23 | LLM APIs and Structured Outputs | Week 23 | Call LLMs reliably and get typed, validated outputs. | Build a provider-agnostic LLM adapter that classifies tickets and returns guaranteed Pydantic JSON objects. | [Phase7.md](FDE/syllabus/Phase7.md) |
| 24 | Vector Embeddings and Search | Week 24 | Implement hybrid retrieval with citations. | Add a vector repository adapter in pgvector to run hybrid dense + keyword search with citations. | [Phase7.md](FDE/syllabus/Phase7.md) |
| 25 | Tool Calling and MCP Servers | Week 25 | Expose domain capabilities to models safely. | Build a local MCP server exposing your domain services as callable tools for an LLM. | [Phase7.md](FDE/syllabus/Phase7.md) |
| 26 | Stateful Agent Workflows | Weeks 26–27 | Orchestrate multi-step agents with human control. | Build a multi-step agent using the State pattern that searches docs, calls SQL tools, and pauses for approval. | [Phase7.md](FDE/syllabus/Phase7.md) |
| 27 | AI Architecture (System-Level) | Week 28 | Choose the right AI architecture for each problem. | Draft an AI Architecture Decision Record (ADR) comparing single-agent RAG vs. multi-agent supervisor routing. | [Phase7.md](FDE/syllabus/Phase7.md) |
| 28 | Fine-Tuning & Model Customization | Week 29 | Adapt models when RAG is not enough. | Fine-tune a small open-weights model (e.g., Llama/Qwen) on your Stage 22 annotated dataset and benchmark vs. base. | [Phase7.md](FDE/syllabus/Phase7.md) |

### [Phase 8: Rapid Prototyping](FDE/syllabus/Phase8.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 29 | Zero-to-One Rapid Prototyping Sprints | Week 30 | Ship a working POC under time pressure. | Complete a timed 48-hour hackathon sprint delivering a working end-to-end POC from a raw client sample dataset. | [Phase8.md](FDE/syllabus/Phase8.md) |
| 30 | Interactive Frontend UI | Week 31 | Stream AI output into a usable interface. | Build a web interface that streams agent reasoning steps in real time and links to cited chunks. | [Phase8.md](FDE/syllabus/Phase8.md) |

### [Phase 9: Multimodal](FDE/syllabus/Phase9.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 31 | Real-Time Multimodal & Voice AI | Week 32 | Build low-latency voice and vision experiences. | Build a sub-500ms real-time voice/vision assistant that answers queries over your knowledge base with interruption handling. | [Phase9.md](FDE/syllabus/Phase9.md) |

### [Phase 10: Verification](FDE/syllabus/Phase10.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 32 | Automated Testing and Evals | Week 33 | Gate changes with tests and AI evals. | Create a 50-question golden test suite that fails CI if retrieval recall or faithfulness drops. | [Phase10.md](FDE/syllabus/Phase10.md) |

### [Phase 11: Resilience](FDE/syllabus/Phase11.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 33 | Caching and Fault Tolerance | Week 34 | Keep systems fast and resilient under failure. | Wrap your LLM adapter with a Redis semantic cache Decorator and circuit-breaker fallback routing. | [Phase11.md](FDE/syllabus/Phase11.md) |

### [Phase 12: Security and Governance](FDE/syllabus/Phase12.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 34 | Data Governance & Compliance | Week 35 | Handle PII and audit requirements properly. | Implement a cloud-portable PII scrubbing vault and immutable audit log before prompts leave private networks. | [Phase12.md](FDE/syllabus/Phase12.md) |
| 35 | Authentication and RBAC | Week 36 | Enforce identity and document-level access. | Enforce metadata filtering in pgvector so users only retrieve documents matching their department role. | [Phase12.md](FDE/syllabus/Phase12.md) |
| 36 | AI Red-Teaming & Adversarial Security | Week 37 | Find and fix LLM-specific attack paths. | Run an automated red-team suite against your agent to block indirect prompt injections and cross-tenant leaks. | [Phase12.md](FDE/syllabus/Phase12.md) |

### [Phase 13: Cloud-Native Deployment](FDE/syllabus/Phase13.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 37 | Docker Containerization | Week 38 | Package the whole stack reproducibly. | Package microservices, Postgres (pgvector), Redis, Kafka, and UI into one docker-compose up stack. | [Phase13.md](FDE/syllabus/Phase13.md) |
| 38 | Multi-Cloud Kubernetes | Week 39 | Run workloads portably on Kubernetes. | Write portable Helm charts and deploy your multi-service stack onto Kubernetes with HPA autoscaling. | [Phase13.md](FDE/syllabus/Phase13.md) |
| 39 | Multi-Cloud IaC and CI/CD | Week 40 | Provision and ship automatically with code. | Write modular Terraform scripts (for AWS/Azure/GCP) and a GitHub Actions workflow running Pytest/RAGAS. | [Phase13.md](FDE/syllabus/Phase13.md) |

### [Phase 14: Rollouts](FDE/syllabus/Phase14.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 40 | Shadow Mode & Progressive Rollouts | Week 41 | Release safely with flags and shadow traffic. | Configure a shadow-mode traffic splitter that logs AI vs. human responses silently before enabling user rollout. | [Phase14.md](FDE/syllabus/Phase14.md) |
| 41 | Multi-Cloud AI Deployment Structures | Week 42 | Route across cloud AI providers with failover. | Deploy an AI Gateway (LiteLLM) routing seamlessly across Bedrock, Azure OpenAI, and Vertex AI with failover. | [Phase14.md](FDE/syllabus/Phase14.md) |

### [Phase 15: FinOps](FDE/syllabus/Phase15.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 42 | AI FinOps & Unit Economics | Week 43 | Control and measure AI cost. | Configure model cascading so simple queries route to a lightweight model, cutting simulated token spend by 60%. | [Phase15.md](FDE/syllabus/Phase15.md) |

### [Phase 16: Observability](FDE/syllabus/Phase16.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 43 | Production Observability | Week 44 | Trace, alert and diagnose production systems. | Instrument end-to-end OTel traces across API Gateway, Kafka, vector DB, and multi-cloud LLMs. | [Phase16.md](FDE/syllabus/Phase16.md) |

### [Phase 17: Client Execution](FDE/syllabus/Phase17.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 44 | FDE Customer Discovery & Scoping | Week 45 | Turn vague pain into scoped, measurable work. | Write a complete FDE discovery package: client problem brief, SLA targets, and multi-cloud architecture blueprint. | [Phase17.md](FDE/syllabus/Phase17.md) |

### [Phase 18: Communication](FDE/syllabus/Phase18.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 45 | Executive Storytelling & Change Management | Week 46 | Align executives and drive adoption. | Deliver a recorded 10-minute executive pitch translating technical architecture into business ROI and adoption steps. | [Phase18.md](FDE/syllabus/Phase18.md) |

### [Phase 19: Productization](FDE/syllabus/Phase19.md)

| Stage | Name | Duration | Core Objective | Graduation Milestone | Phase Page |
|---|---|---|---|---|---|
| 46 | Handover & Core Productization | Week 47 | Transfer ownership and turn field work into product. | Deliver an ops runbook plus a Productization RFC extracting your custom client connector into a reusable core feature. | [Phase19.md](FDE/syllabus/Phase19.md) |

## Related
- [FDE](FDE/FDE.md)
- [Foundation & learn languages](FDE/Foundation%20%26%20learn%20languages.md)
- [Python](FDE/Python.md) · [Data Structure](FDE/Data%20Structure.md) · [System Design](FDE/System%20Design.md)
- [API](FDE/API.md) · [Microservices](FDE/Microservices.md) · [Cloud](FDE/Cloud.md) · [DevOps](FDE/DevOps.md)
- [Artificial Intelligence](FDE/AI.md) · [RAG](FDE/RAG.md) · [AI Agents](FDE/AI%20Agents.md)

---

> [← FDE](FDE/FDE.md) | [↑ FDE Index](README_old.md) | [Foundation & learn languages →](FDE/Foundation%20%26%20learn%20languages.md)
