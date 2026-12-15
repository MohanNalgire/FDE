# Phase 6: Verification, Resilience & Adversarial Security (Weeks 32–36)

## 6.32 Stage 32 · Automated Testing and Evals (Week 33)

> **Prerequisite:** Stages 9, 22, 24, 26
> **Core technologies:** Pytest, Testcontainers, RAGAS, LangSmith
> **Hands-on deliverable:** Create a 50-question golden test suite that fails CI if retrieval recall or faithfulness drops.

- **6.32.1** Unit/integration tests (Testcontainers)
- **6.32.2** golden Q&A datasets
- **6.32.3** RAG faithfulness/recall metrics
- **6.32.4** LLM-as-a-Judge

## 6.33 Stage 33 · Caching and Fault Tolerance (Week 34)

> **Prerequisite:** Stages 10, 14, 27
> **Core technologies:** Redis, Tenacity
> **Hands-on deliverable:** Wrap your LLM adapter with a Redis semantic cache Decorator and circuit-breaker fallback routing.

- **6.33.1** Cache-aside
- **6.33.2** write-through
- **6.33.3** semantic caching
- **6.33.4** rate limiting
- **6.33.5** exponential backoff retries
- **6.33.6** circuit breakers

## 6.34 Stage 34 · Data Governance & Compliance (Week 35)

> **Prerequisite:** Stages 18, 20, 21
> **Core technologies:** AWS KMS, Azure Key Vault, Presidio
> **Hands-on deliverable:** Implement a cloud-portable PII scrubbing vault and immutable audit log before prompts leave private networks.

- **6.34.1** Envelope encryption across clouds (AWS KMS / Azure Key Vault / Cloud KMS)
- **6.34.2** PII vaults
- **6.34.3** audit trails
- **6.34.4** Zero-Data-Retention (ZDR)

## 6.35 Stage 35 · Authentication and RBAC (Week 36)

> **Prerequisite:** Stages 8, 20, 24, 34
> **Core technologies:** OAuth2, JWT, NeMo Guardrails
> **Hands-on deliverable:** Enforce metadata filtering in pgvector so users only retrieve documents matching their department role.

- **6.35.1** OAuth2/JWT tokens
- **6.35.2** cross-cloud identity federation (Entra ID / IAM Identity Center / Okta)
- **6.35.3** document-level ACLs
- **6.35.4** guardrails

## 6.36 Stage 36 · AI Red-Teaming & Adversarial Security (Week 37)

> **Prerequisite:** Stages 32, 35
> **Core technologies:** Garak, PyRIT, Promptfoo
> **Hands-on deliverable:** Run an automated red-team suite against your agent to block indirect prompt injections and cross-tenant leaks.

- **6.36.1** Automated jailbreak probes
- **6.36.2** indirect prompt injection via poisoned RAG docs
- **6.36.3** tool-call privilege escalation
- **6.36.4** OWASP Top 10 for LLMs
