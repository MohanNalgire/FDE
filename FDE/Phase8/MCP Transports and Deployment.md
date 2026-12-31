# MCP Transports and Deployment

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.3.1 transport layer, 2.6.1 local vs. remote, auth and deployment).

MCP separates **what** is said ([JSON-RPC 2.0](MCP%20Layers%20and%20JSON-RPC.md)) from **how** it travels. Choosing and operating the transport is an architecture decision: local subprocess vs. network service, credential model, scaling topology, and blast radius.

## 2.3.1 / 2.6.1 The transport layer and transport options

Per the `2026-07-28` [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture), the transport layer manages communication channels and authentication, handling connection establishment and message framing while keeping the JSON-RPC 2.0 format identical across transports. **Stdio** gives direct local process communication with no network overhead (typically one client per local server); **Streamable HTTP** uses HTTP POST for client→server messages with optional Server-Sent Events for streaming and typically serves many remote clients, supporting bearer tokens, API keys and custom headers — **OAuth is recommended** for obtaining tokens.

| Transport | Status (`2026-07-28`) | Shape | When to use |
| --- | --- | --- | --- |
| **stdio** | Active | Host spawns server process; newline-delimited JSON-RPC on stdin/stdout; **stderr for all logs** | Local desktop tools, files/git, client-side POC, air-gapped single-user setups |
| **Streamable HTTP** | Active | Single MCP endpoint (e.g. `/mcp`) over POST; server replies with JSON or an SSE response stream | Shared enterprise connectors, remote SaaS, multi-user production |
| **HTTP+SSE** | **Deprecated** (since `2025-03-26`) | Separate POST + GET SSE channels | Legacy clients only; migrate to Streamable HTTP |
| **WebSocket** | Removed from SDK / never in spec | — | Do not use |

> [!warning] stdio stdout rule
> On stdio, **stdout is the protocol channel**. A single `print()` / `console.log()` corrupts the JSON-RPC stream. Log to stderr (or a file) in both Python and TypeScript (`console.error`).

## Streamable HTTP details

- Client sends POST requests with `Mcp-Method` and (for tool calls) `Mcp-Name` headers so gateways can route and rate-limit without parsing bodies; tool schema properties annotated `x-mcp-header` are mirrored into `Mcp-Param-*` headers.
- Server responds with `application/json` or `text/event-stream`; request-scoped notifications (`notifications/progress`, `notifications/message`) flow on that request's stream.
- `2026-07-28`: no `Mcp-Session-Id`, no SSE resumability (`Last-Event-ID`); client disconnect cancels the request; `subscriptions/listen` provides the single long-lived notification stream; HTTP `400` for missing `_meta` / missing capability, `404` for unimplemented method, `403` for invalid `Origin`.

## Authorization & identity

**On HTTP**, implementations SHOULD follow MCP's OAuth framework; **on stdio**, SHOULD NOT — retrieve credentials from the environment or OS identity instead.

- **OAuth 2.1 + PKCE** for user-delegated access; bearer tokens scoped to the minimum data/actions.
- **RFC 8414** Authorization Server Metadata discovery; **RFC 9728** Protected Resource Metadata (`WWW-Authenticate` / `.well-known/oauth-protected-resource`).
- **RFC 9207** `iss` validation: clients MUST validate the issuer returned with an authorization code before redeeming it, and must not reuse credentials across different authorization servers.
- **Client registration:** Client ID Metadata Documents are the recommended mechanism; OAuth Dynamic Client Registration (RFC 7591) is deprecated on `2026-07-28` but retained for backwards compatibility.
- **Incremental scope consent / step-up authorization:** request union of prior + newly challenged scopes when a sensitive tool needs elevation.
- **Enterprise identity:** map the signed-in user to a downstream token via Entra ID / Okta / IAM Identity Center + workload identity and a vault; never pass the caller's raw token blindly to a third-party API (confused deputy).

## Network defenses

- **DNS rebinding / Host & Origin validation:** Streamable HTTP servers MUST validate `Host` and `Origin` and return `403 Forbidden` on invalid Origin.
- **TLS everywhere** for remote endpoints; private endpoints / VPC peering / PrivateLink for client on-prem systems.
- **Allowlists:** permitted hostnames, tool names, resource URI roots and outbound egress (block loopback/link-local/private SSRF targets unless explicitly approved).
- **Secrets:** vault-backed short-lived tokens, rotation, no keys in client config files, prompts or logs. MCP Inspector stores secrets in the OS keychain when available, otherwise plaintext `~/.mcp-inspector/secrets.json` unless encrypted — never use it with production credentials on an unsecured host.

## Scaling topology

| Era | Scaling requirement |
| --- | --- |
| `2026-07-28` stateless | Plain round-robin load balancer works; any replica can serve any request. For MRTR, share `RequestStateSecurity` keys across replicas and use a shared `SubscriptionBus` for notifications. |
| `2025-11-25` legacy sessions | `Mcp-Session-Id` binds requests to a worker → sticky sessions / session store required; `stateless_http=True` on 2025-era servers relaxes this for some clients. |
| Multi-replica notifications | Publish through shared bus so a `subscriptions/listen` stream receives events emitted by any replica. |

## Deployment patterns for client engagements

1. **Desktop POC (stdio):** host spawns a local server reading a client CSV/SQLite extract. Fastest demo; no enterprise auth yet. Sandbox the process (container/restricted user, limited FS/network egress).
2. **Remote shared connector (Streamable HTTP):** containerised server in the client's VPC behind an API gateway, OAuth via their IdP, read-only warehouse role, OTel traces and audit log.
3. **MCP gateway / federation:** one gateway presenting a unified tool catalog over many downstream MCP servers and APIs, with central auth, rate limits, version pinning and audit. Best when a client already has many teams' servers.
4. **Air-gapped / regulated estate:** no external OAuth; mutual TLS + internal IdP, vault secrets, on-prem vector/warehouse data, full audit trail and domain-SME sign-off (ties to [Phase 20](../syllabus/Phase20.md) and [Phase 12](../syllabus/Phase12.md)).

## FDE decision checklist

- [ ] One host or many? Many → prefer remote Streamable HTTP over stdio.
- [ ] Who owns credentials? Client IdP → OAuth 2.1; local user → env/OS keychain.
- [ ] What is the data residency / egress boundary? Place the server next to the data, not next to the model.
- [ ] What legacy clients must be supported? Keep dual-era compatibility until they upgrade.
- [ ] Are timeouts, rate limits, `Host`/`Origin` checks, TLS and OTel configured?
- [ ] Document transport, auth model, scopes and rollback plan in the ADR and runbook.

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP Server](MCP%20Server.md)
- [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md)
- [MCP Transport Layer (2.3.1.2)](MCP%20Transport%20Layer.md)
- [MCP Data Layer (2.3.1.1)](MCP%20Data%20Layer.md)
- [MCP Notifications and Subscriptions](MCP%20Notifications%20and%20Subscriptions.md)
- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)
- [AI Connectors and Copilot Extensions](AI%20Connectors%20and%20Copilot%20Extensions.md)
