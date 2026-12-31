# MCP Elicitation and Client Primitives

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.3.2 client primitive & deprecations, 2.3.3 utility features and extensions).

Most MCP attention goes to server primitives ([tools](MCP%20Tools.md), [resources](MCP%20Resources.md), [prompts](MCP%20Prompts.md)). The **client side** defines how a server asks for missing information and what cross-cutting utilities both sides use to make calls reliable and observable.

## 2.3.2 Client feature: elicitation (server asks, user answers)

**Used by:** the **[server](MCP%20Server.md)** to obtain information it needs from the **user via the [client](MCP%20Client.md) and [host](MCP%20Host.md)** — e.g. "Which environment?", "Confirm this write?", "Enter the approval ticket ID". The client declares the `elicitation` capability; the server must not ask if the client did not declare it.

**Modern (`2026-07-28`) — Multi Round-Trip Requests (MRTR):**
- Server-initiated requests are removed from the core protocol. A tool handler returns `InputRequiredResult` (`resultType: "input_required"`) containing `inputRequests` (e.g. `elicitation/create`).
- The client resolves the request through its host/UI callback, then **retries the original request** with `inputResponses` and sealed `requestState`.
- In Python SDK v2, annotate a tool parameter with `Resolve(fn)` returning `Elicit(...)`; the SDK handles both modern MRTR and legacy elicitation with one tool body.

**Legacy (`2025-11-25` and `2025-06-18`):**
- Server sends `elicitation/create` as a server→client request over the session; client replies with `ElicitResult` (`accept` / `decline` / `cancel`).
- Form mode uses a JSON Schema for validated responses; URL mode (added `2025-11-25`) directs the user to an external URL for sensitive interactions that must not pass through the MCP protocol.

> [!warning] Elicitation is not an authorization mechanism
> A user clicking "accept" in an elicitation form is not a substitute for OAuth scopes, RBAC or an approval gate enforced by the host/server. Never use elicitation to ask a user to paste credentials or tokens.

## 2.3.2 Deprecated client/server features and replacements (do not use in new implementations)

As of `2026-07-28`, three client features are **Deprecated** (minimum 12-month deprecation window; still functional on legacy sessions):

| Feature | Former use | Suggested migration |
| --- | --- | --- |
| **Roots** | Server asks client for allowed filesystem roots (`roots/list`) | Pass directories/files via tool parameters, resource URIs, or server config |
| **Sampling** | Server asks host's LLM to generate a completion (`sampling/createMessage`) | Call the LLM provider API directly from your own application/orchestrator |
| **Logging** | Protocol-level `logging/setLevel`, `notifications/message` | `stderr` for stdio; OpenTelemetry for deployed services; per-request `io.modelcontextprotocol/logLevel` remains for 2025-era calls |

On `2026-07-28`, sampling and roots travel inside `InputRequiredResult` if a legacy client needs them, but new code should avoid them. `ping` was removed outright.

## 2.3.3 Utility features (used by client + server)

| Utility | Used by / purpose | Notes |
| --- | --- | --- |
| **`_meta`** | Both sides attach reserved and vendor-prefixed metadata | `progressToken`, `io.modelcontextprotocol/protocolVersion`, `clientCapabilities`, `clientInfo`, `serverInfo`, `subscriptionId`, `logLevel`, `traceparent`/`tracestate`/`baggage` (W3C/OTel) |
| **Pagination** | Both sides on `tools/list`, `resources/list`, `prompts/list`, `resources/templates/list` | Opaque `cursor`; an **empty string is a valid cursor**, not the end of results |
| **Progress** | Server → client on long-running calls | Client opts in via `_meta.progressToken`; `notifications/progress` with `progress`, `total`, `message` |
| **Cancellation** | Client cancels an in-flight request | `notifications/cancelled` (legacy); on `2026-07-28` HTTP, closing the SSE response stream cancels the request and servers MUST treat disconnect as cancellation |
| **Subscriptions** | Client → server for change notifications | `subscriptions/listen` (`2026-07-28`), tags notifications with `subscriptionId` |
| **Caching hints** | Server → client on list/read results | `ttlMs` + `cacheScope` (`public`/`private`) reduce polling; complement change notifications |
| **Completion** | Client → server for argument autocomplete | `completion/complete` for prompt arguments and resource URI template variables |
| **Icons** | Server → host UI | `PNG`/`JPEG` required for icon-rendering clients; reject unsafe URI schemes and untrusted SVG |

## Official extensions (opt-in, negotiated via capabilities)

Beyond core primitives, `2026-07-28` formalizes extensions under reverse-DNS identifiers declared in `extensions` on both sides:

- **Tasks (`io.modelcontextprotocol/tasks`):** durable, asynchronous execution of long-running operations with polling (`tasks/get`), mid-flight input (`tasks/update`), and task handles; moved out of core from the experimental `2025-11-25` design.
- **Skills over MCP:** structured, versioned instructions for agent workflows discovered over MCP.
- **MCP Apps:** inline interactive UI elements (charts, forms, players) rendered in conversations.
- **Events, Enterprise-Managed Authorization:** event-driven and enterprise auth extensions.

## FDE / Data Science framing

- Use **progress notifications** for slow warehouse queries or model training/eval jobs so the host can show status rather than timing out.
- Use **`Resolve` / elicitation** sparingly: ask for a deployment environment or confirmation ID, never for a password; prefer deterministic arguments derived from host context.
- Use **cancellation** to honor user "stop" buttons and cost budgets — a runaway SQL tool should abort cleanly when the SSE stream closes.
- Use **`_meta.traceparent`** to join MCP tool calls with your OTel traces across gateway, server, DB and model call (ties to [Phase 16 · Observability](../syllabus/Phase16.md)).

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP Client](MCP%20Client.md)
- [MCP Server](MCP%20Server.md)
- [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md)
- [MCP Notifications and Subscriptions](MCP%20Notifications%20and%20Subscriptions.md)
- [MCP SDK and Development Toolkit](MCP%20SDK%20and%20Development%20Toolkit.md)
