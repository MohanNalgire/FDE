# MCP Server

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.2 MCP concepts: host, client, server; 2.6 architecture).

The **MCP server** is a focused service that exposes context and capabilities over MCP. It wraps a data source, an API, or a system of action — a database, warehouse, feature store, CRM, ERP, file system, documentation set — and translates protocol requests into safe operations on that system.

## 2.2.3 MCP server — capability provider (local or remote)

Per the `2026-07-28` [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture), an **MCP server** is the program that serves context data, **regardless of where it runs**:

- **Local (stdio):** launched by the host as a subprocess (e.g. Claude Desktop launching the filesystem server), typically serving a single client on the same machine.
- **Remote (Streamable HTTP):** a hosted service (e.g. Sentry's MCP server) serving many clients over HTTP with OAuth/bearer authentication.

Every server must implement `server/discover` to advertise its supported versions and capabilities; see [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md).

## Used by / relationship

| Question | Answer |
| --- | --- |
| **Who uses the server?** | One [client](MCP%20Client.md) for local stdio servers; many clients for remote Streamable HTTP servers; indirectly the hosts' models and end users. |
| **What does the server use?** | The underlying customer system (DB, API, files, ML platform) through its own scoped credentials. |
| **What can it see?** | Only the requests sent to it — **not** the full conversation and **not** other servers. |

## Responsibilities

- **Capability advertisement:** declare supported protocol versions and capabilities (`tools`, `resources`, `prompts`, `completions`, `logging`, `subscriptions`, extensions) via `server/discover` (modern) or `initialize` (legacy).
- **Expose primitives:** implement [tools](MCP%20Tools.md), [resources](MCP%20Resources.md) and [prompts](MCP%20Prompts.md) with valid JSON Schemas (2020-12 default).
- **Validate and bound inputs:** reject malformed arguments before touching downstream systems; enforce row limits, query timeouts, allowed tables/endpoints and path sanitization.
- **Enforce authorization:** verify the caller's token/scopes, map to least-privilege downstream credentials, respect row-level security and tenant isolation.
- **Return typed results and honest errors:** content blocks (`text`, `image`, `audio`, resource links), optional `structuredContent`; use `isError: true` for failures the model should read and recover from, protocol errors for malformed requests.
- **Optional server→user input:** request clarification via [elicitation / MRTR](MCP%20Elicitation%20and%20Client%20Primitives.md) when a call cannot be completed safely.
- **Observability:** emit OTel spans, audit logs and progress notifications for long-running work.

## Design principles

1. **Extremely easy to build:** a server should be a thin adapter — a few decorated functions, not an orchestration engine. Hosts handle the complex agent loop.
2. **Highly composable:** one focused responsibility per server; many servers compose in the host.
3. **Isolated:** never assume conversation continuity across requests, and never communicate with other servers.
4. **Stateless by default (`2026-07-28`):** each request carries its own version, capabilities and identity in `_meta`. Any cross-call state must use explicit server-minted handles passed as ordinary arguments, not connection/session identity.
5. **Progressive capabilities:** only advertise what you actually implement; declare optional features via extensions under reverse-DNS names.

## Local vs. remote servers

| | Local (stdio) | Remote (Streamable HTTP) |
| --- | --- | --- |
| Launch | Host spawns server as a subprocess | Deployed service behind HTTPS / API gateway |
| Transport | stdin/stdout JSON-RPC; **stderr for logs** | POST requests with JSON or SSE response streams |
| Auth | Environment variables / OS identity; no HTTP OAuth | OAuth 2.1, scoped bearer tokens, enterprise SSO |
| Best for | Personal desktop tools, local files/git, POC | Shared enterprise connectors, multi-user, production |
| Caveat | Untrusted code runs on user's machine; sandbox it | Validate Host/Origin headers; scale stateless vs. legacy sticky sessions |

See [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md) for the full deployment decision.

## FDE / Data Science server patterns

- **Analytics / SQL server:** expose `list_tables`, `describe_table`, `run_readonly_sql` against curated views with a read-only DB role, `SET statement_timeout`, `LIMIT` enforcement, PII redaction and cost estimation. Keep DDL/DML out or behind an approval-gated write tool with idempotency keys.
- **Metadata / lineage server:** wrap the data catalog, dbt manifest and Great Expectations run results — low blast radius, high grounding value for agentic data questions.
- **ML lifecycle server:** tools for `get_experiment_metrics`, `get_feature_definition`, `check_model_drift`, `promote_model` (HITL-gated), `get_model_card`; resources for model cards and evaluation reports.
- **Vector / RAG server:** expose ACL-filtered retrieval tools or resources so citations and permissions match your RAG pipeline.
- **Legacy anti-corruption layer:** put an MCP adapter in front of SOAP/XML/SFTP ERP feeds so agents see clean, typed domain operations instead of legacy quirks (ties to [Phase 5](../syllabus/Phase5.md)).
- **Gateway/federation:** for large client estates, put one policy, auth and audit gateway in front of many downstream MCP servers rather than registering dozens of endpoints per host.

> [!warning] Security boundary
> An MCP server is untrusted code holding credentials. Vet and pin third-party servers, isolate stdio processes, use least-privilege scoped tokens, and audit every call. See [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md).

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP Host](MCP%20Host.md)
- [MCP Client](MCP%20Client.md)
- [MCP Tools](MCP%20Tools.md)
- [MCP Resources](MCP%20Resources.md)
- [MCP Prompts](MCP%20Prompts.md)
- [MCP Server Design and Release](MCP%20Server%20Design%20and%20Release.md)
