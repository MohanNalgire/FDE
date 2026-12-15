# FDE Syllabus

> [← FDE](FDE.md) | [↑ FDE Index](README.md) | [Foundation & learn languages →](Foundation%20%26%20learn%20languages.md)

This is the definitive **8-Phase, 46-Stage Forward Deployed Engineer (FDE) Master Syllabus**. It covers field execution, annotation, adversarial security, and stakeholder communication in strict prerequisite order.

## How to use this syllabus
- Follow the phases in order — each stage lists a **prerequisite check**.
- Treat each **hands-on build deliverable** as the graduation gate for that stage.
- Mark stages you have already completed, then build a compressed schedule for the remaining ones.
- Use the [FDE Index](README.md) topic notes as supporting reference while you work through each stage.

## Table of contents at glance
- [8-Phase Macro Overview (46 Stages)](#8-phase-macro-overview-46-stages)
- [Master 46-Stage Syllabus (Strict Dependency Order)](#master-46-stage-syllabus-strict-dependency-order)
- [Book Index (Phases → Stages → Topics → Sub-topics)](#book-index-phases--stages--topics--sub-topics)
  - [Phase 1: Core Software Foundations (Weeks 1–5)](../syllabus/Phase1.md)
  - [Phase 2: Data Engineering & Polyglot Persistence (Weeks 6–8)](../syllabus/Phase2.md)
  - [Phase 3: Backend Engineering & Legacy Integration (Weeks 9–12)](../syllabus/Phase3.md)
  - [Phase 4: Distributed Systems & Multi-Cloud Architecture (Weeks 13–20)](../syllabus/Phase4.md)
  - [Phase 5: Applied AI, Multimodal & Rapid Prototyping (Weeks 21–31)](../syllabus/Phase5.md)
  - [Phase 6: Verification, Resilience & Adversarial Security (Weeks 32–36)](../syllabus/Phase6.md)
  - [Phase 7: Cloud-Native Deployment, Rollouts & FinOps (Weeks 37–43)](../syllabus/Phase7.md)
  - [Phase 8: FDE Client Execution, Communication & Productization (Weeks 44–46)](../syllabus/Phase8.md)


## 8-Phase Macro Overview (46 Stages)

| Learning Phase | Duration | Included Stages | Core Objective | Phase Graduation Milestone |
|---|---|---|---|---|
| **Phase 1: Core Software Foundations** | Weeks 1–5 | Stage 1 · Terminal<br>Stage 2 · Python Programming<br>Stage 3 · DSA and Live Debugging<br>Stage 4 · Coding Principles<br>Stage 5 · Coding Design Patterns | Build clean, algorithmic, asynchronous Python code and debug unfamiliar codebases under time pressure. | A refactored, multi-branch CLI data parser using Protocol interfaces, Factory, and Strategy patterns. |
| **Phase 2: Data Engineering & Polyglot Persistence** | Weeks 6–8 | Stage 6 · Database Types and Selection<br>Stage 7 · Relational SQL<br>Stage 8 · PostgreSQL Database Design | Master relational modeling, query optimization, and matching enterprise workloads to the right database engine. | A normalized multi-tenant PostgreSQL schema with migrations plus a polyglot database decision doc. |
| **Phase 3: Backend Engineering & Legacy Integration** | Weeks 9–12 | Stage 9 · Software Design (LLD)<br>Stage 10 · Backend Enterprise Patterns<br>Stage 11 · RESTful Backend APIs<br>Stage 12 · Legacy & Enterprise Integration | Construct resilient APIs backed by Unit of Work transactions and Anti-Corruption Layers for messy client ERPs. | A production-grade FastAPI service with Swagger docs, Outbox pattern, and an XML/SFTP legacy adapter. |
| **Phase 4: Distributed Systems & Multi-Cloud Architecture** | Weeks 13–20 | Stage 13 · Software Architecture (App HLD)<br>Stage 14 · Distributed System Design<br>Stage 15 · Microservices Architecture<br>Stage 16 · Event-Driven Messaging<br>Stage 17 · Enterprise System Architecture<br>Stage 18 · Multi-Tenancy Design Structures<br>Stage 19 · Primary Cloud Architecture<br>Stage 20 · Multi-Cloud & Portability Architecture | Scale applications across decoupled microservices, event brokers, multi-tenant boundaries, and AWS/Azure/GCP networks. | A Hexagonal, event-driven microservice architecture with PostgreSQL RLS and cloud-agnostic storage adapters. |
| **Phase 5: Applied AI, Multimodal & Rapid Prototyping** | Weeks 21–31 | Stage 21 · Data Ingestion and Cleaning<br>Stage 22 · Data Labeling, Annotation & Active Learning<br>Stage 23 · LLM APIs and Structured Outputs<br>Stage 24 · Vector Embeddings and Search<br>Stage 25 · Tool Calling and MCP Servers<br>Stage 26 · Stateful Agent Workflows<br>Stage 27 · AI Architecture (System-Level)<br>Stage 28 · Fine-Tuning & Model Customization<br>Stage 29 · Zero-to-One Rapid Prototyping Sprints<br>Stage 30 · Interactive Frontend UI<br>Stage 31 · Real-Time Multimodal & Voice AI | Build compound AI systems combining curated datasets, RAG, MCP tools, stateful agents, fine-tuned models, rapid 48-hour MVPs, and low-latency voice/vision UIs. | A full-stack streaming RAG + LangGraph agent web/voice app backed by an MCP server, hybrid pgvector search, and an SME annotation workflow. |
| **Phase 6: Verification, Resilience & Adversarial Security** | Weeks 32–36 | Stage 32 · Automated Testing and Evals<br>Stage 33 · Caching and Fault Tolerance<br>Stage 34 · Data Governance & Compliance<br>Stage 35 · Authentication and RBAC<br>Stage 36 · AI Red-Teaming & Adversarial Security | Harden prototypes into compliant, fault-tolerant enterprise software with automated CI evals, KMS PII vaults, document ACLs, and adversarial red-team defenses. | A 50-question RAGAS eval suite, Redis semantic cache, KMS PII vault, role-filtered vector retrieval, and a passing LLM red-team audit. |
| **Phase 7: Cloud-Native Deployment, Rollouts & FinOps** | Weeks 37–43 | Stage 37 · Docker Containerization<br>Stage 38 · Multi-Cloud Kubernetes<br>Stage 39 · Multi-Cloud IaC and CI/CD<br>Stage 40 · Shadow Mode & Progressive Rollouts<br>Stage 41 · Multi-Cloud AI Deployment Structures<br>Stage 42 · AI FinOps & Unit Economics<br>Stage 43 · Production Observability | Deploy, shadow-test, scale, govern token costs, and trace distributed AI workloads across Kubernetes and multi-cloud endpoints. | A Terraform + Helm deployed stack running a LiteLLM multi-cloud gateway, shadow mode flags, and OTel traces. |
| **Phase 8: FDE Client Execution, Communication & Productization** | Weeks 44–46 | Stage 44 · FDE Customer Discovery & Scoping<br>Stage 45 · Executive Storytelling & Change Management<br>Stage 46 · Handover & Core Productization | Lead client discovery, manage executive expectations and user adoption, hand over live systems, and generalize field patterns into core product features. | A complete FDE engagement package: discovery brief, multi-cloud diagram, executive pitch deck, ops runbook, and product RFC. |

## Related
- [FDE](FDE.md)
- [Foundation & learn languages](Foundation%20%26%20learn%20languages.md)
- [Python](Python.md) · [Data Structure](Data%20Structure.md) · [System Design](System%20Design.md)
- [API](API.md) · [Microservices](Microservices.md) · [Cloud](Cloud.md) · [DevOps](DevOps.md)
- [Artificial Intelligence](AI.md) · [RAG](RAG.md) · [AI Agents](AI%20Agents.md)

---

> [← FDE](FDE.md) | [↑ FDE Index](README.md) | [Foundation & learn languages →](Foundation%20%26%20learn%20languages.md)
