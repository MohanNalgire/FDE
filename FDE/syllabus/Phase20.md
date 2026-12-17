# Phase 20: Domain Knowledge (Weeks 53–59)

> [← Phase 19](Phase19.md) | [↑ FDE Index](../../README.md) | [Phase 21 →](Phase21.md) | [Domain notes →](../Phase20/Banking.md)

> **Optional vertical track.** Take this after the core 19 phases when targeting domain-heavy FDE, Principal FDE, Senior Agentic AI Engineer or specialized-industry roles. It consolidates the major client domains — banking, healthcare and a cross-domain survey of life sciences, insurance, retail, telecom, energy, public sector and manufacturing — on top of the general engineering syllabus. It layers domain depth on the core; it does not replace it.

## 20.1 Stage 1 · Banking: Transaction Banking Fundamentals (Week 53)

> **Prerequisite:** Phase 3 · Stage 3; Phase 5 · Stage 1; Phase 6 · Stages 3, 4
> **Core technologies:** ISO 20022 (pain/camt), SWIFT, payment rails, reconciliation tooling
> **Hands-on deliverable:** Map one domestic and one cross-border payment end-to-end (channel → payment hub → core → settlement) and produce the ISO 20022 `pain.001`/`pain.002`/`camt.054` message set with a reconciliation matrix.

- **20.1.1** Payments landscape
	- domestic rails (RTGS, ACH, Faster Payments, UPI) and cross-border (SWIFT, correspondent banking)
	- wire, card, and account-to-account flows; push vs. pull payments
	- value date, cut-off times, settlement finality
- **20.1.2** Messaging standards
	- SWIFT MT vs. ISO 20022 MX; MT→MX migration
	- `pain.001` (credit transfer initiation), `pain.002` (status), `camt.053/054` (statements), `pacs.008/009`
	- message validation, schema mapping, and translation at the edge
- **20.1.3** Cash & liquidity management
	- notional/cash concentration, physical pooling, header-level vs. account-level reporting
	- liquidity forecasting, intra-day liquidity, Nostro/Vostro accounts
	- cash management services: payables, receivables, collections, virtual accounts
- **20.1.4** Straight-through processing (STP)
	- straight-through vs. exception queues, auto-reconciliation, break classification
	- idempotency and exactly-once money movement; replay/resend safety
- **20.1.5** Reconciliation
	- statement-to-ledger matching, Nostro reconciliation, break detection and aging
	- audit trail and evidence retention
- **20.1.6** FDE application
	- trace a payment across channels, hub, core, and settlement before proposing any change
	- never "fix" a payment issue without checking value date, duplicate suppression, and reconciliation state

## 20.2 Stage 2 · Banking: Corporate Banking, Treasury & Trade Finance (Week 54)

> **Prerequisite:** Phase 20 · Stage 1
> **Core technologies:** TMS, ERP (SAP/Oracle) treasury modules, trade finance platforms
> **Hands-on deliverable:** Design a cash-management/treasury solution blueprint for a corporate client: account structure, pooling model, ERP integration, and a trade-finance workflow, with KPIs and an ADR.

- **20.2.1** Corporate banking services
	- corporate lending, term loans, revolving credit, syndication
	- deposit/account services, overdrafts, guarantees, merchant services
	- relationship/pricing models and bank-corporate operating model
- **20.2.2** Treasury operations
	- cash positioning, cash forecasting, funding and borrowing
	- bank account management, bank statement handling, in-house banking
	- FX and exposure basics; payment factory and shared-service-center models
- **20.2.3** Treasury Management Systems & ERP integration
	- TMS capabilities, ERP treasury modules (SAP/Oracle), host-to-host connectivity
	- master data (bank accounts, counterparties, users), file and API integration
- **20.2.4** Trade finance
	- letters of credit, bank guarantees, factoring, forfaiting, supply-chain finance
	- documentary workflow, discrepancies, and exception handling
- **20.2.5** KYC / AML / sanctions basics
	- onboarding, KYC refresh, sanctions screening, transaction monitoring handoff
	- regulatory constraints that shape solution design (data residency, auditability)
- **20.2.6** FDE application
	- corporate users care about cash visibility, control, and exception reduction — frame ROI in those terms
	- map stakeholder roles: treasury, finance operations, IT, compliance

## 20.3 Stage 3 · Banking: Data Models & Systems Landscape (Week 55)

> **Prerequisite:** Phase 2 · Stages 1–3; Phase 20 · Stage 1
> **Core technologies:** PostgreSQL, double-entry ledger model, MT940/942, BAI2, ISO 20022
> **Hands-on deliverable:** Model a payments/ledger schema (accounts, postings, value dates, status) and ingest a mock MT940/BAI2 statement into it with reconciliation output.

- **20.3.1** Core banking & payment systems landscape
	- core banking, payment hub, switching/routing, TMS, ledger, AML/sanctions engines
	- channel layers (internet/mobile banking, APIs) vs. back-office systems
	- build vs. buy and integration seam identification in a bank estate
- **20.3.2** Ledger & accounting primitives
	- double-entry postings, debit/credit, balances (ledger vs. available), value date
	- accounts, transactions, reversing entries, fees and interest postings
- **20.3.3** Banking data formats
	- MT940/MT942, BAI2, CSV fixed formats, ISO 20022 `camt` statements
	- parsing, normalization, deduplication, and canonical data model
- **20.3.4** Data quality & auditability
	- completeness/freshness checks, lineage from source message to ledger row
	- immutable audit log, retention, and regulatory evidence
- **20.3.5** FDE application
	- assume messy, duplicated, partially-confirmed data; design for idempotent ingestion
	- every number shown to a client must trace back to a source message or ledger posting

## 20.4 Stage 4 · Banking: Integration, Troubleshooting & Compliance (Week 56)

> **Prerequisite:** Phase 20 · Stages 1–3; Phase 12 · Stages 1–3
> **Core technologies:** REST/SOAP, SFTP, SWIFT/FIX/EDI, OTel tracing, secret managers
> **Hands-on deliverable:** Build a payment-orchestration connector over a mock core banking system with idempotent submission, status callbacks, reconciliation, replay, and audit trail; then diagnose a seeded reconciliation break end-to-end.

- **20.4.1** Integration patterns in banking estates
	- host-to-host, SFTP file drops, message queues, REST/SOAP adapters
	- API gateways and ESB/iPaaS; SOA services alongside microservices (see Phase 6 · 6.3)
	- third-party fintech and ERP integrations; partner API contracts
- **20.4.2** Reliability for money movement
	- idempotency keys, exactly-once-by-key, deduplication windows
	- replay/resend, outbox + DLQ, status reconciliation loops
	- timeouts, circuit breakers, and safe retry policy for financial transactions
- **20.4.3** Cross-platform troubleshooting
	- tracing a payment across channel → hub → core → settlement with distributed traces
	- investigating value-date mismatches, duplicate postings, stuck statuses, and reconciliation breaks
	- log forensics, evidence collection, and structured incident notes for client banks
- **20.4.4** Compliance & security controls
	- AML/KYC/sanctions screening hooks, fraud signals, maker-checker approvals
	- PSD2/open banking, consent, data residency, audit and retention
	- least-privilege access, vault-backed credentials, and immutable audit trails
- **20.4.5** FDE application
	- build connectors that banks can certify: versioned contracts, audit logs, support runbook
	- productize a one-off client integration into a reusable payment connector (see Phase 19)

## 20.5 Stage 5 · Healthcare: Domain, Provider Taxonomies & Clinical Workflows (Week 57)

> **Prerequisite:** Phase 8 · Stages 5–8; Phase 12 · Stage 1; Phase 17 · Stage 1
> **Core technologies:** Specialty/provider taxonomies (SNOMED CT, ICD-10), provider directories, FHIR/HL7 basics, Pydantic
> **Hands-on deliverable:** Model a provider directory and specialty taxonomy, label 20 sample queries to specialties, and write an ADR covering taxonomy choice, clinical-validation workflow, and patient-data handling.

- **20.5.1** Healthcare domain model
	- patients, providers, specialties, encounters/appointments, referrals; provider directories and credentialing basics
	- care pathways and clinical workflows: symptom → triage → specialty → appointment → escalation/emergency
	- healthcare classification systems: specialty taxonomies, SNOMED CT / ICD-10 concepts, provider specialty codes
	- adjacent regulated verticals: life sciences (pharma, clinical trials, regulatory submissions) differs from provider healthcare in workflow and data (GxP, eCTD) even though both are regulated
- **20.5.2** Working with clinical advisors and domain experts
	- validate specialty mappings, healthcare classifications and AI decision-making rules with clinicians; record sign-off and change control
	- convert advisor feedback into labeled datasets, rule updates and regression cases
- **20.5.3** Patient data handling and privacy
	- PHI/PII minimization: extract only the fields the task needs; de-identify before prompts leave the private network
	- minimize sensitive data exposure to external LLM providers (private endpoints, zero-data-retention / no-training agreements) and keep comprehensive audit trails: what was sent, what came back, which rule/model version decided
	- consent, purpose limitation, retention and regulator evidence (HIPAA/GDPR-style controls; see [[FDE/syllabus/Phase12|Phase 12]])
- **20.5.4** FDE application
	- map the client's real triage/escalation workflow before proposing an agent; never let the agent book over an emergency path
	- every specialty mapping and safety rule needs a clinical owner and a versioned evidence trail

## 20.6 Stage 6 · Healthcare: Intent, Reasoning & Safety in a Healthcare Agent (Week 58)

> **Prerequisite:** Phase 8 · Stages 6–11; Phase 10 · Stage 1; Phase 20 · Stage 5
> **Core technologies:** Python, LangGraph, embeddings/vector search, Amazon Bedrock / SageMaker, Pydantic, RAGAS
> **Hands-on deliverable:** Build a provider-recommendation agent: an intent resolver with calibrated confidence thresholds and small-LLM fallback, a specialty reasoning engine (deterministic rules + LLM grounded in the taxonomy), deterministic red-flag detection with emergency routing, a labeled eval report (accuracy/precision/recall/calibration/regression), and a production-monitoring dashboard (fallback rate, specialty overrides).

- **20.6.1** Intent resolver
	- embedding-based routing and semantic similarity over intents (find a specialist / book / triage / emergency); extract provider names, specialties and relevant context into typed JSON
	- calibrated confidence thresholds: map raw similarity scores to reliable confidence; abstain or clarify below threshold
	- small-LLM fallback for ambiguous queries; timeout handling and graceful degradation to a safe default
	- see the general pattern in [[FDE/syllabus/Phase8#8.8 Stage 8 · AI Architecture (Week 29)|Phase 8.8 intent routing]] and [[FDE/syllabus/Phase8#8.5 Stage 5 · LLM APIs, Prompting & Structured Outputs (Week 25)|8.5 structured outputs]]
- **20.6.2** Specialty reasoning engine
	- deterministic symptom-to-specialty rules grounded in the healthcare taxonomy as the first, auditable layer
	- LLM-based reasoning for ambiguous cases, constrained to the taxonomy and to retrieved clinical reference content (RAG)
	- multi-specialty handling and controlled clarification: ask one targeted question rather than guessing when several specialties fit
	- structured JSON output contracts, confidence gates and fail-safe responses at every handoff
- **20.6.3** Safety mechanisms
	- deterministic red-flag detection on **every** interaction (rule-based, not LLM-only), with emergency routing that bypasses appointment booking entirely
	- safety override hierarchy: emergency path → deterministic rules → LLM reasoning → safe default/refusal; every override logged
	- guardrails against unsafe advice, hallucinated providers and cross-patient data leakage (ties to [[FDE/syllabus/Phase12|Phase 12]] guardrails and red-teaming)
- **20.6.4** Agent orchestration and Provider Agents
	- LangGraph-based orchestration: a state machine over resolve → reason → safety check → clarify → act
	- Provider Agents integrated through well-defined APIs and typed input/output contracts (tools: search providers, check availability, book, escalate)
	- durable execution, human-in-the-loop review for sensitive actions, auditable tool calls
- **20.6.5** Evaluation framework
	- labeled datasets with clinical-advisor ground truth; accuracy, precision, recall, F1 and calibration metrics
	- regression testing on every rule/model/prompt change; red-flag recall is a blocking gate — never trade safety for throughput
	- trajectory evals for routing and clarification paths, not only the final answer ([[FDE/syllabus/Phase10|Phase 10]])
- **20.6.6** Production monitoring & optimization
	- monitor fallback rate, specialty override rate, red-flag escalations, calibration drift and production behavior against SLOs ([[FDE/syllabus/Phase16|Phase 16]])
	- optimize latency, reliability, scalability and production readiness: model cascading, caching, small-to-frontier routing, workload isolation
	- AWS managed AI/ML options: Bedrock for managed inference, SageMaker for training and deploying custom models ([[FDE/syllabus/Phase14#14.2 Stage 2 · Multi-Cloud AI Deployment Structures (Week 47)|Phase 14.2]])
- **20.6.7** FDE application
	- the safety case is the deliverable: show the client the rules, the eval evidence and the audit trail, not just a demo
	- productize reusable patterns — intent resolver, safety gate, eval harness — across healthcare clients ([[FDE/syllabus/Phase19|Phase 19]])

## 20.7 Stage 7 · Cross-Domain Playbook & Additional Verticals (Week 59)

> **Prerequisite:** Phase 20 · Stages 1–6; Phase 17 · Stage 1
> **Core technologies:** Domain modeling, regulatory frameworks, industry data standards, stakeholder mapping
> **Hands-on deliverable:** A domain-onboarding playbook: for three further verticals (e.g. insurance, retail/e-commerce, telecom), produce a domain vocabulary sheet, key data formats/systems, regulatory constraints, stakeholder map, a candidate AI use case with KPI, and an ADR on where to integrate.

- **20.7.1** A repeatable domain-onboarding method
	- vocabulary → value chain → systems/data landscape → regulations → stakeholders → candidate use cases → KPI/ROI framing
	- separate domain facts (what the client does) from solution facts (what we build); validate with SMEs
- **20.7.2** Additional verticals (survey, depth on demand)
	- Insurance: policy administration, claims, underwriting, reinsurance; ACORD-style data exchange
	- Retail & e-commerce: merchandising, order/inventory, payments, personalization, supply chain; CDP/GA-style analytics
	- Telecom: BSS/OSS, subscriber/billing, network operations, churn
	- Energy & utilities: billing, metering, grid operations, regulatory reporting
	- Public sector: procurement, citizen services, records, accessibility and data-sovereignty constraints
	- Manufacturing: MES/ERP, quality, predictive maintenance, supply planning
- **20.7.3** Reusable domain patterns
	- master data and reference data; entity resolution across systems
	- regulatory reporting and evidence/audit trails; consent and data residency
	- build-vs-buy seams and integration boundaries; vendor/package landscape (SAP, Salesforce, Guidewire, Amdocs, ...)
- **20.7.4** FDE application
	- you do not need to be a domain expert to be trusted; you need a structured method and honest SME checkpoints
	- map the domain before proposing architecture, and record assumptions and their owners

> **See also:** [[FDE/Phase20/Banking|Banking domain note]], [[FDE/Phase20/Healthcare|Healthcare AI domain note]]
