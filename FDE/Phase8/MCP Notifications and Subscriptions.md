# MCP Notifications and Subscriptions

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 · Topic 2.3.3 (utility features and notifications). Based on the `2026-07-28` [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture).

Beyond request/response calls, MCP supports **real-time notifications** so clients stay synchronized without constant polling, plus a set of **utility features** that make long-running, multi-server calls reliable and observable.

## 2.3.3.1 `subscriptions/listen`, acknowledgment and `subscriptionId`

Change notifications are **opt-in**. A client opens a long-lived notification stream by sending `subscriptions/listen` with a `notifications` filter naming the event types it wants (`toolsListChanged`, `resourcesListChanged`, `resourceSubscriptions`, …). The server may only honor types it advertised in `server/discover` (e.g. `"tools": {"listChanged": true}`).

**Listen request:**

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "subscriptions/listen",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {"name": "example-client", "version": "1.0.0"},
      "io.modelcontextprotocol/clientCapabilities": {"elicitation": {}}
    },
    "notifications": {"toolsListChanged": true}
  }
}
```

**Acknowledgment:** the first message carrying that subscription's ID in `_meta`; its `notifications` field reflects the subset of the filter the server agreed to honor (unsupported types are omitted):

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/subscriptions/acknowledged",
  "params": {
    "_meta": {"io.modelcontextprotocol/subscriptionId": 4},
    "notifications": {"toolsListChanged": true}
  }
}
```

Every notification on the stream carries `io.modelcontextprotocol/subscriptionId` set to the JSON-RPC `id` of the `subscriptions/listen` request that opened it (`4` here), so clients can correlate events with subscriptions on stateless connections.

## 2.3.3.2 Event delivery and the refresh cycle

When server state changes — new tools, modified schemas, tools temporarily unavailable — the server delivers a notification on the stream. Notifications are JSON-RPC 2.0 messages with **no `id`** and **no response expected**:

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/tools/list_changed",
  "params": {"_meta": {"io.modelcontextprotocol/subscriptionId": 4}}
}
```

The client typically reacts by re-listing the affected primitive and refreshing the model's tool registry:

```python
async def follow_tool_changes(client):
    async with client.listen(tools_list_changed=True) as sub:
        async for _event in sub:
            tools_response = await client.list_tools()
            app.update_available_tools(client, tools_response.tools)
            if app.conversation.is_active():
                app.conversation.notify_llm_of_new_capabilities()
```

Why this matters: tools may appear/disappear with user permissions or external dependencies, clients poll less often, and long-lived conversations see current capabilities. On legacy sessions this was done with `resources/subscribe` plus a separate HTTP GET SSE stream; on `2026-07-28` `subscriptions/listen` is the single long-lived stream (see [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md)).

## 2.3.3.3 Best-effort delivery and polling fallback

> [!warning] Notifications are best effort
> There is no guarantee every notification is sent or received, especially across transport reconnects. Clients must also rely on **polling** (guided by `ttlMs` / `cacheScope` cache hints from `server/discover` and `tools/list`) to preserve freshness, and on multi-replica deployments the server needs a shared `SubscriptionBus` so a stream receives events emitted by any replica.

In practice: treat a notification as a *hint to refresh now*, not as the sole source of truth. On reconnect, re-open `subscriptions/listen` and reconcile the catalog against `tools/list`.

## 2.3.3.4 Utility features and extensions

| Utility | Used by / purpose | Key details |
| --- | --- | --- |
| **`_meta`** | Both sides attach reserved and vendor-prefixed metadata | `protocolVersion`, `clientCapabilities`, `clientInfo`, `serverInfo`, `progressToken`, `subscriptionId`, `traceparent`; reverse-DNS vendor keys |
| **Progress** | Server → client on long-running calls | Client opts in with `_meta.progressToken`; `notifications/progress` carries `progress`, `total`, `message` |
| **Cancellation** | Client aborts an in-flight request | `notifications/cancelled` (legacy); on `2026-07-28` HTTP, closing the response stream cancels the request and the server MUST treat disconnect as cancellation |
| **Pagination** | Both sides on `*/list` methods | Opaque `cursor`; empty string is a valid cursor, not end-of-results |
| **Caching hints** | Server → client on list/read/discovery results | `ttlMs` + `cacheScope` (`public`/`private`) reduce polling |
| **Completion** | Client → server for argument autocomplete | `completion/complete` for prompt arguments and resource URI template variables |
| **Protocol logging (deprecated)** | Former server feature | As of `2026-07-28` use `stderr` for stdio servers or [OpenTelemetry](https://opentelemetry.io/) for deployed services |

**Extensions** build on the core protocol via capability negotiation. The **Tasks extension** (`io.modelcontextprotocol/tasks`) lets a server return a durable handle for a long-running request so the client can poll status and fetch the result later; also see Skills over MCP and MCP Apps in [MCP Elicitation and Client Primitives](MCP%20Elicitation%20and%20Client%20Primitives.md).

## FDE & Data Science framing

- **Long warehouse queries:** emit `notifications/progress` so the host shows status instead of hitting a client timeout; honor stream disconnect by cancelling the SQL query immediately.
- **Dynamic enterprise catalogs:** when a user's permissions change, `toolsListChanged` lets the host drop newly forbidden tools without a restart — but still enforce ACLs server-side on every call.
- **Multi-replica reality:** publish notifications through a shared bus; a notification emitted on replica A must reach a `subscriptions/listen` stream held by replica B.
- **Observability:** log `(subscriptionId, eventType, refreshedAt)` alongside `_meta.traceparent` so catalog staleness is diagnosable.

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md)
- [MCP Data Layer Walkthrough](MCP%20Data%20Layer%20Walkthrough.md)
- [MCP Elicitation and Client Primitives](MCP%20Elicitation%20and%20Client%20Primitives.md)
- [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md)
- [MCP Tools](MCP%20Tools.md)
