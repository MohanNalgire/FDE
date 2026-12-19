# Tool Calling and MCP

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.7 Stage 7 · Tool Calling, MCP & Agent Workflows (Weeks 27–28)|Phase 8.7]].

Agents are how AI reaches customer systems and takes real actions safely. Tool calling is the contract; MCP is the reusable connector pattern.

## Tool calling

- **JSON-schema function calling:** the model returns a typed call; your code validates and executes it.
- **Safe read/write execution:** permission boundaries and human approval for destructive writes.
- **Tool design for agents:** narrow, idempotent, well-described tools with structured errors the model can recover from.

## Model Context Protocol (MCP)

- **Architecture:** clients vs. servers; stdio and streamable HTTP transports.
- **Primitives:** tools, resources, prompts.
- **Protocol landscape:** MCP (tools/resources) vs. A2A and ACP (agent-to-agent) vs. plain APIs; see [[FDE/Phase8/MCP Alternatives and Protocol Landscape|MCP Alternatives and Protocol Landscape]].
- **Security and limits:** third-party MCP servers are untrusted code with credentials; see [[FDE/Phase8/MCP Security and Limitations|MCP Security and Limitations]].
- **MCP as an AI-connector pattern:** expose customer systems as reusable, permissioned connectors (read for data, write for actions).
- **FastMCP (Python)** to stand up tool/action servers quickly; the low-level MCP SDK when you need fine-grained transport/session control.

## Agent workflow mechanics

- Directed cyclic graphs, state machines, conditional routing, reflection loops.
- Human-in-the-loop interrupts; durable execution with checkpoints and resume-after-failure.
- Memory: short-term conversation state vs. long-term episodic memory; memory as a retrieval problem.
- Complexity ladder: linear chain with tool calls → state machine → multi-agent; earn complexity from the problem.
- Agentic patterns: ReAct (reason → act → observe), planning/decomposition, subagents and handoffs, reusable agent skills, sandboxed code execution, computer use, supervised vs. autonomous modes.
- Guardrails: iteration/budget caps, timeouts, allowed-tool lists. Evals: trajectory-level (right steps, not just right answer).

## FDE framing

- Framework selection: LangChain/LangGraph for chains and durable graphs, LlamaIndex for data-centric RAG, Pydantic AI for provider-agnostic typed agents, no framework for simple pipelines.
- Consume existing MCP servers (Slack, GitHub, Jira, databases) before building custom ones around proprietary APIs.
- Least-privilege scopes, auditable calls and versioned schemas make connectors reusable across agents and Copilot surfaces.

## Related

- [[FDE/Phase8/AI Agents|AI Agents]]
- [[FDE/Phase8/Agentic AI|Agentic AI]]
- [[FDE/Phase8/AI Connectors and Copilot Extensions|AI Connectors and Copilot Extensions]]
- [[FDE/Phase8/Agentic Workflows|Agentic Workflows]]
- [[FDE/Phase8/MCP Alternatives and Protocol Landscape|MCP Alternatives and Protocol Landscape]]
- [[FDE/Phase8/Universal Tool Calling Protocol|Universal Tool Calling Protocol]]
- [[FDE/Phase8/Agent2Agent Protocol|Agent2Agent Protocol]]
- [[FDE/Phase8/Agent Communication Protocol|Agent Communication Protocol]]
- [[FDE/Phase8/MCP Security and Limitations|MCP Security and Limitations]]
