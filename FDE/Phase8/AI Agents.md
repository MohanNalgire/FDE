# AI Agents

> [← Computer Vision](Computer%20Vision.md) | [↑ FDE Index](../README.md) | [Agentic AI →](Agentic%20AI.md)

An AI agent is a system that can perceive context, reason, and take actions toward a goal.

## Core components

- **Goal/Task:** what the agent is trying to accomplish.
- **Perception/Input:** user input, data, tool results, or environment signals.
- **Reasoning/Planning:** decides next steps (LLM or rules).
- **Tools/Actions:** APIs, code, search, DB, or workflows it can call.
- **Memory/State:** keeps context across steps (working/episodic/semantic/procedural).

## Core agent loop

Perceive (goal + context + tool results) → reason/decide (pick next action) → act (tool/action) → observe (result) → repeat until a stop condition (final answer, max steps, timeout/cost budget, human approval, or unrecoverable error).

## Single-agent system

- One autonomous agent works independently toward a goal; centralized control, no peer agents.
- Best for well-defined problems with minimal external interaction (recommendation, fraud detection, support triage).
- Strengths: simpler, cheaper, more predictable.
- Limits: one reasoning loop and one context window cap scope; no division of labor or parallelism.

## Multi-agent system

- Multiple autonomous, interacting agents in a shared environment collaborate/coordinate/negotiate/compete toward individual or collective goals; decision-making is distributed.
- **Core components:** agents (role-specific), shared environment (resources/constraints/communication medium), interaction mechanisms (messages/transports, e.g. JSON/HTTP/MQTT; ACLs such as FIPA ACL/KQML; coordination by bidding/voting/contract nets).
- **How it works:** perception → reasoning (LLM "brain") → action → interaction with peers → orchestration (supervisor/graph sequences agents; frameworks: CrewAI, AutoGen, LangGraph).
- **Benefits:** specialization, scalability, robustness, adaptability, parallelism, shared learning.
- **Challenges:** communication overhead, emergent behavior, safety/data leakage, cost, hard debugging/eval, hallucination/grounding risk (needs trajectory tracing + eval gates).
- **Use cases:** multi-step workflows (supply chain, support, software dev), dynamic environments (traffic, warehouses, robotics), simulation/modeling.
- **Implementation steps:** define goals → design agent roles/capabilities → model environment → choose communication/coordination → integrate tools → build with framework → test/validate → deploy/monitor.
- **FDE rule:** start with a single agent; add agents only when roles are genuinely separable and extra cost/latency/failure modes are justified.

## Related

- [Agentic AI](Agentic%20AI.md)
- [Agentic AI Concepts](Agentic%20AI%20Concepts.md)
- [Agentic Workflows](Agentic%20Workflows.md)
- [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)
- [AI Workflow 1](AI%20Workflow%201.md)
- [Ways to interact with AI](Ways%20to%20interact%20with%20AI.md)

---

> [← Computer Vision](Computer%20Vision.md) | [↑ FDE Index](../README.md) | [Agentic AI →](Agentic%20AI.md)
