# MCP Host

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.2 MCP concepts: host, client, server).

The **MCP host** is the LLM application process that *initiates* connections and coordinates everything around them. It is the **container, orchestrator, and trust-boundary owner** — not a protocol adapter.

Examples: Claude Desktop, Claude Code, Cursor, VS Code with Copilot, Obsidian Copilot, a custom LangGraph service, or an internal enterprise analytics assistant.

## 2.2.1 MCP host — the coordinating application

In the `2026-07-28` [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture), the host is the AI application that **establishes connections to one or more MCP servers by creating one [MCP client](MCP%20Client.md) per server**. Each client maintains a dedicated connection to its corresponding server. For example, VS Code instantiates one client object for the Sentry MCP server and an additional client object for a local filesystem server, while keeping the full conversation private from both.

The host does **not** implement the wire protocol itself — its clients do — but it owns consent, authorization, context aggregation and LLM orchestration.

## Used by / owns

| Question | Answer |
| --- | --- |
| **Who uses the host?** | The **end user** (interacts with it) and the **application/agent team** (builds and deploys it). |
| **Who does the host use?** | It creates and manages **one [MCP client](MCP%20Client.md) per [MCP server](MCP%20Server.md)**, plus the LLM provider API and its own UI/policy layer. |
| **Does the model talk to the host or client?** | The **model talks to the host** (tool schemas, context, tool results). The host's clients carry those calls to servers over MCP. |

## Responsibilities

- **Client lifecycle:** create, configure, connect, monitor and close client instances; control which servers may be added (allowlists, signed configs, admin policy).
- **Consent and authorization:** obtain explicit user consent before exposing user data to servers and before invoking tools; render approval/confirmation UI for writes and sensitive reads.
- **Security policy enforcement:** decide which tools a given user/session may invoke, enforce allow/deny lists, budgets, timeouts, and audit logging.
- **Context aggregation:** merge context from multiple servers and RAG sources into the model's context window, resolve conflicts, and apply document-level ACLs.
- **LLM orchestration:** run the agent loop (reason → tool call → observe → repeat), handle retries, reflection, durable state and human-in-the-loop interrupts.
- **Conversation privacy:** the full conversation history stays in the host; servers receive only what the host explicitly sends.

## Design principles that constrain the host

1. **Servers are isolated:** a server must not be able to read the whole conversation or "see into" other servers. Cross-server flows are mediated by the host.
2. **Full orchestration lives here:** keeping servers thin and dumb is what makes them reusable across hosts.
3. **Progressive capability:** the host declares what it supports on every request (`_meta` in `2026-07-28`, `initialize` in legacy) and must not call features a server did not advertise.
4. **Untrusted metadata:** tool descriptions, annotations, icon URIs and tool results are untrusted input; treat them as prompt material, not as policy.

## FDE / Data Science framing

In a client engagement, the host is usually **your application** (an internal Streamlit/React assistant, a LangGraph service, or a Copilot surface). That makes the host the place to implement controls the client's security team will audit:

- **Per-user identity propagation:** map the signed-in user's Entra ID / Okta identity to a scoped downstream token; never share one service account across all users.
- **Approval UX for data actions:** show SQL (or proposed CRM/ERP write) with estimated cost, row count and target table before execution; log approver, arguments and result.
- **RAG + MCP composition:** the host decides when to retrieve documents (RAG) vs. query live authoritative data (MCP tool) vs. run a deterministic workflow — see [Intent Routing](Intent%20Routing.md).
- **Budget and latency guards:** cap tool calls per turn, query timeout, and token spend; surface structured errors back to the model so it can recover.

> [!warning] Anti-pattern: "thin host, smart server"
> Putting agent orchestration, conversation memory or cross-system joins inside an MCP server breaks isolation and makes the server unusable by other hosts. Keep the server a focused adapter over one system.

## Host vs. client vs. server

| | Host | [Client](MCP%20Client.md) | [Server](MCP%20Server.md) |
| --- | --- | --- | --- |
| Count per deployment | One application process | One **per server** | One per capability/domain |
| Initiates connections | Yes (creates clients) | Yes (on behalf of host) | No (responds) |
| Owns conversation / consent | Yes | No | No |
| Speaks JSON-RPC | Via its clients | Yes | Yes |
| Sees other servers | Yes (host-level) | No (1:1 isolation) | No |

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP Client](MCP%20Client.md)
- [MCP Server](MCP%20Server.md)
- [MCP Tools](MCP%20Tools.md)
- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)
- [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)
