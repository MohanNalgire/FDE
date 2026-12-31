# Foundation Model Selection and Multi-LLM Routing

> [← Prompt Engineering and Structured Outputs](Prompt%20Engineering%20and%20Structured%20Outputs.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.5 · Unit 3 (3.7, 3.8)](../syllabus/Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25).

Model choice is a product decision: balance quality, latency, cost, and compliance. Routing keeps that decision reversible.

## Foundation Model Selection (8.5 · Unit 3, 3.8)

A **foundation model** is a broadly pretrained model (LLM or multimodal model) that can be adapted to many tasks via prompting, RAG, tool use, or fine-tuning.

### Selection criteria

| Criterion | Questions to ask |
|---|---|
| Task quality | Does it solve the real task on your eval set? |
| Cost | Cost per 1M tokens / per request / per successful task? |
| Latency | Time to first token and total response time? |
| Context window | Can it handle prompt + retrieved context + output? |
| Structured output support | Reliable JSON/schema mode/tool calling? |
| Privacy/residency | Data retention, training opt-out, region constraints? |
| Reliability | Rate limits, uptime, provider maturity? |
| Operational fit | SDKs, observability, deployment options, vendor lock-in? |

### Practical selection workflow
1. Define task and success metrics (golden set).
2. Pick 2–3 candidate models (small/cheap + strong frontier + fallback).
3. Run same prompt/schema/eval across providers.
4. Compare quality, latency, cost, and failure modes.
5. Choose default + fallback + routing rules.
6. Re-evaluate when model versions/pricing change.

## Strategy Pattern for Multi-LLM Routing (8.5 · Unit 3, 3.7)

Use a **Strategy pattern** so the application depends on a common LLM interface, not a vendor SDK.

### Interface idea
- `generate(prompt, schema, options) -> validated response`
- `stream(...)`
- `embed(...)` (separate capability if needed)

Each provider adapter implements the same contract (OpenAI, Anthropic, Gemini, local/open-weight).

### Why this matters
- Provider outages/rate limits -> fallback.
- Customer policy may prohibit a provider.
- New better/cheaper model can be adopted without rewriting product logic.
- A/B tests and canary rollouts become possible.

### Routing strategies
- **Static:** one configured default model.
- **Rule-based:** route by task type (classification vs long reasoning).
- **Cost-aware:** cheap model first, escalate on low confidence.
- **Capability-based:** choose model that supports required tools/context/schema.
- **Fallback chain:** primary -> secondary -> safe failure.

## FDE Checklist

- Keep prompts/schemas provider-agnostic.
- Validate the same Pydantic/schema output across all target providers.
- Log model name/version, latency, tokens, cost, and validation failures.
- Make routing config-driven per environment/customer.

## Related

- [LLM](LLM.md)
- [Prompt Engineering and Structured Outputs](Prompt%20Engineering%20and%20Structured%20Outputs.md)
- [Tokenization, Context Windows and Parameters](Tokenization%2C%20Context%20Windows%20and%20Parameters.md)
- [AI Architecture](AI%20Architecture.md)

## Sources

- [Phase 8 syllabus](../syllabus/Phase8.md)