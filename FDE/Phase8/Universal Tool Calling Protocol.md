# Universal Tool Calling Protocol

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), subtopic of 8.7.3.1.

The Universal Tool Calling Protocol (UTCP) is an open protocol for letting an agent call a tool **directly**, without an intermediate MCP server or proxy.

## How it differs from MCP

| | MCP | UTCP |
|---|---|---|
| Call path | Agent → MCP server → tool (two hops) | Agent → tool (single hop) |
| Abstraction | Server exposes tools, resources and prompts | Tool endpoint is called directly |
| Discovery | MCP server capabilities | Tool definitions provided to the agent |
| Auth | Handled around the MCP server | Reuses the tool's existing authentication |
| Transports | stdio, streamable HTTP | HTTP/HTTPS, gRPC, WebSocket and others |

## Reported benefits and trade-offs

- **Claimed benefit:** roughly 50% lower latency because there is no wrapper server or protocol translation layer (vendor claim reported in the 2025 landscape analysis).
- Keeps existing authentication mechanisms instead of adding a new identity layer.
- Supports multiple transport styles, so existing services can be exposed without rewriting them as MCP servers.
- **Trade-offs:** a smaller ecosystem, less standardisation around discovery and permissions, and per-tool auth management. MCP's common interface is more valuable when many tools must be reused across hosts.

## When to use

- You control both the agent and the tool, and the extra MCP hop dominates latency.
- The tool already has a clear HTTP/gRPC/WebSocket contract and auth.
- You do not need MCP's cross-host reuse or its growing server ecosystem.

## Related

- [MCP Alternatives and Protocol Landscape](MCP%20Alternatives%20and%20Protocol%20Landscape.md)
- [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)
- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)
