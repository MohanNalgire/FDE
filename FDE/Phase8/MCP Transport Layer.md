# MCP Transport Layer

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 · Topic 2.3.1 · Subtopic **2.3.1.2 Transport layer**. Based on the `2026-07-28` [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture#transport-layer).

The **transport layer** is the *outer* layer of MCP. It manages the communication channel and authentication between clients and servers: connection establishment, message framing and secure exchange. Crucially, it **abstracts communication details from the [data layer](MCP%20Data%20Layer.md)** so the same JSON-RPC 2.0 message format works over every transport.

```
┌──────────────────────────────────────────────────────────────┐
│  Data layer (inner)   JSON-RPC 2.0, _meta, primitives        │
├──────────────────────────────────────────────────────────────┤
│  Transport layer (outer)                                     │
│   · stdio: local process stdin/stdout (typically 1 client)   │
│   · Streamable HTTP: HTTP POST + optional SSE (many clients) │
│     bearer tokens, API keys, custom headers, OAuth            │
└──────────────────────────────────────────────────────────────┘
```

## 2.3.1.2 Transport layer — the two mechanisms

Per the Architecture overview, MCP supports two transports:

| Transport | How it works | Topology & auth | When an FDE chooses it |
| --- | --- | --- | --- |
| **Stdio transport** | Standard input/output streams for **direct process communication** between local processes on the same machine; optimal performance with **no network overhead** | Host launches the server as a subprocess; typically serves a **single MCP client**; credentials from environment / OS identity (OAuth SHOULD NOT be used) | Desktop POC, local files/git/SQLite, air-gapped single-user tooling |
| **Streamable HTTP transport** | **HTTP POST** for client→server messages with optional **Server-Sent Events (SSE)** for streaming | Remote server communication; typically serves **many MCP clients**; supports standard HTTP auth — **bearer tokens, API keys, custom headers** — with **OAuth recommended** to obtain tokens | Shared enterprise connectors, remote SaaS, multi-user production |

> [!warning] stdio stdout is the protocol channel
> Any `print()` / `console.log()` on stdout corrupts the JSON-RPC stream. Log to `stderr` (or a file) for stdio servers; use OpenTelemetry for deployed services. See [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md).

### Connection establishment, framing and authorization

The transport owns three responsibilities that the data layer never sees:

1. **Connection establishment:** spawning a local subprocess (stdio) or opening an HTTP endpoint such as `/mcp` (Streamable HTTP), plus TLS and Host/Origin validation on remote endpoints.
2. **Message framing:** newline-delimited JSON-RPC on stdio; on Streamable HTTP, a POST returning `application/json` or a `text/event-stream` that can carry request-scoped notifications.
3. **Authorization:** OAuth 2.1 / bearer tokens / API keys / custom headers on HTTP, versus environment or OS identity on stdio. MCP [recommends OAuth](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) for obtaining HTTP tokens.

Because the framing is transport-specific while the payload is not, the same `server/discover`, `tools/list` and `tools/call` frames in [MCP Data Layer Walkthrough](MCP%20Data%20Layer%20Walkthrough.md) work unchanged on either transport.

### Local vs. remote is a property of the server, not its code

The Architecture overview stresses that an **MCP server** is the program serving context data *regardless of where it runs*: Claude Desktop launching the local filesystem server over stdio gives a "local" server; the hosted Sentry MCP server over Streamable HTTP gives a "remote" server. The host creates **one [MCP client](MCP%20Client.md) per [MCP server](MCP%20Server.md)**, each with a dedicated connection — for example VS Code holds separate client objects for Sentry and for a local filesystem server.

| Era / spec | Transport consequence |
| --- | --- |
| `2026-07-28` (stateless) | No `Mcp-Session-Id`; any replica behind a round-robin load balancer can serve a request; client disconnect cancels the in-flight call; `subscriptions/listen` is the single long-lived notification stream |
| `2025-11-25` legacy | Streamable HTTP `Mcp-Session-Id` requires sticky routing or a shared session store; separate HTTP GET SSE stream and SSE resumability via `Last-Event-ID` |

Legacy HTTP+SSE is deprecated since `2025-03-26`; WebSocket was never in the spec. Full details on headers, OAuth 2.1 + PKCE, DNS-rebinding defenses, scaling and deployment patterns: [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md) (syllabus 2.6.1).

## FDE & Data Science framing

- **Start with stdio for a single-user POC**, but plan the data-access layer so the same server can be lifted onto Streamable HTTP for a shared team — do not bake desktop auth into the handler.
- **Put the server next to the data:** in a regulated estate, run Streamable HTTP inside the client's VPC with their IdP, a read-only warehouse role and private endpoints, rather than exposing the warehouse to the model host.
- **Never treat OAuth scopes as row-level security:** enforce RBAC/RLS and least-privilege downstream tokens in the server and database; a transport token authenticates the caller, it does not authorize every query.
- **Validate `Host` / `Origin` and egress** on every remote endpoint; block loopback/private SSRF targets unless explicitly approved.
- **Correlate `_meta.traceparent`** from the data layer with gateway and server spans to separate transport latency from SQL/model latency.

## Related

- [MCP Layers and JSON-RPC (2.3.1 hub)](MCP%20Layers%20and%20JSON-RPC.md)
- [MCP Data Layer (2.3.1.1)](MCP%20Data%20Layer.md)
- [MCP Transports and Deployment (2.6.1)](MCP%20Transports%20and%20Deployment.md)
- [MCP Host](MCP%20Host.md)
- [MCP Client](MCP%20Client.md)
- [MCP Server](MCP%20Server.md)
- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)
- [Model Context Protocol (MCP)](MCP.md)
- [Architecture overview (2026-07-28)](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
