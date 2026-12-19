# Prompt Engineering and Structured Outputs

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.9, 8.5.11, 8.5.13–8.5.15, 8.5.17]].

Most FDE LLM work is: design a clear prompt contract, get reliable structured output, and operate it safely under latency/cost/rate-limit constraints.

## System Prompts (8.5.9)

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

## Prompt Engineering (8.5.13)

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

## JSON Outputs (8.5.11)

JSON output makes LLM responses machine-readable.

- Define a **schema first** (fields, types, required/optional).
- Use provider JSON/structured-output modes when available.
- Keep field names stable; version the schema when changing.
- Prefer enums and constrained fields over free-text where possible.

## Structured Output Reliability (8.5.14)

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

## Streaming (8.5.15)

**Streaming** returns model output incrementally (often via SSE) to reduce perceived latency.

- Useful for chat UIs and long responses.
- For structured outputs, use incremental JSON parsing or stream partial UI states safely.
- Handle cancellation, timeouts, and partial-response logging.
- Do not mark a response "success" until final validation passes.

## Operational Concerns (8.5.17)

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

- [[FDE/Phase8/LLM|LLM]]
- [[FDE/Phase8/Tokenization, Context Windows and Parameters|Tokenization, Context Windows and Parameters]]
- [[FDE/Phase8/Foundation Model Selection and Multi-LLM Routing|Foundation Model Selection and Multi-LLM Routing]]
- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/Agentic Workflows|Agentic Workflows]]
- [[FDE/Phase8/AI Workflow|AI Workflow]]

## Sources

- [[FDE/syllabus/Phase8|Phase 8 syllabus]]