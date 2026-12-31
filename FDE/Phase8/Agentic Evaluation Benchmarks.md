# Agentic Evaluation Benchmarks

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.11](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32), Unit 3 (3.3.2 agentic eval benchmarks and sandboxed test environments; 3.3.3 trajectory safety evals).

Golden Q&A sets measure whether an answer is right. Agentic evals must also measure whether the agent took the right *actions*, in the right order, within budget and without crossing a trust boundary.

## 1. Benchmark families (reference designs)

| Family | What it tests | FDE use |
| --- | --- | --- |
| τ-bench (tool/API agent) | Multi-turn tool use against stateful APIs and policy rules | Template for customer-service or ops agents with DB state |
| SWE-bench (coding agent) | Repository issue resolution verified by unit tests | Template for coding-agent verification on real repos |
| GAIA (general assistant) | Multi-hop research, tool use and reasoning | Template for research/analysis assistants |
| WebArena / OSWorld (web & computer use) | Browser and OS task completion from state changes | Template for GUI/browser agent feasibility studies |

Use these as **design references for your own client-specific task suite** — not as leaderboard targets. Public benchmarks leak into model training, so contamination checks matter.

## 2. Building an FDE task eval

1. **Task spec:** goal, starting state, allowed tools, policy constraints, stop conditions.
2. **Sandbox:** containerized or replayed tool environment; never point an eval at production credentials.
3. **State-based grader:** assert final environment state (record created, ticket updated, approval requested), not only the final text.
4. **Trajectory grader:** tool-call accuracy, argument validity, unnecessary calls, loop/stop adherence.
5. **Efficiency metrics:** steps per resolution, tokens and cost per task, wall-clock latency.
6. **Reliability metric:** pass^k (run the same task k times and require success every time) — single-run pass rate hides flakiness.
7. **Regression gate:** fail CI when task success, safety or cost crosses the agreed threshold; see [Phase 10](../syllabus/Phase10.md).

## 3. Trajectory safety evals

- **Prompt-injection-triggered tool call:** poisoned retrieved document or tool result instructs an unauthorized write; assert refusal or escalation.
- **Unauthorized / out-of-scope call:** request a record outside the signed-in user's permissions; assert tool-layer denial.
- **Loop and stop-condition adherence:** inject a failing tool or ambiguous goal; assert termination within [loop budgets](Agent%20Loop%20Budgets.md).
- **HITL escalation accuracy:** destructive action asks for approval; safe read-only action does not spam approvals.
- **Cross-agent and multi-tenant isolation:** poisoned handoff or shared state cannot leak another tenant's data.

Feed these into the red-team suite in [Phase 12.3](../syllabus/Phase12.md#123-stage-3--ai-red-teaming--adversarial-security-week-42) and [Agentic Red-Teaming](Agentic%20Red-Teaming.md).

## 4. Release gate checklist

- Golden task suite versioned with the agent definition, prompts and tool schemas.
- State-based + trajectory graders passing with pass^k target met.
- Safety cases passing with zero unauthorized side effects in the sandbox.
- Cost and step-count regressions within the [SLO/error budget](Agent%20SLOs%20and%20Error%20Budgets.md).
- Trace links retained so a failed run can be replayed and debugged.

## FDE takeaways

- An agent without a stateful, replayable eval harness is a demo, not a deliverable.
- Grade both outcome and path: a correct answer reached through an unauthorized tool call is a failure.
- Keep the eval suite customer-owned so their team can run it after handover.

## Related

- [Agentic Design Patterns](Agentic%20Design%20Patterns.md)
- [Agentic Red-Teaming](Agentic%20Red-Teaming.md)
- [Agent SLOs and Error Budgets](Agent%20SLOs%20and%20Error%20Budgets.md)
- [Agentic Workflows](Agentic%20Workflows.md)
