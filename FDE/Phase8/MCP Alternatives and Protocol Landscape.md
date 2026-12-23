# MCP Alternatives and Protocol Landscape

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.7 Stage 7 · Tool Calling, MCP & Agent Workflows (Weeks 27–28)|Phase 8.7]], expanding 8.7.3.

MCP standardises how an agent discovers and calls tools, but it is not the only pattern for AI integration. A 2025 landscape analysis by Kord Campbell groups the alternatives into direct MCP replacements, lightweight HTTP-based architectures, and agent-to-agent protocols. Treat its numbers as **reported or claimed in 2025**, not as current measurements.

## Protocol layers (agentic AI protocol landscape)

- **Tool / context layer** (agent ↔ tools/data) - how a model discovers and invokes a capability: JSON-schema function calling, MCP, UTCP, REST/URL-based tools, webhooks.
- **Agent-to-agent layer** (agent ↔ agent) - how agents delegate work to other agents: A2A, ACP (IBM, merged into A2A), ANP (open-web/decentralized discovery).
- **Agent-to-UI layer** (agent ↔ user-facing app) - AG-UI (event stream: lifecycle/text/tool/state) and A2UI (declarative UI payload rendered by client).
- **Payments/commerce layer** - AP2 (Agent Payments Protocol) and Agentic Commerce Protocol (ACP, commerce; different from IBM ACP).
- **Identity/discovery** - Agent Cards (`/.well-known/agent-card.json`) for A2A; DID/`.well-known` agent descriptions for ANP; OAuth/scoped credentials for tool servers.

MCP is agent-to-tool; A2A/ANP are agent-to-agent; AG-UI/A2UI are agent-to-UI. They solve different problems and can coexist (layered, multi-protocol stack).

### ACP naming disambiguation

| Name | Meaning | Status/note |
|---|---|---|
| IBM Agent Communication Protocol | Agent-to-agent REST protocol (BeeAI) | Merged into A2A under Linux Foundation (2025) |
| Agent Client Protocol | Editor/IDE ↔ coding agent (JSON-RPC/stdio) | Different spec; not IBM ACP |
| Agentic Commerce Protocol | Buyer/agent/business checkout flows (Stripe/OpenAI) | Different spec; commerce layer |

## Landscape at a glance

| Option | Origin / shape | Best for | Main trade-off |
|---|---|---|---|
| Function calling | Every major LLM API; JSON schema in, typed call out | one provider, a few tools, lowest latency | little reuse or discovery across hosts |
| REST / URL-based tools + webhooks | plain HTTP | familiar ops, caching, event-driven triggers | no standard tool schema or discovery |
| MCP | Anthropic-led open protocol; JSON-RPC; stdio + streamable HTTP | reusable tools across hosts and models, large server ecosystem | extra server hop and operational complexity |
| [[FDE/Phase8/Universal Tool Calling Protocol\|UTCP]] | open protocol; direct agent→tool calls | latency-sensitive tool access without a proxy | smaller ecosystem, less standardisation |
| Agentica | WrtnLabs; TypeScript framework | smaller/cheaper models, compiler-generated schemas | framework-specific |
| [[FDE/Phase8/Agent2Agent Protocol\|A2A]] | Google (April 2025); JSON-RPC over HTTPS; Agent Cards | agent-to-agent delegation | not a tool protocol |
| [[FDE/Phase8/Agent Communication Protocol\|ACP]] | IBM; RESTful HTTP, local-first | edge/offline agent messaging, multimodal payloads | separate ecosystem |

## Reported MCP pain points

- **Implementation complexity** – basic servers often take hundreds of lines; developers report cryptic errors and thin testing support.
- **Authentication** – the authorisation spec pushes identity-provider duties onto every server and makes servers stateful holders of tokens.
- **Production deployment** – stdio-first examples and documentation aimed at desktop hosts made deployed HTTP use feel second-class at the time of the analysis.
- **Quality variance** – MCPBench reported wide accuracy and latency spreads across MCP servers, with traditional function calling competitive with several implementations.
- **Security** – third-party servers are untrusted code holding credentials; see [[FDE/Phase8/MCP Security and Limitations|MCP Security and Limitations]].

## How to choose

- One model, a few tools, latency-critical → **function calling**.
- The same tools must serve multiple hosts or models, or the customer already runs MCP servers → **MCP**.
- You want direct tool calls with no wrapper server → **UTCP** or a plain HTTP tool.
- Work is triggered by external events → **webhooks**.
- An agent must delegate to another agent → **A2A or ACP**; do not use them for tool access.
- **Hybrid delivery:** prototype with function calling, add MCP adapters when reuse and scale justify them, and keep routes configurable per customer.

## FDE takeaways

- Choose the lightest integration that satisfies the workflow; adopt a protocol for a reason, not for novelty.
- Record the choice and its alternatives in an ADR – customers will ask why MCP rather than a plain tool call or REST endpoint.
- Distinguish tool-level and agent-level protocols in design reviews; conflating them leads to overbuilt architectures.

## Related

- [[FDE/Phase8/Tool Calling and MCP|Tool Calling and MCP]]
- [[FDE/Phase8/Universal Tool Calling Protocol|Universal Tool Calling Protocol]]
- [[FDE/Phase8/Agent2Agent Protocol|Agent2Agent Protocol]]
- [[FDE/Phase8/Agent Communication Protocol|Agent Communication Protocol]]
- [[FDE/Phase8/MCP Security and Limitations|MCP Security and Limitations]]
- [[FDE/Phase8/Agentic Workflows|Agentic Workflows]]
