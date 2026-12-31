# MCP Primitives

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.3.2 MCP primitives). Overview hub; each primitive has a dedicated deep-dive note.

**Primitives** are the capabilities MCP clients and servers expose to each other over JSON-RPC 2.0. They split into **server features** (tools, resources, prompts — plus deprecated logging) and **client features** (elicitation — plus deprecated roots and sampling). The `2026-07-28` specification keeps the core small and moves cross-cutting concerns into [utility features and notifications](MCP%20Elicitation%20and%20Client%20Primitives.md#233-utility-features-used-by-client--server).

For the two-layer framing (data layer + transport layer) and message format, see [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md) and [MCP Data Layer](MCP%20Data%20Layer.md).

## At a glance: who uses which primitive

| Primitive | Side | Primary consumer | Wire methods | Deep dive |
| --- | --- | --- | --- | --- |
| **Tools** | Server | **Model** decides to call them | `tools/list`, `tools/call` | [MCP Tools](MCP%20Tools.md) |
| **Resources** | Server | **Host / user** attaches as context | `resources/list`, `resources/templates/list`, `resources/read` | [MCP Resources](MCP%20Resources.md) |
| **Prompts** | Server | **User** selects a reusable template | `prompts/list`, `prompts/get` | [MCP Prompts](MCP%20Prompts.md) |
| **Logging** *(deprecated)* | Server | Host/debug tooling | `logging/setLevel`, `notifications/message` | [Deprecated features](#deprecated-features-and-migrations-2026-07-28) |
| **Elicitation** | Client | **Server** asks the user for input via host | `InputRequiredResult` / MRTR (legacy `elicitation/create`) | [MCP Elicitation and Client Primitives](MCP%20Elicitation%20and%20Client%20Primitives.md#232-client-feature-elicitation-server-asks-user-answers) |
| **Roots** *(deprecated)* | Client | Server asks for allowed filesystem roots | `roots/list` | [Deprecated features](#deprecated-features-and-migrations-2026-07-28) |
| **Sampling** *(deprecated)* | Client | Server asks host's LLM for a completion | `sampling/createMessage` | [Deprecated features](#deprecated-features-and-migrations-2026-07-28) |

> [!important] The three-way distinction
> - **Tool** = model *calls* it (computation or side effect).
> - **Resource** = host/user *attaches* it as data/context.
> - **Prompt** = user *selects* it as a templated workflow.
> A server can combine all three: a prompt template referencing a schema resource that guides the model to safe read-only tools.

## Server features

### Tools — model-invoked actions

Executable functions exposed by an [MCP server](MCP%20Server.md): query a warehouse, fetch a feature vector, create a ticket, trigger a job. Discovered via `tools/list` (`name`, `description`, `inputSchema`, optional `outputSchema` and `annotations`) and executed via `tools/call` with typed arguments. The [host](MCP%20Host.md) converts schemas into the model's tool-use contract and obtains consent; the server validates inputs and enforces scopes. Invalid arguments should return a **tool execution error** (`isError: true`) the model can self-correct from, not an opaque protocol error.

Design notes: narrow domain-meaningful names, bounded typed inputs, compact outputs, structured recoverable errors, idempotency keys for writes, separate read/write tools, and approval for destructive actions. Full details and code in [MCP Tools](MCP%20Tools.md).

### Resources — addressable context

Data and context addressed by URIs (files, schemas, documents, table definitions, reports, API payloads). Discovered via `resources/list` and `resources/templates/list` (RFC 6570 templates), read with `resources/read` returning text or binary `contents`. The user browses and attaches them in the host UI; the model consumes them as context once attached. Enforce path allowlists (prevent traversal), caller-level ACLs/tenant isolation, and size caps; treat resource text as untrusted data that can carry indirect prompt injection. Full details in [MCP Resources](MCP%20Resources.md).

### Prompts — reusable templates

Parameterized prompt templates selected explicitly by the user (e.g. a slash command like `/analyze-churn segment=enterprise`). Discovered via `prompts/list` and rendered via `prompts/get` into `messages` with roles and content blocks; `completion/complete` suggests argument values. Encode approved investigation methodology, output format, and citation requirements — never credentials or access-control rules. Version prompts alongside the domain data contracts. Full details in [MCP Prompts](MCP%20Prompts.md).

## Client features

### Elicitation — server asks, user answers

The server needs information the client/host holds, such as "Which environment?" or "Confirm this write?". On `2026-07-28`, server-initiated requests are removed from core MCP: a tool handler returns `InputRequiredResult` (`resultType: "input_required"`) containing `inputRequests`, the client resolves them through its host/UI, then retries the original request with `inputResponses` and sealed `requestState` — a **Multi Round-Trip Request (MRTR)**. Legacy sessions use `elicitation/create` with `ElicitResult` (`accept` / `decline` / `cancel`) and form or URL mode.

> [!warning] Elicitation is not authorization
> A user clicking "accept" is not a substitute for OAuth scopes, RBAC, or an approval gate enforced by host/server code. Never ask users to paste credentials or tokens into an elicitation form.

Full mechanics, `Resolve(fn)` / `Elicit(...)` in Python SDK v2, and utility features in [MCP Elicitation and Client Primitives](MCP%20Elicitation%20and%20Client%20Primitives.md).

## Deprecated features and migrations (`2026-07-28`)

Three former primitives are **Deprecated** (minimum 12-month deprecation window; still functional on legacy sessions). Do not use them in new implementations:

| Feature | Former use | Migration |
| --- | --- | --- |
| **Logging** (server) | Protocol-level `logging/setLevel`, `notifications/message` | `stderr` for stdio servers; OpenTelemetry for deployed services. Per-request `io.modelcontextprotocol/logLevel` in `_meta` remains for 2025-era calls. |
| **Roots** (client) | Server asks client for allowed filesystem roots (`roots/list`) | Pass directories/files via tool parameters, resource URIs, or server config. |
| **Sampling** (client) | Server asks host's LLM to generate a completion (`sampling/createMessage`) | Call the LLM provider API directly from your own application/orchestrator. |

`ping` was removed outright. On `2026-07-28`, sampling and roots can travel inside `InputRequiredResult` when a legacy client needs them; clients declare capabilities per request in `_meta.io.modelcontextprotocol/clientCapabilities`, and servers must not assume undeclared capabilities (`-32021`).

## FDE design checklist

- **Pick the right primitive:** action/computation → tool; data to attach → resource; vetted repeatable workflow → prompt; missing user input → elicitation.
- **Least privilege at the server:** enforce ACLs, tenant isolation, path allowlists, and write approvals in code — never rely on tool descriptions, prompt text, or elicitation for security.
- **Recoverable errors:** return `isError: true` with actionable messages on tool calls; treat resource text and prompt messages from third-party servers as untrusted input.
- **Keep schemas stable:** deterministic `tools/list` order, versioned names for breaking changes, bounded inputs (`enums`, min/max, row caps) and idempotent writes.
- **Observe and debug:** use `_meta.traceparent` for OTel correlation, progress notifications for long calls, and [MCP Inspector](MCP%20Inspector.md) to inspect raw primitive frames.
- **Pin the spec era:** target `2026-07-28` stateless `_meta` + `server/discover`; support legacy `initialize` only where hosts require it. See [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md).

## Related

- [Model Context Protocol (MCP)](MCP.md) — concept hub
- [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md) — layers, JSON-RPC messages, versioning
- [MCP Data Layer](MCP%20Data%20Layer.md) — discovery and feature groups
- [MCP Tools](MCP%20Tools.md) · [MCP Resources](MCP%20Resources.md) · [MCP Prompts](MCP%20Prompts.md)
- [MCP Elicitation and Client Primitives](MCP%20Elicitation%20and%20Client%20Primitives.md) — elicitation, deprecations, utility features
- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md) — prompt injection, tool poisoning, confused deputy
- [Tool Calling](Tool%20Calling.md) — model-side function calling fundamentals

## Sources

- [Phase 8.7 syllabus](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728) · Unit 2 (2.3.2 MCP primitives)
- [MCP Architecture overview (`2026-07-28`)](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
