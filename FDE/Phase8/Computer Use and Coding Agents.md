# Computer Use and Coding Agents

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.11](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32), Unit 3 (3.6 agentic application archetypes).

Two high-demand 2026 agentic archetypes need explicit scoping rules: agents that operate a graphical interface, and agents that modify code. Both can cause irrevocable side effects, so isolation and verification are the core engineering work.

## 1. Computer-use / browser / GUI agents

- **Loop:** observe (DOM, accessibility tree, screenshots) → ground the action (element/target coordinates) → act (click, type, navigate) → verify state change → repeat.
- **Observation trade-offs:** DOM/accessibility tree is cheap and precise; screenshots + vision handle canvas and legacy apps but add latency and cost and can miss small UI elements.
- **Fragility:** dynamic layouts, pop-ups, CAPTCHAs, rate limits and session timeouts cause high step failure rates. Prefer an API or MCP tool whenever one exists.
- **Isolation:** run in a disposable VM or isolated browser profile with no production cookies or credentials; scope network egress and file access.
- **Confirmation:** require human approval for irreversible clicks (submit, pay, delete, send), and log before/after state.

## 2. Coding agents

- **Loop:** read repo → plan change → edit → run tests/linters/build → inspect diff → iterate → open PR or propose patch.
- **Isolation:** dedicated worktree or container per task; no shared branches, no production secrets in the environment.
- **Verification:** tests, type checks, static analysis and diff review are the state-based grader; see [Phase 10](../syllabus/Phase10.md).
- **Approval gates:** human review of the diff before merge; read-only by default on CI/CD, deployments and infrastructure.
- **Evaluation:** task suites verified by tests (SWE-bench style, see [Agentic Evaluation Benchmarks](Agentic%20Evaluation%20Benchmarks.md)), plus security, license/IP and secret-leak checks.

## 3. Shared safety envelope

- [Agent identity & delegated authorization](Agent%20Identity%20and%20Delegated%20Authorization.md): OBO credentials, least privilege, audit correlation.
- [Agent loop budgets](Agent%20Loop%20Budgets.md): max steps, wall-clock timeout, token/cost ceiling.
- [Agentic UX and human control](Agentic%20UX%20and%20Human%20Control.md): cancel, undo/rollback, diff preview, approval UX.
- Full execution traces with screenshots/diffs and tool arguments for incident review.

## 4. When fixed automation beats both

- Stable UI or API with a deterministic mapping → use a script, RPA or an MCP connector.
- High-volume, low-ambiguity task → use a workflow with explicit steps.
- No reliable way to verify the resulting state → do not grant autonomous action.

## FDE takeaways

- Quote feasibility honestly: GUI agents are the most brittle archetype; prototype the hardest 3 UI steps before committing to a timeline.
- For coding agents, repo isolation and automated verification are non-negotiable in enterprise environments.
- Both archetypes belong behind the same approval, audit and [SLO](Agent%20SLOs%20and%20Error%20Budgets.md) controls as any other agent.

## Related

- [Agentic Design Patterns](Agentic%20Design%20Patterns.md)
- [Agentic Evaluation Benchmarks](Agentic%20Evaluation%20Benchmarks.md)
- [Agent Loop Budgets](Agent%20Loop%20Budgets.md)
- [AI Workflow](AI%20Workflow.md)
- [Multimodal and Voice AI](Multimodal%20and%20Voice%20AI.md)
