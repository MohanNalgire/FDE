# MCP SDK and Development Toolkit (2.5.1 Overview)

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 · Topic 2.5.1 (MCP SDK overview). This is the hub for the five-part 2.5 toolkit track.

The official SDKs handle JSON-RPC framing, schema generation, capability negotiation, version compatibility and transports, so a server is usually just typed functions plus a `run()` call. Both official SDKs reached **v2** alongside the `2026-07-28` spec — know both v1 and v2 because client estates and tutorials still contain both.

## 2.5 topic map

| Syllabus topic | Companion note | What it covers |
| --- | --- | --- |
| **2.5.1 MCP SDK (overview)** | [MCP SDK and Development Toolkit](MCP%20SDK%20and%20Development%20Toolkit.md) (this note) | What the SDK owns, official SDK landscape, high-level vs. low-level API, FDE pinning rule |
| **2.5.2 MCP SDK v1 (legacy)** | [MCP SDK v1](MCP%20SDK%20v1.md) | Python `FastMCP`, three-layer client stack, TypeScript v1, when v1 still matters |
| **2.5.3 MCP SDK v2 (current)** | [MCP SDK v2](MCP%20SDK%20v2.md) | Python `MCPServer` + `Client`, `Resolve`/`Elicit` + `ToolError`, TypeScript split packages, migration checklist |
| **2.5.4 MCP Inspector** | [MCP Inspector](MCP%20Inspector.md) | Web / CLI / TUI modes, CI contract checks, secret-storage and safety rules |
| **2.5.5 MCP reference servers** | [MCP Reference Servers](MCP%20Reference%20Servers.md) | Server catalog, vetting and pinning, `mcp dev` / `mcp install`, build vs reuse |

## 2.5.1.1 What the SDK owns

An SDK sits above the [JSON-RPC data layer](MCP%20Layers%20and%20JSON-RPC.md) so an FDE writes typed functions rather than wire frames:

- **Schema generation:** Python type hints / Pydantic or TypeScript Zod → `inputSchema` and typed results.
- **Transport & framing:** stdio and Streamable HTTP (see [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md)).
- **Discovery & capabilities:** advertising tools/resources/prompts, protocol-version negotiation and `_meta`.
- **Request correlation & errors:** request IDs, `isError` vs. JSON-RPC error codes, cancellation.
- **Primitives & helpers:** elicitation/MRTR, progress, OAuth wiring, telemetry and local dev tooling.

What the SDK does **not** own: authorization policy, data access control, approval UX, or orchestration — those stay in the [MCP Host](MCP%20Host.md), the [MCP Server](MCP%20Server.md) and the database layer.

## 2.5.1.2 Official SDK landscape

| SDK | v1 (legacy, `initialize`) | v2 (current, `2026-07-28`) |
| --- | --- | --- |
| **Python** (`pip install mcp`) | `from mcp.server.fastmcp import FastMCP`; `mcp = FastMCP("Demo")`; `@mcp.tool()`, `@mcp.resource()`, `@mcp.prompt()`; 3-layer client stack (`stdio_client()`, `ClientSession`, `await session.initialize()`) | `from mcp.server import MCPServer`; `mcp = MCPServer("Demo")`; same decorators; first-class `from mcp import Client`; low-level `Server` rebuilt with `(ctx, params) -> result` handlers; wire types in `mcp-types` with snake_case attributes; `Resolve`/`Elicit` dependencies; OTel on by default |
| **TypeScript** (Node 20+, ESM) | `@modelcontextprotocol/sdk`: `McpServer`, `StdioServerTransport`, Zod `inputSchema` | Split packages: `@modelcontextprotocol/server` (`McpServer`, `registerTool`, `serveStdio`), `@modelcontextprotocol/client`, `@modelcontextprotocol/core`, plus Express/Hono/Fastify/Node adapters; `zod/v4` schemas |
| **Wire types only** | — | `mcp-types` (Python, pydantic + typing-extensions only) for gateways, proxies, code generators |

> [!warning] Pin SDK major versions
> Python `mcp` v2 renamed `FastMCP` → `MCPServer`, removed `mcp[ws]` and `MCPServer.get_context()`, changed `McpError` → `MCPError`, and made low-level handlers explicit. If a library or client isn't ready, pin `mcp>=1.28,<2`. Record the SDK and spec revision in the client's ADR.

## 2.5.1.3 High-level vs. low-level API

| | High-level (`MCPServer` / `McpServer`) | Low-level (`Server`) |
| --- | --- | --- |
| Best for | 95% of servers — tools, resources, prompts from functions/decorators | Custom methods, gateways/proxies, bespoke middleware or protocol-era shims |
| Schema | Generated from type hints / Zod | Written manually; v2 does **not** auto-validate tool arguments |
| Error handling | v2: `ToolError` message reaches model; unexpected exception → sanitized `-32603` | Raise `MCPError(code, message)` for deliberate wire errors; return `is_error=True` for model-readable failures |

**Minimal server (Python v2):**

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

Type hints generate `inputSchema`; `run()` owns transport configuration (`host`, `port`, `stateless_http`, `json_response`). For an in-memory test client: `async with Client(mcp) as client: ...`. Full v1 and v2 examples live in [MCP SDK v1](MCP%20SDK%20v1.md) and [MCP SDK v2](MCP%20SDK%20v2.md).

**Minimal server (TypeScript v2):**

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
console.error('weather MCP server running on stdio'); // stdout is reserved for protocol
```

One Zod schema both derives the JSON Schema for the model and validates arguments before the handler runs.

## 2.5.1.4 FDE pinning rule

- **Python-first data/ML shop** → Python SDK v2 (`MCPServer`), Pydantic for typed tool I/O, `uv` for reproducible envs, `Client(mcp)` for in-memory tests.
- **TypeScript/full-stack or Next.js host** → TypeScript SDK v2 with Zod and Hono/Express/Fastify adapters.
- **Client already on v1 hosts** → serve both eras (v2 SDK does this by default); pin `mcp>=1.28,<2` only for libraries that cannot migrate, and record why in the ADR.
- **Debug first, code second:** use [MCP Inspector](MCP%20Inspector.md) CLI against an existing server to see its real `tools/list` schemas and error behavior before writing client code.
- **Reuse before build:** check [MCP Reference Servers](MCP%20Reference%20Servers.md) for commodity APIs before writing a custom adapter.

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP SDK v1 (2.5.2)](MCP%20SDK%20v1.md)
- [MCP SDK v2 (2.5.3)](MCP%20SDK%20v2.md)
- [MCP Inspector (2.5.4)](MCP%20Inspector.md)
- [MCP Reference Servers (2.5.5)](MCP%20Reference%20Servers.md)
- [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md)
- [MCP Data Layer Walkthrough](MCP%20Data%20Layer%20Walkthrough.md)
- [MCP Server](MCP%20Server.md)
- [MCP Client](MCP%20Client.md)
- [MCP Server Design and Release](MCP%20Server%20Design%20and%20Release.md)
- [Python SDK v2 docs](https://py.sdk.modelcontextprotocol.io/whats-new/)
- [TypeScript SDK v2 docs](https://ts.sdk.modelcontextprotocol.io/v2/get-started/first-server.html)
- [MCP Inspector docs](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector)
