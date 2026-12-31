# Tool Calling and MCP

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728).

Agents are how AI reaches customer systems and takes real actions safely. Tool calling is the contract; MCP is the reusable connector pattern.

## Tool calling

- **JSON-schema function calling:** the model returns a typed call; your code validates and executes it.
- **Safe read/write execution:** permission boundaries and human approval for destructive writes.
- **Tool design for agents:** narrow, idempotent, well-described tools with structured errors the model can recover from.

## Model Context Protocol (MCP)

- **Concept hub:** [Model Context Protocol (MCP)](MCP.md) — N×M integration problem, spec evolution, FDE/data-science use cases.
- **Architecture:** [Host](MCP%20Host.md), [Client](MCP%20Client.md) (one per server), [Server](MCP%20Server.md); stdio and streamable HTTP transports ([Transports and Deployment](MCP%20Transports%20and%20Deployment.md)).
- **Primitives and who uses them:** [Tools](MCP%20Tools.md) (called by the model, executed by the server), [Resources](MCP%20Resources.md) (attached as context by user/host), [Prompts](MCP%20Prompts.md) (selected by the user), [Elicitation & client primitives](MCP%20Elicitation%20and%20Client%20Primitives.md).
- **Architecture (`2026-07-28`):** two layers (JSON-RPC data layer over stdio / Streamable HTTP), host–client–server participants, stateless `_meta` + `server/discover`, primitives, notifications and the four-step example in the [official Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture).
- **Layers (2.3.1):** [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md) (hub), [MCP Data Layer](MCP%20Data%20Layer.md) (2.3.1.1 — discovery, server/client features, utility features, `_meta`), and [MCP Transport Layer](MCP%20Transport%20Layer.md) (2.3.1.2 — stdio, Streamable HTTP, framing and authorization).
- **Protocol & JSON-RPC:** messages, capability negotiation, legacy vs. stateless `2026-07-28` lifecycle; deep dives in [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md), [MCP Notifications and Subscriptions](MCP%20Notifications%20and%20Subscriptions.md), and [MCP Data Layer Walkthrough](MCP%20Data%20Layer%20Walkthrough.md).
- **Toolkit & shipping:** [MCP SDK overview](MCP%20SDK%20and%20Development%20Toolkit.md), [MCP SDK v1](MCP%20SDK%20v1.md) (`FastMCP`), [MCP SDK v2](MCP%20SDK%20v2.md) (`MCPServer`, typed dependencies, split TS packages), [MCP Inspector](MCP%20Inspector.md) (Web/CLI/TUI debugging), [MCP Reference Servers](MCP%20Reference%20Servers.md) (catalog, vetting, build vs reuse), and [MCP Server Design and Release](MCP%20Server%20Design%20and%20Release.md) (tests, evals, CI gates).
- **Protocol landscape:** MCP (tools/resources) vs. A2A and ACP (agent-to-agent) vs. plain APIs; see [MCP Alternatives and Protocol Landscape](MCP%20Alternatives%20and%20Protocol%20Landscape.md).
- **Security and limits:** third-party MCP servers are untrusted code with credentials; see [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md).
- **MCP as an AI-connector pattern:** expose customer systems as reusable, permissioned connectors (read for data, write for actions).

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

- [AI Agents](AI%20Agents.md)
- [Agentic AI](Agentic%20AI.md)
- [AI Connectors and Copilot Extensions](AI%20Connectors%20and%20Copilot%20Extensions.md)
- [Agentic Workflows](Agentic%20Workflows.md)
- [MCP Alternatives and Protocol Landscape](MCP%20Alternatives%20and%20Protocol%20Landscape.md)
- [Universal Tool Calling Protocol](Universal%20Tool%20Calling%20Protocol.md)
- [Agent2Agent Protocol](Agent2Agent%20Protocol.md)
- [Agent Communication Protocol](Agent%20Communication%20Protocol.md)
- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)
