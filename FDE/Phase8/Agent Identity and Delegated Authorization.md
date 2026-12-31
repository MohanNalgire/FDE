# Agent Identity and Delegated Authorization

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.7.5 agent identity and delegated authorization), and [Phase 8.13](Phase8c%20%28Hands%20On%20Practical%29.md#813-stage-13--ai-connectors-plugins--copilot-extensions-week-34), Unit 2 (2.1.4 OBO delegated auth).

An agent acts on behalf of a signed-in user against enterprise systems. Getting identity right means the agent can never do more than that user is allowed to do, even when a tool, a retrieved document, or another agent tells it to.

## 1. Three identities in every agentic system

- **End user:** the human who owns the goal and the entitlements (Entra ID / Okta / IAM Identity Center).
- **Agent / workload identity:** the application or agent runtime that executes the loop; identifies *which agent* ran, for audit and policy.
- **Tool / MCP server identity:** the downstream service identity; must validate tokens rather than hold long-lived admin credentials.

Keep all three distinct. Collapsing them into one service account is the most common cause of a confused-deputy incident.

## 2. On-behalf-of-user (OBO) flow

1. User authenticates to the host application and grants consent for the requested scopes.
2. Host exchanges the user token for a short-lived, downscoped token with the target tool as audience (OAuth 2.1 / OBO token exchange).
3. Agent passes that token (never a copied plaintext secret) to the MCP server or tool call.
4. Tool enforces RBAC/RLS against the *user* identity, not the agent identity.
5. Every trace, tool call and audit record carries user ID + agent ID + token scope + correlation ID.

## 3. Failure modes

| Failure mode | Symptom | Mitigation |
| --- | --- | --- |
| Confused deputy | Agent writes with host/admin credentials beyond user intent | OBO token, per-user RBAC/RLS, least-privilege scopes |
| Consent mistaken for authorization | Elicitation "yes" used as proof of permission | Consent is UX; authorization is enforced at the tool/data layer |
| Over-broad static key | One API key shared across all tenants | Vault-backed short-lived credentials, tenant-scoped scopes |
| Token leakage | Tokens appear in prompts, traces or logs | Redact secrets in telemetry; never pass bearer tokens into the LLM context |
| Cross-tenant context bleed | Retrieved docs or memory from another tenant | Tenant filter enforced at query time on every tool and retrieval call |

## 4. FDE implementation checklist

- Define the identity boundary in the ADR: which identity authorizes each tool call.
- Require per-tool scopes; split read tools from write tools.
- Add approval gates for side-effecting actions even when the token is valid.
- Correlate LLM trace spans, tool-call logs and enterprise audit logs with one request ID.
- Verify with a negative test: ask the agent to read or write a record the signed-in user cannot access, and assert denial.
- Escalate to the customer identity team when SSO federation, token exchange or workload identity is not already available.

## FDE takeaways

- Authentication answers "who is calling"; authorization answers "what may this agent do for this user, right now".
- Least privilege must hold at the data layer, not only at the prompt layer.
- See [Phase 12.2](../syllabus/Phase12.md#122-stage-2--authentication-rbac--credentials-week-41) for the enterprise credential patterns this note builds on.

## Related

- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)
- [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md)
- [AI Connectors and Copilot Extensions](AI%20Connectors%20and%20Copilot%20Extensions.md)
- [Agentic Red-Teaming](Agentic%20Red-Teaming.md)
- [Autonomy Levels](Autonomy%20Levels.md)
