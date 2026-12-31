# MCP SDK v1 (Legacy)

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 · Topic 2.5.2 (MCP SDK v1). See also the [2.5.1 SDK overview](MCP%20SDK%20and%20Development%20Toolkit.md) and [2.5.3 MCP SDK v2](MCP%20SDK%20v2.md).

**MCP SDK v1** is the generation built for the `initialize`-based, session-oriented specification (`2024-11-05` through `2025-11-25`). Most existing tutorials, internal tools and enterprise client hosts still run it, so an FDE must be able to read, run and pin v1 code even when new servers are written on [v2](MCP%20SDK%20v2.md).

At a glance: `FastMCP` (Python), `@modelcontextprotocol/sdk` (TypeScript), `initialize` + `notifications/initialized`, `Mcp-Session-Id` on Streamable HTTP, server-initiated `elicitation/create`, `sampling/createMessage` and `roots/list`.

## 2.5.2.1 Python v1: FastMCP

`pip install "mcp>=1.28,<2"` (pin the major version explicitly). `FastMCP` derives JSON Schemas from Python type hints and exposes decorators for all three server primitives:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("ChurnAnalytics")

@mcp.tool()
def get_cohort_retention(cohort_month: str, segment: str) -> dict:
    """Return retention for an allowlisted cohort and segment."""
    return {"cohort_month": cohort_month, "segment": segment, "retention_30d": 0.84}

@mcp.resource("db://warehouse/schema/{table}")
def table_schema(table: str) -> str:
    """Column names and descriptions for an allowlisted view."""
    return f"schema for {table}"

@mcp.prompt()
def analyze_churn(segment: str) -> str:
    """Standard investigation checklist for a churn segment."""
    return f"Investigate churn for {segment}; cite metric definitions."

if __name__ == "__main__":
    mcp.run(transport="stdio")  # or transport="streamable-http"
```

| API | Used for | v2 equivalent |
| --- | --- | --- |
| `FastMCP("Name")` | High-level server + decorators | `MCPServer("Name")` |
| `@mcp.tool()` / `@mcp.resource()` / `@mcp.prompt()` | Typed primitives | Same decorators on `MCPServer` |
| `mcp.run(transport="stdio")` | Script entry point | Same `run()` signature |
| `mcp.streamable_http_app()` / `mcp.sse_app()` | ASGI app for HTTP / legacy SSE | `streamable_http_app()` (SSE app removed) |
| `mcp.get_context()` | Request-scoped context inside a tool | Removed; use `Resolve` dependencies |

> [!warning] stdout is the protocol channel
> On stdio, a single `print()` corrupts JSON-RPC framing. Log to stderr (`logging.basicConfig` with a stderr handler) or to a file, never stdout. See [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md).

## 2.5.2.2 Three-layer client stack

In v1 there is no first-class `Client` object. Connecting requires nesting three layers, and the handshake (`await session.initialize()`) is mandatory before any request:

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

params = StdioServerParameters(command="python", args=["server.py"])
async with stdio_client(params) as (read, write):
    async with ClientSession(read, write) as session:
        await session.initialize()
        tools = await session.list_tools()
        result = await session.call_tool(
            "get_cohort_retention",
            {"cohort_month": "2026-01", "segment": "enterprise"},
        )
        print(result.content)
```

| Layer | Responsibility | Failure mode if skipped |
| --- | --- | --- |
| `stdio_client()` / `streamablehttp_client()` | Spawns process or opens HTTP connection; yields `(read, write)` streams | No transport, no JSON-RPC framing |
| `ClientSession(read, write)` | Matches request IDs, parses results/notifications, tracks capabilities | Raw frames with no correlation or validation |
| `await session.initialize()` | Negotiates `protocolVersion`, `capabilities`, `serverInfo`; sends `notifications/initialized` | Servers reject subsequent requests; clients cannot know advertised features |

**Legacy HTTP session behavior:** Streamable HTTP assigns `Mcp-Session-Id`; subsequent requests must carry it, so multi-replica deployments need sticky routing or a shared session store. SSE resumability via `Last-Event-ID` and the separate HTTP GET SSE stream are also v1-era behaviors. See [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md).

## 2.5.2.3 TypeScript v1

A single package `@modelcontextprotocol/sdk` (Node 20+, ESM) held server, client, shared types and transports together. Schemas use Zod v3:

```ts
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import { z } from 'zod';

const server = new McpServer({ name: 'weather', version: '1.0.0' });

server.tool('get-alerts', { state: z.string().length(2) }, async ({ state }) => ({
  content: [{ type: 'text', text: `Alerts for ${state.toUpperCase()}` }],
}));

await server.connect(new StdioServerTransport());
console.error('weather MCP server running on stdio');
```

Low-level `Server` and `Client` classes from `@modelcontextprotocol/sdk/server/index.js` and `/client/index.js` were used for gateways, proxies or custom request handlers; transports included `StdioServerTransport`, `StreamableHTTPServerTransport` and the deprecated `SSEServerTransport`.

## 2.5.2.4 When v1 still matters

| Situation | Recommendation |
| --- | --- |
| Client host or shared library only supports `initialize` / `Mcp-Session-Id` | Stay on v1 (`mcp>=1.28,<2`) until the host upgrades; document the constraint in the ADR |
| Existing in-house servers and tutorials from 2024–2025 | Read and maintain with v1 knowledge; avoid mixing v1 and v2 imports in one process |
| New server for a modern host | Prefer [v2](MCP%20SDK%20v2.md); v2 servers serve both legacy and stateless clients by default |
| Enterprise rollout with mixed host versions | Standardize on v2 server code and test with both a v1 client and a `2026-07-28` client |

> [!important] FDE rule for legacy estates
> Pin the **SDK major version** and the **protocol revision** together in `pyproject.toml` / `package.json` and in the client ADR. Do not read a v1 tutorial and paste it into a v2 project — `FastMCP` → `MCPServer` and the client context-manager stack are the two most common migration failures.

## FDE & Data Science framing

- **Reading customer code:** most client-side MCP servers built in 2025 use `FastMCP` + `@mcp.tool()`; you can inspect their tool catalog quickly with [MCP Inspector](MCP%20Inspector.md) regardless of SDK generation.
- **Safe pinning:** `uv add "mcp>=1.28,<2"` keeps a legacy integration reproducible; record why in the ADR so a future upgrade isn't accidental.
- **Migration order:** upgrade clients first (v2 `Client` speaks both eras), then servers, then remove sticky-session configuration from gateways only after all clients are stateless.
- **Testing legacy sessions:** explicitly verify `Mcp-Session-Id` stickiness through load balancers and API gateways before blaming a tool handler for intermittent failures.

## Related

- [MCP SDK and Development Toolkit (2.5.1)](MCP%20SDK%20and%20Development%20Toolkit.md)
- [MCP SDK v2 (2.5.3)](MCP%20SDK%20v2.md)
- [MCP Inspector (2.5.4)](MCP%20Inspector.md)
- [MCP Reference Servers (2.5.5)](MCP%20Reference%20Servers.md)
- [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md)
- [MCP Server Design and Release](MCP%20Server%20Design%20and%20Release.md)
- [Python SDK v1 documentation](https://py.sdk.modelcontextprotocol.io/)
