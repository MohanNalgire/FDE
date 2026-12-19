# AI Connectors and Copilot Extensions

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.13 Stage 13 · AI Connectors, Plugins & Copilot Extensions (Week 34)|Phase 8.13]].

FDEs are often hired to ship AI connectors and reusable plugins/extensions that bring GenAI into enterprise tools developers already use.

## Concepts

- **Connector vs. plugin vs. extension vs. agent skill vs. action/tool:** know which surface you are building for.
- **Manifest/schema contract:** inputs, outputs, errors, auth, permissions.
- **Lifecycle:** versioning, backward compatibility, deprecation, tenant configuration.

## Platform integrations

- **Microsoft 365 Copilot extensibility:** Graph connectors, plugins/actions, Teams message extensions/agent surfaces; grounding on enterprise data (SharePoint/OneDrive/ServiceNow/Jira/SQL) with permission trimming; admin consent, tenant policies, data boundary and compliance review.
- **GitHub Copilot extensions/skills:** chat participants, repo/context grounding; AI across SDLC workflows (PR review, issue triage, docs, tests, CI failure analysis); read-only by default with explicit approval for writes.

## Reusable connector engineering

- REST/GraphQL/webhook/MCP adapters behind a stable domain interface.
- Idempotency, retries, rate limits, pagination, DLQ/replay, schema mapping.
- Observability: structured logs, traces, usage/cost metrics, health checks.
- FastMCP for rapid Python MCP servers; the low-level SDK for custom transports/sessions.
- Enterprise targets: workflow platforms (Appian-style), ERP, CRM/deal platforms (DealCloud, Backstop CRM-style), Snowflake and graph databases - prefer existing APIs over custom build.
- Snowflake as an AI data platform: least-privilege roles, semantic layer, query-backed tools, caching and cost governance.

## Security and lifecycle

- OAuth 2.0/OIDC, scoped tokens, least privilege, secret rotation, workload identity.
- Vault-backed secrets, no hardcoded keys, secret scanning.
- Sandbox → pilot → rollout; versioned releases, deprecation, support runbook.
- MCP server supply chain (vet, pin, scope credentials, audit tool calls): see [[FDE/Phase8/MCP Security and Limitations|MCP Security and Limitations]].

## FDE framing

- Package field-built integrations as reusable core connectors, not one-off scripts.
- Provide docs, sample prompts, troubleshooting and enablement sessions for the teams adopting the connector.

## Related

- [[FDE/Phase8/Tool Calling and MCP|Tool Calling and MCP]]
- [[FDE/Phase8/MCP Security and Limitations|MCP Security and Limitations]]
- [[FDE/Phase8/AI Agents|AI Agents]]
- [[FDE/Phase8/AI SDLC and Evals|AI SDLC and Evals]]
- [[FDE/syllabus/Phase12|Phase 12 · Security and Governance]]
