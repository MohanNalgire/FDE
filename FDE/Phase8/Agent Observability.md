# Agent Observability

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.11 · Unit 5 (Agent Observability)](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32). Builds on [Agent Infrastructure](Agent%20Infrastructure.md) and feeds [Agent Deployment](Agent%20Deployment.md).

Traditional uptime, latency and error-rate monitoring is necessary but not sufficient: an agent can be healthy and still take the wrong action. Observability must explain **one run** (a replayable transcript) and **aggregate many runs** (drift, cost, quality).

Study in this order: **traces & transcripts → token/cost/latency telemetry → drift & online evaluation**.

## 1. Trace every run: spans & transcripts

- **One trace per bounded invocation:** stable trace/run/step IDs, parent-child relationships and span links for retries, subagents, queued continuations and human approvals. Do not stretch a single trace across an unbounded conversation.
- **OpenTelemetry GenAI semantic conventions:** `invoke_agent` (or `invoke_workflow`) root span with `chat {model}` and `execute_tool {tool}` children; shared attributes such as `gen_ai.agent.name` and `gen_ai.conversation.id`. Emit `gen_ai.invoke_agent.duration`, `gen_ai.invoke_agent.inference_calls` and `gen_ai.invoke_agent.tool_calls`.
- **Version-tag every transcript:** actor/tenant, environment, release, model snapshot, prompt version, tool/schema version, policy version, retrieval-index version and eval-dataset version. Without the versions, a failed run cannot be reproduced.
- **Events worth capturing:** request identity & policy decision, route, context build, retrieval query/rerank, model call, output validation, tool authorization & execution, approval, terminal outcome and eval score.
- **Privacy and retention:** do not record prompts, responses, tool arguments or secrets by default. Use metadata-only in production, or store content externally and record references on spans under separate access controls; get compliance sign-off on where transcripts live and how long they are kept.

| Span / event | What it answers |
| --- | --- |
| `invoke_agent` | What was the run's goal, outcome, total latency and cost? |
| `chat {model}` | Which model/prompt version, tokens, TTFT/TPOT, finish reason? |
| `execute_tool {tool}` | Which tool, arguments (redacted), authorization, status, retries, idempotency key? |
| retrieval / context | Which sources, ranks, freshness, access decision, citations? |
| policy / approval | Which rule fired, who approved, exact action approved? |
| eval / outcome | Did it pass the grader, and which slice did it belong to? |

## 2. Token, cost & latency telemetry

- **Per-run accounting:** input/output/cached/reasoning tokens, inference call count, tool call count, wall-clock latency, TTFT and p95/p99 inter-token latency; derive cost per run and cost per successful task.
- **Avoid double-counting:** sum tokens at the `chat` / inference layer, not across `invoke_agent` + `chat` + subagent spans, and filter by operation name before aggregating metrics.
- **Cardinality discipline:** never use prompt text, trace IDs, raw route reasons or free-form user IDs as time-series metric labels; use bounded dimensions (agent name, environment, release, route class).
- **Agent-specific alerts:** token-budget breach in a short window (runaway loop), call-depth cap, tool error-rate spike, p95 latency regression, guardrail block-rate spike and cost anomaly. Wire alarms to automated throttling or a restrictive policy; see [Agent SLOs and Error Budgets](Agent%20SLOs%20and%20Error%20Budgets.md).

## 3. Drift, quality & online evaluation

Agent degradation is often gradual — a model alias update changes tool selection, or a re-index shifts retrieval relevance, without a single request failing.

| Signal | Catches |
| --- | --- |
| Tool-selection accuracy / argument validity | Model or tool-schema drift |
| Task completion & user feedback | Outcome quality regression |
| Average tokens and steps per session | Reasoning efficiency regression |
| Guardrail block rate & over-refusal | Safety-policy or prompt regression |
| Retrieval relevance, citation support, grounding | Knowledge-base / index drift |
| Trajectory safety checks | Prompt-injection-triggered or unauthorized tool calls |

- **Online evals on live runs:** score sampled production conversations with deterministic rules and/or calibrated LLM graders; add user feedback so reviewers see one case, the agent's answer, the expected answer and the full transcript on one page.
- **Feedback into the eval set:** turn every confirmed production failure into a versioned regression case; keep a blinded holdout set out of the hillclimbing loop to detect overfitting. See [Agentic Evaluation Benchmarks](Agentic%20Evaluation%20Benchmarks.md).
- **Alert on SLOs and regression slices**, not every noisy model event; report evaluator coverage, grader version and confidence intervals on drift dashboards.

## FDE takeaways

- Set up tracing before the first real user arrives — debugging an incident without transcripts is guesswork.
- Transcripts are where subject-matter experts review agent work; engineers cannot judge business correctness from raw JSON alone.
- Retain the exact version set (prompt, model, tools, policy, index, eval data) with every run so failures are reproducible and attributable.

## Related

- [Agent Infrastructure](Agent%20Infrastructure.md)
- [Agent Deployment](Agent%20Deployment.md)
- [Agentic Evaluation Benchmarks](Agentic%20Evaluation%20Benchmarks.md)
- [Agent SLOs and Error Budgets](Agent%20SLOs%20and%20Error%20Budgets.md)
- [Agent Loop Budgets](Agent%20Loop%20Budgets.md)
- [Phase 8.11 syllabus](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32)

## References

- [AI Agent Observability - Evolving Standards and Best Practices](https://opentelemetry.io/blog/2025/ai-agent-observability/) and [Semantic conventions for GenAI agent invocations](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/invoke-agent.md) (OpenTelemetry) — spans, metrics and token-aggregation rules.
- [Observability | Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/agents/observability) (Microsoft Learn) — `invoke_agent`, `chat`, `execute_tool` spans and sensitive-data guidance.
- Alexander Bricken, [Don't let infrastructure slow down your agent build](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build) (Anthropic / Claude Resources, Dec 14, 2026) — transcript storage, version tagging and expert review UI.
- Sandeep Kulkarni & Chandana Keswarkar, [Building a Production AI Agent on AWS: A Six-Pillar Walkthrough](https://aws.amazon.com/blogs/industries/building-a-production-ai-agent-on-aws-a-six-pillar-walkthrough/) (AWS for Industries, Sep 2, 2026) — CloudWatch alarms, drift dashboards and online A/B evaluation.
- [Production AI Engineering](https://handbooks.surfaces.systems/production-ai-engineering/editions/v1.4.0/production-ai-engineering-v1.4.0.md) — span structure, privacy controls and drift dashboards.
