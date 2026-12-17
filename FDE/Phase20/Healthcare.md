# Healthcare AI Domain Note

> [← FDE Index](../README.md) | [Syllabus →](../syllabus/Phase20.md)

> Companion note to [[FDE/syllabus/Phase20#20.5 Stage 5 · Healthcare: Domain, Provider Taxonomies & Clinical Workflows (Week 57)|Phase 20 · Healthcare stages]]. Holds the domain vocabulary a Senior Agentic AI Engineer needs so that agent design decisions are clinically safe and defensible.

## Healthcare domain vocabulary

- **Care pathways:** symptom → triage → specialty → provider → appointment → escalation/emergency. The agent's job is often routing, not diagnosing.
- **Providers & specialties:** provider directories, credentials, specialties, sub-specialties, availability; provider taxonomies and specialty classification systems (SNOMED CT, ICD-10, internal provider catalogs).
- **Clinical advisors:** clinicians/SMEs who validate symptom-to-specialty mappings, healthcare classifications and AI decision rules; their sign-off is a release gate, not an afterthought.
- **Red flags:** deterministic, rule-based signals that require emergency routing and must never be resolved by an LLM or enter an appointment-booking path.

## The agent pipeline for a provider-recommendation use case

| Layer | What it does | Safety/quality control |
|---|---|---|
| Intent resolver | embedding-based routing + semantic similarity; extract provider names, specialties, context | calibrated confidence thresholds; small-LLM fallback; clarify on low confidence |
| Specialty reasoning engine | deterministic symptom-to-specialty rules + taxonomy-grounded LLM reasoning | multi-specialty handling; controlled clarification; structured JSON contracts |
| Safety gate | deterministic red-flag detection on every interaction | emergency routing; override hierarchy; every override logged |
| Orchestration | LangGraph state machine; Provider Agents behind typed APIs/I/O contracts | HITL review for sensitive actions; durable execution; auditable tool calls |
| Eval & monitoring | labeled datasets, accuracy/precision/recall/calibration/regression | red-flag recall as a blocking gate; monitor fallback rate, overrides, drift |

## Data, privacy & audit

- Minimize PHI/PII exposure: extract only needed fields, de-identify before prompts leave the private network, prefer private endpoints and zero-data-retention / no-training agreements with external LLM providers.
- Comprehensive audit trails: what was sent to which model, what came back, which rule/model version decided, and who overrode it.
- Consent, purpose limitation and retention under HIPAA/GDPR-style controls — see [[FDE/syllabus/Phase12|Phase 12: Security and Governance]].

## FDE framing

- Map the client's real triage and escalation workflow before proposing an agent; the emergency path takes priority over booking convenience.
- Never let probabilistic reasoning override a deterministic red-flag rule.
- The deliverable is a safety case — rules, eval evidence, audit trail — not just a working demo.
- Reusable patterns (intent resolver, safety gate, eval harness) productize across healthcare clients — see [[FDE/syllabus/Phase19|Phase 19]].

## See also

- [[FDE/syllabus/Phase8#8.8 Stage 8 · AI Architecture (Week 29)|Phase 8 · Intent routing]]
- [[FDE/syllabus/Phase10|Phase 10 · Verification]]
- [[FDE/syllabus/Phase16|Phase 16 · Observability]]
