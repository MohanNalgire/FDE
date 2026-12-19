---
epoch: 1797684945051
mode: agent
backendId: opencode
sessionId: "ses_d71a0eee3ffesCvK9dOXdwLdUz"
model: '{"baseModelId":"opencode/nemotron-3.5-super-vl-free","effort":"none"}'
tags:
  - copilot-conversation
lastReplyAt: 1797689741443
topic: "Phase 8.7 agent protocols index"
usage: '{"usedTokens":61028,"updatedAt":1797685386612}'
---

**user**: use the internet to write the index for following points properly 


- **8.7.1** JSON schema function calling
	- tools described as JSON schemas; the model picks a tool and arguments, which are validated before execution
- **8.7.2** safe read/write tool execution
	- permission boundaries and human approval for destructive writes
- **8.7.3** AI agent communication protocols types 
	- Model to tool interaction - 
	- Agent to Agnet interaction
	- Agent Network protocol
	- MCP (Model Context Protocol)
	- further reading: Jay Alammar & Maarten Grootendorst, *Hands-On Large Language Models* — https://rexresearch1.com/LargeLanguageModelsLibrary/HandsOn%20Large%20Language%20Models%20LanguageAlammar.pdf
	- clients vs. servers; stdio and streamable HTTP transports
	- primitives: tools, resources, prompts
	- protocol landscape: MCP is agent-to-tool; A2A and ACP are agent-to-agent; plain APIs are ordinary service calls
	- MCP as an AI-connector pattern: expose customer systems as reusable, permissioned connectors/tools (read for data, write for actions)
	- FastMCP (Python) for quickly standing up tool/action servers; low-level MCP SDK when fine-grained transport/session control is needed
	- **8.7.3.1** [MCP alternatives and the protocol landscape](../Phase8/MCP Alternatives and Protocol Landscape.md)
		- plain function calling, REST/URL-based tools and webhooks
		- [UTCP (Universal Tool Calling Protocol)](../Phase8/Universal Tool Calling Protocol.md)
		- [A2A (Agent2Agent Protocol)](../Phase8/Agent2Agent Protocol.md)
		- [ACP (Agent Communication Protocol)](../Phase8/Agent Communication Protocol.md)
		- Agentica: compiler-generated tool schemas for smaller models
	- **8.7.3.2** [MCP limitations and security](../Phase8/MCP Security and Limitations.md)
		- stdio-first production deployment and auth-spec complexity
		- server quality and benchmark variance
		- third-party server supply-chain risk
- **8.7.4** Tool design for agents
	- narrow, idempotent, well-described tools
	- structured errors the model can recover from
- **8.7.5** Directed cyclic graphs
	- nodes as steps, edges as control flow; cycles enable iteration and retry instead of a fixed linear chain
- **8.7.6** state machines
	- explicit state and transitions; deterministic control wrapped around non-deterministic LLM steps
- **8.7.7** conditional routing
	- branch on structured output or confidence to choose the next step dynamically
- **8.7.8** reflection loops
	- critique-and-revise cycles with bounded iterations to control cost and latency
- **8.7.9** human-in-the-loop interrupts
	- pause at approval gates, persist state, and resume with an auditable human decision
- **8.7.10** Durable execution
	- checkpoints and resume after failure
	- long-running jobs with approval gates
- **8.7.11** Memory
	- short-term conversation state vs. long-term episodic memory
	- memory as a retrieval problem
- **8.7.12** Complexity ladder
	- linear chain with tool calls → state machine → multi-agent
	- earn complexity from the problem, not from the framework
- **8.7.13** Agentic AI patterns
	- ReAct loop (reason → act → observe)
	- planning and task decomposition
	- subagents, handoffs and delegation
	- agent skills as reusable capabilities (Skills.md: scoped permissions, token-efficient context)
	- sandboxed code execution
	- computer use: vision-driven browser and desktop automation
	- supervised vs. autonomous operation modes
- **8.7.14** Agent guardrails
	- iteration and budget caps, timeouts, allowed-tool lists
- **8.7.15** Agent evaluation
	- trajectory-level evals: right steps, not just the right answer
- **8.7.16** FDE application
	- framework selection: LangChain/LangGraph for chains and durable stateful graphs, LlamaIndex for data-centric RAG, Pydantic AI for provider-agnostic typed agents, no framework for simple pipelines
	- choosing between function calling, MCP, UTCP and A2A/ACP: see [MCP alternatives and the protocol landscape](../Phase8/MCP Alternatives and Protocol Landscape.md)
	- consuming existing MCP servers (Slack, GitHub, Jira, databases) vs. building custom servers around proprietary customer APIs
	- the customer's audit and approval requirements often decide the architecture
	- design connectors with least-privilege scopes, auditable tool calls, and versioned schemas so they can be reused across agents and Copilot surfaces
	- enterprise connector targets: the same read/write tool pattern applies to workflow platforms (Appian-style), ERP suites, CRM/deal platforms (DealCloud, Backstop CRM-style), data warehouses (Snowflake) and Graph DBs — prefer existing client APIs and minimise custom build
<!-- copilot-message {"notes":["FDE/syllabus/Phase8.md"]} -->
[Timestamp: 2026/12/19 18:25:45]

**ai**: **Error:** Internal error: Free usage limit reached. Connect a provider or subscribe to OpenCode Go to keep going, or switch models.
more message: Internal error: Free usage limit reached. Connect a provider or subscribe to OpenCode Go to keep going, or switch models.
[Timestamp: 2026/12/19 18:25:45]

**user**: try now
<!-- copilot-message {"notes":["FDE/syllabus/Phase8.md"]} -->
[Timestamp: 2026/12/19 18:25:58]

**ai**: I read the current 8.7 section and checked the protocol docs on the web (MCP transports/primitives, A2A/ACP/ANP status). Now I'll rewrite the 8.7 index in place, fixing the typos and linking the companion notes.The large match failed on whitespace. I'll split it into smaller edits.Updated the **8.7** index in [[FDE/syllabus/Phase8|Phase 8]] and checked the protocol facts against the current docs (MCP architecture/transports, A2A/ACP/ANP comparisons). Changed:

- Fixed typos and titles: "Agent to Agnet" → agent-to-agent, "protocols types" → "protocol types", dropped stray trailing dashes.
- **8.7.3** now separates the layers properly: model-to-tool (function calling, MCP, UTCP, REST/URL, webhooks) vs. agent-to-agent (A2A, ACP, ANP), and names ANP as the Agent Network Protocol (open networks, HTTP + W3C DIDs).
- Corrected MCP facts: JSON-RPC 2.0, introduced by Anthropic (Nov 2024), now under the Agentic AI Foundation / Linux Foundation; stdio vs. Streamable HTTP (which replaced HTTP+SSE in the 2025-03-26 spec); server primitives (tools/resources/prompts) vs. client primitives (elicitation/sampling/roots).
- Annotated ACP as merged into A2A (August 2025) in 8.7.3.1, and added the ANP distinction to the protocol landscape line.
- Added a link to [[FDE/Phase8/Tool Calling and MCP|Tool Calling and MCP]] and [[FDE/Phase8/Agentic Workflows|Agentic Workflows]].
- Fleshed out 8.7.1–8.7.15 with short, practical sub-points (schema validation, least-privilege read/write split, audit trails, DAG vs. cyclic graph, state-machine guards, bounded reflection, durable replay, memory types, guardrails, trajectory scoring).

One thing worth noting: the companion note [[FDE/Phase8/Agent Communication Protocol|Agent Communication Protocol]] may still describe ACP as an active protocol; I only updated the syllabus index, so say the word if you want that note refreshed too.
<!-- copilot-message {"tools":["read (read): FDE/syllabus/Phase8.md","glob (search)","read (read): FDE/Phase8/Tool Calling and MCP.md","read (read): FDE/Phase8/MCP Alternatives and Protocol Landscape.md","read (read): FDE/Phase8/Phase 8 Topics.md","read (read): FDE/Phase8/Agentic Workflows.md","websearch (other)","edit (edit): FDE/syllabus/Phase8.md","grep (search): FDE/syllabus/Phase8.md"]} -->
[Timestamp: 2026/12/19 18:25:58]

**user**: i have deleted the 8.7 index use the url to create proper index and also refere same book name in book reference https://www.rivista.ai/wp-content/uploads/2025/12/1765468370834.pdf
<!-- copilot-message {"notes":["FDE/syllabus/Phase8.md"]} -->
[Timestamp: 2026/12/19 19:29:52]

**ai**: **Error:** Internal error: Internal service failure
more message: Internal error: Internal service failure
<!-- copilot-message {"tools":["grep (search): FDE/syllabus/Phase8.md","read (read): FDE/syllabus/Phase8.md","Invoke-WebRequest -Uri \"https://www.rivista.ai/wp-content/uploads/2025/12/1765468370834.pdf\" -OutFile \"$env:TEMP\\agents-guide.pdf\"; Get-Item \"$env:TEMP\\agents-guide.pdf\" | Select-Object FullName,Length (execute)","read (read)"]} -->
[Timestamp: 2026/12/19 19:29:52]

**user**: udpate the 8.7 properly as index
<!-- copilot-message {"notes":["FDE/syllabus/Phase8.md"]} -->
[Timestamp: 2026/12/19 19:39:15]

**ai**: **Error:** Internal error: Internal service failure
more message: Internal error: Internal service failure
[Timestamp: 2026/12/19 19:39:15]

**user**: try now
<!-- copilot-message {"notes":["FDE/syllabus/Phase8.md"]} -->
[Timestamp: 2026/12/19 19:39:52]

**ai**: **Error:** Internal error: the prompt is longer than the context length currently available to the model; shorten the prompt, adjust the context length in settings, or use a model with a longer context length
more message: Internal error: the prompt is longer than the context length currently available to the model; shorten the prompt, adjust the context length in settings, or use a model with a longer context length
[Timestamp: 2026/12/19 19:39:52]

**user**: try no
<!-- copilot-message {"notes":["FDE/syllabus/Phase8.md"]} -->
[Timestamp: 2026/12/19 19:45:23]

**ai**: **Error:** Internal error: Free usage limit reached. Connect a provider or subscribe to OpenCode Go to keep going, or switch models.
more message: Internal error: Free usage limit reached. Connect a provider or subscribe to OpenCode Go to keep going, or switch models.
[Timestamp: 2026/12/19 19:45:23]

**user**: fix the index of phase8 file 8.7
<!-- copilot-message {"notes":["FDE/syllabus/Phase8.md"]} -->
[Timestamp: 2026/12/19 19:45:40]

**ai**: **Error:** Internal error: Free usage limit reached. Connect a provider or subscribe to OpenCode Go to keep going, or switch models.
more message: Internal error: Free usage limit reached. Connect a provider or subscribe to OpenCode Go to keep going, or switch models.
[Timestamp: 2026/12/19 19:45:40]