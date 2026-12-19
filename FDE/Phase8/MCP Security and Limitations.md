# MCP Security and Limitations

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.7 Stage 7 · Tool Calling, MCP & Agent Workflows (Weeks 27–28)|Phase 8.7]], expanding 8.7.3.2.

MCP is a powerful connector standard, but a production MCP deployment is a supply-chain and security decision, not just an integration choice. This note separates the reported 2025 findings from the mitigations an FDE should apply.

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

- [[FDE/Phase8/MCP Alternatives and Protocol Landscape|MCP Alternatives and Protocol Landscape]]
- [[FDE/Phase8/Tool Calling and MCP|Tool Calling and MCP]]
- [[FDE/Phase8/Tool Calling and MCP|Tool calling]] – safe read/write execution
- [[FDE/Phase8/RAG Guardrails|RAG Guardrails]] – injection through retrieved content
- [[FDE/Phase8/AI Connectors and Copilot Extensions|AI Connectors and Copilot Extensions]]
