# AI SDLC Evolution and Differences

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.12 · Unit 1 (AI SDLC Foundations & Lifecycle)](Phase8c%20%28Hands%20On%20Practical%29.md#812-stage-12--ai-sdlc-week-33), [Unit 2 §2.2](Phase8c%20%28Hands%20On%20Practical%29.md#812-stage-12--ai-sdlc-week-33) and [Phase 8.10](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31). Relates to the four foundations in [8.1 §1.1](../syllabus/Phase8a.md#81-stage-1--ai-engineering-foundations-week-21) and the four architecture/SDLC units in [8.10 §1–4](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31).

![[Four Concepts - Architecture and SDLC.excalidraw]]

**AI SDLC, GenAI SDLC, AI Agent SDLC and Agentic AI SDLC are not four completely separate lifecycles.** They are overlapping evolutions of how software is built and operated, shifting from predictive models → content/code generation → single-purpose tool-using agents → multi-agent autonomous systems with harnesses and governance.

Teams use these terms loosely, so the cleanest way to separate them is **by what changes in the SDLC**:

| Evolution | What changes in the lifecycle | Syllabus anchor |
| --- | --- | --- |
| AI (predictive ML) | Data / training pipelines | [8.1](../syllabus/Phase8a.md#81-stage-1--ai-engineering-foundations-week-21), [8.3–8.4](../syllabus/Phase8a.md) |
| Generative AI | Prompt & grounding pipelines | [8.1 §1.1.4](../syllabus/Phase8a.md#81-stage-1--ai-engineering-foundations-week-21), [8.5–8.6](../syllabus/Phase8b.md), [8.10 §1](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) |
| AI Agent | Tool / harness & trajectory evaluation | [8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), [8.10 §2](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31), [8.11](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32) |
| Agentic AI | Coordination / safety boundaries | [8.10 §3–4](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31), [8.11](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32) |

## Architecture comparison

The same dependency chain shows up in **architecture** as in SDLC: **AI/ML → Generative AI → AI Agent → Agentic AI**. IBM puts it directly: *"An AI agent is designed to perceive information, make decisions and take actions toward a goal. AI agents are one component of the broader concept of agentic AI."*

| | **AI (predictive ML)** | **Generative AI** | **AI Agent** | **Agentic AI** |
|---|---|---|---|---|
| **Architecture core** | Data → training pipeline → serving → drift feedback | Compound AI system: ingestion/chunk/embed → vector index → AI gateway → LLM → guardrails | Model + Harness: ReAct loop, tools/MCP, memory, sandbox, hooks | Orchestrator + specialized agents + independent governance and assurance planes |
| **Control flow** | Fixed pipeline | Predefined chain/route | Model-directed loop within a task | Goal-directed, multi-step, multi-agent, adaptive |
| **Canonical SDLC** | MLOps (8-step loop, continuous training) | GLOE: Development (PoC) → Preproduction → Production | Build → Test → Deploy → Monitor → Iterate | Define → Design → Develop → Deploy, plus evaluation/governance/orchestration/assurance layers |
| **Gate / eval** | Holdout metrics vs. production baseline, drift alerts | Versioned eval set, red-teaming, LLM-as-a-judge | Offline + trace + multi-turn evals, HITL hooks | Trace contracts, deterministic replay, fault injection, ODTA placement |
| **Unit of release** | Model + data version | Prompt + model config + index + code | Model + harness config | Topology + roles + policies + runtime config |
| **Primary failure** | Data/concept drift, training–serving skew | Wrong *content*: hallucination, injection, PII | Wrong *actions*: compounding errors, non-termination, context rot | Systemic side effects, role drift, cascading tool errors |

- **AI/ML:** two pipelines (data/training and serving) plus a monitoring feedback loop, with data and model management as a cross-cutting function ([Google Cloud MLOps](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning), [Google MLOps Practitioners Guide](https://services.google.com/fh/files/misc/practitioners_guide_to_mlops_whitepaper.pdf), [Azure MLOps v2](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/machine-learning-operations-v2)).
- **Generative AI:** decompose the monolith into compound AI microservices; an **AI gateway** centralizes auth, key management, quotas, fallback/routing, cost tracking and prompt/response logging. Google's two-subsystem view separates **data ingestion** (upload → parse → chunk → embed → index) from **serving** (query embed → vector search → augmented prompt → LLM → safety filter) ([AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/preprod-architecting.html), [Google Cloud RAG reference architecture](https://docs.cloud.google.com/architecture/gen-ai-rag-vertex-ai-vector-search)).
- **AI Agent:** **Agent = Model + Harness** — prompts, tools/skills/MCP, filesystem/bash/sandbox, orchestration and hooks; ReAct loop with environmental ground truth and context engineering against context rot ([LangChain](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness), [Anthropic](https://www.anthropic.com/research/building-effective-agents), [IBM agent architecture](https://www.ibm.com/think/architectures/patterns/agentic-ai)).
- **Agentic AI:** orchestration layer over specialized agents, with a **governance/control plane outside the agents** enforcing delegated identity, capability limits, policy mediation and audit; **assurance** adds Message-Action Traces, step/trace contracts and deterministic replay ([IBM](https://www.ibm.com/think/architectures/patterns/agentic-ai), [IBM multi-agent orchestration](https://cloud.ibm.com/docs/pattern-multiagent-orchestration-architecture?format=markdown&topic=pattern-multiagent-orchestration-architecture-white-paper), [BMC](https://www.bmc.com/resources/topics/agentic-vs-generative-ai-workflow-orchestration.html), [arXiv:2603.18096](https://arxiv.org/html/2603.18096)).

## Canonical SDLC and gates in detail

- **MLOps:** ML development → training operationalization → continuous training → model deployment → prediction serving → continuous monitoring, with data/model management at the centre; 8 operational steps run from data extraction through monitoring and retraining ([Google](https://services.google.com/fh/files/misc/practitioners_guide_to_mlops_whitepaper.pdf), [Google Cloud](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)).
- **GenAIOps / GLOE:** Development → Preproduction → Production, with the six coupled assets promoted together as one immutable release bundle — detailed in [GenAI SDLC (GLOE) and operating model](#genai-sdlc-gloe-and-operating-model).
- **Agent lifecycle:** Build (framework/runtime/harness, prompts, tools, skills, MCP, state) → Test (ground-truth and criteria-based metrics, experiments, multi-turn simulations) → Deploy (durable execution/checkpoint-resume, HITL approval, sandboxes, context hub) → Monitor (full trajectory traces, feedback attached to runs, failures turned into eval cases) → Iterate ([LangChain](https://www.langchain.com/blog/the-agent-development-lifecycle)).
- **Agentic engineering:** four complementary layers — **Evaluation** (what happened), **Governance** (what should happen), **Orchestration** (what may happen now), **Assurance** (how the claim is proven) — plus the **ODTA runtime-placement test** (Observability + Decidability + Timeliness → runtime gate; otherwise Attestability → post-hoc audit or design-time control) and a **Minimum Action-Evidence Bundle** for state-changing actions ([arXiv:2604.19818](https://arxiv.org/html/2604.19818), [arXiv:2603.18096](https://arxiv.org/html/2603.18096), [Specification-Governed Agentic Systems](https://doi.org/10.20944/preprints202611.1115.v1), [CEAD](https://arxiv.org/abs/2605.08258)).

## GenAI SDLC (GLOE) and operating model

Implements [Phase 8.10 §1.4–1.5](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) on AWS's [GLOE framework](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html): **Development → Preproduction → Production**.

### GLOE phases (§1.4)

| Phase | Activities | Gate / exit criterion |
| --- | --- | --- |
| **Development / PoC** | Prompt optimization; experiment tracking; human-labeled eval set; LLM-as-a-judge | Candidate prompt + model config clears the human-labeled and judge-based eval baseline |
| **Preproduction** | Modular resources; unit / integration / e2e tests; online validation; AI gateway; tracing; guardrails; adversarial / red-team testing | Automated tests, safety/red-team gates and trace instrumentation pass; [platform architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/preprod-architecting.html) is in place |
| **Production** | Feedback collection; shadow testing; canary / rollback; continuous monitoring; cost tagging; governance sign-off | Progressive rollout with pinned release ID, cost/quality dashboards and compliance sign-off |

- **Asset promotion as a gate (§1.4.4):** the six coupled assets — prompts and context templates, LLM version, hyperparameters, application and harness code, eval datasets and rubrics, Infrastructure as Code (IaC) — advance together as one immutable bundle. Full mechanics, manifest and source pillars in [Asset Promotion as a Gate](Asset%20Promotion%20as%20a%20Gate.md).

### Operating model (§1.5)

- **Unit of release & plane separation (§1.5.1):** one immutable release manifest (`prompt + model config + index + code + evals + IaC`) binds the bundle to a single release ID. Two planes operate over it:
  - **[LLMOps](LLMOps.md) — runtime plane:** inference, model/route selection, latency, token economics, caching and request-level observability.
  - **[GenAIOps](GenAIOps.md) — governance plane:** eval gates, safety/moderation, compliance, provenance and audit trails.
- **Cross-functional ownership & continuous feedback loops (§1.5.2):**

| Persona | Owns |
| --- | --- |
| **GenAI Devs** | Prompts/context templates, retrieval grounding, feature behavior, prompt-level experiments |
| **AI Engineers** | Eval sets and rubrics, LLM-as-a-judge, CI eval gates, tracing and benchmark harnesses |
| **Platform / DevOps** | AI gateway, IaC, vector index and embedding versioning, deployment/canary/rollback machinery |
| **InfoSec** | Red-team/adversarial testing, PII and prompt-injection controls, compliance and release sign-off |
| **Product** | Task success criteria, user feedback triage, priority of recurring failure modes |

- **Feedback loop:** production traces, cost/latency telemetry and user/HITL corrections → triaged into new golden cases and rubric updates → fed back into **Development** eval sets → enforced by the **Preproduction** gate for the next release. Production failures become regression tests, not one-off fixes.

## Side-by-side comparison

| Dimension | AI SDLC (Classic / ML) | GenAI SDLC | AI Agent SDLC | Agentic AI SDLC |
| --- | --- | --- | --- | --- |
| **Core artifact** | Supervised/unsupervised models (tabular, CV, recsys) | Foundation models + prompts, RAG indexes, guardrails | Tool-calling agent + harness (loop, memory, MCP/APIs) | Multi-agent system, handoffs, shared state, workflows |
| **Primary shift in dev** | Data versioning, feature stores, retraining triggers | Prompt/context engineering, chunking, retrieval tuning | Tool schemas, sandboxes, state/checkpoints, retries | Orchestration graphs, delegation contracts, conflict resolution |
| **Testing & evals** | Offline metrics (AUC, RMSE), drift alerts | Groundedness, faithfulness, latency/cost per token | Trajectory evals, tool-call accuracy, replay sandboxes | Multi-turn pass^k, deadlock/loop tests, red-teaming |
| **Runtime risk** | Data/concept drift, bias, stale weights | Hallucinations, prompt injection, PII leakage | Unauthorized tool calls, side effects, runaway loops | Cascading errors, privilege escalation, goal hijack |
| **Ops focus** | [MLOps](MLOps.md) (pipelines, model registry, shadow deploy) | [LLMOps](LLMOps.md) (gateway, caching, semantic routing) | Harness ops (isolation, HITL gates, trace spans) — see [Agent Infrastructure](Agent%20Infrastructure.md), [Agent Observability](Agent%20Observability.md) | Fleet/swarm ops (budgets, quotas, kill switches, audit) — see [Agent Deployment](Agent%20Deployment.md) |

## How each one looks in practice

- **AI SDLC (Predictive ML):** You still own the classic ML loop — labeling, feature engineering, training, offline validation, and canary/shadow rollouts. Most failure modes are statistical (covariate shift, label lag). See [Machine Learning](Machine%20Learning.md), [Data Labeling and Active Learning](Data%20Labeling%20and%20Active%20Learning.md).
- **GenAI SDLC (Foundation Models & RAG):** Instead of training from scratch for every task, you spend most of your cycle on model routing, retrieval quality, system prompts, structured outputs, and token economics. See [RAG](RAG.md), [Vector Embeddings and Search](Vector%20Embeddings%20and%20Search.md), [Prompt Engineering and Structured Outputs](Prompt%20Engineering%20and%20Structured%20Outputs.md).
- **AI Agent SDLC (Single / Scoped Tool-Using Agents):** Once a model can read tickets, query DBs, or open PRs, "unit tests" aren't enough. You engineer the harness (context compaction, idempotency, permissions, human-in-the-loop approvals) and evaluate *how* it got to the answer, not just the final text. See [AI Agents](AI%20Agents.md), [Agent Skills and Capability Packaging](Agent%20Skills%20and%20Capability%20Packaging.md), [Agentic Evaluation Benchmarks](Agentic%20Evaluation%20Benchmarks.md).
- **Agentic AI SDLC (Multi-Agent / Autonomous Systems):** Often used where planner, researcher, coder, verifier or specialist agents collaborate over longer horizons. The SDLC adds contract testing between agents, shared memory/artifact versioning, budget caps, and adversarial containment. See [Agentic AI](Agentic%20AI.md), [Agentic Orchestration](Agentic%20Orchestration.md), [Multi-Agent Failure Modes](Multi-Agent%20Failure%20Modes.md).

## Stages mapped across the four lifecycles

| SDLC stage | AI (Classic / ML) | GenAI | AI Agent | Agentic AI |
| --- | --- | --- | --- | --- |
| **Discovery / intent** | Target metric, label availability, baseline | Task fit, model choice, grounding source | Which actions the agent may take, authority boundary | Role split, delegation contracts, autonomy level |
| **Build** | Data pipeline, features, training | Prompts, chunking, index, guardrails | Tool schemas, harness loop, checkpoints, sandbox | Orchestration graph, handoffs, shared state, memory |
| **Evaluate** | Holdout metrics, bias/fairness | Groundedness, faithfulness, cost/latency per token | Trajectory evals, tool-call accuracy, replayed sandboxes | Multi-turn pass^k, deadlock/loop tests, red-teaming |
| **Deploy** | Model registry, shadow → canary | Prompt/index versioning, gateway routing | Eval-gated release, HITL approval gates, kill switches | Fleet rollout, budgets/quotas, per-agent policy |
| **Operate** | Drift alerts, retraining triggers | Hallucination/injection monitoring, cache & routing tuning | Trace spans, runaway-loop alerts, incident → eval case | Cross-agent containment, audit, privilege escalation alerts |

## Where people mix them up

- **"AI Agent SDLC" vs. "Agentic AI SDLC":** many orgs treat them as synonyms. When a distinction is useful, *AI Agent* leans toward a concrete runtime unit (one agent + tools), while *Agentic AI* leans toward the broader system behaviour (delegation, autonomy, multi-step coordination).
- **Don't forget "AI-assisted SDLC":** using coding agents inside your IDE/CI to build normal software is an AI-accelerated SDLC — you can still ship a boring CRUD microservice without running an Agentic AI SDLC in production. See [8.12 UNIT 2](Phase8c%20%28Hands%20On%20Practical%29.md#812-stage-12--ai-sdlc-week-33) and [AI Workflow](AI%20Workflow.md).
- **Don't read the four as a maturity ladder you must climb:** pick the lightest lifecycle that matches the artifact you ship; a well-evaluated RAG system is not "less advanced" than a multi-agent swarm.

## FDE takeaways

- Name the artifact and the failure modes first — that determines which lifecycle, eval suite and ops stack the customer actually needs.
- Each step up the evolution *adds* a lifecycle concern (data → grounding → trajectory → coordination/safety); it does not replace the previous one.
- Keep the customer's eval report and runbook matched to the right column of the matrix, not a generic checklist.

## Related

- [AI SDLC and Evals](AI%20SDLC%20and%20Evals.md)
- [AI](AI.md) · [Generative AI](Generative%20AI.md) · [AI Agents](AI%20Agents.md) · [Agentic AI](Agentic%20AI.md)
- [AI Architecture](AI%20Architecture.md) · [Asset Promotion as a Gate](Asset%20Promotion%20as%20a%20Gate.md) · [AI Agent Harness](AI%20Agent%20Harness.md)
- [Agent Infrastructure](Agent%20Infrastructure.md) · [Agent Observability](Agent%20Observability.md) · [Agent Deployment](Agent%20Deployment.md)
- [MLOps](MLOps.md) · [LLMOps](LLMOps.md) · [GenAIOps](GenAIOps.md)
- [Phase 8.10 syllabus](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) · [Phase 8.12 syllabus](Phase8c%20%28Hands%20On%20Practical%29.md#812-stage-12--ai-sdlc-week-33)

## References

- Side-by-side practitioner comparison of AI SDLC, GenAI SDLC, AI Agent SDLC and Agentic AI SDLC (dimensions, practice notes and term confusion), supplied as the basis for this note.
- [Phase 8.12 · AI SDLC](Phase8c%20%28Hands%20On%20Practical%29.md#812-stage-12--ai-sdlc-week-33) and [AI SDLC and Evals](AI%20SDLC%20and%20Evals.md).
- **AI / MLOps architecture and lifecycle:** [Google Cloud MLOps](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning); [Google MLOps Practitioners Guide](https://services.google.com/fh/files/misc/practitioners_guide_to_mlops_whitepaper.pdf); [Azure MLOps v2](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/machine-learning-operations-v2); [AWS ML Lens](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/architecture-diagram.html).
- **Generative AI architecture and GLOE:** [AWS Modular GenAI Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/preprod-architecting.html); [AWS GLOE Framework](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html); [AWS GenAIOps](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/genops04-bp02.html); [Google Cloud RAG Reference Architecture](https://docs.cloud.google.com/architecture/gen-ai-rag-vertex-ai-vector-search); [AWS — Building an Enterprise-Ready Generative AI Platform](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/introduction.html) (cross-functional operating model, cost-allocation tagging).
- **Evaluation and asset promotion (8.10 §1.4–1.5):** Chip Huyen, [*AI Engineering*, Chapter 4: Evaluate AI Systems](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch04.html); Martin Fowler, [Continuous Delivery for Machine Learning (CD4ML)](https://martinfowler.com/articles/cd4ml.html); MLflow, [Prompt and Eval Dataset Versioning](https://mlflow.org/articles/prompt-dataset-versioning/) and [Prompt Version Control](https://mlflow.org/articles/prompt-version-control/); full canonical map in [Unit 1 — Gen AI Architecture and SDLC References](Unit%201%20-%20Gen%20AI%20Architecture%20and%20SDLC%20References.md).
- **AI Agent architecture and lifecycle:** [LangChain — The Anatomy of an Agent Harness](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness); [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents); [LangChain — The Agent Development Lifecycle](https://www.langchain.com/blog/the-agent-development-lifecycle); [LangChain Deep Agents](https://docs.langchain.com/oss/python/deepagents/overview).
- **Agentic AI architecture and assurance:** [IBM — Guide to Agentic AI Systems](https://www.ibm.com/think/architectures/patterns/agentic-ai); [IBM — Agentic AI vs. Generative AI](https://www.ibm.com/think/topics/agentic-ai-vs-generative-ai); [IBM — Multi-agent orchestration reference architecture](https://cloud.ibm.com/docs/pattern-multiagent-orchestration-architecture?format=markdown&topic=pattern-multiagent-orchestration-architecture-white-paper); [BMC — Agentic vs. Generative workflow orchestration](https://www.bmc.com/resources/topics/agentic-vs-generative-ai-workflow-orchestration.html); [Beyond Task Success (arXiv:2604.19818)](https://arxiv.org/html/2604.19818); [Trace-Based Assurance Framework (arXiv:2603.18096)](https://arxiv.org/html/2603.18096); [Specification-Governed Agentic Systems](https://doi.org/10.20944/preprints202611.1115.v1); [CEAD (arXiv:2605.08258)](https://arxiv.org/abs/2605.08258).
- **AI-native SDLC:** [Anthropic — The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook).
