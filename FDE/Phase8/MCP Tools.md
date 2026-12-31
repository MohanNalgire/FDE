# MCP Tools

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.3.2 core server primitive: tools).

**Tools** are executable functions exposed by an [MCP server](MCP%20Server.md) that the **model can decide to call**. They are the model-facing action surface: query a warehouse, fetch a feature vector, create a ticket, trigger a job.

## Used by

| Participant | Role |
| --- | --- |
| **LLM / model** | **Primary consumer.** Selects a tool and supplies typed arguments via function calling (tool schemas are injected into the model's context by the host). |
| **Host** | Converts server tool schemas into the model's tool-use contract, obtains user consent/approval, enforces policy and budgets, returns tool results to the model loop. |
| **[Client](MCP%20Client.md)** | Sends `tools/list` and `tools/call` to its one server; carries results/notifications back. |
| **[Server](MCP%20Server.md)** | Defines and **executes** the tool against the underlying system; validates inputs and enforces scopes. |
| **User** | Approves sensitive/destructive calls and sees results in the UI; does not usually invoke MCP tools directly. |

> [!important] Tool vs. resource vs. prompt
> **Tools** = model *calls* them (side effects or computation). **[Resources](MCP%20Resources.md)** = host/user *attaches* them as context. **[Prompts](MCP%20Prompts.md)** = user *selects* a reusable template.

## 2.3.2 Wire mechanics: `tools/list` and `tools/call`

- **Discovery:** `tools/list` returns `Tool` objects: `name`, `description`, `inputSchema` (JSON Schema 2020-12 default), optional `outputSchema`, `annotations`, `icons`, `_meta`, `title`.
- **Invocation:** `tools/call` with `{ name, arguments, _meta }`. Servers validate arguments against `inputSchema`; invalid arguments should produce a **tool execution error** (`isError: true`) the model can read and self-correct, not an opaque protocol error.
- **Result:** `CallToolResult` with `content` blocks (`text`, `image`, `audio`, `resource_link`, embedded resource), optional `structuredContent` matching `outputSchema`, and `isError` flag.
- **Caching & ordering (`2026-07-28`):** servers SHOULD return `tools/list` in deterministic order for prompt-cache hits; list results carry `ttlMs` / `cacheScope` cache hints; `toolsListChanged` notifications arrive on `subscriptions/listen`.

## Tool annotations (trust hints)

- `readOnlyHint` — does not modify its environment.
- `destructiveHint` — may perform destructive updates (default `true` when absent, so mark safe tools explicitly).
- `idempotentHint` — repeated identical calls have no additional effect.
- `openWorldHint` — interacts with external/open systems vs. a closed local corpus.

Annotations are **advisory hints, not enforcement**: the host and server must enforce real permissions regardless of what a tool claims. Treat annotations from third-party servers as untrusted.

## Tool design for agents (FDE checklist)

- **Narrow, domain-meaningful names:** `get_customer_churn_score`, not `do_query`; follow server/tool naming guidance.
- **Descriptions are part of the prompt:** state preconditions, limits, units, and side effects. A misleading description is a tool-poisoning vector.
- **Bounded typed inputs:** enums, min/max, row caps, date windows, tenant IDs; reject unbounded `SELECT *` or free-form shell commands.
- **Structured, recoverable errors:** explain *why* a call failed and what to change ("table not allowlisted; available tables: …"), so the agent can self-correct.
- **Idempotency for writes:** accept an idempotency key; separate read tools from write tools; require human approval for destructive actions.
- **Determinism & determinism of listing:** stable tool order, stable schemas, versioned names when breaking changes occur.

## Data-science example

```python
from mcp.server import MCPServer  # Python SDK v2

mcp = MCPServer("warehouse-analytics")

@mcp.tool()
async def run_readonly_sql(query: str, max_rows: int = 200) -> dict:
    """Run a bounded SELECT against curated analytics views.

    Only allowlisted views are queryable; results are truncated at max_rows.
    """
    validate_select_only(query)          # reject DDL/DML/multi-statement
    enforce_allowlist(query)             # curated views only
    rows = await db.query(query, limit=min(max_rows, 500), timeout_s=15)
    return {"row_count": len(rows), "rows": rows, "truncated": len(rows) == max_rows}
```

Pair this with `list_tables` and `describe_table` tools, a **read-only DB role**, row-level security for the caller's tenant/department, PII redaction, and an audit log of `(user, query, approval, rows, duration)`. Keep the tool body thin: SQL policy lives in the database layer, not in prompt instructions.

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP Server](MCP%20Server.md)
- [MCP Resources](MCP%20Resources.md)
- [MCP Prompts](MCP%20Prompts.md)
- [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)
- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)
