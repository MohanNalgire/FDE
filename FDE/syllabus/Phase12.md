# Phase 12: Security and Governance

> [← Phase 11](Phase11.md) | [↑ FDE Index](../../README.md) | [Phase 13 →](Phase13.md)

## 12.1 Stage 1 · Data Governance & Compliance (Week 40)

> **Prerequisite:** Phase 7 · Stages 2, 4; Phase 8 · Stage 1
> **Core technologies:** AWS KMS, Azure Key Vault, Presidio
> **Hands-on deliverable:** Implement a cloud-portable PII scrubbing vault and immutable audit log before prompts leave private networks.

- **12.1.1** Envelope encryption across clouds (AWS KMS / Azure Key Vault / Cloud KMS)
- **12.1.2** PII vaults
- **12.1.3** audit trails
- **12.1.4** Zero-Data-Retention (ZDR)
- **12.1.5** Sensitive-domain data handling (e.g. healthcare PHI)
	- minimize fields sent to external LLM providers; de-identify before prompts leave the private network; prefer private endpoints and ZDR / no-training agreements
	- comprehensive audit trails for AI decisions: what was sent, what came back, which rule/model version decided, and who overrode it (see [Phase 20](Phase20.md) and [8.13 lifecycle](Phase8c%20%28Hands%20On%20Practical%29.md#813-stage-13--ai-connectors-plugins--copilot-extensions-week-34))

## 12.2 Stage 2 · Authentication, RBAC & Credentials (Week 41)

> **Prerequisite:** Phase 2 · Stage 3; Phase 7 · Stage 4; Phase 8 · Stage 4; Phase 12 · Stage 1
> **Core technologies:** OAuth2, JWT, NeMo Guardrails
> **Hands-on deliverable:** Enforce metadata filtering in pgvector so users only retrieve documents matching their department role; replace static keys with OIDC workload identity + vault secrets.

- **12.2.1** OAuth2/OIDC/JWT tokens
- **12.2.2** cross-cloud identity federation (Entra ID / IAM Identity Center / Okta)
- **12.2.3** document-level ACLs
- **12.2.4** guardrails
- **12.2.5** Secure credential management
	- vault-backed secrets (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager)
	- short-lived credentials, rotation/revocation, least-privilege scopes
	- CI/CD workload identity (OIDC) instead of long-lived keys; secret scanning and audit logs

## 12.3 Stage 3 · AI Red-Teaming & Adversarial Security (Week 42)

> **Prerequisite:** Phase 10 · Stage 1; Phase 12 · Stage 2
> **Core technologies:** Garak, PyRIT, Promptfoo
> **Hands-on deliverable:** Run an automated red-team suite against your agent to block indirect prompt injections and cross-tenant leaks.

- **12.3.1** Automated jailbreak probes
- **12.3.2** indirect prompt injection via poisoned RAG docs
- **12.3.3** tool-call privilege escalation
- **12.3.4** OWASP Top 10 for LLMs
