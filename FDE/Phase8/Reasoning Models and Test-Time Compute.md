# Reasoning Models and Test-Time Compute

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.10](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31), Unit 3 (3.2.4 reasoning models and test-time compute).

Reasoning models spend extra inference-time compute before answering (deliberation / "thinking" tokens, extended search or verification). In an agent loop this is a per-step architectural choice with direct latency and cost consequences.

## 1. What changes in an agent loop

- **Standard model:** lower latency and cost per step; better for routing, extraction, formatting and routine tool calls.
- **Reasoning model:** higher accuracy on multi-hop diagnosis, code, math and ambiguous planning; higher latency and token spend per step.
- **Deliberation budget:** configurable effort/thinking budget or max reasoning tokens; treat it like any other [loop budget](Agent%20Loop%20Budgets.md).
- **Test-time compute:** spending more on verification, self-critique or candidate comparison instead of changing model weights.

## 2. When it pays off

| Situation | Default choice |
| --- | --- |
| Intent routing, schema extraction, summarization | Standard small model |
| Routine tool selection with clear schemas | Standard model |
| Ambiguous multi-step planning, root-cause analysis, complex code | Reasoning model on the planning/reflection step only |
| Strict latency budget (e.g. real-time voice) | Standard model + cached/rule path; see [Phase 8.14](Phase8c%20%28Hands%20On%20Practical%29.md#814-stage-14--real-time-multimodal--voice-ai-week-37) |
| Safety-critical decision gate | Reasoning model + deterministic rule override |

## 3. FDE levers

- **Step-level routing:** use a reasoning model for the plan or critic node, standard models for execution and formatting steps.
- **Budget caps:** set max reasoning tokens and per-step timeout; fail closed or fall back to a deterministic path.
- **Model cascading:** cheap model first → escalate only on low confidence or failed verification; see [Phase 15](../syllabus/Phase15.md).
- **Telemetry:** record reasoning effort, reasoning tokens, latency and cost per step in traces so the tuning decision is evidence-based.
- **Eval gate:** compare reasoning vs. standard on a golden task suite; adopt the expensive model only if task success or safety improves enough to justify cost.

## 4. Failure modes

- Overthinking simple steps, inflating latency and token cost without accuracy gain.
- Inconsistent calibration: confident wrong reasoning still needs confidence gates and rule overrides.
- Hidden reasoning traces may echo PII or secrets; keep them out of customer-visible logs and external retention.
- Vendor-specific effort parameters make prompts less portable — hide them behind the [provider adapter](Foundation%20Model%20Selection%20and%20Multi-LLM%20Routing.md).

## FDE takeaways

- Reasoning is a per-step resource allocation decision, not a blanket upgrade of the whole agent.
- Always A/B it against a standard-model baseline on the customer's own task suite.
- Combine reasoning with deterministic safety gates; never substitute deliberation for a hard rule in high-stakes domains.

## Related

- [Foundation Model Selection and Multi-LLM Routing](Foundation%20Model%20Selection%20and%20Multi-LLM%20Routing.md)
- [Agent Loop Budgets](Agent%20Loop%20Budgets.md)
- [Agentic Design Patterns](Agentic%20Design%20Patterns.md)
- [Agentic Evaluation Benchmarks](Agentic%20Evaluation%20Benchmarks.md)
