# AI Connectors and Copilot Extensions

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.13](Phase8c%20%28Hands%20On%20Practical%29.md#813-stage-13--ai-connectors-plugins--copilot-extensions-week-34).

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
- MCP server supply chain (vet, pin, scope credentials, audit tool calls): see [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md).

## FDE framing

- Package field-built integrations as reusable core connectors, not one-off scripts.
- Provide docs, sample prompts, troubleshooting and enablement sessions for the teams adopting the connector.

## Related

- [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)
- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)
- [AI Agents](AI%20Agents.md)
- [AI SDLC and Evals](AI%20SDLC%20and%20Evals.md)
- [Phase 12 · Security and Governance](../syllabus/Phase12.md)
