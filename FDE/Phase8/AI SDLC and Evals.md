# AI SDLC and Evals

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.12](Phase8c%20%28Hands%20On%20Practical%29.md#812-stage-12--ai-sdlc-week-33).

The AI lifecycle changes the SDLC - data is a dependency, evals replace unit tests, model upgrades are releases - and FDEs must speak both languages to customers.

## AI SDLC vs. classic SDLC

- What changes: data as a dependency, probabilistic outputs, model upgrades as releases.
- Evals instead of unit tests; drift instead of bit-rot.

## Lifecycle and artifacts

- Phases: discovery and intent → data → build → evaluate → release → operate → retire; gates between phases and who signs each one.
- Artifacts per phase: intent spec, data card, model card, ADR, eval report, runbook.
- Roles and RACI: FDE, ML engineer, data engineer, security, customer SME.

## Evals

- **Golden sets and regression gates;** eval-gated CI/CD.
- **RAG evals:** retrieval recall, faithfulness, answer relevance (RAGAS-style); LLM-as-a-judge with human spot checks.
- **Agent evals:** trajectory-level - right steps, not just the right answer.
- **Safety evals:** red-team suites, refusal checks, cross-tenant leakage (see [Phase 12](../syllabus/Phase12.md)).
- **Calibration and drift:** track confidence calibration, fallback/override rates and hallucination drift in production (see [Phase 16](../syllabus/Phase16.md)).

## Release and operations

- Release strategy: dev/staging/prod; shadow → canary → progressive rollout; rollback plan for model and prompt changes.
- Responsible AI gates: security review, PII handling, bias/fairness checks, governance sign-off.
- Model deployment & MLOps pipeline: registry (MLflow/W&B), artifact versioning, eval-gated promotion, containerized serving (Docker/K8s, vLLM/LiteLLM) with rollback.
- DevSecOps: SAST/DAST, SBOM, secret scanning, policy-as-code, compliance gates.
- Emerging-technology evaluation: maintain a tech radar (adopt / trial / assess / hold).

## Agentic SDLC and XOps

- Agents across the dev lifecycle: spec-driven development, AI IDEs, agent review loops.
- Enterprise AI tools in delivery: GitHub Copilot / Microsoft 365 Copilot / GenAI platforms, with guardrails for human review, secrets/PII, license/IP and prompt/log retention.
- XOps: DevOps, DataOps, MLOps, ModelOps, LLMOps, GenAIOps, AgentOps, AIOps, AISecOps, AI FinOps (TokenOps) - see [MLOps](MLOps.md), [LLMOps](LLMOps.md), [GenAIOps](GenAIOps.md).

## FDE framing

- Map the engagement to the customer's SDLC gates: design review, security review, UAT, go-live.
- Every AI deliverable needs its eval report and runbook before handover.
- Measure AI-adoption impact (cycle time, defect rate, PR lead time) and publish a developer enablement playbook.

## Related

- [AI SDLC Evolution and Differences](AI%20SDLC%20Evolution%20and%20Differences.md)
- [Data Labeling and Active Learning](Data%20Labeling%20and%20Active%20Learning.md)
- [Agentic Workflows](Agentic%20Workflows.md)
- [MLOps](MLOps.md)
- [LLMOps](LLMOps.md)
- [GenAIOps](GenAIOps.md)
