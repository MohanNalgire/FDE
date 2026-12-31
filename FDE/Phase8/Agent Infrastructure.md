# Agent Infrastructure

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.11 · Unit 4 (Agent Infrastructure)](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32). Followed by [Agent Observability](Agent%20Observability.md) and [Agent Deployment](Agent%20Deployment.md).

An agent demo runs on a laptop; a production agent needs governed access to live systems, an isolated runtime, and durable state. Anthropic's forward-deployed engineers report that enterprise agent projects are usually delayed by this infrastructure — data access, API capacity, gateway approvals and sandbox review — not by the agent loop itself.

Study in this order: **backend access & gateway → sandboxed runtime → queue & checkpoints → platform choice & fleet governance**.

## 1. Backend access, capacity & tool/MCP gateway

- **Backend access and API capacity:** every system the agent must read or write needs an API, plus a tested rate limit for concurrent agent tool calls (human-oriented systems often throttle bursts). Load-test against a replica before the first production run.
- **One governed route:** put an [MCP gateway](MCP%20Security%20and%20Limitations.md) in front of enterprise systems so there is a single authenticated endpoint for identity checks, per-tool authorization, audit logging and environment routing (frozen eval snapshot vs. live production).
- **Credentials outside the agent:** verified identity (SSO/OAuth/API token) decides *whose* permissions apply; secrets stay in a secrets manager and are attached by the gateway at call time, never in prompts, code or config. See [Agent Identity and Delegated Authorization](Agent%20Identity%20and%20Delegated%20Authorization.md).
- **Action authorization in code:** enforce scopes, spend thresholds and approval rules at the gateway/policy layer (e.g. Cedar policies), not with a sentence in the system prompt.

| Without it | Symptom |
| --- | --- |
| No API access / capacity | Tool timeouts, 429s under concurrent runs |
| No gateway | Separate credentials and reviews per system; no single audit trail |
| Credentials in agent context | Prompt injection can exfiltrate keys |

## 2. Sandboxed agent runtime & execution isolation

- **Package the harness:** pin the harness, prompt, model, tool schemas and dependencies in a container or managed runtime so eval and production execute the same code.
- **Isolation boundary:** containers or microVMs with capped CPU/memory/time, restricted egress through an approved proxy, and no ambient production credentials. Code-writing agents additionally need worktree/container isolation; see [Computer Use and Coding Agents](Computer%20Use%20and%20Coding%20Agents.md).
- **Enforceable limits:** per-run token/time/tool-call budgets, call-depth caps and HITL approval gates on irreversible actions; see [Agent Loop Budgets](Agent%20Loop%20Budgets.md) and [Agentic UX and Human Control](Agentic%20UX%20and%20Human%20Control.md).
- **Idempotent side effects:** key every externally visible action so a retry after a crash resumes from the last checkpoint instead of duplicating emails, orders or writes.

## 3. Queues, durable checkpoints & state/memory

Production agents are **long-running, stateful, multi-user and concurrent**. Separate *receiving a message* from *doing the work*:

1. **API server + adapters:** one entry point for chat UI, Slack, webhooks, alerts and schedules; keep the agent agnostic of the source.
2. **Job queue + background workers:** Redis/SQS-style queue; add workers for throughput; tag live user runs ahead of background work.
3. **Durable checkpoints:** save progress to a database after each externally visible step so a restart or deploy does not lose the task; pausing for approval releases the worker and re-queues on approval.
4. **Concurrency rules:** one active run per conversation (prevent history overwrite); explicit policy for follow-up messages (queue, restart or reject); clean cancellation of in-flight tool calls.
5. **Memory layers:** short-term conversation history in the checkpoint store; long-term memory separated into shared agent knowledge and per-user preferences, with retention/pruning ("dreaming") and privacy controls. See [Agentic AI Concepts](Agentic%20AI%20Concepts.md).

| Need | Minimum persistence boundary |
| --- | --- |
| Request-only answer | Request log + trace |
| Conversation continuity | Thread / conversation store |
| Human approval wait | Checkpoint + approval record |
| Tool side effect | Idempotency key + side-effect record |
| Long-running workflow | Workflow state + step checkpoints |
| Learned knowledge | Governed memory store with retention/deletion |

## 4. Scaling, platform choice & fleet governance

- **Managed agent platform vs self-hosted orchestration:** managed runtimes (e.g. Bedrock AgentCore, LangSmith Agent Server, Claude Managed Agents) supply queues, checkpoints, sandboxes and scaling; self-hosted [LangGraph / CrewAI / AutoGen / Strands](Agent%20Orchestration.md) gives control over network policy, data residency and custom state machines. Choose on compliance, ops ownership and existing platform — not novelty.
- **Registry and discovery:** catalog agents, tools and MCP servers with owner, risk level, dependencies and review cadence so teams reuse capabilities instead of duplicating them.
- **Fleet-wide policy:** enforce per-session token budgets, tool-level access control and kill switches centrally at the gateway/policy layer; see [Agent SLOs and Error Budgets](Agent%20SLOs%20and%20Error%20Budgets.md).

## FDE takeaways

- Request backend API access, capacity limits, a gateway, a runtime, transcript storage and security requirements in **week one** — these dependencies often take months.
- The eval environment and production should share the same gateway and runtime; switching from eval to production should not require rewriting the agent.
- If any step has a side effect, design checkpoints and idempotency before scaling workers.

## Related

- [Agent Observability](Agent%20Observability.md)
- [Agent Deployment](Agent%20Deployment.md)
- [Agent Skills and Capability Packaging](Agent%20Skills%20and%20Capability%20Packaging.md)
- [Agent Identity and Delegated Authorization](Agent%20Identity%20and%20Delegated%20Authorization.md)
- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)
- [Agent Loop Budgets](Agent%20Loop%20Budgets.md)
- [Phase 8.11 syllabus](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32)

## References

- Alexander Bricken, [Don't let infrastructure slow down your agent build](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build) (Anthropic / Claude Resources, Dec 14, 2026) — production-ready stack: backend access and capacity, test case schema, MCP gateway, agent runtime, observability platform, evaluation harness, release CI/CD.
- Ishaan Lal, [Everything you need to take an agent to production](https://www.langchain.com/blog/everything-you-need-to-take-an-agent-to-production) (LangChain, Dec 23, 2026) — API adapters, background queues and workers, checkpoints, concurrency rules, memory, tool gateway, sandboxes.
- Sandeep Kulkarni & Chandana Keswarkar, [Building a Production AI Agent on AWS: A Six-Pillar Walkthrough](https://aws.amazon.com/blogs/industries/building-a-production-ai-agent-on-aws-a-six-pillar-walkthrough/) (AWS for Industries, Sep 2, 2026) — Build/Test/Run/Secure/Observe/Govern, Cedar action authorization, registry and fleet policy.
- [Deployment Walkthrough | Agentic Systems Patterns](https://gturitto.github.io/Agentic-Systems-Patterns/book/production-runtime/deployment-walkthrough/) — persistence boundaries, config/secret groups, and rollout evidence.
