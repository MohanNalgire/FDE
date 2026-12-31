# Phase 8C: Agentic Systems, AI SDLC & Production RAG

> [← Phase 8B](Phase8b.md) | [↑ Phase 8](Phase8.md) | [↑ FDE Index](../../README.md) | [Phase 9 →](Phase9.md)

- Part C of [Phase 8: AI Engineering](Phase8.md) (coverage map).
- Stages 8.11–8.16: Gen AI / AI Agent / Agentic AI architecture and SDLC, agentic workflows, AI SDLC, connectors & copilot extensions, real-time multimodal & voice AI, and production RAG systems engineering capstone.

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.11 Stage 11 · Gen AI, AI Agent & Agentic AI: Architecture and SDLC (Week 31)

![[Four Concepts - Architecture and SDLC.excalidraw]]

> **Why:** Required for FDEs in design reviews and customer conversations - precise vocabulary, architecture and SDLC gates for Gen AI, AI Agent and Agentic AI are needed to say what a system can/cannot do and to justify the chosen topology and lifecycle.
>
> **Can ignore:** academic taxonomies and history - keep only what changes a design decision.
>
> **Prerequisite:** Phase 8 · Stages 1–9
>
> **Core technologies (what is covered in this topic):**
> 1. Mermaid
>     - agent topology and oversight diagrams
> 2. LLM APIs
>     - reasoning loop, tool calling, reflection, model fallbacks
> 3. embedding search / vector stores
>     - retrieval grounding and agent memory as retrieval
> 4. confidence calibration tools
>     - uncertainty, abstain, escalation gates
> 5. deterministic rule engines
>     - safety overrides in high-stakes domains
> 6. AI gateway + tracing/eval platform (LiteLLM / LangSmith)
>     - prompt/model versioning, trace spans, eval gates
> 7. CI/CD + IaC
>     - artifact promotion across dev/staging/prod
>
> **Hands-on deliverable:** Write a one-page architecture + SDLC design brief: classify a customer workflow as Gen AI, AI Agent or Agentic AI; draw the component topology; specify the eval gates, approval hooks and ops stack; justify why the simpler level is insufficient.
>
> **Book reference:** Jay Alammar & Maarten Grootendorst, *An Illustrated Guide to AI Agents* - reasoning models, memory, planning, multi-agent systems; AIMA (Russell & Norvig) - intelligent agents, search, planning, uncertainty, multi-agent foundations; Chip Huyen, *AI Engineering* - compound AI systems, evaluation, inference.

------------------------------------------------------------------------
### UNIT 1: Generative AI Architecture & SDLC

> Reference map with canonical sources for §1.1–1.5: [Unit 1 — Gen AI Architecture and SDLC References](../Phase8/Unit%201%20-%20Gen%20AI%20Architecture%20and%20SDLC%20References.md)

> **Builds on:** [8.1 §1.1](Phase8a.md#81-stage-1--ai-engineering-foundations-week-21), [8.5 §1–4](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25), [8.6 §1–4](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26), [8.8 §1–2](Phase8b.md#88-stage-8--ai-architecture-week-29). This unit adds the four-concept vocabulary and Gen AI lifecycle only; revisit those stages for LM internals, prompting, chunking, retrieval and architecture trade-offs.

- **1.1 Gen AI foundations and role in the stack** — [Generative AI](../Phase8/Generative%20AI.md), [AI](../Phase8/AI.md); covered in [8.1 §1.1](Phase8a.md#81-stage-1--ai-engineering-foundations-week-21) and [8.5 §1.1–2.1](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25). Here: Gen AI's position in the AI/ML → Gen AI → AI Agent → Agentic AI chain (see the embedded diagram above).
- **1.2 Compound AI system architecture** — [AI Architecture](../Phase8/AI%20Architecture.md); 
	- 1) modular ingestion/embedding, 
	- 2) retrieval, 
	- 3) orchestration, 
	- 4) frontend/backend, 
	- 5) feedback and 
	- 6) logging services plus 
	- 7) the AI gateway (auth, keys, TPM/RPM quotas, fallback, centralized logging, cost tracking) are covered in [8.5 §3.7–3.8](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25) and [8.8 §1.6, §2.3–2.4](Phase8b.md#88-stage-8--ai-architecture-week-29). Compound framing: system quality comes from orchestrating modular components, with guardrails as a pipeline component rather than an afterthought.
- **1.3 Grounding and retrieval in the Gen AI stack** — [RAG](../Phase8/RAG.md); vector store/index semantics and ingestion-vs-serving pipelines are covered in [8.6 §1–4](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26) and grounding trade-offs in [8.8 §2.1–2.3](Phase8b.md#88-stage-8--ai-architecture-week-29). Failure modes (hallucination, prompt injection, PII leakage) are the risk lens applied in §4.1 below.
- **1.4 GenAI SDLC (GLOE: Development → Preproduction → Production)** — [AI SDLC Evolution and Differences](../Phase8/AI%20SDLC%20Evolution%20and%20Differences.md)
	- 1.4.1 Development/PoC: 
		- prompt optimization, 
		- experiment tracking, 
		- human-labeled eval set, 
		- LLM-as-a-judge
	- 1.4.2 Preproduction: 
		- modular resources, 
		- unit/integration/e2e tests, 
		- online validation, 
		- AI gateway, 
		- tracing, 
		- guardrails and 
		- adversarial/red-team testing
	- 1.4.3 Production: 
		- feedback collection, 
		- shadow testing, 
		- canary/rollback, 
		- continuous monitoring, 
		- cost tagging, 
		- governance sign-off
	- 1.4.4 Asset promotion as a gate — [Asset Promotion as a Gate](../Phase8/Asset%20Promotion%20as%20a%20Gate.md)
		- 6 coupled assets in the release bundle:
			- prompts and context templates
			- LLM version
			- hyperparameters
			- application and harness code
			- eval datasets and rubrics
			- Infrastructure as Code (IaC)
- **1.5 Operating model** — [LLMOps](../Phase8/LLMOps.md), [GenAIOps](../Phase8/GenAIOps.md)
	- 1.5.1 Unit of release & plane separation:
		- immutable release manifest (prompt + model config + index + code + evals + IaC);
		- LLMOps runtime (inference, routing, latency, token economics) vs. GenAIOps governance (eval gates, compliance, audit trails)
	- 1.5.2 Cross-functional ownership & continuous feedback loops:
		- persona boundaries (GenAI Devs, AI Engineers, Platform/DevOps, InfoSec, Product);
		- production traces and user/HITL feedback feeding back into Development eval sets
	- 1.5.3 Reference: [AWS Prescriptive Guidance — Understanding the GLOE Framework](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html)

------------------------------------------------------------------------
### UNIT 2: AI Agent Architecture & SDLC

- **2.1 AI agent definition, taxonomy and agency** — [AI Agents](../Phase8/AI%20Agents.md), [Agency](../Phase8/Agency.md); builds on the chatbot→agent boundary in [8.5 §1.2.3](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25) and tool use in [8.7 §1.1](Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728)
	- 2.1.1 Perceive, reason, use tools, act toward a goal; goals, planning, self-reflection, situatedness
	- 2.1.2 Taxonomies: reactive, deliberative, BDI, hybrid; traditional AI vs. autonomous systems vs. agentic AI — [Automation](../Phase8/Automation.md), [Narrow AI](../Phase8/Narrow%20AI.md), [AGI](../Phase8/AGI.md), [ASI](../Phase8/ASI.md)
- **2.2 Agent = Model + Harness** — [AI Agent Harness](../Phase8/AI%20Agent%20Harness.md)
	- 2.2.1 Harness components: system prompts, tools/skills/MCP, bundled infrastructure (filesystem, bash/code exec, sandbox), orchestration logic, hooks/middleware
	- 2.2.2 ReAct loop with environmental ground truth, stopping conditions and deterministic constraints
	- 2.2.3 Context engineering: compaction, tool-output offloading, skills with progressive disclosure, `AGENTS.md` memory, fighting context rot
	- 2.2.4 Memory and search: short-term state, durable filesystem/git, web/MCP lookup for post-cutoff knowledge
- **2.3 Workflows vs. agents (architecture choice)** — [Agentic Design Patterns](../Phase8/Agentic%20Design%20Patterns.md); fixed workflow topologies are enumerated in [8.7 §3.1](Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728) and [8.8 §1.2](Phase8b.md#88-stage-8--ai-architecture-week-29), and implemented in [8.11 §2.2](#811-stage-11--agentic-workflows-week-32)
	- 2.3.1 Fixed-code workflows: prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer
	- 2.3.2 Dynamic agents: when unpredictable step count justifies autonomy, latency and cost; simplicity, transparency and agent-computer interface principles
- **2.4 Autonomy, gates and control** — [Autonomy Levels](../Phase8/Autonomy%20Levels.md); gate/approval design carried into §4.1 below and [8.11 §6.1.2](#811-stage-11--agentic-workflows-week-32)
	- 2.4.1 Suggested action → approved single step → bounded multi-step → supervised autonomy; map each level to approval gates and rollback
- **2.5 Agent SDLC (Build → Test → Deploy → Monitor → Iterate)** — [AI SDLC Evolution and Differences](../Phase8/AI%20SDLC%20Evolution%20and%20Differences.md)
	- 2.5.1 Build: framework vs. runtime vs. harness; prompts, tools, skills, MCP servers, state, hooks
	- 2.5.2 Test: ground-truth and criteria-based metrics, experiments, multi-turn simulations, offline eval gates
	- 2.5.3 Deploy: durable execution/checkpoint-resume, HITL pause/approval, isolated sandboxes, context/prompt hub
	- 2.5.4 Monitor: full execution traces + feedback attached to runs; production failures become eval cases
	- 2.5.5 Ref: https://www.langchain.com/blog/the-agent-development-lifecycle

------------------------------------------------------------------------
### UNIT 3: Agentic AI Fundamentals & Architectures

- **3.1 What makes a system agentic** — [Agentic AI](../Phase8/Agentic%20AI.md), [Agentic AI Concepts](../Phase8/Agentic%20AI%20Concepts.md)
	- 3.1.1 Goals, initiative, persistence, adaptation; when an agent beats a fixed pipeline (and when it doesn't)
	- 3.1.2 Single-agent system (default) vs. multi-agent system (specialized roles, shared environment); FDE rule: start single
- **3.2 Planning, memory and reasoning** — [Agentic AI Concepts](../Phase8/Agentic%20AI%20Concepts.md); memory hierarchies and reasoning trade-offs introduced in [8.8 §1.4](Phase8b.md#88-stage-8--ai-architecture-week-29) and [8.7 §5.1](Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728)
	- 3.2.1 Classical planning (state-space search, operator schemas), hierarchical task networks (HTN)
	- 3.2.2 Memory types: working, episodic, semantic, procedural; memory as retrieval/context-engineering problem
	- 3.2.3 Symbolic vs. statistical reasoning; decision-making under uncertainty, confidence calibration, self-reflection/meta-cognition
	- 3.2.4 Reasoning models and test-time compute — [Reasoning Models and Test-Time Compute](../Phase8/Reasoning%20Models%20and%20Test-Time%20Compute.md): inference-time scaling, deliberation budgets, latency/cost vs. accuracy, reasoning vs. standard model per loop step
- **3.3 Agentic AI architectures** — [Agentic AI Concepts](../Phase8/Agentic%20AI%20Concepts.md); orchestration styles also in [8.8 §1.2](Phase8b.md#88-stage-8--ai-architecture-week-29), pattern implementations in [8.11 §2.2](#811-stage-11--agentic-workflows-week-32)
	- 3.3.1 BDI; RAG as an agent architecture; LLM-based frameworks (tool-using LLM, planner-executor, supervisor/worker)
	- 3.3.2 Symbolic vs. sub-symbolic trade-offs; cognitive architectures (SOAR, ACT-R) as reference models
	- 3.3.3 Static vs. dynamic workflows: static for regulated/cross-domain auditable processes, dynamic for single-domain short-horizon tasks
	- 3.3.4 Cognitive computing: meaning and link to agent/cognitive architectures; FDE use for translating vague "cognitive" asks into concrete capabilities
- **3.4 Orchestration and multi-agent coordination** — [Agent Orchestration](../Phase8/Agent%20Orchestration.md), [Agentic Orchestration](../Phase8/Agentic%20Orchestration.md)
	- 3.4.1 Orchestrator role: task assignment, workflow sequencing, routing, monitoring/fallback; AI vs. agent vs. multi-agent orchestration
	- 3.4.2 Orchestration styles: centralized, decentralized, hierarchical, federated; selection criteria (control, scalability, resilience, privacy/data boundary)
	- 3.4.3 Supervisor/worker, hierarchical and swarm patterns; dynamic task decomposition, tool routing, context sharing
	- 3.4.4 Orchestrating agents (app layer) vs. agentic orchestration (workflow/control-plane layer): deterministic control around nondeterministic steps; HITL checkpoints and escalation
	- 3.4.5 Operational challenges: coordination, fault tolerance, observability, security, adaptability
	- 3.4.6 Ref: https://www.ibm.com/think/architectures/patterns/agentic-ai
- **3.5 Multi-agent failure modes and containment** — [Multi-Agent Failure Modes](../Phase8/Multi-Agent%20Failure%20Modes.md)
	- 3.5.1 MAS topologies, roles, communication, handoffs and delegation; shared state/memory and conflict resolution
	- 3.5.2 Game-theoretic framing of agent interaction
	- 3.5.3 Role drift, duplicated work, handoff/context loss, looping/deadlock, cascading tool errors, emergent behaviour; containment via step budgets, supervisor veto, tracing

------------------------------------------------------------------------
### UNIT 4: Agentic AI Governance, Assurance & SDLC

- **4.1 Safety, governance and oversight** — responsible-AI gates and security automation are defined in [8.12 §1.6, §4.3](#812-stage-12--ai-sdlc-week-33); here the agent-specific control plane:
	- 4.1.1 Value misalignment and specification gaming
	- 4.1.2 Interpretability, value learning, corrigibility
	- 4.1.3 Fairness, bias, transparency; oversight/governance and technical risk mitigation
	- 4.1.4 Independent governance/control plane outside the agents: delegated identity, per-agent capability limits, policy mediation (allow/rewrite/block), full action audit trail
- **4.2 Four-layer agentic engineering model** — [AI SDLC Evolution and Differences](../Phase8/AI%20SDLC%20Evolution%20and%20Differences.md)
	- 4.2.1 Evaluation (what happened) → Governance (what should happen) → Orchestration (what may happen now) → Assurance (how that claim is proven)
	- 4.2.2 Trajectory-aware metrics: task success, termination reliability, contract compliance, containment, cost efficiency; benchmarks alone are not enough
	- 4.2.3 ODTA runtime-placement test: Observability + Decidability + Timeliness → runtime gate; otherwise Attestability → post-hoc audit or design-time control
	- 4.2.4 Minimum Action-Evidence Bundle for state-changing actions: identity/scope, policy decision, pre-action state, resolved parameters, mediation outcome, external side-effect handle, trace linkage
- **4.3 Specification-governed lifecycle** — [AI SDLC and Evals](../Phase8/AI%20SDLC%20and%20Evals.md)
	- 4.3.1 Define → Design → Develop → Deploy; separate frozen scaffold/spec from versioned runtime configuration (prompts, thresholds, policies)
	- 4.3.2 Assurance mechanisms: Message-Action Traces, step/trace contracts, deterministic replay, structured fault injection
- **4.4 Application domains and decision safety**
	- 4.4.1 Domains: robotics, education, automation, autonomous vehicles, healthcare, finance
	- 4.4.2 Finance (fraud, credit scoring, AML/KYC, docs), healthcare (CDS, imaging, triage, records), retail (recommendation, forecasting, personalization, support, inventory)
	- 4.4.3 High-stakes rule: deterministic rule gates override probabilistic reasoning; sensitive data, approvals, human oversight
	- 4.4.4 Refs: https://arxiv.org/html/2604.19818, https://arxiv.org/html/2603.18096, https://doi.org/10.20944/preprints202611.1115.v1

------------------------------------------------------------------------
### UNIT 5: Agentic UX and Human Control

- **5.1 Agentic UX and human control** — [Agentic UX and Human Control](../Phase8/Agentic%20UX%20and%20Human%20Control.md)
	- 5.1.1 Interruptibility and cancellation
	- 5.1.2 Undo and rollback of agent actions
	- 5.1.3 Confidence and provenance display
	- 5.1.4 Approval-UX design
	- 5.1.5 "What the agent did" summaries

------------------------------------------------------------------------
### UNIT 6: FDE Application

- **6.1 FDE application** — [AI SDLC Evolution and Differences](../Phase8/AI%20SDLC%20Evolution%20and%20Differences.md)
	- 6.1.1 Pick the lightest architecture and lifecycle that fits the artifact (predictive / Gen AI / single agent / agentic system)
	- 6.1.2 Write the one-page design brief: topology, eval gates, approval hooks, ops stack, ADR with rejected alternatives
	- 6.1.3 Map safety/oversight topics to customer risk review and the handover runbook

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.12 Stage 12 · Agentic Workflows (Week 32)

> **Why:** Required for FDEs who ship agentic features - this is the implementation layer that turns concepts into working, evaluated workflows; depth needed per project, not exhaustive mastery of every pattern.
>
> **Can ignore:** patterns outside the current project's scope - consult the catalogue per project.
>
> **Prerequisite:** Phase 8 · Stages 5–10
>
> **Core technologies (what is covered in this topic):**
> 1. Python + LLM APIs
>     - workflow loop, prompting, tool use, context engineering
> 2. MCP Python SDK
>     - MCP tools in the workflow
> 3. LangGraph / CrewAI / AutoGen / LangChain Agents
>     - orchestration framework trade-offs
> 4. RAG + rerankers
>     - agentic RAG, router/supervisor/corrective patterns
> 5. tracing / telemetry stacks
>     - trajectory evals, token/cost telemetry, drift monitoring
>
> **Hands-on deliverable:** Build a small agentic RAG assistant following the handbook's progression (simple agent → context engineering → MCP tools → multimodal RAG), recording which pattern each iteration implements and an eval result per iteration.
>
> **Book reference:** Jay Alammar & Maarten Grootendorst, *An Illustrated Guide to AI Agents* - end-to-end agent patterns, memory, MCP, multi-agent, coding agents; Chip Huyen, *AI Engineering* - agent evaluation and production considerations.

------------------------------------------------------------------------
### UNIT 1: Agentic Workflow Fundamentals & Core Loop

> **Builds on:** [8.7 §3.1, §5.1–5.2](Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728) and [8.10 §2.2–2.3](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31). The core agent loop, tool calling and workflow-vs-agent choice are defined there; this stage turns them into implementable patterns.

- **1.1 Agentic workflows vs. traditional automation** — [Agentic Workflows](../Phase8/Agentic%20Workflows.md) (RPA/rule-based vs. agentic, AOT vs. JIT, when a deterministic pipeline wins; see also [8.10 §3.3.3](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31)).
- **1.2 The agentic workflow loop (core agent loop)** — covered in [8.7 §5.1](Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728) and [8.10 §2.2.2](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31); here applied as the implementation loop with bounded iterations, timeout/cost budget, HITL gate and a worked multi-step IT-troubleshooting example.

------------------------------------------------------------------------
### UNIT 2: Components, Patterns & Context/Memory

- **2.1 Components of agentic workflows** — tools/tool calling in [8.7 §1.1–1.2](Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728); memory/context in [8.8 §1.4](Phase8b.md#88-stage-8--ai-architecture-week-29) and [8.10 §2.2.3–2.2.4](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31); multi-agent frameworks and orchestration in [8.8 §1.2](Phase8b.md#88-stage-8--ai-architecture-week-29) and [8.10 §3.4](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31).
- **2.2 The handbook's design-pattern catalogue** — [Agentic Design Patterns](../Phase8/Agentic%20Design%20Patterns.md); extends the five fixed-code workflows of [8.10 §2.3.1](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) into an 11-pattern implementation catalogue:
	- 2.2.1 Pattern 1 · Prompt chaining
	- 2.2.2 Pattern 2 · Routing (intent / classifier / LLM)
	- 2.2.3 Pattern 3 · Parallelization (sectioning / voting)
	- 2.2.4 Pattern 4 · Tool-using ReAct loop
	- 2.2.5 Pattern 5 · Planner–executor
	- 2.2.6 Pattern 6 · Reflection / generator–critic
	- 2.2.7 Pattern 7 · Supervisor–worker (hierarchical)
	- 2.2.8 Pattern 8 · Handoffs / swarm
	- 2.2.9 Pattern 9 · Agentic RAG (router / CRAG / Self-RAG)
	- 2.2.10 Pattern 10 · Human-in-the-loop (approve / edit / abstain)
	- 2.2.11 Pattern 11 · Memory & context compaction
	- 2.2.12 For each pattern: when to use · cost/latency · failure mode · LangGraph or MCP implementation
- **2.3 Implementation guidelines** — 2.3.1 Start from the simplest pattern that works (see [8.10 §2.3.2](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) and §2.4 below).
- **2.4 When not to use an agent** — 2.4.1 Cost, latency and reliability arguments against agency (see [8.10 §3.1.1](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31)).
- **2.5 Context engineering for agents** — covered in [8.10 §2.2.3](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) (compaction, tool-output offloading, progressive disclosure, context rot).

------------------------------------------------------------------------
### UNIT 3: AI Agent Harness, Agentic RAG & Evaluation

- **3.1 Simple → advanced agentic systems and the agent harness** — [AI Agent Harness](../Phase8/AI%20Agent%20Harness.md); harness definition and responsibilities (§3.1.1–3.1.2) are covered in [8.10 §2.2](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31); here: the progression and long-running harness pattern
	- 3.1.3 Progression: simple agent → tool-using → RAG agent → multi-agent
	- 3.1.4 Long-running harness pattern (initializer/setup + incremental worker, durable artifacts)
	- 3.1.5 Skills and capability packaging — [Agent Skills and Capability Packaging](../Phase8/Agent%20Skills%20and%20Capability%20Packaging.md): versioned tool/skill bundles, progressive disclosure of tool schemas, least-privilege defaults, registry/discovery, reuse across clients (see [8.13 §1.4.7](#813-stage-13--ai-connectors-plugins--copilot-extensions-week-34))
- **3.2 Agentic RAG and multimodal agents** — covered in [8.10 §3.3.1](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31), §2.2.9 above and [8.15 §4.4](#815-stage-15--production-rag-systems-engineering-capstone); here: 3.2.1 multi-agent RAG (router, supervisor, corrective RAG patterns).
- **3.3 Evaluating agentic systems** — trajectory evals introduced in [8.7 §5.2](Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728) and [8.10 §4.2.2](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31); capstone depth:
	- 3.3.1 Trajectory evals and eval-gated iteration
	- 3.3.2 Agentic eval benchmarks and sandboxed test environments — [Agentic Evaluation Benchmarks](../Phase8/Agentic%20Evaluation%20Benchmarks.md): τ-bench, SWE-bench, GAIA, WebArena/OSWorld; replayed tool sandboxes; task success, steps/resolution, cost/task, pass^k; contamination checks
	- 3.3.3 Trajectory safety evals — [Agentic Evaluation Benchmarks](../Phase8/Agentic%20Evaluation%20Benchmarks.md): prompt-injection-triggered tool calls, unauthorized calls, loop/stop adherence, HITL escalation accuracy; see [Phase 12.3](Phase12.md#123-stage-3--ai-red-teaming--adversarial-security-week-42)

------------------------------------------------------------------------
### UNIT 4: [Agent Infrastructure](../Phase8/Agent%20Infrastructure.md)

- **4.1 [Agent infrastructure runtime](../Phase8/Agent%20Infrastructure.md)** — in build order: governed access → isolated runtime → durable state → platform choice
	- 4.1.1 Backend access & API capacity; MCP/tool gateway for identity, authorization, audit and eval-vs-prod routing; credentials kept outside the agent
	- 4.1.2 Sandboxed agent runtime: container/microVM isolation, egress policy, resource and loop budgets, HITL approval gates, idempotent side effects
	- 4.1.3 Job queues, background workers, durable checkpoints and state/memory (one run per conversation, follow-up policy, short-term history + governed long-term memory)
	- 4.1.4 Scaling and platform choice: managed agent platform vs self-hosted orchestration; agent/tool registry and fleet-wide policy

------------------------------------------------------------------------
### UNIT 5: [Agent Observability](../Phase8/Agent%20Observability.md)

- **5.1 [Agent observability](../Phase8/Agent%20Observability.md)** — explain one run, then aggregate many runs
	- 5.1.1 Trace every run: OpenTelemetry GenAI spans (`invoke_agent`, `chat`, `execute_tool`), version-tagged transcripts, privacy/redaction and retention
	- 5.1.2 Token, cost and latency telemetry (TTFT/TPOT, p95/p99, cost per task); avoid span double-counting; alerts for runaway loops and cost anomalies
	- 5.1.3 Drift and quality monitoring: tool-selection accuracy, task completion, guardrail block rate, grounding/citation drift; online evals feeding trajectory evals and regression suites

------------------------------------------------------------------------
### UNIT 6: [Agent Deployment](../Phase8/Agent%20Deployment.md)

- **6.1 [Agent deployment and release](../Phase8/Agent%20Deployment.md)** — version → eval gate → progressive rollout → rollback
	- 6.1.1 Versioned agent artifacts (harness + prompt/skills + model snapshot + tools/MCP + policy + index + eval dataset) with fail-closed CI eval gate (see 3.3)
	- 6.1.2 Production smoke test → shadow mode → limited/HITL pilot → canary → progressive rollout, reviewed on traces, cost and per-slice evals (see 8.12 §1.5)
	- 6.1.3 Rollback, kill switches and version retirement: capability-level disable without code deploy, pre-agreed triggers, incidents fed back into the eval suite

------------------------------------------------------------------------
### UNIT 7: FDE Application

- **7.1 FDE application**
	- 7.1.1 Use pattern catalogue to justify architecture choices in ADRs
	- 7.1.2 Validate patterns against implementation and evals

------------------------------------------------------------------------
### UNIT 8: Agentic Application Archetypes

- **8.1 Agentic application archetypes** — [Computer Use and Coding Agents](../Phase8/Computer%20Use%20and%20Coding%20Agents.md)
	- 8.1.1 Computer-use / browser / GUI agents: DOM + screenshot observation, action grounding, VM/browser sandbox isolation, confirmation for irreversible clicks, fragility on dynamic UI
	- 8.1.2 Coding agents: worktree/container isolation, test-and-diff verification, PR approval gates
	- 8.1.3 When fixed automation beats both

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.13 Stage 13 · AI SDLC (Week 33)

> **Why:** Required for every FDE — the AI lifecycle changes the SDLC (data as dependency, evals as gates, model upgrades as releases) and FDEs must speak both languages to customers.
>
> **Can ignore:** org-specific RACI details — what matters is the artifact each phase produces and the gate that blocks promotion.
>
> **Prerequisite:** Phase 8 · Stages 3–11
>
> **Core technologies (what is covered in this topic):**
> 1. GitHub Actions
>     - eval-gated CI/CD, rollout gates
> 2. RAGAS / golden sets / LLM-as-judge
>     - evaluation gates
> 3. Docker + Kubernetes + vLLM/LiteLLM
>     - served model/agent artifacts with rollback
> 4. MLflow / W&B
>     - model registry and prompt/model versioning
> 5. Kubeflow Pipelines
>     - portable, containerized ML workflows on Kubernetes
> 6. ADRs + runbooks
>     - design and handover artifacts
>
> **Hands-on deliverable:** Take your Stage 7 agent and write its full AI-SDLC delivery packet: intent spec, eval report, release plan (shadow → canary → rollout) and operational runbook.
>
> **Book reference:** Chip Huyen, *AI Engineering* — evaluation methodology, AI-as-judge, inference optimization, observability, feedback loops, and AI system design.

------------------------------------------------------------------------
### UNIT 1: AI SDLC Foundations & Lifecycle

> **Builds on:** [8.10 §1.4–1.5, §2.5, §4.1–4.2](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) and [8.11 §3.3, §5–6](#811-stage-11--agentic-workflows-week-32). GLOE, asset promotion, operating planes and agent rollout are defined there; this stage consolidates them into one delivery packet.

- **1.1 AI SDLC vs. classic SDLC** — covered in [8.10 §1.4](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) and [AI SDLC and Evals](../Phase8/AI%20SDLC%20and%20Evals.md): data as a dependency, probabilistic outputs, model upgrades as releases, evals instead of unit tests, drift instead of bit-rot.
- **1.2 Lifecycle phases** — [8.10 §1.4 GLOE](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) (Development → Preproduction → Production) and [8.10 §2.5](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) (Build → Test → Deploy → Monitor → Iterate); mapped here to discovery and intent → data → build → evaluate → release → operate → retire, with phase gates and sign-offs.
- **1.3 Artifacts per phase** — [AI SDLC and Evals](../Phase8/AI%20SDLC%20and%20Evals.md): 1.3.1 intent spec, data card, model card, ADR, eval report, runbook.
- **1.4 Eval-driven development** — covered in [8.10 §1.4.1, §1.4.4](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) and [8.11 §3.3](#811-stage-11--agentic-workflows-week-32): golden sets and regression gates; eval-gated CI/CD (see §4.1 below).
- **1.5 Release strategy** — covered in [8.10 §1.4.3–1.4.4](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) and [8.11 §6.1](#811-stage-11--agentic-workflows-week-32): dev/staging/prod, shadow → canary → progressive rollout, rollback plan for model and prompt changes.
- **1.6 Responsible AI gates** — covered in [8.10 §4.1–4.3](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31): security review, PII handling, bias/fairness checks, governance sign-off.
- **1.7 Roles and RACI** — [AI SDLC and Evals](../Phase8/AI%20SDLC%20and%20Evals.md): 1.7.1 FDE, ML engineer, data engineer, security, customer SME.
- **1.8 Four evolving SDLCs compared** — covered in [8.10 §1.4 + §2.5 + §4.2](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) and [AI SDLC Evolution and Differences](../Phase8/AI%20SDLC%20Evolution%20and%20Differences.md): AI/ML (data + training pipelines) → GenAI (prompts + grounding) → AI Agent (harness + trajectory evals) → Agentic AI (coordination + safety boundaries); pick the lightest gate set that fits the shipped artifact.

------------------------------------------------------------------------
### UNIT 2: Agentic SDLC & AI-Assisted Delivery

- **2.1 Agentic SDLC** — [AI Workflow](../Phase8/AI%20Workflow.md)
	- 2.1.1 agents across the dev lifecycle: spec-driven development, AI IDEs, agent review loops
	- 2.1.2 enterprise AI tools in daily delivery: GitHub Copilot / Microsoft 365 Copilot / GenAI platforms for coding, code review, documentation, analysis, and productivity workflows (platform integration details in [8.13 §1.2–1.3](#813-stage-13--ai-connectors-plugins--copilot-extensions-week-34))
	- 2.1.3 guardrails: human review, secret/PII handling, license/IP checks, and prompt/log retention policies for AI-assisted work
- **2.2 AI-native SDLC playbook** — [AI SDLC Evolution and Differences](../Phase8/AI%20SDLC%20Evolution%20and%20Differences.md)
	- 2.2.1 non-linear loop across Plan → Design → Build → Test → Deploy → Maintain
	- 2.2.2 committed-artifact chain: `intent.md` → `spec.md` → `plan.md` → diff + tests → PR + review findings → incident record; the commit chain is the audit trail
	- 2.2.3 continuous evals in CI on configuration changes (prompts, skills, hooks, `CLAUDE.md`); hooks as approval gates; humans accountable at judgment gates
	- 2.2.4 Ref: https://claude.com/resources/articles/the-ai-native-sdlc-playbook

------------------------------------------------------------------------
### UNIT 3: XOps Landscape & Operating Models

- **3.1 The XOps landscape** — [Data, AI and Specialized Domain Ops](../Phase8/Data%2C%20AI%20and%20Specialized%20Domain%20Ops.md)
	- 3.1.1 DevOps: application delivery automation — detailed in 3.2
	- 3.1.2 MLOps and ModelOps: model lifecycle and governance — detailed in 3.3
	- 3.1.3 AIOps: operations intelligence for IT incidents — detailed in 3.4
	- 3.1.4 Agentic AIOps: autonomous detection-to-resolution — detailed in 3.5
	- 3.1.5 LLMOps: LLM application runtime operations — detailed in 3.6
	- 3.1.6 GenAIOps (FMOps): generative-AI governance and multimodal operations — detailed in 3.7
	- 3.1.7 AgentOps:
		- trajectory tracing,
		- tool-call telemetry,
		- loop limits, memory state,
		- HITL gates — detailed in 3.8
	- 3.1.8 DataOps:
		- pipeline reliability,
		- lineage and RAG chunking;
	- 3.1.9 AISecOps:
		- prompt-injection defense,
		- PII redaction,
		- jailbreak guardrails,
		- RBAC tool permissions;
	- 3.1.10 AI FinOps (TokenOps):
		- token tracking,
		- dynamic model routing,
		- caching,
		- quota limits,
		- cost per resolved task
	- 3.1.11 framing: these are parallel problem spaces for different teams, not stages on one maturity curve — LogicMonitor, *Ops Explained: AIOps vs. DevOps vs. MLOps vs. Agentic AIOps*: https://www.logicmonitor.com/blog/aiops-devops-mlops-and-agentic-aiops
- **3.2 DevOps** — [DevOps](../Phase13/DevOps.md)
	- 3.2.1 what it is: cultural and technical movement joining software development and operations to build, test and deploy code reliably; CI/CD, Infrastructure as Code (IaC) and container orchestration replaced slow manual release processes
	- 3.2.2 focus area: application delivery automation; primary users: developers and DevOps engineers; core purpose: automate and accelerate code releases
	- 3.2.3 key tools: Jenkins, GitLab CI/CD, Terraform, Kubernetes
	- 3.2.4 why it matters:
		- automates the build-and-release cycle,
		- reduces errors,
		- accelerates deployments and lets teams ship with confidence and consistency
	- 3.2.5 interacts with other Ops:
		- MLOps adapts DevOps principles (CI/CD, versioning) to model workflows;
		- AIOps consumes the telemetry (metrics, events, logs, traces) that DevOps pipelines generate — but DevOps itself does not run ML workflows or manage IT incidents
	- 3.2.6 FDE lens: application-delivery automation is the baseline; AI work adds model and prompt artifacts on top of it, not a replacement for it
- **3.3 MLOps** — [MLOps](../Phase8/MLOps.md)
	- 3.3.1 what it is: disciplined build/deploy/maintain loop for custom ML models trained on the customer's own data; focus area: ML lifecycle management; primary users: ML engineers and data scientists; core purpose: deploy, monitor and retrain models
	- 3.3.2 core use cases: fraud detection, recommendation engines, demand forecasting, computer-vision quality control
	- 3.3.3 workflow: define business objective → gather structured/unstructured data → clean and transform → feature engineering → select algorithm → train and tune → deploy → monitor and retrain → scale and automate
	- 3.3.4 key components: data versioning and lineage (DVC), experiment tracking (MLflow, Weights & Biases), feature stores for consistent transforms, model registry, A/B testing for gradual rollout, drift detection with retraining triggers; typical toolchain also includes Kubeflow, TFX and SageMaker
	- 3.3.5 why it matters: keeps models accurate, stable and useful over time by making a one-off ad hoc process governed, repeatable and production-ready
	- 3.3.6 interacts with other Ops: adapts DevOps principles such as pipeline automation and versioning; supplies trained models that AIOps uses for anomaly detection — but is neither an extension of DevOps nor a prerequisite for AIOps (LogicMonitor)
	- 3.3.7 when NOT to use: API-based or pretrained-LLM work needs no feature-engineering or training infrastructure — forcing MLOps there adds weeks of needless complexity
	- 3.3.8 implementation roadmap: data versioning → experiment tracking → reproducible training pipelines → registry and deployment automation → drift/performance monitoring
	- 3.3.9 FDE lens: use it for genuine trained-model work, not by default for prompting/RAG engagements
	- 3.3.10 Ref (8-step operational loop): https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning
- **3.4 AIOps** — [AIOps](../Phase16/AIOps.md)
	- 3.4.1 what it is: software platforms applying machine learning and analytics to IT operations data — focus area: IT operations and incident intelligence; primary users: IT operations, SREs and NOC teams; core purpose: reduce alert fatigue, detect anomalies and predict outages — see [Ops landscape](../Phase8/Data%2C%20AI%20and%20Specialized%20Domain%20Ops.md)
	- 3.4.2 mindset shift: from "monitor everything" to "understand what matters"; surfaces the problem and accelerates root-cause analysis, but often stops short of action — a human still decides what to do
	- 3.4.3 primary applications: anomaly detection across distributed systems, predictive maintenance, automated root-cause analysis, intelligent alert correlation/noise reduction, capacity planning and resource optimisation
	- 3.4.4 pipeline: define scope → ingest logs/metrics → preprocess/clean/normalise → select algorithm → build models → anomaly detection and RCA → automate remediation → deploy and monitor → optimise continuously
	- 3.4.5 key capabilities: correlation engines, real-time telemetry stream processing, unsupervised learning for unknown failure patterns, time-series forecasting for capacity, natural-language incident summarisation, integration with existing monitoring stacks
	- 3.4.6 AI-system signals: logs, metrics and traces from LLM calls, tools, queues and serving infrastructure; tie latency/cost/error spikes to the release or prompt version that caused them
	- 3.4.7 interacts with other Ops: ingests telemetry from DevOps-managed environments but operates independently of DevOps workflows; may use built-in, third-party or homegrown ML models without requiring an internal MLOps process
	- 3.4.8 value: cuts alert fatigue and mean time to resolution (the Medium guide reports large MTTR and false-positive reductions); enable auto-remediation gradually with human oversight
	- 3.4.9 feed incidents back into eval gates and drift monitoring
	- 3.4.10 implementation roadmap: integrate with current monitoring → baseline normal behaviour → anomaly detection on critical metrics → alert correlation → gradual auto-remediation
	- 3.4.11 FDE lens: without AIOps the customer reports the AI incident before the delivery team sees it
- **3.5 Agentic AIOps** — [AIOps](../Phase16/AIOps.md)
	- 3.5.1 what it is: the next evolution inside IT operations — context-aware, goal-driven AI agents that move from insight to autonomous action, closing the loop between detection and resolution rather than running rule-based scripts or rigid automations
	- 3.5.2 focus area: autonomous incident response; primary users: IT operations, platform teams, SREs and NOC; core purpose: automate real-time resolution and enable self-managing systems
	- 3.5.3 key capabilities: intelligent automation, safe autonomy and policy-driven guardrails
	- 3.5.4 example actions: scale resources during a traffic spike, isolate a failing microservice, rebalance workloads to optimise cost — before users notice an issue
	- 3.5.5 interacts with other Ops: extends AIOps by acting on its insights; operates on telemetry from DevOps-managed environments; may incorporate homegrown, third-party or built-in ML models — an extension of the AIOps category, not a convergence of DevOps, MLOps and AIOps
	- 3.5.6 distinct from AgentOps (3.8): Agentic AIOps automates operation of the customer's IT environment; AgentOps operates the autonomous AI product being delivered
	- 3.5.7 human role: removes repetitive low-value toil rather than replacing teams, so they spend less time firefighting and more time architecting, scaling and innovating
	- 3.5.8 FDE lens: propose guarded autonomy — scope, policy guardrails, approval gates and rollback — before letting agents act on production infrastructure
- **3.6 LLMOps** — [LLMOps](../Phase8/LLMOps.md); runtime/governance plane split and unit of release are defined in [8.10 §1.5](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31). Ops-landscape specifics:
	- 3.6.3 use cases: domain chatbots, document analysis/extraction, code assistance, semantic search
	- 3.6.6 cost dimension: costs accumulate per API call — a 2,000-token prompt can cost roughly four times a 500-token one; track token patterns, compress prompts and cache aggressively
	- 3.6.7 differentiators from MLOps: no training infrastructure, prompts replace feature engineering, evaluation is partly qualitative, latency and cost per request are first-class metrics, versioning covers prompts and context rather than weights
	- 3.6.8 implementation roadmap: prompt versioning/testing → cost and token monitoring → eval framework with test cases → RAG for domain knowledge → feedback loops
	- 3.6.10 FDE lens: the unit of release is prompt + retrieval + model + tools, not just code; even "simple" chatbots need this discipline from day one
- **3.7 GenAIOps (FMOps)** — [GenAIOps](../Phase8/GenAIOps.md); governance plane and GLOE lifecycle in [8.10 §1.4–1.5](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31). Ops-landscape specifics:
	- 3.7.3 use cases: content-generation pipelines, multimodal generation (text, image, audio, video), enterprise generative assistants
	- 3.7.4 production concerns: multimodal serving, GPU orchestration, content-safety and moderation layers, output validation, license/IP and PII controls
	- 3.7.5 governance: quality gates before release, audit trails of prompts/models/context, regulatory and customer-policy sign-off — tied to responsible-AI gates (1.6) and AISecOps (3.1)
	- 3.7.6 differentiators from LLMOps (3.6): LLMOps centres on the LLM runtime and its feedback loops; GenAIOps centres on governing generative output at scale — moderation, provenance, multimodal serving and compliance
	- 3.7.7 implementation roadmap: eval framework with test cases → safety filters and output validation → quality monitoring → cost and latency optimisation → governance sign-off gates
	- 3.7.8 FDE lens: treat generative output as a governed artifact — version it, evaluate it, moderate it and prove compliance before release
	- 3.7.9 Ref (AWS GLOE: PoC → preproduction → production): https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/introduction.html
- **3.8 AgentOps** — [Agentic Workflows](../Phase8/Agentic%20Workflows.md); agent SDLC, observability and rollout are covered in [8.10 §2.5](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) and [8.11 §5–6](#811-stage-11--agentic-workflows-week-32). Ops-landscape specifics:
	- 3.8.2 emerging applications: research agents, DevOps remediation agents, sales qualification, data-analysis agents, multi-step personal assistants
	- 3.8.4 unique challenges: monitoring reasoning chains and decision paths, tool-usage and failure patterns, state across long interactions, evaluating complex tasks, debugging emergent behaviour, autonomy vs. human oversight
	- 3.8.5 observability gap: conventional monitoring shows what happened, not why — AgentOps needs full execution traces (tools considered, facts retrieved, strategy changes)
	- 3.8.6 reality check: most teams do not need AgentOps yet; it becomes necessary with dynamic tool selection, unscripted multi-step planning, self-correction/retries or ambiguous goals — otherwise LLMOps is enough
	- 3.8.7 implementation roadmap: clear task boundaries and success criteria → execution tracing → HITL approval workflows → agent-specific eval metrics → rollback and recovery procedures
	- 3.8.8 FDE lens: master LLMOps before adding agency; earn AgentOps complexity from the workflow
	- 3.8.9 Agent-specific SLOs and error budgets — [Agent SLOs and Error Budgets](../Phase8/Agent%20SLOs%20and%20Error%20Budgets.md): task success rate, steps per resolution, loop-abort rate, approval/override rate, cost per resolution; tie to [Phase 16.1](Phase16.md#161-stage-1--production-observability-week-49)
- **3.9 Choosing the ops stack (decision framework)** — [Data, AI and Specialized Domain Ops](../Phase8/Data%2C%20AI%20and%20Specialized%20Domain%20Ops.md)
	- 3.9.1 decision tree: training a model from scratch on your own data → MLOps; using AI to manage infrastructure/operations → AIOps or Agentic AIOps if the goal is autonomous resolution; building on existing LLMs → LLMOps; governing generative/multimodal output at scale → GenAIOps; autonomous multi-step product behaviour → AgentOps
	- 3.9.2 common mismatches: applying MLOps to LLM projects (feature pipelines and training infra for API calls — weeks of waste); skipping LLMOps for "simple" chatbots (degraded answers, spiralling cost, unchecked hallucination); rushing to AgentOps before LLMOps maturity; treating the Ops areas as a maturity ladder to "graduate" through (LogicMonitor)
	- 3.9.3 evolution path: MLOps (custom prediction models) → LLMOps (LLM integration) → GenAIOps (generative governance) → AIOps (AI-managed infrastructure) → Agentic AIOps (autonomous resolution) → AgentOps (autonomous agents) — a useful investment sequence, but each area still solves a distinct problem for a distinct team
	- 3.9.4 questions to ask: what is the AI actually doing; is it training, adapting or calling a model; what are today's operational pain points; what capability is genuinely needed
	- 3.9.5 FDE lens: record the choice in the ADR and show why the simpler stack is insufficient before promoting
- **3.10 How the disciplines stack** — [Data, AI and Specialized Domain Ops](../Phase8/Data%2C%20AI%20and%20Specialized%20Domain%20Ops.md)
	- 3.10.1 foundation layer: DevOps, DataOps and AIOps; agentic extension of that layer: Agentic AIOps
	- 3.10.2 model layer: MLOps, ModelOps, LLMOps and GenAIOps
	- 3.10.3 autonomy layer: AgentOps
	- 3.10.4 cross-cutting controls: AISecOps and AI FinOps
	- 3.10.5 caveat: this stack view is a teaching aid — in practice (LogicMonitor) these are parallel problem spaces for different teams, not layers to be climbed in order
	- 3.10.6 Phase 8 owns this map; Phases 12, 15 and 16 own the security, cost and observability deep-dives

------------------------------------------------------------------------
### UNIT 4: Deployment, Pipelines & DevSecOps

- **4.1 Model deployment & MLOps pipeline (hands-on)** — [MLOps](../Phase8/MLOps.md); eval-gated promotion and the 6-asset immutable release bundle are defined in [8.10 §1.4.4](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) and [Asset Promotion as a Gate](../Phase8/Asset%20Promotion%20as%20a%20Gate.md)
	- 4.1.2 containerized model/agent serving (Docker/Kubernetes, vLLM/LiteLLM) with rollback
	- 4.1.3 deliverable: CI/CD pipeline that versions prompt+model, runs golden/RAGAS evals, deploys to staging → prod, and can roll back
- **4.2 Kubeflow and portable ML pipelines** — [MLOps](../Phase8/MLOps.md)
	- 4.2.1 Kubeflow Pipelines: declarative, containerized ML workflows on Kubernetes; each step is a reusable component with typed inputs/outputs
	- 4.2.2 artifacts, caching and reproducibility; lineage across data prep, training, evaluation and deployment
	- 4.2.3 related tooling: KServe for model serving, Katib for hyperparameter tuning, feature stores for reusable features
	- 4.2.4 Kubeflow vs. generic CI/CD (GitHub Actions): use a dedicated ML pipeline platform when the customer has the Kubernetes estate and MLOps maturity; avoid platform sprawl
	- 4.2.5 FDE lens: portable pipelines make handover and re-runs reproducible across client environments
- **4.3 DevSecOps** — [DevSecOps](../Phase13/DevSecOps.md)
	- 4.3.1 embed security, compliance and governance controls in every SDLC gate
	- 4.3.2 shift-left security automation: SAST/DAST, dependency and SBOM scanning, secret scanning, policy-as-code
	- 4.3.3 compliance-driven development: evidence and approvals as pipeline gates, linked to the responsible-AI gates (1.6) and AISecOps (3.1) — see [Phase 12](Phase12.md)
	- 4.3.4 no promotion without security, license/IP and governance sign-off

------------------------------------------------------------------------
### UNIT 5: Emerging Tech Evaluation

- **5.1 Emerging-technology evaluation** — [AI SDLC and Evals](../Phase8/AI%20SDLC%20and%20Evals.md)
	- 5.1.1 maintain a tech radar (adopt / trial / assess / hold) for new AI tools, models and frameworks
	- 5.1.2 run time-boxed evaluations with explicit success criteria and a publish/decide step; avoid novelty-driven adoption
	- 5.1.3 agentic tech-radar "assess" items (out of scope for core FDE delivery): agentic RL / self-training agents, full A2A / AG-UI / AP2 protocol implementation specs, academic AGI taxonomy — revisit only when a customer engagement justifies them

------------------------------------------------------------------------
### UNIT 6: FDE Application

- **6.1 FDE application** — [AI SDLC and Evals](../Phase8/AI%20SDLC%20and%20Evals.md)
	- 6.1.1 map your engagement to the customer's SDLC gates: design review, security review, UAT, go-live
	- 6.1.2 every AI deliverable needs its eval report and runbook before handover
	- 6.1.3 measure AI-adoption impact (cycle time, defect rate, PR lead time) and publish a developer enablement playbook for the customer team
	- 6.1.4 mentor teams on AI-assisted development tools, coding copilots, automated testing and intelligent workflow automation

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.14 Stage 14 · AI Connectors, Plugins & Copilot Extensions (Week 34)

> **Why:** Highly required for FDEs - connectors/plugins are a common deliverable, bringing GenAI into the enterprise tools developers already use; depth needed is secure contract, auth and lifecycle, not every platform's marketplace steps.
>
> **Can ignore:** platform-specific marketplace publishing steps until a customer targets that platform.
>
> **Prerequisite:** Phase 3 · Stage 3; Phase 5 · Stages 1, 5; Phase 8 · Stages 5, 7, 12
>
> **Core technologies (what is covered in this topic):**
> 1. MCP Python SDK / FastMCP
>     - MCP connectors and tool/action servers
> 2. GitHub Copilot Extensions / Agent Skills
>     - developer-tool integrations
> 3. Microsoft 365 Copilot
>     - Graph connectors, actions, Teams manifests
> 4. OpenAI Actions / Apps SDK
>     - action/tool contracts
> 5. OAuth2/OIDC + Secret Managers
>     - scoped auth, least privilege, secret rotation
> 6. REST/GraphQL/webhooks
>     - adapter patterns behind a stable interface
>
> **Hands-on deliverable:** Build one reusable AI connector (MCP server + REST action) and expose it as a GitHub Copilot extension/skill and a Microsoft 365 Copilot/Teams-compatible action, with OAuth2, audit logs, versioned schema, and an enablement README.
>
> **Book reference:** Chip Huyen, *AI Engineering* - tool use and agent interfaces; Jay Alammar & Maarten Grootendorst, *An Illustrated Guide to AI Agents* - MCP and tool-use patterns.

------------------------------------------------------------------------
### UNIT 1: Connector Fundamentals & Platform Integrations

- **1.1 Connector and extension concepts**
	- 1.1.1 AI connector vs plugin vs extension vs agent skill vs action/tool
	- 1.1.2 Manifest/schema contract (inputs, outputs, errors, auth, permissions)
	- 1.1.3 Versioning, backward compatibility, deprecation and tenant configuration
- **1.2 Microsoft 365 Copilot and enterprise platform integrations**
	- 1.2.1 M365 Copilot extensibility: Graph connectors, plugins/actions, Teams message extension/agent surfaces
	- 1.2.2 Grounding on enterprise data (SharePoint/OneDrive/ServiceNow/Jira/SQL) with permission trimming
	- 1.2.3 Admin consent, tenant policies, data boundary and compliance review
- **1.3 GitHub Copilot extensions and developer-tool integrations**
	- 1.3.1 GitHub Copilot extensions/skills, chat participants, repo/context grounding
	- 1.3.2 SDLC workflows: PR review, issue triage, docs generation, test generation, CI failure analysis
	- 1.3.3 Safe tool use: read-only by default, explicit approval for writes
- **1.4 Reusable connector engineering**
	- 1.4.1 REST/GraphQL/webhook/MCP adapters behind a stable domain interface
	- 1.4.2 Idempotency, retries, rate limits, pagination, DLQ/replay, schema mapping
	- 1.4.3 Observability: structured logs, traces, usage/cost metrics, health checks
	- 1.4.4 FastMCP for rapid Python MCP servers; low-level SDK for custom transports/sessions
	- 1.4.5 Enterprise connector targets (workflow platforms, ERP/CRM suites, Snowflake, graph DBs) — same auth/schema/read-vs-write/least-privilege pattern
	- 1.4.6 Snowflake as AI data platform (roles/role-transfer, semantic layer, query-backed tools, grounding, caching/cost governance) — see [Phase 21](Phase21.md)
	- 1.4.7 Agent Skills / tool bundles — [Agent Skills and Capability Packaging](../Phase8/Agent%20Skills%20and%20Capability%20Packaging.md): versioned capability packages, explicit invocation contracts, least-privilege defaults, reuse across clients (see 8.11 §3.1.5)

------------------------------------------------------------------------
### UNIT 2: Security & Lifecycle

- **2.1 Security and credential management**
	- 2.1.1 OAuth 2.0/OIDC, scoped tokens, least privilege, secret rotation, workload identity
	- 2.1.2 Vault-backed secrets, no hardcoded keys, scanning
	- 2.1.3 MCP server supply chain (vet, pin, scope credentials, audit tool calls) — [MCP Security and Limitations](../Phase8/MCP%20Security%20and%20Limitations.md)
	- 2.1.4 On-behalf-of-user (OBO) delegated auth — [Agent Identity and Delegated Authorization](../Phase8/Agent%20Identity%20and%20Delegated%20Authorization.md): agent identity vs. user identity, per-action consent, token exchange, downstream audit correlation; see 8.7 §2.7.5 and [Phase 12.2](Phase12.md#122-stage-2--authentication-rbac--credentials-week-41)
- **2.2 Integration lifecycle management**
	- 2.2.1 Sandbox → pilot → rollout, versioned releases, deprecation, support/runbook

------------------------------------------------------------------------
### UNIT 3: FDE Application

- **3.1 FDE application**
	- 3.1.1 Package field-built integrations as reusable core connectors, not one-off scripts
	- 3.1.2 Provide docs, sample prompts, troubleshooting, and enablement sessions for dev teams

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.15 Stage 15 · Real-Time Multimodal & Voice AI (Week 37)

> **Why:** Conditionally required for FDEs on multimodal/voice engagements - low-latency voice/vision is the product there; depth needed is streaming integration, not model training.
>
> **Can ignore:** training speech/vision models themselves - integrate providers and focus on the sub-500ms streaming pipeline.
>
> **Prerequisite:** Phase 8 · Stage 3; Phase 9 · Stage 2
>
> **Core technologies (what is covered in this topic):**
> 1. LiveKit / Pipecat
>     - real-time media transport and agent orchestration
> 2. Deepgram
>     - streaming Speech-to-Text
> 3. TTS providers
>     - low-latency speech synthesis
> 4. WebSockets / WebRTC
>     - real-time transport
> 5. barge-in logic
>     - interruption handling in the voice loop
>
> **Hands-on deliverable:** Build a sub-500ms real-time voice/vision assistant that answers queries over your knowledge base with interruption handling.
>
> **Book reference:** Chip Huyen, *AI Engineering* - multimodal and production latency considerations; Jurafsky & Martin, *SLP3* - speech, ASR/TTS, dialogue systems.

------------------------------------------------------------------------
### UNIT 1: Multimodal & Voice Fundamentals

- **1.1 Multimodal AI fundamentals**
	- 1.1.1 Modalities: text, speech/audio, images/video; real-time = streaming + low latency
	- 1.1.2 Voice pipeline: STT → LLM → TTS, with barge-in and feedback loops
	- 1.1.3 Vision in the loop: frames/images parsed and grounded into LLM context
	- 1.1.4 Latency budgets (turn-taking, time-to-first-token/byte)
	- 1.1.5 FDE scope: integrate providers/orchestrate pipeline; do not train speech/vision models
- **1.2 Low-latency WebSockets / WebRTC**
	- 1.2.1 Duplex transport for streaming audio/video; backpressure, reconnection, jitter handling
- **1.3 Streaming Speech-to-Text (STT)**
	- 1.3.1 Partial transcripts, endpointing, provider latency vs accuracy trade-offs
- **1.4 Text-to-Speech (TTS)**
	- 1.4.1 Streaming synthesis, voice consistency, time-to-first-byte budget
- **1.5 Barge-in interruption**
	- 1.5.1 Detect user speech during playback, cancel in-flight TTS, re-plan the turn

------------------------------------------------------------------------
### UNIT 2: Vision & Agentic Video

- **2.1 Vision parsing**
	- 2.1.1 Frame/screen capture, OCR and object parsing in the live loop
	- 2.1.2 Frame sampling vs streaming video models; temporal context and event detection — [Computer Vision](../Phase8/Computer%20Vision.md)
- **2.2 Agentic video understanding**
	- 2.2.1 Video as sampled frames/clips; agent decides when to sample/inspect/act
	- 2.2.2 Temporal reasoning across frames (sequence, changes, anomalies)
	- 2.2.3 Latency, bandwidth and privacy trade-offs; blur/redact by default; log only what needed
	- 2.2.4 Use cases (live monitoring, visual QA, remote assistance) and when a fixed rule beats an agent

------------------------------------------------------------------------
### UNIT 3: FDE Application

- **3.1 FDE application**
	- 3.1.1 Integrate provider STT/TTS; measure end-to-end latency
	- 3.1.2 Handle interruption safely; ground answers in enterprise data

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.16 Stage 16 · Production RAG Systems Engineering (Capstone)

> **Why:** End-to-end production RAG requires combining ingestion, retrieval, generation, evaluation, security, and deployment into one reliable system.
>
> **Prerequisite:** Phase 8 · Stages 3, 5, 6, 7, 10, 11
>
> **See also:** [Building RAG Systems](../Phase8/Building%20RAG%20Systems.md), [RAG Pipeline and Optimization](../Phase8/RAG%20Pipeline%20and%20Optimization.md), [Data Ingestion and Cleaning](../Phase8/Data%20Ingestion%20and%20Cleaning.md), [Vector Embeddings and Search](../Phase8/Vector%20Embeddings%20and%20Search.md), [LLMOps](../Phase8/LLMOps.md), [RAG Guardrails](../Phase8/RAG%20Guardrails.md)

------------------------------------------------------------------------
### UNIT 1: Foundations of Retrieval-Augmented Generation & Data Ingestion

> **Builds on:** [8.3 §1–2](Phase8a.md#83-stage-3--data-ingestion-and-cleaning-week-23), [8.5 §4](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25), [8.6 §1–2](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26), [8.8 §1.1](Phase8b.md#88-stage-8--ai-architecture-week-29). Only capstone-only depth and the integration labs are listed here.

- **1.1 RAG Architecture Fundamentals** — covered in [8.5 §4.5](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25), [8.6 §1.1](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26) and [8.8 §1.1](Phase8b.md#88-stage-8--ai-architecture-week-29): parametric vs. non-parametric memory; fine-tuning vs. RAG vs. long-context trade-offs; offline ingestion vs. online inference lifecycle.
- **1.2 Document Parsing & Unstructured Data Extraction** — covered in [8.3 §1.2, §1.5](Phase8a.md#83-stage-3--data-ingestion-and-cleaning-week-23); capstone depth: Docling / Unstructured.io / LlamaParse / PyMuPDF, layout-aware table extraction, OCR + VLM parsing for scanned PDFs.
- **1.3 Chunking & Text Segmentation Strategies** — covered in [8.6 §2.3](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26) and [8.5 §2.4–2.5](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25); capstone depth: late chunking, hierarchical parent-child (small-to-big) and sentence-window retrieval.
- **1.4 Metadata Engineering** — covered in [8.3 §2.2](Phase8a.md#83-stage-3--data-ingestion-and-cleaning-week-23) and [8.6 §3.6](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26); capstone depth: LLM-generated summaries, keywords and entity extraction as retrieval metadata.
- **1.5 Practical Lab 1:** Building a Multi-Format Document Ingestion & Metadata Tagging Pipeline

------------------------------------------------------------------------
### UNIT 2: Vector Representations, Embeddings & Vector Databases

> **Builds on:** [8.6 §2–4](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26).

- **2.1 Vector Space & Embedding Models** — dense vs. sparse, cosine/dot/L2 and embedding selection covered in [8.6 §2.1–2.2, §3.2](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26); capstone depth: MTEB leaderboard, dimensionality, Matryoshka embeddings, proprietary vs. open-weight (OpenAI text-embedding-3, Cohere embed-v3, BGE-M3, E5).
- **2.2 Vector Indexing Algorithms** — exact KNN and HNSW covered in [8.6 §3.3](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26); capstone depth: IVF (inverted file index) and Product Quantization (PQ) compression trade-offs.
- **2.3 Vector Storage Systems** — store selection covered in [8.6 §4.1](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26); capstone depth: pre-filtering vs. post-filtering mechanics across dedicated (Qdrant, Pinecone, Weaviate, Milvus), relational/hybrid (pgvector, MongoDB Atlas, Elasticsearch/OpenSearch) and embedded stores (ChromaDB, FAISS, LanceDB).
- **2.4 Practical Lab 2:** Deploying a Vector Store with HNSW Indexing & Metadata Pre-Filtering

------------------------------------------------------------------------
### UNIT 3: Advanced Retrieval & Query Optimization

> **Builds on:** [8.6 §3.1, §3.4–3.5](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26), [8.8 §1.3, §2.4–2.5](Phase8b.md#88-stage-8--ai-architecture-week-29).

- **3.1 Hybrid Search Architecture** — BM25 + dense + RRF covered in [8.6 §3.1, §3.5](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26); capstone depth: TF-IDF/SPLADE lexical variants and Reciprocal Rank Fusion score combination.
- **3.2 Query Transformation & Routing** — query rewriting and intent routing covered in [8.6 §1.1.5](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26) and [8.8 §2.4–2.5](Phase8b.md#88-stage-8--ai-architecture-week-29); capstone depth: sub-query decomposition, multi-query expansion, HyDE, step-back prompting, semantic vs. logical routing (vector store / SQL / web search).
- **3.3 Post-Retrieval Processing & Reranking** — cross-encoder reranking covered in [8.6 §3.4](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26); capstone depth: bi- vs. cross-encoders, Cohere Rerank / BGE-Reranker / FlashRank, context compression and lost-in-the-middle mitigation.
- **3.4 GraphRAG (Knowledge Graph + Vector Retrieval)** — covered in [8.8 §1.3](Phase8b.md#88-stage-8--ai-architecture-week-29), [8.5 §4.3](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25) and [8.3 §1.5.3](Phase8a.md#83-stage-3--data-ingestion-and-cleaning-week-23); capstone depth: entity-relationship extraction and graph construction (Neo4j, Microsoft GraphRAG), multi-hop reasoning over subgraphs + vector chunks.
- **3.5 Practical Lab 3:** Implementing Hybrid Search (BM25 + Dense) with Cross-Encoder Reranking

------------------------------------------------------------------------
### UNIT 4: RAG Orchestration Frameworks, Generation & Agentic RAG

> **Builds on:** [8.5 §3.1–3.3](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25), [8.7 §3.1, §4.1](Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), [8.8 §1.4, §2.3](Phase8b.md#88-stage-8--ai-architecture-week-29), [8.11 §2.2.9, §3.1–3.2](#811-stage-11--agentic-workflows-week-32).

- **4.1 RAG Orchestration Frameworks** — LlamaIndex (data-centric), LangChain/LangGraph/Haystack (chain & graph workflows), Vercel AI SDK / LangChain.js (TypeScript/web), and zero-dependency raw SDK pipelines; framework choice per [8.7 §4.1](Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728).
- **4.2 Grounded Generation & Prompt Engineering** — covered in [8.5 §3.1–3.3](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25) and [8.6 §5.1.2](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26); capstone depth: strict context adherence, inline verifiable citations, abstention on unanswerable queries.
- **4.3 Conversational Memory & State Management** — covered in [8.5 §1.2.2](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25) and [8.8 §1.4](Phase8b.md#88-stage-8--ai-architecture-week-29); capstone depth: history-aware retrievers and short-term session vs. long-term user memory.
- **4.4 Agentic RAG Patterns** — covered in [8.11 §2.2.9, §3.2](#811-stage-11--agentic-workflows-week-32); capstone depth: tool-calling retrievers and multi-source federation, Self-RAG and Corrective RAG (CRAG), HITL verification workflows.
- **4.5 Practical Lab 4:** Building a Stateful, Citation-Backed Agentic RAG Pipeline with Corrective Fallback

------------------------------------------------------------------------
### UNIT 5: Evaluation, Benchmarking & LLMOps Observability

> **Builds on:** [8.4 §2.4](Phase8a.md#84-stage-4--data-labeling-data-annotation--active-learning-week-24), [8.6 §3.7](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26), [8.11 §5](#811-stage-11--agentic-workflows-week-32), [8.12 §1.4, §3.6](#812-stage-12--ai-sdlc-week-33).

- **5.1 Evaluation Dataset Engineering** — golden datasets covered in [8.4 §2.4](Phase8a.md#84-stage-4--data-labeling-data-annotation--active-learning-week-24) and [8.12 §1.4](#812-stage-12--ai-sdlc-week-33); capstone depth: question / ground-truth context / ground-truth answer triples and automated synthetic test-data generation.
- **5.2 Quantitative RAG Evaluation Metrics** — retrieval metrics covered in [8.6 core technologies #6 + §3.7](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26) and LLM-as-a-judge in [8.10 §1.4.1](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31); capstone depth: Hit Rate, MRR, NDCG, Context Precision/Recall, Faithfulness, Answer Relevance/Correctness with Ragas, DeepEval, TruLens.
- **5.3 Production Tracing & Observability** — covered in [8.11 §5](#811-stage-11--agentic-workflows-week-32) and [8.12 §3.6–3.8](#812-stage-12--ai-sdlc-week-33); RAG-specific spans: distributed retrieval/generation tracing, token usage, cost per query, TTFT, and Langfuse / LangSmith / Arize Phoenix / OpenTelemetry.
- **5.4 Practical Lab 5:** Setting Up Automated Ragas Evaluation & End-to-End Query Tracing

------------------------------------------------------------------------
### UNIT 6: Enterprise Security, Governance & Guardrails

> **Builds on:** [8.3 §1.4](Phase8a.md#83-stage-3--data-ingestion-and-cleaning-week-23), [8.6 §3.6](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26), [8.10 §1.3, §4.1](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31), [8.12 §1.6, §4.3](#812-stage-12--ai-sdlc-week-33).

- **6.1 Identity & Access Control** — metadata filtering covered in [8.6 §3.6](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26); capstone depth: document-level RBAC/ABAC and syncing Okta / Active Directory permissions into vector metadata.
- **6.2 Data Privacy & Compliance** — PII redaction covered in [8.3 §1.4](Phase8a.md#83-stage-3--data-ingestion-and-cleaning-week-23); capstone depth: Microsoft Presidio / AWS Comprehend pipelines, encryption at rest and in transit, zero-data-retention (ZDR) LLM endpoints.
- **6.3 AI Safety & Guardrails** — prompt injection and governance covered in [8.10 §1.3.2, §4.1](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31) and [8.6 §1.1.5](Phase8b.md#86-stage-6--rag-systems--vector-search-week-26); capstone depth: direct and indirect injection in retrieved documents, topical guardrails and output moderation (NeMo Guardrails, Guardrails AI, Llama Guard), plus [Agentic Red-Teaming](../Phase8/Agentic%20Red-Teaming.md) (poisoned-doc → unauthorized tool call, cross-tenant exfiltration, tool poisoning; release gate on [Phase 12.3](Phase12.md#123-stage-3--ai-red-teaming--adversarial-security-week-42)).
- **6.4 Practical Lab 6:** Enforcing Multi-Tenant RBAC Filtering & Prompt Injection Guardrails

------------------------------------------------------------------------
### UNIT 7: Cloud Architecture, Scaling & Production Deployment

> **Builds on:** [8.3 §2.3](Phase8a.md#83-stage-3--data-ingestion-and-cleaning-week-23), [8.5 §3.4, §3.7](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25), [8.9 §2.3](Phase8b.md#89-stage-9--model-customization-week-30), [8.10 §1.4.3–1.4.4](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31).

- **7.1 Backend API & Asynchronous Ingestion Architecture** — SSE covered in [8.5 §3.4](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25) and CDC/incremental sync in [8.3 §2.3](Phase8a.md#83-stage-3--data-ingestion-and-cleaning-week-23); capstone integration: FastAPI/NestJS streaming APIs, event-driven ingestion workers (Celery, BullMQ, Kafka, AWS SQS), SHA-256 file hashing with incremental upserts/deletions.
- **7.2 Performance & Cost Optimization (FinOps)** — caching, routing and quantization covered in [8.5 §3.7, §2.5](Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25) and [8.9 §2.3](Phase8b.md#89-stage-9--model-customization-week-30); capstone depth: semantic caching (Redis / GPTCache), prompt caching + small-model routing/grading vs. large-model synthesis, vector quantization and storage tiering; [Agent Loop Budgets](../Phase8/Agent%20Loop%20Budgets.md): max steps/time/tokens per task, tool-call caching, mid-loop model cascading; see [Phase 15](Phase15.md).
- **7.3 Cloud-Native RAG Reference Architectures** — new to Phase 8: AWS (Bedrock Models & Knowledge Bases, OpenSearch Serverless / Aurora pgvector, ECS Fargate, S3 event notifications), Azure (AI Foundry, AI Search hybrid + Semantic Ranker, Container Apps, Blob Storage), GCP (Vertex AI, AlloyDB pgvector / Vertex AI Search, Cloud Run, Cloud Storage), self-hosted/private cloud (vLLM / Ollama, Qdrant, PostgreSQL, Kubernetes).
- **7.4 Practical Lab 7:** Containerizing & Deploying a Full-Stack Cloud RAG Service with Semantic Caching and Async Ingestion

## References

- Core books, supporting references, and LLM/RAG video references for Stages 8.5–8.9 are in [Phase 8B References](Phase8b.md#references).

### Agent orchestration references

- IBM — What is AI agent orchestration?: https://www.ibm.com/think/topics/ai-agent-orchestration
- Kestra — Agentic Orchestration vs Orchestrating Agents: What's the Difference?: https://kestra.io/resources/ai/agentic-orchestration-vs-orchestrating-agents

### Asset promotion and release gates references

> Full pillar-by-pillar list in [Asset Promotion as a Gate](../Phase8/Asset%20Promotion%20as%20a%20Gate.md#references) (see [8.10 §1.4.4](#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31)).

- Foundational CD4ML: Martin Fowler, [Continuous Delivery for Machine Learning](https://martinfowler.com/articles/cd4ml.html); Thoughtworks, [CD4ML technique](https://www.thoughtworks.com/en-in/radar/techniques/continuous-delivery-for-machine-learning-cd4ml).
- Textbook: Chip Huyen, [*AI Engineering*](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) Ch. 4–5 — automated eval pipelines, prompt/model versioning ([Ch. 5](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch05.html)).
- Registries: MLflow, [Prompt Version Control](https://mlflow.org/articles/prompt-version-control/) & [Prompt & Eval Dataset Versioning](https://mlflow.org/articles/prompt-dataset-versioning/); Langfuse, [Prompt Version Control](https://langfuse.com/docs/prompt-management/features/prompt-version-control).
- Release & gate patterns: Arthur AI, [Version & Rollback for LLM Agent Prompts](https://www.arthur.ai/column/version-rollback-prompts-llm-agents); Joinloop, [Prompt Versioning and Release Management](https://joinloop.co.in/blog/prompt-versioning-registry-release-management-llm-apps); Anaconda, [Guide to LLMOps](https://www.anaconda.com/blog/guide-to-llmops).

