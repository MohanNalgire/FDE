# GenAIOps

> [← AIOps](../Phase16/AIOps.md) | [↑ FDE Index](../README.md) | [LLMOps →](LLMOps.md)

> Companion note for [Phase 8.10 · Unit 1 (1.5 Operating model)](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) and [Phase 8.12 · 3.7](Phase8c%20%28Hands%20On%20Practical%29.md#812-stage-12--ai-sdlc-week-33). See also [AI SDLC Evolution and Differences](AI%20SDLC%20Evolution%20and%20Differences.md).

GenAIOps focuses on operating and governing generative AI applications in production. **It is the governance plane** of the GenAI operating model: eval gates, compliance, provenance and audit trails — paired with [LLMOps](LLMOps.md) as the runtime plane.

## Focus Areas
- Prompt and model versioning
- Evaluation and quality monitoring
- Safety, guardrails, and compliance
- Cost and latency optimization

## Release gates & cross-functional ownership

Promotion is governed by the **immutable release manifest** (`prompt + model config + index + code + evals + IaC`) and the automated gate in [Asset Promotion as a Gate](Asset%20Promotion%20as%20a%20Gate.md). No environment resolves to a floating `:latest` tag; every promotion is tied to a pinned release ID with an auditable eval report and sign-off.

| Persona | Governance responsibility |
| --- | --- |
| **GenAI Devs** | Prompt/context versions, grounding sources, feature behavior |
| **AI Engineers** | Golden sets, rubrics, LLM-as-a-judge, CI eval gates, trace instrumentation |
| **Platform / DevOps** | AI gateway, IaC, index/embedding versioning, canary and atomic rollback |
| **InfoSec** | Adversarial/red-team testing, PII and prompt-injection controls, release sign-off |
| **Product** | Success criteria, user/HITL feedback triage, failure prioritization |

Production traces and user/HITL feedback feed back into Development eval sets, so governance is a continuous loop across [GLOE](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html) rather than a one-time pre-launch checklist. See [AI SDLC Evolution and Differences](AI%20SDLC%20Evolution%20and%20Differences.md#genai-sdlc-gloe-and-operating-model).

## Related
- [LLMOps](LLMOps.md)
- [MLOps](MLOps.md)
- [RAG](RAG.md)
- [Asset Promotion as a Gate](Asset%20Promotion%20as%20a%20Gate.md)
- [AI SDLC Evolution and Differences](AI%20SDLC%20Evolution%20and%20Differences.md)

## References
- AWS Prescriptive Guidance, [Understanding the GLOE framework for generative AI](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html); [Building an Enterprise-Ready Generative AI Platform on AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/introduction.html) ([best practices](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/best-practices.html)) — AI CoE, model governance committee, cross-functional roles, cost-allocation tagging.
- AWS Well-Architected Framework, [GenAIOps release governance](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/genops04-bp02.html).
- MLflow, [Prompt and Eval Dataset Versioning](https://mlflow.org/articles/prompt-dataset-versioning/) and [Prompt Version Control](https://mlflow.org/articles/prompt-version-control/).
- [Unit 1 — Gen AI Architecture and SDLC References](Unit%201%20-%20Gen%20AI%20Architecture%20and%20SDLC%20References.md).

---

> [← AIOps](../Phase16/AIOps.md) | [↑ FDE Index](../README.md) | [LLMOps →](LLMOps.md)
