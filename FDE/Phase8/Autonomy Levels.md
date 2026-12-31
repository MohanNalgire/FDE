# Autonomy Levels

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.10](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31), Unit 2 (2.4 autonomy, gates and control).

Vendors use different "level" labels (L0–L5 and similar). Use explicit contractual wording during customer scoping: what the agent may propose, what it may execute, and who approves each step.

## 1. Four practical levels

| Level | Name | What the agent does | Human role |
| --- | --- | --- | --- |
| 1 | Suggested action | Proposes text, answer or next step; no tool side effects | Human executes everything |
| 2 | Approved single step | Proposes one concrete tool/API action; executes after explicit approval | Human approves or rejects each action |
| 3 | Bounded multi-step | Executes a scoped sequence of read/write steps within caps and allowlists | Human sets scope up front, reviews outcome, can abort |
| 4 | Supervised autonomy | Runs longer workflows with checkpoints, escalation and rollback | Human monitors exceptions and high-risk gates |

## 2. Controls by level

| Control | Level 1 | Level 2 | Level 3 | Level 4 |
| --- | --- | --- | --- | --- |
| Tool access | Read-only / none | Read + single approved write | Allowlisted reads & writes | Allowlisted + policy-gated |
| Approval gate | None needed | Every write | High-impact writes only | Risk-tiered checkpoints |
| [Loop budgets](Agent%20Loop%20Budgets.md) | Single call | One step | Steps, tokens, time, cost | Full-workflow caps + kill switch |
| Audit trail | Answer + sources | Proposal, approver, execution | Full trajectory | Full trajectory + cross-agent correlation |
| Rollback | Not applicable | Undo single action | Compensating transaction | Runbook + staged rollout |
| [Eval gate](Agentic%20Evaluation%20Benchmarks.md) | Golden answers | Tool-call & approval accuracy | Task suite + safety cases | Continuous SLO + red-team gates |

## 3. Customer scoping questions

- Which actions are irreversible, regulated or financially material?
- Who is accountable if the agent takes a wrong action?
- What is the maximum acceptable blast radius per step and per run?
- How fast can a human detect, interrupt and undo an action?
- What evidence must exist for audit or regulator review?

## 4. Escalation and de-escalation

- Start at Level 1–2 in production for any new customer workflow; promote only after measured task success and zero unauthorized side effects.
- De-escalate automatically after an incident, a policy change, a new data source or a model swap.
- Record the agreed level, gates and promotion criteria in the ADR and runbook.

## FDE takeaways

- "Autonomous" is not a product feature you turn on — it is a risk boundary you negotiate and enforce.
- Higher autonomy requires stronger [identity](Agent%20Identity%20and%20Delegated%20Authorization.md), [UX](Agentic%20UX%20and%20Human%20Control.md), evals and [AgentOps](Phase8c%20%28Hands%20On%20Practical%29.md#812-stage-12--ai-sdlc-week-33) controls, not looser ones.
- Deterministic rule gates override probabilistic reasoning in high-stakes domains; see [Phase 20](../syllabus/Phase20.md).

## Related

- [Agentic UX and Human Control](Agentic%20UX%20and%20Human%20Control.md)
- [Agentic Orchestration](Agentic%20Orchestration.md)
- [Agent Identity and Delegated Authorization](Agent%20Identity%20and%20Delegated%20Authorization.md)
- [Agentic AI Concepts](Agentic%20AI%20Concepts.md)
