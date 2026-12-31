# MCP Data Layer

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 · Topic 2.3.1 · Subtopic **2.3.1.1 Data layer**. Based on the `2026-07-28` [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture#data-layer) and [Data Layer Protocol](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture#data-layer-protocol).

The **data layer** is the *inner* layer of MCP. It defines the JSON-RPC 2.0 message structure and semantics for client–server communication, independent of [how those messages travel](MCP%20Transport%20Layer.md). Because SDKs abstract most of the transport away, this is the layer an FDE works with most directly when designing capabilities and debugging a connector.

```
┌──────────────────────────────────────────────────────────────┐
│  Data layer (inner)   JSON-RPC 2.0 message structure         │
│   · 2.3.1.1.1 Discovery     · 2.3.1.1.2 Server features      │
│   · 2.3.1.1.3 Client features · 2.3.1.1.4 Utility features   │
├──────────────────────────────────────────────────────────────┤
│  Transport layer (outer)   stdio | Streamable HTTP + auth    │
└──────────────────────────────────────────────────────────────┘
```

## 2.3.1.1 Data layer — the four feature groups

| Syllabus item | Focus | Companion note(s) |
| --- | --- | --- |
| **2.3.1.1.1 Discovery** | Versions, capabilities and identity | [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md) |
| **2.3.1.1.2 Server features** | Tools, resources, prompts | [MCP Tools](MCP%20Tools.md), [MCP Resources](MCP%20Resources.md), [MCP Prompts](MCP%20Prompts.md) |
| **2.3.1.1.3 Client features** | Elicitation via MRTR; deprecations | [MCP Elicitation and Client Primitives](MCP%20Elicitation%20and%20Client%20Primitives.md) |
| **2.3.1.1.4 Utility features** | Notifications, progress, `_meta`, caching | [MCP Notifications and Subscriptions](MCP%20Notifications%20and%20Subscriptions.md), [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md) |

### 2.3.1.1.1 Discovery

Lets clients query a server's supported **protocol versions, capabilities and identity** through the `server/discover` request. Every server **must** implement it; clients **may** send it before any other request. Because MCP `2026-07-28` is **stateless**, every request carries the version and client capabilities relevant to that request in `_meta`, and clients should also identify themselves there unless configured not to:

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

The discovery response provides `supportedVersions`, `capabilities` (server features and `listChanged` flags), `serverInfo` in `_meta`, plus `ttlMs` / `cacheScope` caching hints so discovery need not run on every request. Calling `server/discover` is optional — a client can send any request directly and handle `UnsupportedProtocolVersionError` — but it is the single convenient way to fetch identity, capabilities and versions together. Full negotiation, error codes and caching: [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md); message shapes: [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md).

### 2.3.1.1.2 Server features

Enables servers to provide core functionality to the client and model:

| Primitive | Used by | Discovery | Execution / retrieval | Note |
| --- | --- | --- | --- | --- |
| **Tools** | Model selects and calls executable functions (queries, API calls, actions) | `tools/list` | `tools/call` | [MCP Tools](MCP%20Tools.md) |
| **Resources** | User / host attaches addressable context data (files, schemas, records) | `resources/list`, `resources/templates/list` | `resources/read` | [MCP Resources](MCP%20Resources.md) |
| **Prompts** | User / host selects reusable interaction templates | `prompts/list` | `prompts/get` | [MCP Prompts](MCP%20Prompts.md) |

Listings are **dynamic**: the client calls `*/list` to build the registry exposed to the host/model, then routes the selected call to the owning server. A database server, for example, can expose query tools, a schema resource and a few-shot prompt. Protocol **logging** is a deprecated server feature — log to `stderr` for stdio servers or use OpenTelemetry for deployed services.

### 2.3.1.1.3 Client features

Allows servers to build richer interactions by requesting input from the user through the client:

- **Elicitation:** servers request additional information or confirmation via `elicitation/create`, delivered through the **Multi Round-Trip Request (MRTR)** pattern (server returns `InputRequiredResult`; client resolves the input and retries the original request). See [MCP Elicitation and Client Primitives](MCP%20Elicitation%20and%20Client%20Primitives.md).
- **Deprecated as of `2026-07-28`:** **roots** (pass directories/files through tool parameters, resource URIs or server configuration instead), **sampling** (integrate directly with LLM provider APIs — the protocol defines no replacement for completions through the client), and protocol **logging** (`stderr` / OpenTelemetry).

### 2.3.1.1.4 Utility features

Supports real-time updates, long-running operations and metadata that make stateless, multi-server calls reliable:

- **Notifications:** JSON-RPC 2.0 messages with **no `id`** and **no response expected**; opt-in via a long-lived `subscriptions/listen` stream with a `notifications` filter (e.g. `toolsListChanged`), tagged with `io.modelcontextprotocol/subscriptionId`, delivered best effort and paired with `ttlMs`-guided polling. See [MCP Notifications and Subscriptions](MCP%20Notifications%20and%20Subscriptions.md) and the [four-step walkthrough](MCP%20Data%20Layer%20Walkthrough.md).
- **Progress, cancellation, pagination, caching:** `_meta.progressToken` + `notifications/progress` for long warehouse queries; stream disconnect / `notifications/cancelled` for abort; opaque `cursor` on `*/list`; `ttlMs` + `cacheScope` freshness hints.
- **`_meta` and extensions:** reserved keys (`protocolVersion`, `clientCapabilities`, `clientInfo`, `serverInfo`, `progressToken`, `subscriptionId`, `traceparent`) plus reverse-DNS vendor keys. Extensions such as the **Tasks extension** let servers return a durable handle for long-running requests. Full reference: [MCP Elicitation and Client Primitives](MCP%20Elicitation%20and%20Client%20Primitives.md) and [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md).

## FDE & Data Science framing

- **Design the data layer first:** decide which warehouse/ML operations become tools, which schemas/docs become resources, and which vetted analyst workflows become prompts before worrying about deployment.
- **Keep listings honest and cacheable:** give tools clear `name`, `title`, `description` and `inputSchema` (JSON Schema 2020-12), and set realistic `ttlMs` / `cacheScope` so a host with many servers does not re-list on every LLM turn.
- **Use progressive tool discovery** for large estates instead of flooding the model context with every tool from every server.
- **Separate tool errors from protocol errors:** return model-recoverable validation failures as `isError: true`; reserve JSON-RPC error codes for malformed protocol requests.
- **Debug frames before prompts:** inspect `server/discover`, `tools/list` and `tools/call` with [MCP Inspector](MCP%20Inspector.md) when a tool call misbehaves.

## Related

- [MCP Layers and JSON-RPC (2.3.1 hub)](MCP%20Layers%20and%20JSON-RPC.md)
- [MCP Transport Layer (2.3.1.2)](MCP%20Transport%20Layer.md)
- [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md)
- [MCP Data Layer Walkthrough](MCP%20Data%20Layer%20Walkthrough.md)
- [MCP Notifications and Subscriptions](MCP%20Notifications%20and%20Subscriptions.md)
- [MCP Elicitation and Client Primitives](MCP%20Elicitation%20and%20Client%20Primitives.md)
- [Model Context Protocol (MCP)](MCP.md)
- [Architecture overview (2026-07-28)](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
