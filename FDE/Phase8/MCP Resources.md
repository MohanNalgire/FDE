# MCP Resources

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.3.2 core server primitive: resources).

**Resources** are addressable pieces of context and data exposed by an [MCP server](MCP%20Server.md) via URIs — files, schemas, documents, table definitions, reports, API payloads. They let a host/user attach authoritative context to a conversation without calling an executable function.

## Used by

| Participant | Role |
| --- | --- |
| **User** | **Primary consumer / selector** in many hosts: browses the resource catalog and attaches a resource in the UI (e.g. `@file`, "Add resource"). |
| **Host** | Lists resources, enforces consent before reading, applies ACLs, injects the returned content into the model's context window. |
| **Model / LLM** | **Consumes the content as context** once attached — it does not "call" a resource the way it calls a tool. Some hosts also expose resource reading as a model-selectable capability. |
| **[Client](MCP%20Client.md)** | Sends `resources/list`, `resources/templates/list`, `resources/read`, and (legacy) `resources/subscribe`; listens for update notifications. |
| **[Server](MCP%20Server.md)** | Defines URIs, resolves reads, enforces path/tenant checks, emits update notifications. |

> [!important] Resource vs. tool
> A **tool** is chosen by the model and *executed* (can have side effects). A **resource** is *read/attached* as context by host or user and is expected to be data-oriented. If the model must compute or act, use a tool; if it needs a document or schema, use a resource.

## 2.3.2 Wire mechanics: `resources/list`, `resources/templates/list` and `resources/read`

- **Discovery:** `resources/list` (concrete URIs) and `resources/templates/list` (RFC 6570 URI templates, e.g. `file:///project/{+path}`, `db://analytics/tables/{table}`). Each entry has `uri`, `name`, `title`, `description`, `mimeType`, `icons`, `_meta`.
- **Reading:** `resources/read` with `{ uri }` returns `contents`: text (`text`, `mimeType`) or binary (`blob`, `mimeType`).
- **Completion:** argument completion for URI template variables (`completion/complete`) helps UIs auto-fill resource URIs.
- **Subscriptions & notifications:**
  - `2026-07-28`: `subscriptions/listen` opens one long-lived POST-response stream; client opts into `resourcesListChanged` / `resourceSubscriptions`; notifications are tagged with `_meta["io.modelcontextprotocol/subscriptionId"]`.
  - Legacy (`2025-11-25` and earlier): `resources/subscribe` / `resources/unsubscribe` plus an HTTP GET SSE stream.
- **Caching hints (`2026-07-28`):** `resources/read` and list results carry `ttlMs` and `cacheScope` (`public` / `private`).
- **Error handling:** missing resource returns `-32602` (Invalid Params) with the URI in `error.data` on `2026-07-28`; older servers return `-32002`, which clients should still accept.

## Security considerations

- **Path traversal:** servers serving `file://` resources **MUST** sanitize paths to prevent directory traversal; constrain reads to an explicit root allowlist.
- **URI template safety:** RFC 6570 expansion must reject `..` and traversal in extracted values (Python SDK v2 does this by default).
- **Access control:** enforce caller-level ACLs and tenant isolation on every `resources/read` — do not rely on URI obscurity.
- **Size limits:** cap resource size and binary payloads to avoid context-window exhaustion or memory abuse.
- **Untrusted content:** resource text can carry indirect prompt injection; treat it as data, not instructions (see [RAG Guardrails](RAG%20Guardrails.md)).

## FDE / Data Science examples

| Resource URI pattern | Content | Used for |
| --- | --- | --- |
| `db://warehouse/schema/{table}` | Columns, types, descriptions, owner, freshness | Grounding SQL generation before a tool call |
| `db://catalog/lineage/{model}` | dbt manifest lineage and upstream dependencies | Impact analysis for a broken metric |
| `docs://policy/{doc_id}` | Approved policy / data-governance text (ACL-checked) | Citations and compliance answers |
| `ml://models/{name}/card` | Model card, training data, eval metrics, known limitations | Deciding whether a model is fit for a use case |
| `file://{path}` (root-scoped) | Local documents or notebooks in a desktop host | Personal knowledge grounding |

> [!tip] FDE rule of thumb
> Expose **stable, human-meaningful resources** for discovery and grounding, and **narrow tools** for actions. For a data-quality incident, an agent reads `db://catalog/lineage/...` as a resource, then calls a `get_freshness_status` tool for live state.

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP Server](MCP%20Server.md)
- [MCP Tools](MCP%20Tools.md)
- [MCP Prompts](MCP%20Prompts.md)
- [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md)
- [RAG](RAG.md)
