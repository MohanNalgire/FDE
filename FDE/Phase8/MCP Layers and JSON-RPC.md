# MCP Layers and JSON-RPC

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.3.1 MCP layers hub, 2.4.3 JSON-RPC messages, 2.4.4 versioning).

MCP has a deliberately small stack: a **data layer** built on JSON-RPC 2.0, carried over a pluggable **transport layer** ([stdio or Streamable HTTP](MCP%20Transports%20and%20Deployment.md)). Understanding the wire format is what lets an FDE debug a broken connector, pin compatible versions, and defend the protocol choice in a security review.

## 2.3.1 MCP layers — hub and two-layer model

Per the `2026-07-28` [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture), the **data layer** is the inner layer and the **transport layer** is the outer layer. The transport abstracts connection establishment, message framing and authorization so the same JSON-RPC 2.0 format works over either transport.

| Syllabus subtopic | Companion note | What it covers |
| --- | --- | --- |
| **2.3.1.1 Data layer** | [MCP Data Layer](MCP%20Data%20Layer.md) | JSON-RPC 2.0 structure and semantics: discovery, server features, client features, utility features, stateless `_meta` |
| **2.3.1.2 Transport layer** | [MCP Transport Layer](MCP%20Transport%20Layer.md) | Connection establishment, message framing and authorization over stdio and Streamable HTTP |

| Layer | Group | What it defines |
| --- | --- | --- |
| **Data layer** (JSON-RPC 2.0) | Discovery | Supported protocol versions, capabilities and identity via `server/discover` |
| | Server features | Tools, resources, prompts (`*/list`, `tools/call`, `resources/read`, `prompts/get`) |
| | Client features | Elicitation (user input via [MRTR](MCP%20Elicitation%20and%20Client%20Primitives.md)) |
| | Utility features | Notifications/progress, cancellation, pagination, caching, `_meta` |
| **Transport layer** | stdio | Local stdin/stdout process communication, no network overhead |
| | Streamable HTTP | HTTP POST + optional SSE streaming; bearer tokens, API keys, custom headers, OAuth recommended ([Transports and Deployment](MCP%20Transports%20and%20Deployment.md)) |

Deep dives: [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md), [MCP Notifications and Subscriptions](MCP%20Notifications%20and%20Subscriptions.md), and [MCP Data Layer Walkthrough](MCP%20Data%20Layer%20Walkthrough.md).

```
┌──────────────────────────────────────────────────────────────┐
│  Capabilities:  Tools · Resources · Prompts | Elicitation    │
├──────────────────────────────────────────────────────────────┤
│  Data layer:    JSON-RPC 2.0 messages, _meta, versioning,    │
│                 lifecycle, message patterns, error codes     │
├──────────────────────────────────────────────────────────────┤
│  Transport:     stdio  |  Streamable HTTP (+ OAuth 2.1)      │
└──────────────────────────────────────────────────────────────┘
```

## 2.4.3 JSON-RPC 2.0 messages

**Request** (client → server in core MCP; ID is string or integer, never `null`):

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "run_readonly_sql",
    "arguments": {"query": "SELECT ...", "max_rows": 50},
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "traceparent": "00-..."
    }
  }
}
```

**Result response** (`resultType` required on `2026-07-28`; `"complete"` or `"input_required"`, omitted on older servers → treat as `"complete"`):

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "complete",
    "content": [{"type": "text", "text": "..."}],
    "isError": false,
    "_meta": {"io.modelcontextprotocol/serverInfo": {"name": "warehouse", "version": "1.0.0"}}
  }
}
```

**Error response:** `{ "jsonrpc": "2.0", "id": 2, "error": { "code": -32602, "message": "...", "data": {...} } }`.

**Notification** (one-way, **no ID**, no response): `notifications/cancelled`, `notifications/progress`, `notifications/tools/list_changed`, etc.

**JSON-RPC batching** is supported since `2025-03-26`.

## Message patterns

| Pattern | Flow | Used for |
| --- | --- | --- |
| **Request / response** | Client → server → result or error | `tools/call`, `resources/read`, `prompts/get` |
| **Multi Round-Trip Request (MRTR)** | Server returns `InputRequiredResult` (`resultType: "input_required"`); client resolves `inputRequests` and retries original request with `inputResponses` + sealed `requestState` | Elicitation (`2026-07-28`); replaces server-initiated requests |
| **Subscribe / notify** | Client opens `subscriptions/listen` with types; server acknowledges and streams tagged notifications | `toolsListChanged`, `resourcesListChanged`, `resourceSubscriptions` |

## 2.4.4 Versioning: legacy vs. stateless (`2026-07-28`)

| Aspect | `2025-11-25` and earlier (session-based) | `2026-07-28` (current, stateless) |
| --- | --- | --- |
| Negotiation | `initialize` request/response → `notifications/initialized` | Per-request `_meta`: required `protocolVersion` + `clientCapabilities`; optional `server/discover` probe |
| Session | Streamable HTTP `Mcp-Session-Id` header | No protocol sessions or session header |
| State | Inferred from connection/session | Every request self-contained; cross-call state via explicit server-minted handles in arguments |
| Scaling | Sticky routing required for session affinity | Any replica behind round-robin LB can serve a request (except multi-round-trip `requestState` key sharing) |
| Server→client requests | `elicitation/create`, `sampling/createMessage`, `roots/list` | None; delivered via `InputRequiredResult` (MRTR) |
| Change notifications | HTTP GET SSE stream + `resources/subscribe` | Single `subscriptions/listen` long-lived POST-response stream |
| Transport errors | SSE resumability via `Last-Event-ID` | Removed; broken stream = retry with a new request ID; stream close = cancellation |

SDKs commonly serve **both eras from one deployment** (Python SDK v2 `Client` probes `server/discover` and falls back to `initialize`), which matters during enterprise rollouts where client hosts upgrade at different speeds.

## Capability negotiation & `_meta`

- Servers advertise capabilities in `server/discover` (modern) or `initialize` (legacy): `tools`, `resources`, `prompts`, `completions`, `subscriptions`, `logging`, `extensions`.
- Clients declare relevant capabilities in `_meta.io.modelcontextprotocol/clientCapabilities` on **each** request; servers MUST NOT assume undeclared capabilities and return `-32021` when one is required.
- Reserved `_meta` keys: `progressToken`, `io.modelcontextprotocol/protocolVersion`, `clientInfo`, `clientCapabilities`, `logLevel`, `serverInfo`, `subscriptionId`, `traceparent`, `tracestate`, `baggage`. Vendor keys use reverse-DNS prefixes; any prefix whose second label is `modelcontextprotocol` or `mcp` is reserved.
- `clientInfo` / `serverInfo` are self-reported for display and debugging — **never use them for security decisions**.

## Error codes

| Code | Meaning |
| --- | --- |
| `-32700` | Parse error |
| `-32600` | Invalid request |
| `-32601` | Method not found (HTTP `404` on Streamable HTTP) |
| `-32602` | Invalid params — includes missing required `_meta`, undeclared capability (HTTP `400`), and missing resource on `2026-07-28` |
| `-32603` | Internal error |
| `-32020` | `HeaderMismatch` |
| `-32021` | `MissingRequiredClientCapability` |
| `-32022` | `UnsupportedProtocolVersion` |
| `-32000..-32019` | Legacy range (grandfathered; no new codes) |
| `-32002`, `-32042` | Removed; clients SHOULD still accept `-32002` (resource not found) from older servers |

**Key distinction for agents:** input validation errors on a tool call should be returned as **tool execution errors** (`isError: true` with a helpful message) so the model can self-correct; malformed protocol requests are JSON-RPC errors.

## Schema layer

- Default dialect **JSON Schema 2020-12**; tools declare `inputSchema` (must be `"type": "object"`), optional `outputSchema`; `structuredContent` may be any JSON value on `2026-07-28`.
- Implementations MUST NOT auto-dereference network `$ref` URIs (SSRF risk); bound composition keywords (`anyOf`, `oneOf`, `allOf`) to prevent validator DoS.

## FDE debugging checklist

1. Inspect raw JSON-RPC frames with [MCP Inspector](MCP%20Inspector.md) (Web/CLI/TUI) before blaming the LLM.
2. Check `_meta.protocolVersion` and client/server capability declarations on the first failing call.
3. Distinguish tool error (`isError: true`) from protocol error (`-326xx` / `-320xx`).
4. On legacy HTTP sessions, confirm `Mcp-Session-Id` stickiness through gateways/proxies.
5. Correlate `traceparent` with your OTel backend to separate host, client, server and DB latency.

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP Primitives (2.3.2)](MCP%20Primitives.md)
- [MCP Data Layer (2.3.1.1)](MCP%20Data%20Layer.md)
- [MCP Transport Layer (2.3.1.2)](MCP%20Transport%20Layer.md)
- [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md)
- [MCP Notifications and Subscriptions](MCP%20Notifications%20and%20Subscriptions.md)
- [MCP Data Layer Walkthrough](MCP%20Data%20Layer%20Walkthrough.md)
- [MCP Client](MCP%20Client.md)
- [MCP Elicitation and Client Primitives](MCP%20Elicitation%20and%20Client%20Primitives.md)
- [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md)
- [MCP base protocol specification](https://modelcontextprotocol.io/specification/2026-07-28/basic)
