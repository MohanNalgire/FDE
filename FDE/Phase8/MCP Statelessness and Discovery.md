# MCP Statelessness and Discovery

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 · Topic 2.4 (MCP specification, statelessness and JSON-RPC). Based on the `2026-07-28` [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) and [statelessness specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/index.md#statelessness).

**MCP `2026-07-28` is a stateless protocol:** every request contains all the information the server needs to process it, so the server infers nothing from earlier requests. That single design decision is what lets an FDE scale an MCP server behind a plain round-robin load balancer instead of engineering sticky sessions.

## 2.4.1 Statelessness and per-request `_meta`

Every request carries its protocol version and the capabilities relevant to that request in `_meta`, so the server can process each request on its own. Clients should also identify themselves in the same field unless configured not to.

| `_meta` key | Required? | Purpose |
| --- | --- | --- |
| `io.modelcontextprotocol/protocolVersion` | **Required on every request** | Declares the protocol version this request speaks (e.g. `"2026-07-28"`); server rejects unsupported versions with `UnsupportedProtocolVersionError` (`-32022`) listing supported versions, and the client retries with a mutually supported one |
| `io.modelcontextprotocol/clientCapabilities` | **Required on every request** | Declares what the client can handle (e.g. `{"elicitation": {}}`); server MUST NOT assume undeclared capabilities and returns `-32021` (`MissingRequiredClientCapability`) if one is required |
| `io.modelcontextprotocol/clientInfo` | Should include (unless opted out) | Self-reported `{name, version}` for display, logging and debugging — **never use for security decisions** |
| `io.modelcontextprotocol/serverInfo` | In responses | Self-reported server identity advertised in `_meta` |
| `traceparent` / `tracestate` / `baggage` | Optional | W3C / OpenTelemetry trace correlation across host, client, server and database |

> [!important] Stateless ≠ featureless
> Statelessness means no server-side session state inferred from connection identity. Work that genuinely spans calls uses explicit server-minted handles passed as ordinary arguments (e.g. a durable task handle from the [Tasks extension](MCP%20Elicitation%20and%20Client%20Primitives.md)), not `Mcp-Session-Id`.

| Aspect | `2025-11-25` and earlier (session-based) | `2026-07-28` (current, stateless) |
| --- | --- | --- |
| Handshake | `initialize` + `notifications/initialized` | None required; optional `server/discover` probe |
| Version / capabilities | Negotiated once per session | Declared in `_meta` on **every** request |
| HTTP session | `Mcp-Session-Id` header | No session header |
| Scaling | Sticky routing or shared session store | Any replica behind round-robin LB (share `RequestStateSecurity` keys for MRTR and a `SubscriptionBus` for notifications) |

See [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md) for the full legacy-vs-modern lifecycle and [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md) for scaling topology.

## 2.4.2 Discovery: `server/discover`, versions, capabilities and caching

Every MCP server **must** implement `server/discover`; a client may send it before any other request to learn what the server supports. Calling it is **optional** — because every request already carries `_meta`, a client can send a request directly and handle `UnsupportedProtocolVersionError` if one comes back. In the Python SDK v2, discovery happens automatically while the client connects and the results are available on the client object.

**Request:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "server/discover",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {"name": "example-client", "version": "1.0.0"},
      "io.modelcontextprotocol/clientCapabilities": {"elicitation": {}}
    }
  }
}
```

**Response:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "complete",
    "supportedVersions": ["2026-07-28"],
    "capabilities": {
      "tools": {"listChanged": true},
      "resources": {}
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {"name": "example-server", "version": "1.0.0"}
    },
    "ttlMs": 3600000,
    "cacheScope": "public"
  }
}
```

The exchange serves three purposes:

1. **Protocol version selection:** `io.modelcontextprotocol/protocolVersion` declares the client's version; `supportedVersions` lists server-accepted versions. On mismatch the server returns `UnsupportedProtocolVersionError` and the client retries with a mutually supported version.
2. **Capability discovery:** the client declares its capabilities in `_meta` on each request, and the server returns its `capabilities` object (`tools`, `resources`, `prompts`, `listChanged` flags, subscriptions, extensions). Neither side attempts an operation the other did not advertise.
3. **Identity exchange:** `clientInfo` / `serverInfo` provide identification for display, logging and debugging.

**Caching hints:** `ttlMs` (freshness in milliseconds) and `cacheScope` (`public` / `private`) tell clients how long a discovery or list response can be reused, so discovery need not run on every request. `resultType: "complete"` marks a finished response (versus `"input_required"` in [MRTR](MCP%20Elicitation%20and%20Client%20Primitives.md)). See [MCP Data Layer Walkthrough](MCP%20Data%20Layer%20Walkthrough.md) for the four-step end-to-end sequence.

```python
# Python SDK v2: discovery runs on connect
async with Client(stdio_client(server_config)) as client:
    if client.server_capabilities.tools:
        app.register_mcp_server(client, supports_tools=True)
    app.set_server_ready(client)
```

## FDE & Data Science framing

- **Cache discovery in the client manager:** store `(supportedVersions, capabilities, ttlMs)` per server; a host with 20 servers should not re-discover on every LLM turn.
- **Gate progressive tool loading:** use advertised capabilities and cache hints to decide which servers' `tools/list` to fetch up front; federate many servers through progressive tool discovery rather than flooding the model context with every tool.
- **Debug version mismatches fast:** a `-32022` (`UnsupportedProtocolVersionError`) or `-32021` (`MissingRequiredClientCapability`) means protocol negotiation failed — inspect `_meta` in [MCP Inspector](MCP%20Inspector.md) before touching tool code.
- **Propagate `traceparent`:** the per-request `_meta` is the one reliable place to join gateway, client, server and warehouse spans on a stateless deployment.

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md)
- [MCP Data Layer (2.3.1.1)](MCP%20Data%20Layer.md)
- [MCP Data Layer Walkthrough](MCP%20Data%20Layer%20Walkthrough.md)
- [MCP Notifications and Subscriptions](MCP%20Notifications%20and%20Subscriptions.md)
- [MCP Client](MCP%20Client.md)
- [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md)
