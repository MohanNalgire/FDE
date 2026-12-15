# Phase 13: Security and Governance

> [← Phase 12](Phase12.md) | [↑ FDE Index](../../README.md) | [Phase 14 →](Phase14.md)

## 13.34 Stage 34 · Data Governance & Compliance (Week 35)

> **Prerequisite:** Stages 18, 20, 21
> **Core technologies:** AWS KMS, Azure Key Vault, Presidio
> **Hands-on deliverable:** Implement a cloud-portable PII scrubbing vault and immutable audit log before prompts leave private networks.

- **13.34.1** Envelope encryption across clouds (AWS KMS / Azure Key Vault / Cloud KMS)
- **13.34.2** PII vaults
- **13.34.3** audit trails
- **13.34.4** Zero-Data-Retention (ZDR)

## 13.35 Stage 35 · Authentication and RBAC (Week 36)

> **Prerequisite:** Stages 8, 20, 24, 34
> **Core technologies:** OAuth2, JWT, NeMo Guardrails
> **Hands-on deliverable:** Enforce metadata filtering in pgvector so users only retrieve documents matching their department role.

- **13.35.1** OAuth2/JWT tokens
- **13.35.2** cross-cloud identity federation (Entra ID / IAM Identity Center / Okta)
- **13.35.3** document-level ACLs
- **13.35.4** guardrails

## 13.36 Stage 36 · AI Red-Teaming & Adversarial Security (Week 37)

> **Prerequisite:** Stages 32, 35
> **Core technologies:** Garak, PyRIT, Promptfoo
> **Hands-on deliverable:** Run an automated red-team suite against your agent to block indirect prompt injections and cross-tenant leaks.

- **13.36.1** Automated jailbreak probes
- **13.36.2** indirect prompt injection via poisoned RAG docs
- **13.36.3** tool-call privilege escalation
- **13.36.4** OWASP Top 10 for LLMs
