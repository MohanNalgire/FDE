# Multi-Agent Failure Modes

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.10](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31), Unit 3 (3.5.3 multi-agent failure modes).

Multi-agent systems add coordination overhead, cost and new failure classes that do not exist in a single-agent loop. Knowing these failure modes is how an FDE justifies starting single-agent and sets containment controls before adding a second agent.

## 1. Failure-mode catalogue

| Failure mode | Symptom | Detection signal | Containment |
| --- | --- | --- | --- |
| Role drift | Specialist starts doing another agent's job or answering directly | Tool-call distribution crosses role boundaries | Narrow role prompts + tool allowlist per agent |
| Duplicated work | Two agents fetch, compute or write the same thing | Repeated identical tool calls in trace | Shared state/checkpoints, task ownership, dedupe keys |
| Handoff / context loss | Critical fact or user constraint disappears between agents | Grader fails despite good individual agent traces | Typed handoff schema, required fields, summary verification |
| Looping / deadlock | Agents ping-pong or wait on each other | Handoff count / step count hits cap | Step cap, supervisor veto, deterministic timeout |
| Cascading tool errors | One bad write corrupts downstream agents' inputs | Error rate spikes after first failed tool call | Idempotent operations, transactional boundaries, rollback |
| Emergent behaviour | System-level outcome no agent intended | Unexpected state changes in eval sandbox | Trajectory evals, least privilege, HITL on writes |
| Shared-state conflict | Concurrent agents overwrite memory or records | Version/ETag conflicts, lost updates | Optimistic locking, single-writer rule per resource |
| Cost / latency blowup | Many small model calls multiply spend and delay | Cost per resolution, steps per resolution | [Agent loop budgets](Agent%20Loop%20Budgets.md), model cascading |

## 2. Justifying a second agent

Add an agent only when **all** of the following hold:

- Roles have genuinely disjoint tools, data domains or trust boundaries.
- A single agent has hit a measured context, capability or quality ceiling.
- Coordination cost and failure modes are acceptable in the [SLO](Agent%20SLOs%20and%20Error%20Budgets.md).
- You have trajectory tracing and a multi-agent task eval before the change.

## 3. Containment defaults

- Single-writer per resource; explicit owner for each task and handoff.
- Supervisor or deterministic orchestrator holds the stop/abort authority.
- Every agent gets its own least-privilege credential and tool allowlist.
- Cap total steps, handoffs, tokens and wall-clock time across the whole system, not just per agent.
- Log a correlation ID across all agents so one trace reconstructs the full workflow.

## FDE takeaways

- Most customer "we need a multi-agent system" requests are really a single agent plus two or three deterministic tools.
- Instrument and evaluate the single-agent baseline first; use the measured ceiling as the ADR evidence.
- If you do add agents, prefer a stable supervisor–worker topology over a free-form swarm; see [Agentic Design Patterns](Agentic%20Design%20Patterns.md).

## Related

- [AI Agents](AI%20Agents.md)
- [Agent Orchestration](Agent%20Orchestration.md)
- [Agentic Orchestration](Agentic%20Orchestration.md)
- [Agentic Design Patterns](Agentic%20Design%20Patterns.md)
- [Agent SLOs and Error Budgets](Agent%20SLOs%20and%20Error%20Budgets.md)
