# Unit 1 — Gen AI Architecture and SDLC References

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md) | [8.10 UNIT 1](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31)

> Companion reference map for [Phase 8.10 · UNIT 1: Generative AI Architecture & SDLC](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) (§1.1–1.5). Each syllabus section below pairs its canonical engineering sources with the vault notes that develop the topic.

| § | Syllabus section | Companion note(s) |
|---|---|---|
| 1.1 | Gen AI foundations and role in the stack | [Generative AI](Generative%20AI.md), [AI](AI.md), [Agentic AI](Agentic%20AI.md) |
| 1.2 | Compound AI system architecture | [AI Architecture](AI%20Architecture.md) |
| 1.3 | Grounding, retrieval & failure modes | [RAG](RAG.md), [Vector Embeddings and Search](Vector%20Embeddings%20and%20Search.md) |
| 1.4 | GenAI SDLC (GLOE) & asset promotion gates | [AI SDLC Evolution and Differences](AI%20SDLC%20Evolution%20and%20Differences.md), [Asset Promotion as a Gate](Asset%20Promotion%20as%20a%20Gate.md) |
| 1.5 | Operating model (LLMOps & GenAIOps) | [LLMOps](LLMOps.md), [GenAIOps](GenAIOps.md) |

## 1.1 Gen AI Foundations & Role in the Stack

> [!info] Canonical sources — §1.1
> - Chip Huyen, [*AI Engineering*, Chapter 1: Introduction to Building AI Applications with Foundation Models](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch01.html) ([full book](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)) — explains the shift from predictive ML to foundation models ("model as a service"), the three-layer AI engineering stack, and how AI engineering differs from ML and full-stack engineering. Grounds [§1.1.1 content creation vs. prediction](Generative%20AI.md) and [§1.1.2 role in the stack](AI.md).
> - Anthropic, [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) — draws the architectural boundary between **workflows** (predefined code paths: augmented LLM, prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer) and **agents** (LLM dynamically directs its own process and tool use). Grounds the reactive prompt → response vs. agentic distinction in [§1.1.2](Agentic%20AI.md).

## 1.2 Compound AI System Architecture

> [!info] Canonical sources — §1.2
> - BAIR (Berkeley AI Research), [The Shift from Models to Compound AI Systems](https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/) — the seminal argument that state-of-the-art results come from **modular compound systems** (retrievers, routers, code executors, verifiers, multi-sample aggregation) rather than a single monolithic model. Basis for [§1.2.1 modular microservices](AI%20Architecture.md#generative-ai-reference-architecture).
> - AWS Prescriptive Guidance, [Architecting generative AI applications for production](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/preprod-architecting.html) — decomposes GenAI monoliths into reusable microservices (data ingestion/processing, model abstraction **AI gateway**, orchestration, memory/gateway services, feedback & logging), centralizes auth, TPM/RPM quotas, fallback/spillover routing and observability at the gateway, and specifies asset promotion across environments. Covers [§1.2.1–1.2.2](AI%20Architecture.md#generative-ai-reference-architecture) and [§1.2.4 guardrails as a pipeline component](AI%20Architecture.md).

## 1.3 Grounding, Retrieval & Failure Modes

> [!info] Canonical sources — §1.3
> - OWASP GenAI Security Project, [Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) ([2026 edition](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)) — the industry-standard risk taxonomy matching [§1.3.2 failure modes](RAG.md#limits-and-failure-modes): **LLM01 Prompt Injection**, **LLM02 Sensitive Information Disclosure (PII leakage)**, **LLM07 Misinformation / hallucination**, and **LLM09 Vector and Embedding Weaknesses**.
> - Chip Huyen, [*AI Engineering*, Chapter 6: RAG and Agents](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch06.html) — RAG architecture, retrieval algorithms and retrieval optimization (chunking, embedding and hybrid retrieval trade-offs), plus context construction and agent failure modes. Grounds [§1.3.1 vector store / index semantics and grounding data in the prompt](Vector%20Embeddings%20and%20Search.md).

## 1.4 GenAI SDLC & Asset Promotion Gates

> [!info] Canonical sources — §1.4
> - AWS Prescriptive Guidance, [Understanding the GLOE framework for generative AI](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html) — the lifecycle backbone: **Development → Preproduction → Production**, with PoC experimentation, staging validation and guardrails, shadow/canary deployment, and continuous feedback loops. See [GenAI SDLC (GLOE) and operating model](AI%20SDLC%20Evolution%20and%20Differences.md#genai-sdlc-gloe-and-operating-model).
> - Martin Fowler / Thoughtworks, [Continuous Delivery for Machine Learning (CD4ML)](https://martinfowler.com/articles/cd4ml.html) — foundational blueprint for versioning and promoting code, data, models and parameters together as one deployable artifact through automated quality gates. See [§1.4.4 Asset promotion as a gate](Asset%20Promotion%20as%20a%20Gate.md#1-the-6-coupled-assets-in-the-release-bundle).
> - Chip Huyen, [*AI Engineering*, Chapter 4: Evaluate AI Systems](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch04.html) — evaluation criteria, model selection, and building an automated evaluation pipeline with LLM-as-a-judge rubrics used to gate releases. Grounds [§1.4.1 human-labeled eval set & LLM-as-a-judge](AI%20SDLC%20Evolution%20and%20Differences.md#genai-sdlc-gloe-and-operating-model).

## 1.5 Operating Model (LLMOps & GenAIOps)

> [!info] Canonical sources — §1.5
> - MLflow, [Prompt and Eval Dataset Versioning: A Practical Guide](https://mlflow.org/articles/prompt-dataset-versioning/) and [Prompt Version Control for Developers](https://mlflow.org/articles/prompt-version-control/) — practical implementation of immutable version snapshots, environment aliases (`@staging`, `@production`), linked prompt/dataset/scorer versions, metric-gated CI/CD promotion, and a release manifest as the unit of release. See [LLMOps](LLMOps.md#unit-of-release--operating-boundary), [GenAIOps](GenAIOps.md#release-gates--cross-functional-ownership) and [Asset Promotion as a Gate](Asset%20Promotion%20as%20a%20Gate.md).
> - AWS Prescriptive Guidance, [Building an Enterprise-Ready Generative AI Platform on AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/introduction.html) ([best practices](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/best-practices.html), [layered approach](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/layered-approach.html)) — four-layer platform architecture, AI Center of Excellence and model governance committee, cross-functional roles across platform engineers, AI engineers, InfoSec and business stakeholders, and FinOps/cost-allocation tagging. Grounds [§1.5.2 persona boundaries](GenAIOps.md#release-gates--cross-functional-ownership) and [§1.4.3 cost tagging / governance sign-off](AI%20SDLC%20Evolution%20and%20Differences.md#genai-sdlc-gloe-and-operating-model).

## References

Canonical links behind the reference list supplied for UNIT 1 (search-result URLs replaced with publisher URLs):

**1.1 Gen AI foundations**
- Chip Huyen, [*AI Engineering*](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) — [Chapter 1: Introduction to Building AI Applications with Foundation Models](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch01.html).
- Anthropic, [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).

**1.2 Compound AI system architecture**
- Berkeley AI Research (BAIR), [The Shift from Models to Compound AI Systems](https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/).
- AWS Prescriptive Guidance, [Architecting generative AI applications for production](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/preprod-architecting.html).

**1.3 Grounding, retrieval & failure modes**
- OWASP GenAI Security Project, [Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) · [OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/).
- Chip Huyen, [*AI Engineering*, Chapter 6: RAG and Agents](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch06.html).

**1.4 GenAI SDLC & asset promotion gates**
- AWS Prescriptive Guidance, [Understanding the GLOE framework for generative AI](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html).
- Martin Fowler, [Continuous Delivery for Machine Learning (CD4ML)](https://martinfowler.com/articles/cd4ml.html).
- Chip Huyen, [*AI Engineering*, Chapter 4: Evaluate AI Systems](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch04.html).

**1.5 Operating model**
- MLflow, [Prompt and Eval Dataset Versioning](https://mlflow.org/articles/prompt-dataset-versioning/) · [Prompt Version Control](https://mlflow.org/articles/prompt-version-control/).
- AWS Prescriptive Guidance, [Building an Enterprise-Ready Generative AI Platform on AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/introduction.html) · [Best practices](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/best-practices.html) · [Layered approach](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/layered-approach.html).
