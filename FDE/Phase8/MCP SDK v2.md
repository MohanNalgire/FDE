# MCP SDK v2 (Current)

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 · Topic 2.5.3 (MCP SDK v2). See also the [2.5.1 SDK overview](MCP%20SDK%20and%20Development%20Toolkit.md) and [2.5.2 MCP SDK v1](MCP%20SDK%20v1.md).

**MCP SDK v2** targets the stateless `2026-07-28` specification: no `initialize` handshake requirement, no `Mcp-Session-Id`, per-request `_meta` version/capability declarations, and `InputRequiredResult` multi-round-trip requests (MRTR) instead of server-initiated requests. Both official SDKs serve **both protocol eras** from one deployment, which is what makes a staged enterprise migration possible.

## 2.5.3.1 Python v2: MCPServer and first-class Client

`pip install mcp` (v2). The high-level server is now `MCPServer` and the client is a top-level `Client`:

```python
from mcp.server import MCPServer

mcp = MCPServer("ChurnAnalytics")

@mcp.tool()
async def get_cohort_retention(cohort_month: str, segment: str) -> dict:
    """Return retention for an allowlisted cohort and segment."""
    return {"cohort_month": cohort_month, "segment": segment, "retention_30d": 0.84}

if __name__ == "__main__":
    mcp.run(transport="streamable-http")  # or transport="stdio"
```

```python
from mcp import Client

async with Client("http://localhost:8000/mcp") as client:
    tools = await client.list_tools()
    result = await client.call_tool("get_cohort_retention", {
        "cohort_month": "2026-01", "segment": "enterprise",
    })
```

| Capability | v2 API | FDE use |
| --- | --- | --- |
| In-memory contract tests | `async with Client(mcp) as client:` | Fast unit/contract tests with no subprocess or network |
| Transport options | `mcp.run(transport="stdio" \| "streamable-http")` | Local desktop POC vs shared VPC connector |
| Configuration | `host`, `port`, `stateless_http`, `json_response` | Scale behind round-robin LB; avoid sticky sessions |
| Wire types | `mcp-types` (pydantic + typing-extensions, snake_case attributes) | Gateways, proxies, log parsers, code generators |
| Telemetry | OpenTelemetry enabled by default; `traceparent` in `_meta` | Correlate host, client, server and DB spans |

## 2.5.3.2 Typed dependencies and errors

v2 introduces dependency injection for elicitation and cleaner separation between model-readable tool errors and wire-level protocol errors:

```python
from mcp.server import MCPServer
from mcp.server.elicitation import Elicit, Resolve
from mcp import ToolError

mcp = MCPServer("WarehouseAnalytics")

async def pick_environment() -> str:
    return await Elicit("Which environment: prod, staging, or dev?")

@mcp.tool()
async def get_freshness(env: Resolve[str] = Resolve(pick_environment)) -> dict:
    """Return freshness status for the chosen warehouse environment."""
    if env not in {"prod", "staging", "dev"}:
        raise ToolError("Allowed environments: prod, staging, dev")
    return {"environment": env, "fresh": True}
```

- **`Resolve` + `Elicit`:** one tool body works on both `2026-07-28` MRTR (`InputRequiredResult` + `inputResponses` + sealed `requestState`) and legacy `elicitation/create`. The host/UI resolves the question with the user and retries the original call.
- **`ToolError`:** the message reaches the model as a tool execution error so the agent can self-correct; unexpected exceptions return a sanitized `-32603` internal error without leaking stack traces or secrets.
- **Low-level `Server`:** handlers have the explicit shape `(ctx, params) -> result`; v2 does **not** auto-validate low-level tool arguments — validate with schemas yourself.
- **Low-level wire errors:** raise `MCPError(code, message)` for deliberate JSON-RPC errors; return `is_error=True` for model-readable failures.

See [MCP Elicitation and Client Primitives](MCP%20Elicitation%20and%20Client%20Primitives.md) and [MCP Tools](MCP%20Tools.md).

## 2.5.3.3 TypeScript v2: split packages

The TypeScript SDK splits into focused packages (Node 20+, ESM); schemas use Zod v4:

| Package | Responsibility |
| --- | --- |
| `@modelcontextprotocol/server` | `McpServer`, `registerTool`, `serveStdio` |
| `@modelcontextprotocol/client` | Client connection, discovery, calls |
| `@modelcontextprotocol/core` | Shared protocol types and JSON-RPC helpers |
| Web adapters | Express / Hono / Fastify / Node HTTP integration |

```ts
import { McpServer } from '@modelcontextprotocol/server';
import { serveStdio } from '@modelcontextprotocol/server/stdio';
import * as z from 'zod/v4';

const createServer = (): McpServer => {
  const server = new McpServer({ name: 'weather', version: '1.0.0' });
  server.registerTool(
    'get-alerts',
    {
      description: 'Get active weather alerts for a US state',
      inputSchema: z.object({ state: z.string().length(2).describe('Two-letter US state code') }),
    },
    async ({ state }) => ({
      content: [{ type: 'text' as const, text: `Alerts for ${state.toUpperCase()}` }],
    }),
  );
  return server;
};

void serveStdio(createServer);
console.error('weather MCP server running on stdio');
```

One Zod schema derives the JSON Schema exposed to the model and validates arguments before the handler runs.

## 2.5.3.4 Migration checklist (v1 → v2)

| v1 | v2 | Action |
| --- | --- | --- |
| `from mcp.server.fastmcp import FastMCP` | `from mcp.server import MCPServer` | Update imports and server construction |
| `stdio_client()` → `ClientSession` → `initialize()` | `from mcp import Client`; `async with Client(url) as client:` | Replace the 3-layer client stack |
| `McpError` | `MCPError` | Rename exception handling |
| `mcp[ws]` extra, `MCPServer.get_context()` | Removed; WebSocket never in spec | Remove dependency; use `Resolve` dependencies |
| Low-level implicit validation | Explicit `(ctx, params) -> result` handlers | Add schema validation for low-level methods |
| `Mcp-Session-Id` sticky routing | Stateless per-request `_meta` | Remove session affinity after all clients upgrade |
| `resources/subscribe`, `sampling/createMessage`, `roots/list` | `subscriptions/listen`, MRTR `InputRequiredResult`; sampling/roots deprecated | Migrate or drop deprecated client features |

**Staged rollout:** deploy v2 servers (they negotiate both eras), upgrade your own clients to v2 `Client` and verify with [MCP Inspector](MCP%20Inspector.md) in both legacy and `2026-07-28` modes, then retire sticky-session infrastructure. Pin SDK and spec versions in the client ADR; see [MCP Server Design and Release](MCP%20Server%20Design%20and%20Release.md).

## FDE & Data Science framing

- **Python-first DS/ML teams:** `MCPServer` + Pydantic + `uv` + `Client(server)` in-memory tests give a short feedback loop for warehouse, feature-store and model-registry tools.
- **TypeScript/full-stack hosts:** `@modelcontextprotocol/server` + Zod v4 + Hono/Express adapters fit Next.js or Node gateways.
- **Dual-era safety:** never assume every host in a customer estate is on `2026-07-28`; exercise both client generations in CI before removing legacy compatibility.
- **Observability:** propagate `_meta.traceparent` and log `(server, tool, arguments, duration, status, approver)` for audit and [trajectory evals](AI%20SDLC%20and%20Evals.md).

## Related

- [MCP SDK and Development Toolkit (2.5.1)](MCP%20SDK%20and%20Development%20Toolkit.md)
- [MCP SDK v1 (2.5.2)](MCP%20SDK%20v1.md)
- [MCP Inspector (2.5.4)](MCP%20Inspector.md)
- [MCP Reference Servers (2.5.5)](MCP%20Reference%20Servers.md)
- [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md)
- [Python SDK v2 docs](https://py.sdk.modelcontextprotocol.io/whats-new/)
- [TypeScript SDK v2 docs](https://ts.sdk.modelcontextprotocol.io/v2/get-started/first-server.html)
