# Agent Loop Budgets

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.15](Phase8c%20%28Hands%20On%20Practical%29.md#815-stage-15--production-rag-systems-engineering-capstone), Unit 7 (7.2.4 agent loop budgets).

An unbounded agent loop is a reliability, cost and security defect. Every production agent runs inside explicit ceilings that force termination even when the model keeps wanting another step.

## 1. Budget dimensions

| Budget | Examples | Stop behaviour |
| --- | --- | --- |
| Max steps / iterations | e.g. 10 loop iterations; 5 handoffs across agents | Abort with partial result + escalation |
| Wall-clock timeout | e.g. 60s per step, 5 min per task | Cancel in-flight tool calls; mark timed out |
| Token / cost ceiling | e.g. max input+output tokens or USD per task | Abort or downgrade model tier |
| Tool-call limits | Max calls per tool, per type, per task | Deny further calls; require approval |
| Retry / backoff caps | Max 2 retries on transient tool errors | Fail the step; trigger fallback path |
| Context / compaction threshold | Trigger summary when context passes a set fraction of window | Compact or trim before next step |
| Concurrency / rate limits | Max parallel agents or calls per tenant | Queue or reject with backpressure |

## 2. Enforcement points

- **Agent harness:** primary loop counter, stop conditions, checkpoint/resume for long-running tasks; see [Phase 8.11](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32).
- **MCP server / tools:** per-tool timeouts, rate limits, idempotency keys, payload caps.
- **Workflow control plane:** workflow-level timeouts, retries, HITL gates; see [Agentic Orchestration](Agentic%20Orchestration.md).
- **AI gateway / FinOps:** tenant quotas, model routing and cancellation; see [Phase 15](../syllabus/Phase15.md).

Enforce at more than one layer: prompt-level "please stop" is not a control.

## 3. Cost controls inside the loop

- **Tool-call caching:** cache deterministic read-only tool results within a run and across identical queries (with TTL).
- **Mid-loop model cascading:** cheap model for routine steps, escalate on low confidence or failed verification; see [Reasoning Models and Test-Time Compute](Reasoning%20Models%20and%20Test-Time%20Compute.md) and [Phase 15](../syllabus/Phase15.md).
- **Semantic / prompt caching** for repeated context; trim retrieved chunks and tool schemas to what the step needs.
- **Budget-aware planning:** expose remaining budget to the planner so it chooses fewer steps as the task nears its cap.

## 4. Observability and incident response

- Emit structured telemetry: steps used, tokens, cost, tool calls, abort reason, compaction events.
- Track [loop-abort rate and cost per resolution](Agent%20SLOs%20and%20Error%20Budgets.md) as first-class SLOs.
- Include cap-hit cases in [agentic evals](Agentic%20Evaluation%20Benchmarks.md) and [red-teaming](Agentic%20Red-Teaming.md) — an attacker can deliberately induce loops.
- Tune caps from measured p95 successful runs, not guesses; too tight blocks real work, too loose burns budget.

## FDE takeaways

- Set budgets before the first production run and record them in the ADR and runbook.
- On abort, return a clear partial result plus the reason so the user can decide to retry, narrow scope or approve continuation.
- Budgets are a safety control as much as a FinOps control: they bound blast radius during prompt injection or tool failure.

## Related

- [Agentic Workflows](Agentic%20Workflows.md)
- [Agent SLOs and Error Budgets](Agent%20SLOs%20and%20Error%20Budgets.md)
- [Agentic Red-Teaming](Agentic%20Red-Teaming.md)
- [Reasoning Models and Test-Time Compute](Reasoning%20Models%20and%20Test-Time%20Compute.md)
