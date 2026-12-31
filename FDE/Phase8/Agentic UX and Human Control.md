# Agentic UX and Human Control

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.10](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31), Unit 5 (5.1 agentic UX and human control).

Approval prompts are a control surface, not a formality. If the UI hides what the agent is about to do or asks for approval on every trivial step, users rubber-stamp or disable the gate — and the safety control disappears.

## 1. Control-surface checklist

- **Interrupt / cancel:** stop the run mid-loop, including in-flight tool calls and child agents.
- **Undo / rollback:** compensate or revert side-effecting actions, with an explicit recovery runbook.
- **Action preview:** show tool name, typed arguments, affected records and blast radius *before* execution.
- **Confidence and provenance:** surface sources, uncertainty and which rule/model version produced the recommendation.
- **"What the agent did":** concise post-run summary of steps, tools, approvals and outcomes.
- **Escalation path:** clear handoff to a human owner when confidence is low or a gate blocks progress.
- **Audit export:** user, agent identity, arguments, approver, result and correlation ID.

## 2. Designing approval gates

- **Risk-tiered:** read-only actions run without prompts; destructive, external, financial or regulated actions require approval.
- **Explain the consequence**, not just the JSON: "will email 42 customers" beats `POST /bulk-send`.
- **Default deny** on out-of-scope or malformed tool calls; allowlist exact argument shapes.
- **Avoid approval fatigue:** batch or pre-authorize low-risk repetitive actions within a bounded scope and [level of autonomy](Autonomy%20Levels.md).
- **Record the approver** and their decision time; approval must be attributable.

## 3. Measuring UX health

| Signal | What it tells you |
| --- | --- |
| Approval/override rate | Too high → poor autonomy calibration or noisy gates; too low → possible rubber-stamping |
| Approval latency | Users cannot understand what they are approving |
| Cancel/abort rate | Agent direction is unclear or users distrust it |
| Undo/rollback rate | Verification or action preview is insufficient |

Feed these into [Agent SLOs and Error Budgets](Agent%20SLOs%20and%20Error%20Budgets.md) and the [trajectory safety evals](Agentic%20Evaluation%20Benchmarks.md).

## FDE takeaways

- Design the approval UX with the customer's actual operators and include failure/abort flows in UAT.
- A rollback path is part of the feature, not an operational afterthought.
- Human oversight only works when the human has enough context and time to make a real decision.

## Related

- [Autonomy Levels](Autonomy%20Levels.md)
- [Agent SLOs and Error Budgets](Agent%20SLOs%20and%20Error%20Budgets.md)
- [Agentic Design Patterns](Agentic%20Design%20Patterns.md)
- [Agent Loop Budgets](Agent%20Loop%20Budgets.md)
