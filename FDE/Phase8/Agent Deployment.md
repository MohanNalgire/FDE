# Agent Deployment

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.11 · Unit 6 (Agent Deployment)](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32). Depends on [Agent Infrastructure](Agent%20Infrastructure.md), [Agent Observability](Agent%20Observability.md) and Unit 3 evaluation.

Deploying an agent is a release loop, not a one-time push: **version → offline eval gate → deploy → observe online → collect failures → improve → retire old version**. The unit of release is the whole agent configuration, not just code.

Study in this order: **versioned artifacts & eval gate → progressive rollout → rollback, kill switches & retirement**.

## 1. Versioned release artifacts & CI eval gate

Pin every input that can change behaviour as one release manifest:

| Component | Version to pin |
| --- | --- |
| Harness / orchestration graph | Container image, commit SHA |
| Prompt & skills | Prompt/skill version, system-instruction hash |
| Model | Provider + model snapshot, decoding settings, fallback route |
| Tools / MCP | Tool schema version, MCP server version, gateway route |
| Policy & identity | Policy version, approval mode, disabled capabilities |
| Knowledge & memory | Retrieval index version, memory schema |
| Evals | Golden dataset version, grader/judge version, thresholds |

- **Eval-gated CI:** run deterministic unit tests (parsers, ACL filters, idempotency, budgets, termination) plus golden workflow, adversarial and pass^k trajectory evals on every tagged change. Tie the blocking eval subset to the change type (prompt → task success/schema/policy; model → refusal/tool-argument quality/cost; tool → authorization/idempotency; retrieval → access/freshness/citations).
- **Fail closed:** if the eval dataset cannot load or a High-severity safety/authorization/side-effect case fails, block promotion — a global score gain must not mask a slice regression. Publish an evidence summary (SHA, dataset version, passed/failed checks, trace-contract result, release owner).
- **Secrets and config:** commit `.env.example`, keep real secrets in the platform secret manager, fail startup when required values are missing, and log which config version loaded — never the secret values.

## 2. Shadow mode → canary → progressive rollout

1. **Production smoke test:** after promoting MCP servers, containers, runtime, credentials, triggers and UI to the production environment, confirm every tool is reachable and one case completes end to end.
2. **Shadow mode:** run the agent on live cases alongside the current human process *without acting on its outputs*. SMEs grade both on the same rubric; errors become golden-set cases while cost and latency are measured. See [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents).
3. **Internal / limited cohort:** start read-only or with human review on the case types where shadow mode performed best; widen by cohort, case type and authority rather than by percentage of traffic alone.
4. **Canary & progressive rollout:** route a small share of traffic to the new version, review traces, cost, policy decisions and user-visible outcomes at each stage, then expand only when evidence is complete and risk stays in scope.
5. **Full release:** keep sampled QA, regression evals on every change (including model upgrades) and alerts on drift and cost per case.

| Rollout stage | Authority | Evidence required |
| --- | --- | --- |
| Local / staging | Fixtures, synthetic data | Unit tests, deterministic replay |
| Production shadow | No live side effects | SME grading, cost/latency, integration check |
| Limited pilot | Read-only or HITL-approved | Trace review, policy decisions, error budget |
| Canary / expanded | Scoped write access | Per-slice evals, online evals, SLO alerts |
| Full release | Agreed authority | Sign-off, runbook, rollback owner |

## 3. Rollback, kill switches & retirement

Every production agent needs a fast disable path that does **not** require a code deploy for common failures:

| Layer | Disable / revert action |
| --- | --- |
| Model | Route to previous model snapshot or deterministic fallback |
| Prompt / skill | Revert version |
| Tool | Disable one capability in the tool registry / gateway |
| Memory | Disable writes while keeping safe reads |
| Workflow | Pause new runs; let safe in-flight runs finish |
| Policy | Tighten to approval-required or denied |
| Agent / route | Route traffic back to human or deterministic workflow |

- **Pre-agreed rollback triggers:** define thresholds specific enough for the on-call engineer to act without a meeting (token-budget breach, unauthorized tool call, task-success drop, cost-per-case spike).
- **Close the loop:** every rollback or incident becomes a fixture in the eval suite before the next promotion.
- **Retire old versions:** keep old artifacts deployable for rollback, then retire them once the new version is stable and its traces/evals are reviewed; see [Phase 8.12 §1.5](Phase8c%20%28Hands%20On%20Practical%29.md#812-stage-12--ai-sdlc-week-33) and [AI SDLC and Evals](AI%20SDLC%20and%20Evals.md) for the SDLC release framing.

## FDE takeaways

- "The demo worked" is not release evidence; a second engineer must be able to deploy, inspect, stop and replay the agent from the runbook.
- Ship versioned releases so any production result is attributable to an exact prompt/model/tool/policy combination.
- Prefer capability-level kill switches and policy tightening over emergency redeploys.

## Related

- [Agent Infrastructure](Agent%20Infrastructure.md)
- [Agent Observability](Agent%20Observability.md)
- [Agentic Evaluation Benchmarks](Agentic%20Evaluation%20Benchmarks.md)
- [AI SDLC and Evals](AI%20SDLC%20and%20Evals.md)
- [Agent SLOs and Error Budgets](Agent%20SLOs%20and%20Error%20Budgets.md)
- [Phase 8.11 syllabus](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32)

## References

- [Deploying Scalable Agents with Microsoft Foundry](https://microsoft.github.io/ai-agents-for-beginners/16-deploying-scalable-agents/README.md) (Microsoft) — Create → Version → Evaluate offline → Deploy → Observe online → Collect failures → Improve → Retire loop.
- [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) (Anthropic / Claude Resources, Dec 7, 2026) — golden dataset, hillclimbing, production environment setup, shadow mode, phased rollout and rollback triggers.
- Alexander Bricken, [Don't let infrastructure slow down your agent build](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build) (Anthropic / Claude Resources, Dec 14, 2026) — agent release CI/CD pipeline gating on regression evals.
- [Deployment Walkthrough | Agentic Systems Patterns](https://gturitto.github.io/Agentic-Systems-Patterns/book/production-runtime/deployment-walkthrough/) — CI eval gates by change type, staged rollout decision flow, kill-switch layers.
- Sandeep Kulkarni & Chandana Keswarkar, [Building a Production AI Agent on AWS: A Six-Pillar Walkthrough](https://aws.amazon.com/blogs/industries/building-a-production-ai-agent-on-aws-a-six-pillar-walkthrough/) (AWS for Industries, Sep 2, 2026) — online A/B evaluation, automatic rollback, policy-based suspension and budget hard-stops.
