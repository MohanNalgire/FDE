# Prompt Engineering and Structured Outputs

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.5 · Unit 3 (3.1–3.4, 3.6)](../syllabus/Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25).

Most FDE LLM work is: design a clear prompt contract, get reliable structured output, and operate it safely under latency/cost/rate-limit constraints.

## System Prompts (8.5 · Unit 3, 3.1)

A **system prompt** defines the model's role, boundaries, and output contract.

### Good system prompt structure
- **Role:** who the model is.
- **Task:** what it must do.
- **Inputs:** what it will receive.
- **Constraints:** what it must not do.
- **Output contract:** exact format/schema.
- **Fallback behavior:** what to do when info is missing.

### Tips
- Prefer explicit instructions over vague guidance.
- Separate policy/instructions from user content.
- For RAG, instruct: "answer only from context; cite sources; say when unknown."

## Prompt Engineering (8.5 · Unit 3, 3.2)

Prompt engineering is the practice of designing prompts that produce consistent, testable outputs.

| Technique | Use when | Example |
|---|---|---|
| Zero-shot | Simple tasks | "Classify sentiment as positive/negative/neutral" |
| Few-shot | Need format/style consistency | Provide 2–3 input/output examples |
| Chain-of-thought / stepwise reasoning | Multi-step reasoning tasks | Ask for structured reasoning steps (when appropriate) |
| Task decomposition | Complex workflows | Break into extract -> validate -> summarize |
| Prompt versioning | Production systems | Store prompt templates with version IDs and eval results |

### Prompt hygiene
- Keep prompts versioned in code/config.
- Use regression evals on golden cases.
- Avoid hidden prompt changes in UI only.
- Test against edge cases and adversarial inputs.

## JSON Outputs (8.5 · Unit 3, 3.3)

JSON output makes LLM responses machine-readable.

- Define a **schema first** (fields, types, required/optional).
- Use provider JSON/structured-output modes when available.
- Keep field names stable; version the schema when changing.
- Prefer enums and constrained fields over free-text where possible.

## Structured Output Reliability (8.5 · Unit 3, 3.3)

Structured output is only useful when it is valid.

### Reliability pattern
1. Ask for schema-constrained JSON.
2. Parse strictly.
3. Validate with Pydantic/schema validator.
4. Retry with validation errors (bounded retries).
5. Fallback (smaller schema, human review, or safe default).

### Common failure modes
- Extra text around JSON.
- Missing required fields.
- Wrong types/nulls.
- Hallucinated enum values.

## Streaming (8.5 · Unit 3, 3.4)

**Streaming** returns model output incrementally (often via SSE) to reduce perceived latency.

- Useful for chat UIs and long responses.
- For structured outputs, use incremental JSON parsing or stream partial UI states safely.
- Handle cancellation, timeouts, and partial-response logging.
- Do not mark a response "success" until final validation passes.

## Operational Concerns (8.5 · Unit 3, 3.6)

| Concern | What to do |
|---|---|
| Token accounting | Log input/output/total tokens and cost per request |
| Cost estimation | Estimate by model price x tokens; monitor outliers |
| Rate limits | Backoff/retry with jitter; use queues where needed |
| Retries | Retry transient failures only; cap attempts |
| Timeouts | Set request deadlines; stream or degrade gracefully |
| Observability | Log prompt version, model, latency, errors, validation failures |
| Provider portability | Keep provider-agnostic adapter and shared schema/tests |

## FDE Checklist

- Never skip output validation.
- Make provider/model routing configurable.
- Version prompts, schemas, and model choices.
- Evaluate the same schema across providers before lock-in.

## Related

- [LLM](LLM.md)
- [Tokenization, Context Windows and Parameters](Tokenization%2C%20Context%20Windows%20and%20Parameters.md)
- [Foundation Model Selection and Multi-LLM Routing](Foundation%20Model%20Selection%20and%20Multi-LLM%20Routing.md)
- [RAG](RAG.md)
- [Agentic Workflows](Agentic%20Workflows.md)
- [AI Workflow](AI%20Workflow.md)

## Sources

- [Phase 8 syllabus](../syllabus/Phase8.md)