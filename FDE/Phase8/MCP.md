# Model Context Protocol (MCP)

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), expanding Unit 2 (MCP Protocol).

MCP is an **open protocol for connecting LLM applications to external context and capabilities** through one standard interface. Introduced by Anthropic in November 2024 and inspired by the Language Server Protocol (LSP), it plays the same role for AI applications that LSP plays for IDEs: one integration contract instead of a bespoke adapter for every pair of host application and data/tool provider.

For an FDE / data scientist, MCP is the **connector layer** that turns customer systems — Snowflake, Postgres, dbt, feature stores, model registries, CRM/ERP APIs, ticketing — into discoverable, permissioned capabilities an agent can use.

## Scope of MCP (2.1.2–2.1.3)

Per the `2026-07-28` [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture), the MCP project encompasses four parts:

| Part | Role | Companion note |
| --- | --- | --- |
| **MCP Specification** | Implementation requirements for clients and servers | [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md) |
| **MCP SDKs** | Language implementations of the protocol | [MCP SDK and Development Toolkit](MCP%20SDK%20and%20Development%20Toolkit.md) |
| **MCP Development Tools** | Tools for developing servers/clients, incl. MCP Inspector | [MCP Inspector](MCP%20Inspector.md) |
| **MCP Reference Server Implementations** | Ready-made servers wrapping commodity systems | [MCP Reference Servers](MCP%20Reference%20Servers.md) |

> [!important] What MCP does not dictate
> MCP focuses **solely on the protocol for context exchange** — it does not specify how AI applications use LLMs or manage the provided context. Orchestration, approval UX, authorization policy and context engineering live in the [MCP Host](MCP%20Host.md).

## The N × M problem (2.1.1)

Without a standard, N AI hosts (IDE, chat UI, internal agent) each need M bespoke integrations to M customer systems: N × M connectors to build and maintain. With MCP, each host implements MCP **once** and each system exposes MCP **once**: N + M integrations.

> [!tip] The FDE value proposition
> One permissioned MCP server over a client's warehouse can serve Claude Desktop, Cursor, an internal LangGraph agent, and a Copilot extension. That reuse — not protocol novelty — is why MCP wins in multi-host enterprise estates.

## Mental model in one paragraph

A **host** (the LLM app) creates one **client** per **server**. Each client speaks JSON-RPC 2.0 to exactly one server over **stdio** (local subprocess) or **Streamable HTTP** (remote service). Servers advertise **tools** (callable functions), **resources** (addressable context/data), and **prompts** (reusable templated workflows). The host aggregates context, enforces consent and policy, and keeps the full conversation private from servers. Servers are thin adapters; orchestration stays in the host/agent.

## What MCP is — and is not

| MCP is | MCP is not |
| --- | --- |
| A wire protocol (JSON-RPC 2.0 + capability negotiation) | An agent framework or orchestration engine |
| A standard way to discover and invoke tools, resources, prompts | A replacement for REST/GraphQL/SQL — it wraps them |
| A trust boundary with explicit host consent | A security guarantee by itself (servers are untrusted code) |
| Agent-to-tool / agent-to-context integration | An agent-to-agent protocol (that is [A2A](Agent2Agent%20Protocol.md) / [ACP](Agent%20Communication%20Protocol.md)) |
| Complementary to RAG and function calling | Always required: see [MCP Alternatives and Protocol Landscape](MCP%20Alternatives%20and%20Protocol%20Landscape.md) |

## Roles at a glance

| Role | One-line definition | Dedicated note |
| --- | --- | --- |
| **Host** | LLM application that initiates connections, owns consent and the conversation | [MCP Host](MCP%20Host.md) |
| **Client** | Connector inside the host, 1:1 with one server, speaks the protocol | [MCP Client](MCP%20Client.md) |
| **Server** | Thin capability provider wrapping data or actions | [MCP Server](MCP%20Server.md) |

## Inner structure: who uses what

| Primitive | Primary user / consumer | How it is discovered and used | Note |
| --- | --- | --- | --- |
| **Tools** | **The LLM/model** chooses and calls them; the **server executes** them; the **host/user** approves them | `tools/list`, `tools/call`, JSON Schemas, annotations | [MCP Tools](MCP%20Tools.md) |
| **Resources** | **The user or host** selects them to attach as context; the **model consumes them as context** | `resources/list`, `resources/read`, URIs/templates | [MCP Resources](MCP%20Resources.md) |
| **Prompts** | **The user** (slash command / picker) or **host workflow** selects a reusable template | `prompts/list`, `prompts/get`, arguments | [MCP Prompts](MCP%20Prompts.md) |
| **Elicitation** *(client feature)* | **The server** asks for missing input; **user answers via host/client** | `InputRequiredResult` (MRTR) or legacy `elicitation/create` | [Elicitation & client primitives](MCP%20Elicitation%20and%20Client%20Primitives.md) |

> [!important] Common misconception
> - **Tools** are called by the *model* and executed by the server.
> - **Resources** are *read/attached* by the *host or user* as context — not functions the model calls directly.
> - **Prompts** are *chosen by the user* as reusable prompt templates — not executed by the model as code.

## Protocol evolution (know both eras)

| Revision | What changed | Why an FDE cares |
| --- | --- | --- |
| `2024-11-05` | Initial spec: hosts/clients/servers, tools/resources/prompts, stdio + HTTP+SSE, `initialize` handshake | Baseline for older tutorials and servers |
| `2025-03-26` | OAuth 2.1 authorization, Streamable HTTP replaces HTTP+SSE, tool annotations, JSON-RPC batching | Remote hosted MCP servers become viable |
| `2025-06-18` | Structured tool output, elicitation, OAuth improvements | Better typed results and user input |
| `2025-11-25` | JSON Schema 2020-12 default, icons, URL elicitation, experimental tasks, stricter Origin validation | Enterprise auth and long-running tool calls |
| `2026-07-28` | **Stateless protocol**: no `initialize` / `Mcp-Session-Id`, per-request `_meta` version + capabilities, `server/discover`, `subscriptions/listen`, MRTR replaces server-initiated requests, tasks/Skills/Apps as extensions; Roots, Sampling, Logging deprecated | Plain round-robin load balancing and horizontal scaling of MCP servers; legacy clients still supported |

> [!warning] Version drift in the ecosystem
> Many blog posts and client configs still describe the `initialize` handshake and `FastMCP` (v1 SDK). The current spec (`2026-07-28`) is stateless and the Python SDK is at v2 (`MCPServer`). Pin SDK and protocol versions in client configs and ADRs; see [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md) for the side-by-side lifecycle.

## Where MCP fits in an AI system

- **RAG vs. MCP:** RAG retrieves document knowledge for grounding and citations; MCP connects to authoritative live data and actions. They compose — an MCP tool can query the warehouse while RAG supplies policy docs (see [RAG Comparisons](RAG%20Comparisons.md)).
- **Function calling vs. MCP:** function calling is the model's tool-use contract; MCP is the reusable transport/discovery contract between host and server. A host can expose MCP server tools to the model as function-call schemas.
- **Deterministic workflow vs. MCP:** if the task is a fixed pipeline, call the API directly. Introduce MCP when multiple hosts/models must reuse the same tools, or when the customer already runs MCP servers.
- **Intent routing:** route questions to RAG, an MCP tool, or a deterministic workflow by intent and confidence (see [Intent Routing](Intent%20Routing.md)).

## FDE & data-science use cases

- **Read-only analytics:** expose curated warehouse views, schema catalog, and query execution with row-level security and cost/timeout caps (never give the model raw superuser credentials).
- **Metadata & lineage:** tools for table descriptions, dbt model lineage, data-quality test results, and freshness checks — high value, low blast radius.
- **ML workflows:** trigger a scored batch job, read model metrics/drift reports, or promote a model after approval; keep training and deployment behind RBAC and audit logs.
- **Enterprise actions:** create a CRM ticket, update an ERP order, or start an Appian process — write tools require least-privilege scopes, idempotency keys, and human approval.
- **Document & vector access:** expose authorized document search over pgvector/Qdrant with metadata filters so MCP and RAG share the same ACLs.

## Concept map

| Area | Note |
| --- | --- |
| MCP layers hub + JSON-RPC messages | [MCP Layers and JSON-RPC](MCP%20Layers%20and%20JSON-RPC.md) |
| Data layer (2.3.1.1) | [MCP Data Layer](MCP%20Data%20Layer.md) |
| Transport layer (2.3.1.2) | [MCP Transport Layer](MCP%20Transport%20Layer.md) |
| Statelessness, `server/discover`, `_meta` (2.4.1–2.4.2) | [MCP Statelessness and Discovery](MCP%20Statelessness%20and%20Discovery.md) |
| Notifications, `subscriptions/listen` (2.3.3) | [MCP Notifications and Subscriptions](MCP%20Notifications%20and%20Subscriptions.md) |
| End-to-end JSON-RPC example (2.4.5) | [MCP Data Layer Walkthrough](MCP%20Data%20Layer%20Walkthrough.md) |
| Transports, OAuth, deployment | [MCP Transports and Deployment](MCP%20Transports%20and%20Deployment.md) |
| SDK overview (2.5.1) | [MCP SDK and Development Toolkit](MCP%20SDK%20and%20Development%20Toolkit.md) |
| SDK v1 / v2 (2.5.2–2.5.3) | [MCP SDK v1](MCP%20SDK%20v1.md), [MCP SDK v2](MCP%20SDK%20v2.md) |
| Inspector & reference servers (2.5.4–2.5.5) | [MCP Inspector](MCP%20Inspector.md), [MCP Reference Servers](MCP%20Reference%20Servers.md) |
| Building, testing, releasing | [MCP Server Design and Release](MCP%20Server%20Design%20and%20Release.md) |
| Threat model and limitations | [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md) |
| Alternatives and landscape | [MCP Alternatives and Protocol Landscape](MCP%20Alternatives%20and%20Protocol%20Landscape.md) |
| Connector productization | [AI Connectors and Copilot Extensions](AI%20Connectors%20and%20Copilot%20Extensions.md) |

## Related

- [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)
- [Intent Routing](Intent%20Routing.md)
- [RAG Comparisons](RAG%20Comparisons.md)
- [Agent2Agent Protocol](Agent2Agent%20Protocol.md)
- [Phase 8.7 syllabus](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728)

## External references

- [MCP specification (latest)](https://modelcontextprotocol.io/specification/latest)
- [Architecture overview (2026-07-28 learn guide)](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
- [MCP architecture](https://modelcontextprotocol.io/specification/2026-07-28/architecture)
- [2026-07-28 changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
