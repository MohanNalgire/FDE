# Agentic Workflows

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.11](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32).

The implementation layer that turns agent concepts into shipped, evaluated workflows.

## Workflows vs. automation

- RPA and rule-based pipelines: static decision trees, predefined responses.
- Agentic workflows: dynamic, multistep, iterative, adapting to real-time data and unexpected conditions.
- Pre-planned (AOT) vs. dynamic (JIT) workflows: determinism vs. adaptability.
- Know when a deterministic pipeline is the right answer.

## The workflow loop

Understand the problem → execute steps → adaptive tool use → iterate on results → finalize and learn.

## Components

- LLM core and parameters (e.g. temperature).
- Tools: external datasets, web search, APIs.
- Feedback mechanisms: human-in-the-loop and agent-to-agent.
- Prompting: chain-of-thought, few-shot, self-reflection.
- Multi-agent collaboration with specialized roles.
- Integration frameworks: LangGraph (graph/state machine), CrewAI (role-based crews), AutoGen (conversational multi-agent), LangChain Agents (tool-driven chains) - pick per problem, not preference.

## Engineering practices

- Start from the simplest pattern that works; consult the pattern catalogue per project.
- Context engineering for agents.
- Simple → advanced agentic systems: the agentic harness (RAG, orchestration, observability, tools, skills).
- Agentic RAG and multimodal agents: router, supervisor and corrective RAG patterns.
- Deploying, monitoring and evaluating: trajectory evals and production telemetry.
- Agent infrastructure and observability: gateways, sandboxed execution, queues, scaling (infrastructure + per-agent execution environments), traces/spans, token/cost telemetry, drift and hallucination monitoring.

## FDE framing

- Use the pattern catalogue to justify architecture choices in ADRs.
- Treat the handbook as a conceptual lens; validate its patterns against your implementation and evals.

## Related

- [Agentic AI Concepts](Agentic%20AI%20Concepts.md)
- [AI Workflow](AI%20Workflow.md)
- [AI Agents](AI%20Agents.md)
- [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)
- [AI SDLC and Evals](AI%20SDLC%20and%20Evals.md)
