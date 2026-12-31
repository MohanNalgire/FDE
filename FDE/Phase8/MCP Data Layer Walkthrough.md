# MCP Data Layer Walkthrough

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 · Topic 2.4.5 (end-to-end `2026-07-28` walkthrough). Mirrors the [Example](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture#example) in the official Architecture overview.

This note traces one complete client–server exchange on the `2026-07-28` **data layer**: `server/discover` → `tools/list` → `tools/call` → `subscriptions/listen` / `notifications/tools/list_changed`. Every request is self-contained and carries `_meta`, so the same frames work over [stdio or Streamable HTTP](MCP%20Transports%20and%20Deployment.md).

## 2.4.5.1 Step 1 — Discovery (`server/discover`)

The client declares its version, capabilities and identity in `_meta`; the server replies with `supportedVersions`, `capabilities`, `serverInfo`, `resultType: "complete"` and caching hints (`ttlMs`, `cacheScope`). Called optionally before other requests (mandatory for servers to implement); in Python SDK v2 it happens on connect.

```json
{"jsonrpc": "2.0", "id": 1, "method": "server/discover",
 "params": {"_meta": {
   "io.modelcontextprotocol/protocolVersion": "2026-07-28",
   "io.modelcontextprotocol/clientInfo": {"name": "example-client", "version": "1.0.0"},
   "io.modelcontextprotocol/clientCapabilities": {"elicitation": {}}}}}
```

```json
{"jsonrpc": "2.0", "id": 1, "result": {
  "resultType": "complete",
  "supportedVersions": ["2026-07-28"],
  "capabilities": {"tools": {"listChanged": true}, "resources": {}},
  "_meta": {"io.modelcontextprotocol/serverInfo": {"name": "example-server", "version": "1.0.0"}},
  "ttlMs": 3600000, "cacheScope": "public"}}
```

The `"tools": {"listChanged": true}` capability means this server honors a `toolsListChanged` filter on `subscriptions/listen`; `"resources": {}` means it handles `resources/list` and `resources/read`. Full negotiation details: [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md).

## 2.4.5.2 Step 2 — Tool discovery (`tools/list`)

`tools/list` needs no parameters beyond `_meta`, plus an optional `cursor` for [pagination](MCP%20Elicitation%20and%20Client%20Primitives.md). The response carries a `tools` array and cache hints (`ttlMs: 300000`, `cacheScope: "public"`):

```json
{"jsonrpc": "2.0", "id": 2, "method": "tools/list",
 "params": {"_meta": {
   "io.modelcontextprotocol/protocolVersion": "2026-07-28",
   "io.modelcontextprotocol/clientInfo": {"name": "example-client", "version": "1.0.0"},
   "io.modelcontextprotocol/clientCapabilities": {"elicitation": {}}}}}
```

```json
{"jsonrpc": "2.0", "id": 2, "result": {
  "resultType": "complete",
  "tools": [{
    "name": "weather_current",
    "title": "Weather Information",
    "description": "Get current weather information for any location worldwide",
    "inputSchema": {
      "type": "object",
      "properties": {
        "location": {"type": "string", "description": "City name, address, or coordinates"},
        "units": {"type": "string", "enum": ["metric", "imperial", "kelvin"], "default": "metric"}
      },
      "required": ["location"]
    }
  }],
  "ttlMs": 300000, "cacheScope": "public",
  "_meta": {"io.modelcontextprotocol/serverInfo": {"name": "example-server", "version": "1.0.0"}}}}
```

Each tool carries `name` (primary key for execution, e.g. `weather_current`), `title` (human display name), `description` (when to use it) and `inputSchema` (JSON Schema 2020-12, `"type": "object"`). The host merges listings from all connected servers into one tool registry for the model:

```python
available_tools = []
for client in app.mcp_clients():
    tools_response = await client.list_tools()
    available_tools.extend(tools_response.tools)
conversation.register_available_tools(available_tools)
```

For estates with many servers, use **progressive tool discovery** instead of loading every tool upfront. See [MCP Tools](MCP%20Tools.md).

## 2.4.5.3 Step 3 — Tool execution (`tools/call`)

`name` must match the discovered tool exactly; `arguments` must satisfy `inputSchema`; `_meta` repeats the per-request fields:

```json
{"jsonrpc": "2.0", "id": 3, "method": "tools/call",
 "params": {
   "name": "weather_current",
   "arguments": {"location": "San Francisco", "units": "imperial"},
   "_meta": {
     "io.modelcontextprotocol/protocolVersion": "2026-07-28",
     "io.modelcontextprotocol/clientInfo": {"name": "example-client", "version": "1.0.0"},
     "io.modelcontextprotocol/clientCapabilities": {"elicitation": {}}}}}
```

```json
{"jsonrpc": "2.0", "id": 3, "result": {
  "resultType": "complete",
  "content": [{"type": "text",
    "text": "Current weather in San Francisco: 68°F, partly cloudy with light winds from the west at 8 mph. Humidity: 65%"}],
  "_meta": {"io.modelcontextprotocol/serverInfo": {"name": "example-server", "version": "1.0.0"}}}}
```

Key response details:

- **`content` array:** multi-format blocks — `text`, `image`, `audio`, `resource_link`, embedded `resource`. Not every model accepts all types, so the client may need to adapt unsupported content.
- **`structuredContent` (optional):** a JSON value for programmatic consumption; on `2026-07-28` it may be any JSON value.
- **`resultType`:** `"complete"`, or `"input_required"` when the server needs user input via [MRTR](MCP%20Elicitation%20and%20Client%20Primitives.md).
- **Errors:** input validation failures the model should recover from belong in tool execution errors (`isError: true`); malformed protocol requests return JSON-RPC error codes (see [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md)).

```python
async def handle_tool_call(conversation, tool_name, arguments):
    client = app.find_mcp_client_for_tool(tool_name)
    result = await client.call_tool(tool_name, arguments)
    conversation.add_tool_result(result.content)
```

## 2.4.5.4 Step 4 — Real-time updates (`subscriptions/listen` → notification)

Change notifications are opt-in. The client opens a long-lived stream with a `notifications` filter, receives `notifications/subscriptions/acknowledged` with `_meta.io.modelcontextprotocol/subscriptionId`, and then receives event-driven `notifications/tools/list_changed` tagged with that ID:

```json
{"jsonrpc": "2.0", "id": 4, "method": "subscriptions/listen",
 "params": {"_meta": {"io.modelcontextprotocol/protocolVersion": "2026-07-28",
                      "io.modelcontextprotocol/clientCapabilities": {"elicitation": {}}},
            "notifications": {"toolsListChanged": true}}}

{"jsonrpc": "2.0", "method": "notifications/subscriptions/acknowledged",
 "params": {"_meta": {"io.modelcontextprotocol/subscriptionId": 4},
            "notifications": {"toolsListChanged": true}}}

{"jsonrpc": "2.0", "method": "notifications/tools/list_changed",
 "params": {"_meta": {"io.modelcontextprotocol/subscriptionId": 4}}}
```

Notifications have **no `id`** and expect no response. The client refreshes its registry with `tools/list` (id 5) and updates the model's available capabilities. Delivery is best effort — combine with `ttlMs`-guided polling. See [MCP Notifications and Subscriptions](MCP%20Notifications%20and%20Subscriptions.md).

## FDE debugging sequence with MCP Inspector

1. `Inspector --cli --method server/discover` — confirm `supportedVersions`, capabilities and cache hints.
2. `Inspector --cli --method tools/list` — verify tool `name`, `inputSchema`, deterministic order and `ttlMs`.
3. `Inspector --cli --method tools/call --tool-name ... --tool-arg ...` — inspect `content`, `structuredContent`, `isError`, and `_meta.traceparent`.
4. Watch the Web JSON-RPC monitor for `subscriptions/listen` and `notifications/tools/list_changed` when catalog state changes.
5. Only then wire the server into the host/agent — never debug JSON-RPC framing through the LLM first.

## Related

- [MCP Data Layer (2.3.1.1)](MCP%20Data%20Layer.md)
- [MCP Transport Layer (2.3.1.2)](MCP%20Transport%20Layer.md)
- [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md)
- [MCP Notifications and Subscriptions](MCP%20Notifications%20and%20Subscriptions.md)
- [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md)
- [MCP Tools](MCP%20Tools.md)
- [MCP Inspector](MCP%20Inspector.md)
- [Model Context Protocol (MCP)](MCP.md)
