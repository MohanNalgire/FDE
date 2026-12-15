# Phase 12: Security and Governance

> [← Phase 11](Phase11.md) | [↑ FDE Index](../../README.md) | [Phase 13 →](Phase13.md)

## 12.34 Stage 34 · Data Governance & Compliance (Week 35)

> **Prerequisite:** Stages 18, 20, 21
> **Core technologies:** AWS KMS, Azure Key Vault, Presidio
> **Hands-on deliverable:** Implement a cloud-portable PII scrubbing vault and immutable audit log before prompts leave private networks.

- **12.34.1** Envelope encryption across clouds (AWS KMS / Azure Key Vault / Cloud KMS)
- **12.34.2** PII vaults
- **12.34.3** audit trails
- **12.34.4** Zero-Data-Retention (ZDR)

## 12.35 Stage 35 · Authentication and RBAC (Week 36)

> **Prerequisite:** Stages 8, 20, 24, 34
> **Core technologies:** OAuth2, JWT, NeMo Guardrails
> **Hands-on deliverable:** Enforce metadata filtering in pgvector so users only retrieve documents matching their department role.

- **12.35.1** OAuth2/JWT tokens
- **12.35.2** cross-cloud identity federation (Entra ID / IAM Identity Center / Okta)
- **12.35.3** document-level ACLs
- **12.35.4** guardrails

## 12.36 Stage 36 · AI Red-Teaming & Adversarial Security (Week 37)

> **Prerequisite:** Stages 32, 35
> **Core technologies:** Garak, PyRIT, Promptfoo
> **Hands-on deliverable:** Run an automated red-team suite against your agent to block indirect prompt injections and cross-tenant leaks.

- **12.36.1** Automated jailbreak probes
- **12.36.2** indirect prompt injection via poisoned RAG docs
- **12.36.3** tool-call privilege escalation
- **12.36.4** OWASP Top 10 for LLMs
