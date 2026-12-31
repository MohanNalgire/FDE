# Agentic AI Concepts

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.10](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31), Units 3 (3.1–3.3) and 4.

Design reviews and customer conversations demand precise vocabulary for what agents can and cannot do.

## Foundations

- **What makes a system agentic:** goals, initiative, persistence, adaptation.
- **Traditional AI vs. autonomous systems vs. agentic AI.**
- **Narrow vs. general AI** (weak vs. strong); where today's agents sit.
- When an agent beats a fixed pipeline - and when it doesn't.

## Concepts and types

- Goals, planning, self-reflection, situatedness.
- Agent taxonomies: reactive, deliberative, BDI, hybrid.
- **Planning and task decomposition:** state-space search and operator schemas; hierarchical task networks (HTN).

## Memory and reasoning

- Memory types: working, episodic, semantic, procedural; memory as a retrieval and context-engineering problem.
- Symbolic vs. statistical reasoning; hybrid architectures.
- Decision-making under uncertainty; confidence estimation and calibration.
- Self-reflection and meta-cognition as guardrail inputs.

## Architectures and coordination

- Belief-Desire-Intention (BDI); RAG as an agent architecture; LLM-based agent frameworks.
- Symbolic vs. sub-symbolic trade-offs; cognitive architectures (SOAR, ACT-R) as reference models.
- Multi-agent systems: topologies, roles, coordination, communication, handoffs, delegation; game-theoretic framing.

## Safety and domains

- Value misalignment and specification gaming; interpretability, value learning, corrigibility.
- Fairness, bias and transparency; oversight and governance of autonomous agents; technical risks and mitigation.
- Domains: robotics, education, large-scale automation, autonomous vehicles; high-stakes domains (healthcare, finance) need deterministic rule gates that override probabilistic reasoning - e.g. red-flag detection with emergency routing (see [Phase 20](../syllabus/Phase20.md)).

## FDE framing

- Pick the simplest architecture that satisfies the workflow.
- Map safety and oversight topics to the customer's risk review.

## Related

- [Agentic AI](Agentic%20AI.md)
- [AI Agents](AI%20Agents.md)
- [Agentic Workflows](Agentic%20Workflows.md)
- [AI](AI.md)
- [Phase 8.10](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31)
