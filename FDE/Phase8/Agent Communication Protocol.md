# Agent Communication Protocol

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.7 Stage 7 · Tool Calling, MCP & Agent Workflows (Weeks 27–28)|Phase 8.7]], subtopic of 8.7.3.1.

The Agent Communication Protocol (ACP) is IBM's open protocol for communication between agents. It is an **agent-to-agent** protocol, like [[FDE/Phase8/Agent2Agent Protocol|A2A]], not a tool-calling protocol like [[FDE/Phase8/Tool Calling and MCP|MCP]].

## Design characteristics

- **RESTful architecture over HTTP** – familiar request/response semantics and ordinary web tooling.
- **Synchronous and asynchronous interaction** – supports short calls and longer-running agent work.
- **Local-first** – can run without cloud dependencies, which suits edge computing and offline environments.
- **Multimodal messaging** – multi-part MIME messages can carry text, structured data and other content.
- **Transport flexibility** – the analysis lists gRPC, ZeroMQ and custom runtime buses in addition to HTTP.

## Where it fits

- Useful when agents must exchange rich messages locally or at the edge.
- Complements tool protocols: ACP moves work between agents; MCP or function calling gives those agents tools.
- The agent-to-agent space is fragmented (A2A, ACP, ANP and older standards such as FIPA-ACL and KQML); check which protocols a customer's platform actually supports before committing.

## Trade-offs

- Separate ecosystem from A2A; interoperability between the two is not automatic.
- RESTful messaging is easy to operate but less standardised for agent-specific semantics than a dedicated agent protocol.
- Like any multi-agent protocol, it needs trust boundaries, authentication and audit logging.

## Related

- [[FDE/Phase8/MCP Alternatives and Protocol Landscape|MCP Alternatives and Protocol Landscape]]
- [[FDE/Phase8/Agent2Agent Protocol|Agent2Agent Protocol]]
- [[FDE/Phase8/Agentic AI|Agentic AI]]
- [[FDE/Phase8/Tool Calling and MCP|Tool Calling and MCP]]
