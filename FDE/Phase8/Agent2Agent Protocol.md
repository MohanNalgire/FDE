# Agent2Agent Protocol

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.7 Stage 7 · Tool Calling, MCP & Agent Workflows (Weeks 27–28)|Phase 8.7]], subtopic of 8.7.3.1.

The Agent2Agent (A2A) protocol is an open standard for communication and interoperability between **independent agentic applications**. Google announced it in April 2025 with a large partner ecosystem, and Microsoft added support in Azure AI Foundry.

## What it solves

- Agents built on different frameworks and vendors need to delegate tasks, exchange context and report results without sharing internals.
- A2A treats each agent as an opaque service with declared capabilities rather than exposing its implementation.
- It is **complementary to MCP**: MCP connects an agent to tools and context, A2A connects an agent to another agent.

## How it works

- **Agent Cards** – machine-readable descriptions of an agent's identity, skills, endpoints and auth requirements, used for capability discovery.
- **JSON-RPC 2.0 over HTTPS** – the transport and message envelope.
- **Task-oriented interaction** – a client sends a task, the remote agent processes it, and the task moves through states with streaming updates and artifacts.
- Supports long-running work and human-in-the-loop interaction, not just request/response.

## Trade-offs

- Adds coordination overhead: routing, trust between agents, and duplicated guardrails.
- Does not replace tool integration – an agent still needs MCP, function calling or an API to act on the world.
- Multi-agent architectures are harder to debug and evaluate than a single agent; earn the complexity.

## When to use

- You must integrate agents across organisational or vendor boundaries.
- Different teams own different agents and need a stable interoperability contract.
- You need agent-to-agent delegation rather than agent-to-tool calls.

## Related

- [[FDE/Phase8/MCP Alternatives and Protocol Landscape|MCP Alternatives and Protocol Landscape]]
- [[FDE/Phase8/Agent Communication Protocol|Agent Communication Protocol]]
- [[FDE/Phase8/Agentic AI|Agentic AI]]
- [[FDE/Phase8/Agentic Workflows|Agentic Workflows]]
- [[FDE/Phase8/Tool Calling and MCP|Tool Calling and MCP]]
