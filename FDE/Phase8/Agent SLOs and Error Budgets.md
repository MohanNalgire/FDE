# Agent SLOs and Error Budgets

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.12](Phase8c%20%28Hands%20On%20Practical%29.md#812-stage-12--ai-sdlc-week-33), Unit 3 (3.8.9 agent-specific SLOs and error budgets).

Uptime does not tell you whether an agent is doing its job. Agent reliability is measured in completed tasks, bounded cost and safe behaviour, and governed with an error budget just like any other production service.

## 1. Core agent SLI/SLO set

| Metric | Definition | Source | Why it matters |
| --- | --- | --- | --- |
| Task success rate | Fraction of tasks passing state-based + trajectory graders | [Agentic evals](Agentic%20Evaluation%20Benchmarks.md), production outcome checks | The primary user-facing SLI |
| Steps per resolution | Median and p95 loop iterations per successful task | Execution traces | Detects planning regressions and looping |
| Cost per resolution | Token + tool cost divided by successfully resolved tasks | [Phase 15](../syllabus/Phase15.md) telemetry | Ties agency to unit economics |
| Loop-abort rate | Runs terminated by step/time/token caps | [Agent loop budgets](Agent%20Loop%20Budgets.md) | Early warning of broken tools or prompts |
| Approval / override rate | Share of runs requiring approval or human correction | [Agentic UX](Agentic%20UX%20and%20Human%20Control.md) | Calibration and trust signal |
| Tool-error rate | Failed or invalid tool calls per run | MCP / tool logs | Isolates connector regressions |
| Safety-gate escalation rate | Runs hitting guardrails or deterministic rule overrides | Guardrail + [Phase 12](../syllabus/Phase12.md) logs | Detects drift into risky behaviour |

## 2. Error budgets and release gates

- Set a target per SLI in the ADR with the customer (e.g. task success floor, p95 step cap, max cost per resolution).
- Burn the error budget on prompt/model/tool changes the same way as code releases; freeze autonomy promotions when the budget is exhausted.
- Require [eval passes](Agentic%20Evaluation%20Benchmarks.md), [loop budgets](Agent%20Loop%20Budgets.md) and [red-team cases](Agentic%20Red-Teaming.md) before canary or shadow rollout.
- Alert on deviations from the validated baseline and feed recurring incidents back into the eval suite; see [Phase 16.1](../syllabus/Phase16.md#161-stage-1--production-observability-week-49).

## 3. Distinguish failure classes

- **Model/prompt regression:** answer and tool-choice quality drops; fix via eval-gated prompt or model version rollback.
- **Connector/tool regression:** tool-error and loop-abort rates spike; isolate MCP server version.
- **Data drift:** retrieval or confidence calibration degrades; re-check golden dataset and [Phase 10](../syllabus/Phase10.md) metrics.
- **Adversarial activity:** safety-gate escalation spikes; trigger [Phase 12.3](../syllabus/Phase12.md#123-stage-3--ai-red-teaming--adversarial-security-week-42) investigation.

## FDE takeaways

- Define the SLO set before go-live so "working" has a measurable meaning in the runbook.
- Track success, cost and safety together — optimizing only task success usually blows up cost or guardrail bypasses.
- Hand the customer dashboards plus the eval suite so they can operate the agent after handover.

## Related

- [Agent Loop Budgets](Agent%20Loop%20Budgets.md)
- [Agentic Evaluation Benchmarks](Agentic%20Evaluation%20Benchmarks.md)
- [Agentic UX and Human Control](Agentic%20UX%20and%20Human%20Control.md)
- [Agentic Workflows](Agentic%20Workflows.md)
