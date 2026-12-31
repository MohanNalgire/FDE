# Tokenization, Context Windows and Parameters

> [← LLM](LLM.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.5 · Unit 2 (2.4–2.6)](../syllabus/Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25).

Tokenization, context windows, and decoding parameters determine what a model can see, how much it costs, and how it behaves.

## Tokenization (8.5 · Unit 2, 2.4)

**Tokenization** converts text into tokens (subword units) that the model processes as integer IDs.

- Models do not read raw text directly; they read token IDs.
- Tokens are often subwords, not whole words (e.g., a word may split into multiple tokens).
- Same meaning can use different token counts depending on language, punctuation, whitespace, and formatting.
- Token count affects **cost**, **latency**, and **context usage**.

### Why it matters
- Prompt/response billing is usually token-based.
- Long prompts may be truncated or rejected if they exceed limits.
- Poor formatting can waste tokens (verbose JSON, repeated instructions).

### Practical tips
- Keep prompts concise and structured.
- Avoid unnecessary large context dumps.
- Measure token usage during evals and production logging.

## Context Windows (8.5 · Unit 2, 2.5)

The **context window** is the maximum amount of tokens a model can consider for a request (input + output, depending on provider/model).

- Includes system prompt, developer/user messages, retrieved context, tool results, and generated output.
- If input is too large, systems may truncate, error, or drop important context.
- Larger context windows help, but do not guarantee better reasoning or retrieval.

### Design implications
- Put critical instructions early and clearly.
- Use retrieval ([RAG](RAG.md)) to select relevant context instead of stuffing everything.
- Reserve output budget (`max tokens`) for the response.
- Track truncation and context-overflow errors.

## Temperature and Generation Parameters (8.5 · Unit 2, 2.6)

Decoding parameters control how the next token is selected.

| Parameter | What it does | Typical use |
|---|---|---|
| Temperature | Controls randomness/creativity | Low for extraction/classification; higher for brainstorming |
| Top-p (nucleus sampling) | Samples from smallest token set with cumulative probability p | Alternative/complement to temperature |
| Max tokens | Caps output length | Prevents runaway responses/cost |
| Stop sequences | Stops generation at specific strings | Structured outputs, templates |
| Frequency/presence penalties (provider-specific) | Discourage repetition/new-topic bias | Style control when needed |

### Practical guidance
- **Deterministic-ish tasks** (JSON extraction, routing, classification): low temperature (often 0–0.3).
- **Creative tasks** (drafting, ideation): moderate/high temperature.
- Tune one parameter at a time and evaluate on a fixed test set.

## FDE Checklist

- Log prompt tokens, completion tokens, total tokens, and truncation events.
- Set `max_tokens` intentionally; don’t rely on defaults.
- Use low temperature for structured outputs and validation-sensitive workflows.
- Treat context as a budget: instructions + evidence + room for answer.

## Related

- [LLM](LLM.md)
- [Prompt Engineering and Structured Outputs](Prompt%20Engineering%20and%20Structured%20Outputs.md)
- [RAG](RAG.md)
- [AI Architecture](AI%20Architecture.md)

## Sources

- [Phase 8 syllabus](../syllabus/Phase8.md)