# LLMOps

> [← GenAIOps](GenAIOps.md) | [↑ FDE Index](../README.md) | [NetOps →](../Phase16/NetOps.md)

> Companion note for [Phase 8.10 · Unit 1 (1.5 Operating model)](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) and [Phase 8.12 · 3.6](Phase8c%20%28Hands%20On%20Practical%29.md#812-stage-12--ai-sdlc-week-33). See also [AI SDLC Evolution and Differences](AI%20SDLC%20Evolution%20and%20Differences.md).

LLMOps is the set of practices and tools for deploying, monitoring, and maintaining LLM-powered applications. **It is the runtime plane** of the GenAI operating model: inference, model/route selection, latency, token economics and request-level observability — paired with [GenAIOps](GenAIOps.md) as the governance plane.

## Key Concerns
- Prompt management and evaluation
- [RAG](RAG.md) pipeline quality
- Latency, cost, and token usage (caching, routing, quotas)
- Hallucination, safety, and guardrails (enforced with [GenAIOps](GenAIOps.md))
- Observability and feedback loops

## Unit of release & operating boundary

LLMOps runs the **immutable release manifest** (`prompt + model config + index + code + evals + IaC`) defined in [Asset Promotion as a Gate](Asset%20Promotion%20as%20a%20Gate.md) — never a floating `:latest` pointer. Runtime decisions stay inside pinned bounds: AI gateway routing/fallbacks, latency and token budgets, caching, and trace emission. Governance decisions (eval gates, compliance, audit trails) belong to [GenAIOps](GenAIOps.md).

In [GLOE](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html), LLMOps owns serving and runtime telemetry in **Production**, while feeding traces, cost signals and user/HITL corrections back into Development eval sets.

## Related
- [LLM](LLM.md)
- [GenAIOps](GenAIOps.md)
- [MLOps](MLOps.md)
- [AI SDLC Evolution and Differences](AI%20SDLC%20Evolution%20and%20Differences.md)
- [Asset Promotion as a Gate](Asset%20Promotion%20as%20a%20Gate.md)

## References
- AWS Prescriptive Guidance, [Understanding the GLOE framework for generative AI](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html); [Building an Enterprise-Ready Generative AI Platform on AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/introduction.html) — platform roles, FinOps and cost-allocation tagging.
- MLflow, [Prompt and Eval Dataset Versioning](https://mlflow.org/articles/prompt-dataset-versioning/) and [Prompt Version Control](https://mlflow.org/articles/prompt-version-control/) — immutable versions, environment aliases, metric-gated promotions.
- [Unit 1 — Gen AI Architecture and SDLC References](Unit%201%20-%20Gen%20AI%20Architecture%20and%20SDLC%20References.md).

---

> [← GenAIOps](GenAIOps.md) | [↑ FDE Index](../README.md) | [NetOps →](../Phase16/NetOps.md)
