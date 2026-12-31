# MCP Inspector

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 · Topic 2.5.4 (MCP Inspector). Part of the [2.5 MCP SDK and development toolkit](MCP%20SDK%20and%20Development%20Toolkit.md).

**MCP Inspector** is the official developer tool for testing and debugging any MCP server — local (stdio) or remote (Streamable HTTP) — without first wiring it into an LLM host. One package, `@modelcontextprotocol/inspector`, provides three clients (Web, CLI, TUI) on one core and supports both the legacy `initialize` era and stateless `2026-07-28`.

**Used by:** the **FDE / developer** building or integrating a server, and **CI pipelines** running contract checks. It is not an end-user application and should not be shipped as a host.

## 2.5.4.1 Web mode

```bash
npx @modelcontextprotocol/inspector
npx @modelcontextprotocol/inspector python server.py          # attach to a stdio server
npx @modelcontextprotocol/inspector --url http://localhost:8000/mcp
```

- Browse the live catalog of **tools, resources, resource templates and prompts**, including JSON Schemas, annotations, icons and `_meta` cache hints.
- **Live JSON-RPC monitor:** inspect raw requests, responses, notifications, `_meta` version/capability fields and error codes — the fastest way to tell a protocol error from a tool error (`isError: true`).
- **Auth and UI checks:** exercise OAuth flows, elicitation/MRTR prompts, progress notifications and MCP Apps rendering.
- **Node requirement:** Node 22.23.4+, 24.22.1+ or 26.12.1+.

## 2.5.4.2 CLI mode

Scriptable, non-interactive checks for CI and shell pipelines:

```bash
npx @modelcontextprotocol/inspector --cli python server.py --method tools/list
npx @modelcontextprotocol/inspector --cli python server.py --method tools/call \
    --tool-name run_readonly_sql --tool-arg 'query=SELECT 1' --tool-arg max_rows=10
npx @modelcontextprotocol/inspector --cli --url http://localhost:8000/mcp --method resources/list
```

| CI check | Command / assertion | Why an FDE cares |
| --- | --- | --- |
| Schema conformance | `--method tools/list` | Verify `inputSchema` is `type: object`, names/annotations are as documented, order is deterministic |
| Contract smoke test | `--method tools/call` on a safe read tool | Catch broken framing, auth or downstream credentials before the LLM sees the tool |
| Error behavior | Call with invalid args / forbidden table | Confirm structured `isError` recovery, not opaque `-32603` leaks |
| Resource safety | `--method resources/read` with traversal URI | Prove path sanitization and ACL enforcement |

Pair with in-memory `Client(server)` tests from [MCP SDK v2](MCP%20SDK%20v2.md) for full [quality gates](MCP%20Server%20Design%20and%20Release.md).

## 2.5.4.3 TUI and extras

```bash
npx @modelcontextprotocol/inspector --tui python server.py
```

- **TUI:** terminal-based browsing and JSON-RPC inspection without a browser — useful over SSH into a client's VPC or air-gapped environment.
- **`mcpdo`:** persistent-connection CLI client for repeated interactive calls during development.
- **Load testing:** exercise concurrent tool calls, cancellation and `subscriptions/listen` behavior before production rollout.
- **Dual-era testing:** run the same server once with a legacy client and once with a `2026-07-28` client to confirm both handshake styles work.

## 2.5.4.4 FDE safety and secret storage

> [!warning] Secret storage caveat
> Inspector stores secrets in the **OS keychain** when available; otherwise it writes them to **plaintext** `~/.mcp-inspector/secrets.json` unless encrypted with a key. Never use production OAuth tokens or warehouse credentials with Inspector on an unsecured developer laptop or shared jump host. Use scoped dev credentials and rotate them.

Additional rules for client engagements:

- Run Inspector against **dev/staging** endpoints and sandbox stdio servers (restricted user, limited filesystem and network egress).
- Do not paste customer PII or regulated data into Inspector call arguments; use synthetic fixtures.
- Treat tool descriptions and tool results shown in Inspector as **untrusted input** — they can carry prompt-injection payloads (see [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)).
- Validate `Host`/`Origin` and TLS on remote endpoints; Inspector connecting successfully does not prove your gateway defenses are configured.

## FDE debugging sequence

1. `Inspector --cli --method tools/list` — confirm the server speaks and advertises the expected schemas.
2. Inspect `_meta` version/capabilities and the first JSON-RPC error code in the Web monitor.
3. Distinguish tool execution error (`isError: true`) from protocol error (`-326xx` / `-320xx`).
4. Check auth scopes, `Mcp-Session-Id` stickiness (legacy) or stateless `_meta` (modern).
5. Correlate `_meta.traceparent` with OTel traces to separate host, client, server and DB latency.

## Related

- [MCP SDK and Development Toolkit (2.5.1)](MCP%20SDK%20and%20Development%20Toolkit.md)
- [MCP SDK v1 (2.5.2)](MCP%20SDK%20v1.md)
- [MCP SDK v2 (2.5.3)](MCP%20SDK%20v2.md)
- [MCP Reference Servers (2.5.5)](MCP%20Reference%20Servers.md)
- [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md)
- [MCP Server Design and Release](MCP%20Server%20Design%20and%20Release.md)
- [MCP Inspector docs](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector)
