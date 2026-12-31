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
| Incident & operations | On-call rotation, alert triage, RCA, service restoration | Incident reports, postmortems, runbooks |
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
| Stabilize | Hypercare, defect triage, adoption tracking, handover to support | Stabilization report, support handover checklist |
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

- Software engineering: [SDLC](../Phase1/SDLC.md), system design, testing
- Architecture: [Software Architecture](../Phase6/Software%20Architecture.md), [Enterprise Software Architecture](../Phase7/Enterprise%20Software%20Architecture.md)
- Integration: [API](../Phase3/API.md), [API Architectures](../Phase3/API%20Architectures.md), microservices, SOA
- Data: SQL, data engineering, business analytics, [DataOps](../Phase8/DataOps.md)
- Cloud and ops: [Cloud](../Phase7/Cloud.md), [DevOps](../Phase13/DevOps.md), containers, CI/CD, IaC/scripting, observability and incident management
- AI: [AI](../Phase8/AI.md), [LLM](../Phase8/LLM.md), [RAG](../Phase8/RAG.md), AI agents
- Communication: solution design, demos, executive storytelling ([Solution Engineer](Solution%20Engineer.md))
- Security: auth, RBAC, data governance
- Domain: banking domain depth (payments, cash/liquidity, treasury, trade finance) for regulated-industry roles

## Master FDE Syllabus: Tracks, Job Roles, SDLC & AI-SDLC

The syllabus is **21 phases / 56 stages / 61 weeks**: 19 core phases (47 stages / 52 weeks) plus 2 optional specialization phases (9 stages / 9 weeks). Stage numbers below follow the sequential P1–P21 order; the canonical row-by-row table — with per-stage technologies, deliverables, and SDLC / AI-SDLC alignment — is in [the FDE Syllabus master table](../../README.md).

| Track | Phases | Sequential stages | Focus | Job roles |
|---|---|---|---|---|
| Track 1: Foundations | P1–P2 | 1–8 | Terminal, Python, DSA, SOLID/patterns, SQL, PostgreSQL, database selection | Software Engineer, Data Engineer, DB Developer |
| Track 2: App Dev | P3–P5 | 9–13 | LLD, enterprise patterns, REST APIs, frontend UI, legacy integration | Backend, Frontend, Full-Stack, Integration Eng. |
| Track 3: Architecture | P6–P7 | 14–21 | Hexagonal/clean architecture, distributed design, microservices + SOA, event-driven messaging, enterprise network, multi-tenancy, primary/multi-cloud | Software, Solution, Enterprise, Cloud Architect |
| Track 4: AI & Security | P8–P12 | 22–37 | Data ingestion/labeling (PDFs/Office docs), prompt engineering & vibe coding, embeddings (pgvector/Qdrant/Pinecone), MCP/tool calling (FastMCP, read/write), intent routing (RAG vs MCP vs workflow), agents, AI architecture (incl. knowledge graphs/GraphRAG), fine-tuning, AI connectors for enterprise targets (Appian/ERP/CRM/Snowflake/Graph DB) & Copilot extensions, prototyping, multimodal, evals, resilience, governance/RBAC, red-teaming | AI Eng., ML Eng., Applied Scientist, AI Sec., GenAI Solution Architect, Senior AI Application Developer |
| Track 5: Ops & FinOps | P13–P16 | 38–44 | Docker, Kubernetes, IaC/scripting, CI/CD (GitHub Actions/Jenkins/Azure DevOps), AI deployment, rollouts + stabilization, FinOps, observability + incident management | DevOps, Platform, MLOps, SRE, FinOps Eng. |
| Track 6: FDE Field | P17–P19 | 45–47 | Discovery/scoping + architecture reviews/technical assessments/code-quality evaluations + modernization/cloud-native transformation leadership + workshops, executive storytelling/enablement + Principal leadership, handover/productization + stabilization-to-support | Forward Deployed Eng., Solutions Eng., Field CTO, AI SDLC Architect |
| Track 7: Domain Knowledge (optional) | P20 | 48–54 | Banking (payments, ISO 20022, treasury, trade finance, KYC/AML, data models, compliance), healthcare (taxonomies, clinical workflows, intent resolvers, red-flag safety, Provider Agents), and a cross-domain survey (life sciences, insurance, retail, telecom, energy, public sector, manufacturing) | Principal FDE, Senior Agentic AI Engineer, AI Eng., Applied Scientist |
| Track 8: Data & Insights (optional) | P21 | 55–56 | Data engineering (ELT/dbt, dimensional modelling) and business analytics/insight delivery | Principal FDE, Data Engineer, Analytics Eng. |

Principal-level (12–15 years) expectations are covered by Tracks 7–8 plus the in-week additions in Phases 17-18: vertical domain depth, multi-stack fluency, data-driven insight, cross-team influence, mentoring, architecture reviews, and Agile/hybrid delivery governance. See [Principal FDE competencies](../FDE.md).

GenAI Solution Architect (10–15 years) expectations are covered by Track 4 (Phases 8-12) plus the client-execution and leadership phases: lead architecture across RAG/MCP/orchestration layers, own the RAG-vs-MCP-vs-workflow intent-routing decision, be the primary client technical interface, leverage existing client APIs to minimise custom build, and guide offshore AI/ML and data engineers. See [GenAI Solution Architect competencies](../FDE.md).

AI SDLC Architect (8–12 years) expectations are covered by the AI SDLC stage (Phase 8.12), Tracks 2/3/5 and the leadership phases: define AI-assisted SDLC frameworks, integrate GenAI/Agentic AI across dev/test/delivery, drive DevSecOps with security automation and compliance gates, design CI/CD and platform engineering practices, lead application modernization and cloud-native transformation, and run architecture reviews, technical assessments and code-quality evaluations while mentoring teams on AI-assisted tooling. (The JD's Ruby on Rails and Go stack requirements are out of scope for this general syllabus.) See [AI SDLC Architect competencies](../FDE.md).

Senior Agentic AI Engineer (8–15 years) expectations are covered by Track 4 (Phases 8-12), the verification/security/observability phases and the healthcare track: build GenAI/Agentic applications in Python with LangChain/LangGraph; implement an intent resolver (embedding routing, calibrated confidence thresholds, small-LLM fallback) and a taxonomy-grounded specialty reasoning engine; enforce deterministic red-flag detection and emergency routing; validate mappings and decision rules with clinical advisors; run labeled evals with calibration/regression gates; monitor fallback and override rates; handle PHI/PII with audit trails; and integrate Provider Agents through typed APIs on AWS (Bedrock/SageMaker). See [Senior Agentic AI Engineer competencies](../FDE.md) and [Phase 20](../syllabus/Phase20.md).

Senior AI Application Developer (8–12 years) expectations are covered by Track 4 and the FDE field phases: build enterprise GenAI/Agentic applications with context management, grounding, tool invocation, orchestration, state and error handling; implement RAG, semantic/vector search and knowledge graphs; ship GitHub Actions CI/CD, secure production-ready backends, architecture reviews, PoCs, technical documentation, developer guides and runbooks. See [Senior AI Application Developer competencies](../FDE.md).

## Related

- [FDE](../FDE.md)
- [FDE Syllabus](../README.md)
- [Solution Engineer](Solution%20Engineer.md)
- [Software Engineer](../Phase1/Software%20Engineer.md)
- [Platform Engineer](../Phase13/Platform%20Engineer.md)
- [Software Product Engineer](../Phase3/Software%20Product%20Engineer.md)
- [SDLC](../Phase1/SDLC.md)

---

> [← FDE](../FDE.md) | [↑ FDE Index](../README.md) | [FDE Syllabus →](../README.md)
