# MCP Reference Servers

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 · Topic 2.5.5 (MCP reference servers). Part of the [2.5 MCP SDK and development toolkit](MCP%20SDK%20and%20Development%20Toolkit.md).

**Reference servers** are ready-made, open-source MCP servers that wrap commodity systems (files, git, databases, code hosting, chat). An FDE's first instinct should be **reuse before build**: most of what a POC needs already exists as a reference server, and vetted catalogs shorten discovery.

## 2.5.5.1 Catalog

| Reference server | Exposes | FDE use | Caveat |
| --- | --- | --- | --- |
| **Filesystem** | Root-scoped read/write files | Local doc/POC grounding | Sandbox to an explicit root; path traversal checks |
| **Git** | Repo status, diffs, history, branch ops | Code-assistant workflows | Read-only role for shared repos; avoid pushing without approval |
| **Postgres / SQLite** | Schema inspection, bounded SQL reads | Analytical POC over a client extract | Use a read-only DB role, statement timeout and `LIMIT`; RLS for multi-tenant data |
| **GitHub** | Issues, PRs, code search | SDLC copilots and triage | Scope tokens to minimum repos; webhook/secret hygiene |
| **Slack / Jira** | Messages, channels, tickets | Enterprise action/notification tools | Write tools need approval gates and idempotency |
| **Web search / fetch** | Search and page retrieval | Grounding for public-info questions | SSRF and untrusted page content (prompt injection) |

Also check the official MCP server registry and vendor-published servers (Snowflake, dbt, cloud providers, data catalogs) before writing a custom adapter.

## 2.5.5.2 Vetting and pinning

Third-party MCP servers are **untrusted code holding credentials** — treat every reference server like a dependency in a security review:

- [ ] **Review source** (especially tool descriptions, annotations and outbound network calls) before running; pin version and, for container images, digest/SHA.
- [ ] **Inspect the tool catalog** with [MCP Inspector](MCP%20Inspector.md) (`--cli --method tools/list`); watch for over-broad tools (`exec_command`, unbounded `run_sql`).
- [ ] **Least-privilege credentials:** read-only DB roles, scoped OAuth tokens, vault-backed secrets, no long-lived admin keys in client config files.
- [ ] **Sandbox local stdio servers** (dedicated OS user, container, restricted filesystem and egress).
- [ ] **Network controls** for remote servers: TLS, `Host`/`Origin` validation, allowlisted egress, no loopback/private SSRF targets unless approved.
- [ ] **Audit & eval:** log every `(server, tool, args, approver, result)` and run a golden-set eval before exposing tools to users.

See [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md) and [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md).

## 2.5.5.3 Local workflow: mcp dev and mcp install

Python SDK CLI tooling wraps `uv` for reproducible environments:

```bash
mcp dev server.py                       # run locally with Inspector attached
uv run --with mcp python server.py      # pinned, isolated dependency env
mcp install server.py                   # install into a supported desktop host
```

| Command | Used for | FDE note |
| --- | --- | --- |
| `mcp dev` | Rapid local iteration + Inspector | Dev-only credentials; stdout reserved for JSON-RPC |
| `uv run --with ...` | Reproducible pinned env per server | Commit `pyproject.toml` / `uv.lock`; pin `mcp<2` for legacy hosts |
| `mcp install` | Desktop host registration | Validate config diff and secrets handling before client demos |

For production, package the server as a container behind an API gateway rather than relying on desktop install; see [MCP Server Design and Release](MCP%20Server%20Design%20and%20Release.md).

## 2.5.5.4 Build vs reuse decision

| Situation | Decision |
| --- | --- |
| Files, git, Postgres/SQLite, GitHub, Jira/Slack, public web | **Reuse** a vetted reference/vendor server; configure scopes and limits |
| Customer-private warehouse with RLS, PII redaction, cost caps | **Build** a thin [MCP server](MCP%20Server.md) over curated views; policy lives in the DB layer |
| Legacy SOAP/XML/SFTP ERP or mainframe feed | **Build** an anti-corruption MCP adapter exposing clean typed operations |
| ML lifecycle (experiments, feature store, drift, model registry) | **Build** a domain server with approval-gated promotion tools |
| Many teams' servers across an enterprise estate | **Federate** behind an MCP gateway for central auth, rate limits, version pinning and audit |

> [!tip] FDE rule of thumb
> Reuse for commodity APIs, build for **customer-specific authorization and domain semantics**, federate for **scale and governance**. A custom server should be a thin adapter — never an orchestration engine (that belongs in the [MCP Host](MCP%20Host.md)).

## Related

- [MCP SDK and Development Toolkit (2.5.1)](MCP%20SDK%20and%20Development%20Toolkit.md)
- [MCP SDK v1 (2.5.2)](MCP%20SDK%20v1.md)
- [MCP SDK v2 (2.5.3)](MCP%20SDK%20v2.md)
- [MCP Inspector (2.5.4)](MCP%20Inspector.md)
- [MCP Server](MCP%20Server.md)
- [MCP Server Design and Release](MCP%20Server%20Design%20and%20Release.md)
- [MCP Alternatives and Protocol Landscape](MCP%20Alternatives%20and%20Protocol%20Landscape.md)
