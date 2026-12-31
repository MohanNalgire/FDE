# MCP Security and Limitations

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.7 MCP security and limitations).

MCP is a powerful connector standard, but a production MCP deployment is a supply-chain and security decision, not just an integration choice. This note separates the reported 2025 findings from the mitigations an FDE should apply.

## 2.7.1–2.7.4 Threat model at a glance

| Syllabus item | Attack surface | Primary mitigation |
| --- | --- | --- |
| **2.7.1 Prompt injection** | Tool descriptions, [resources](MCP%20Resources.md), tool results and retrieved docs enter the model as untrusted text | Treat all server-supplied content as data, never policy; validate outputs and add injection cases to your golden-set evals |
| **2.7.2 Tool poisoning** | Misleading descriptions, rug-pull catalog updates via `toolsListChanged`, or shadowing of trusted tool names across servers | Vet and pin servers, diff `tools/list` in CI with [MCP Inspector](MCP%20Inspector.md), allowlist server/tool names, require approval for writes |
| **2.7.3 Confused deputy** | Host or server uses a broad credential to act beyond the signed-in user's intent; **user consent via elicitation is not authorization** | Per-user identity propagation, RBAC/RLS in the data layer, least-privilege downstream scopes — see [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md) |
| **2.7.4 Token handling** | Long-lived admin keys in client config files, plaintext secret caches, over-broad OAuth scopes | Scoped OAuth 2.1 + PKCE, vault-backed short-lived tokens with rotation, no admin keys in config/prompts/logs; avoid production credentials in Inspector |

## Reported limitations (2025)

### Complexity and developer experience

- Basic servers often require hundreds of lines; error messages are reported as cryptic and testing support is thin.
- Documentation has historically centred on desktop hosts (Claude Desktop) rather than deployed services.
- The client side is often harder than expected, not the server.

### Authentication and identity

- The authorisation spec requires each server to behave like a full identity provider instead of validating tokens an enterprise already issues.
- Servers become stateful and must hold secure tokens, which expands the attack surface.
- Enterprise identity teams will ask how MCP servers fit SSO, scoped tokens, rotation and workload identity.

### Transport and production deployment

- The ecosystem was stdio-first; many examples and servers assumed a local desktop process.
- Deployed APIs need HTTP transports, authentication, observability and timeout/retry behaviour.
- Streamable HTTP is now part of MCP, but server and host support still varies.

### Security findings

- Equixly's 2025 research on tested MCP implementations reported:
  - **43%** vulnerable to command injection
  - **30%** vulnerable to server-side request forgery (SSRF)
  - **22%** exposed arbitrary file access
- These are findings on a sample of implementations, not a claim that every MCP server is vulnerable.
- Tool output is also untrusted input: retrieved documents and tool results can carry prompt injection into the agent loop.

### Performance and quality variance

- MCPBench reported large differences between servers – for example, web-search accuracy ranging from roughly 10% (DuckDuckGo) to 64% (Bing), with traditional function calling around 55%.
- Time per valid sample ranged from roughly 14 seconds (Brave) to 231 seconds (Exa).
- PostgreSQL MCP servers showed gains through declarative interfaces, so the result is implementation-dependent, not uniformly negative.
- The extra client → server → tool hop is a real architectural cost; it pays off when standardisation, reuse and concurrency matter.

## Mitigations and FDE checklist

- **Vet and pin** third-party servers; prefer vendor-maintained or internally reviewed implementations, and record versions.
- **Least privilege** – scope credentials to the minimum data and actions; separate read tools from write tools.
- **Secrets** – vault-backed storage, short-lived tokens, rotation, no keys in config or prompts.
- **Sandbox** – isolate stdio servers in containers or restricted processes; limit filesystem, network egress and command execution.
- **Human approval** for destructive writes; read-only by default.
- **Audit** every tool call (who, what, arguments, result, approval) and keep traces for incident review.
- **Validate outputs** and treat tool results as untrusted content when building prompts; guard against injection.
- **Limits** – timeouts, rate limits, iteration and budget caps, allowed-tool lists.
- **Benchmark your own tools** on a golden set instead of trusting ecosystem-wide claims.
- **Document** the chosen transport, auth model, scopes and rollback plan in the runbook.

## Related

- [MCP Alternatives and Protocol Landscape](MCP%20Alternatives%20and%20Protocol%20Landscape.md)
- [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)
- [Tool calling](Tool%20Calling%20and%20MCP.md) – safe read/write execution
- [RAG Guardrails](RAG%20Guardrails.md) – injection through retrieved content
- [AI Connectors and Copilot Extensions](AI%20Connectors%20and%20Copilot%20Extensions.md)
