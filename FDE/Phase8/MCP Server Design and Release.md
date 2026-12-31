# MCP Server Design and Release

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.6.2 writing/testing/shipping a first server; 2.8.1–2.8.5 testing and release quality gates).

Building an MCP server is easy; shipping one an enterprise trusts is a lifecycle problem. This note is the FDE playbook for taking a thin adapter from first tool call to a versioned, evaluated, audited connector.

## Build progression (first server to production)

1. **Define the boundary:** one domain system, one scoped identity, explicit list of reads vs. writes. Write a one-paragraph ADR: why MCP instead of a direct API or function call ([MCP Alternatives and Protocol Landscape](MCP%20Alternatives%20and%20Protocol%20Landscape.md)).
2. **Pick high-value, low-risk primitives first:** `list_tables`, `describe_table`, `get_metric_definition` ([tools](MCP%20Tools.md) + [resources](MCP%20Resources.md)), before any write tool.
3. **Implement with the high-level SDK:** Python `MCPServer` or TypeScript `McpServer` ([MCP SDK and Development Toolkit](MCP%20SDK%20and%20Development%20Toolkit.md)); derive schemas from types; keep handlers thin.
4. **Push authorization and policy down:** read-only DB role, RLS for tenant/department, allowlisted tables, timeouts, row caps, PII redaction. Never enforce access control via prompt text.
5. **Add write safety:** separate write tools, idempotency keys, `destructiveHint` annotations, host/user approval gate, rollback or compensating action, immutable audit log.
6. **Instrument:** OTel spans (`traceparent` in `_meta`), structured logs to stderr/OTel, progress notifications for long jobs, `tools/list` deterministic order and cache hints.
7. **Verify locally with Inspector:** Web for interactive exploration, CLI for contract checks in CI.
8. **Evaluate on a golden set:** measure tool-call accuracy, argument validity, latency, token/cost and safety refusals — benchmark your own server rather than trusting ecosystem claims ([MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)).
9. **Ship & operate:** container, pinned SDK/spec versions, staged rollout, versioned schemas, runbook, rollback gate.

## Example: read-only warehouse server (FDE / DS baseline)

```python
from mcp.server import MCPServer
from pydantic import BaseModel, Field

mcp = MCPServer("WarehouseAnalytics", instructions="Read-only access to curated analytics views.")

class QueryArgs(BaseModel):
    query: str = Field(description="Single SELECT over allowlisted analytics views.")
    max_rows: int = Field(default=200, ge=1, le=500)

@mcp.tool()
async def run_readonly_sql(args: QueryArgs) -> dict:
    """Execute a bounded read-only SELECT; requires caller RLS context."""
    stmt = parse_single_select(args.query)
    assert_tables_allowlisted(stmt)
    rows = await db.execute(stmt, limit=args.max_rows, timeout_s=15, rls_user=current_user())
    return {"rows": redact_pii(rows), "row_count": len(rows)}

@mcp.resource("db://warehouse/schema/{table}")
async def table_schema(table: str) -> str:
    """Column names, types and descriptions for an allowlisted view."""
    return await catalog.describe(table)
```

Control checklist behind this code: read-only credentials, declared statement timeout, server-side `LIMIT`, allowlisted views, caller-scoped RLS, PII scrubbing, audit log of `(user, query, approval, row_count, duration_ms, cost)`, and a blocked-write test proving `DELETE`/`UPDATE`/DDL fail even if the model asks.

## 2.8 Quality gates (maps to syllabus 2.8.1–2.8.5)

| Syllabus gate | What to test | Tooling |
| --- | --- | --- |
| **2.8.1 Local / contract** | JSON-RPC framing, `_meta` fields, capability declarations, schema conformance (`inputSchema` is `"type": "object"`), deterministic `tools/list`, resource path sanitization, error codes | [MCP Inspector](MCP%20Inspector.md) CLI/Web, in-memory `Client(server)`, schema/JSON-RPC tests |
| **2.8.2 Swarm / multi-agent** | Exercise tools inside realistic multi-step workflows and multi-server agents; concurrent calls, cancellation, budget caps, no cross-server leakage | LangGraph/agent harness with mock downstream APIs |
| **2.8.3 User testing** | Task success, failure recovery, approval/UX flows, elicitation flow, understandable error messages, feedback capture | UAT playbook with domain SMEs |
| **2.8.4 Evals** | Tool-call correctness, argument validity, latency/token cost, faithfulness of returned data, safety/guardrail cases (prompt injection, destructive-write refusal); regression suites | Pytest + golden Q&A/trajectory evals ([Phase 10 · Verification](../syllabus/Phase10.md)) |
| **2.8.5 CI/CD & release** | Automated MCP tests/evals in pipeline, SDK/spec version pinning, container SBOM & secret scan, staged rollout (shadow → canary → GA), rollback gates | GitHub Actions / Jenkins / Azure DevOps ([Phase 13](../syllabus/Phase13.md)) |

## Release-artifact checklist

- [ ] Tool/resource/prompt catalog with descriptions, schemas and annotations
- [ ] ADR: MCP vs. alternatives; transport; auth model; scopes; data residency
- [ ] Pinned Python/TypeScript SDK and MCP spec revision; compatibility matrix for legacy clients
- [ ] Secrets & credential flow documented (vault, rotation, workload identity)
- [ ] Audit log schema and retention policy; OTel trace/dashboard
- [ ] Golden-set eval report and red-team/injection results
- [ ] Rate limits, timeouts, budgets, sandboxing and rollback runbook
- [ ] Enablement docs + client-team handover ([Phase 19 · Productization](../syllabus/Phase19.md))

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP Server](MCP%20Server.md)
- [MCP Tools](MCP%20Tools.md)
- [MCP SDK and Development Toolkit](MCP%20SDK%20and%20Development%20Toolkit.md)
- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)
- [AI Connectors and Copilot Extensions](AI%20Connectors%20and%20Copilot%20Extensions.md)
