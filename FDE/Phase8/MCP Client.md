# MCP Client

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.2 MCP concepts: host, client, server).

The **MCP client** is the connector inside the [host](MCP%20Host.md) that communicates with **exactly one [MCP server](MCP%20Server.md)**. It is the protocol endpoint: one client instance per server connection, created and owned by the host.

## 2.2.2 MCP client — one dedicated connection per server

Per the `2026-07-28` [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture), the client maintains a dedicated connection with its corresponding server and **obtains context from that server for the host to use**. A host with five servers runs five clients; clients never share credentials or state across servers. A local stdio client typically talks to a single-client server process, while a remote Streamable HTTP client connects to a server serving many clients.

## Used by / relationship

| Question | Answer |
| --- | --- |
| **Who uses the client?** | The **host** only. Neither the model nor the end user addresses an MCP client directly. |
| **How many?** | Strictly **1:1** with a server. A host with 5 servers runs 5 clients, keeping security boundaries between servers. |
| **What does it connect to?** | One stdio subprocess (local) or one Streamable HTTP endpoint (remote), using the transport the host configured. |

## Responsibilities

- **Protocol framing:** send JSON-RPC 2.0 requests and notifications; parse results and errors; match responses to request IDs; cancel in-flight calls on timeout or user abort.
- **Per-request metadata (`2026-07-28`):** attach `io.modelcontextprotocol/protocolVersion` and `io.modelcontextprotocol/clientCapabilities` to *every* request, plus optional `clientInfo` and `logLevel`, `traceparent` for OTel; legacy (`2025-11-25` and earlier) sends these once in `initialize`.
- **Version & capability negotiation:** call `server/discover` (modern) or `initialize` (legacy) to learn supported versions, capabilities and instructions; never exercise a feature the server did not declare.
- **Discovery and invocation:** `tools/list` / `tools/call`, `resources/list` / `resources/read`, `prompts/list` / `prompts/get`, argument completion.
- **Notifications & subscriptions:** handle progress, cancellation and request-scoped messages; open `subscriptions/listen` (modern) or `resources/subscribe` (legacy) for change notifications.
- **Elicitation callbacks:** answer server requests for user input — via `InputRequiredResult` retry on `2026-07-28` or `elicitation/create` on legacy connections; route the question to the host's UI.
- **Isolation:** maintain separate credentials, scopes and state per server so a compromised or buggy server cannot influence another.

## Lifecycle at a glance

**Modern (`2026-07-28`, stateless):**
1. Host creates client with transport config.
2. Client may call `server/discover` to check supported versions/capabilities.
3. Each request is self-contained (`_meta` carries version + capabilities). No session ID, no handshake requirement.
4. Host closes client → transport ends.

**Legacy (`2025-11-25` and earlier, session-based):**
1. Client opens transport (spawns stdio process or connects HTTP).
2. `initialize` → server returns `protocolVersion`, `capabilities`, `serverInfo`; client sends `notifications/initialized`.
3. Streamable HTTP assigns `Mcp-Session-Id`; requests carry it, requiring sticky routing if scaled.
4. Client closes transport.

See [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md) for message shapes and [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md) for transport/auth details.

## FDE / Data Science framing

- **Your host code usually just uses the SDK client:** Python v2 `from mcp import Client; async with Client("http://localhost:8000/mcp") as client: ...` (v1 required a transport context manager + `ClientSession` + `await session.initialize()`). TypeScript v2 uses `@modelcontextprotocol/client`.
- **Connect to customer-hosted servers first:** before writing a custom server, point your client at vendor servers (Snowflake, Jira, GitHub, Slack) or the client's existing MCP endpoints.
- **Wrap clients behind a domain interface:** in an FDE codebase, keep `MCPClient` behind a `ToolProvider` Protocol so you can swap MCP for direct function calling or REST per client estate ([MCP Alternatives and Protocol Landscape](MCP%20Alternatives%20and%20Protocol%20Landscape.md)).
- **Test in memory:** Python SDK v2 accepts the server object itself (`Client(mcp)`) for fast contract tests with no subprocess or network.
- **Trace every call:** propagate `traceparent` in `_meta` and log `(server, tool, arguments, duration, status, approver)` for audit and evals.

> [!warning] Client-side validation matters
> Python SDK v2 validates inbound messages against the negotiated protocol version. When connecting to community servers, expect your client to be the component that discovers schema violations — pin SDK versions and catch `ValidationError` gracefully.

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP Host](MCP%20Host.md)
- [MCP Server](MCP%20Server.md)
- [MCP SDK and Development Toolkit](MCP%20SDK%20and%20Development%20Toolkit.md)
- [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md)
