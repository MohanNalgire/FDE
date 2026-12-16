# Phase 13: Security and Governance

> [← Phase 12](Phase12.md) | [↑ FDE Index](../../README.md) | [Phase 14 →](Phase14.md)

## 13.1 Stage 1 · Data Governance & Compliance (Week 39)

> **Prerequisite:** Phase 7 · Stages 2, 4; Phase 8 · Stage 1
> **Core technologies:** AWS KMS, Azure Key Vault, Presidio
> **Hands-on deliverable:** Implement a cloud-portable PII scrubbing vault and immutable audit log before prompts leave private networks.

- **13.1.1** Envelope encryption across clouds (AWS KMS / Azure Key Vault / Cloud KMS)
- **13.1.2** PII vaults
- **13.1.3** audit trails
- **13.1.4** Zero-Data-Retention (ZDR)

## 13.2 Stage 2 · Authentication and RBAC (Week 40)

> **Prerequisite:** Phase 2 · Stage 3; Phase 7 · Stage 4; Phase 8 · Stage 4; Phase 13 · Stage 1
> **Core technologies:** OAuth2, JWT, NeMo Guardrails
> **Hands-on deliverable:** Enforce metadata filtering in pgvector so users only retrieve documents matching their department role.

- **13.2.1** OAuth2/JWT tokens
- **13.2.2** cross-cloud identity federation (Entra ID / IAM Identity Center / Okta)
- **13.2.3** document-level ACLs
- **13.2.4** guardrails

## 13.3 Stage 3 · AI Red-Teaming & Adversarial Security (Week 41)

> **Prerequisite:** Phase 11 · Stage 1; Phase 13 · Stage 2
> **Core technologies:** Garak, PyRIT, Promptfoo
> **Hands-on deliverable:** Run an automated red-team suite against your agent to block indirect prompt injections and cross-tenant leaks.

- **13.3.1** Automated jailbreak probes
- **13.3.2** indirect prompt injection via poisoned RAG docs
- **13.3.3** tool-call privilege escalation
- **13.3.4** OWASP Top 10 for LLMs
