# Prompt Engineering and Structured Outputs

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5]].

Most FDE work is reliable, provider-agnostic LLM calls returning validated structured output.

## LLM API fundamentals

- **Tokenization, context windows, temperature:** cost and behavior knobs you must reason about.
- **System prompts:** role, constraints and output contract.
- **Multi-LLM routing:** the Strategy pattern keeps the adapter swappable.
- **Foundation model selection:** OpenAI, Anthropic, Google Gemini (AI SDK / Vertex AI) and open-weight families (GPT/Claude/Gemini/Llama/Qwen class).
- **Decision axes:** task quality on domain data, cost per million tokens, data residency, latency, data-retention/privacy commitments.
- **Provider-agnostic contract:** the same prompt, schema and tests runnable across OpenAI, Gemini and Anthropic.

## Prompting

- Few-shot examples, task decomposition, chain-of-thought.
- Prompt versioning and regression checks.
- Vibe coding / spec-driven development: natural-language specs → working prototypes with AI coding agents (Claude Code/Cursor), with review, tests and guardrails so speed does not replace engineering discipline.

## Structured outputs

- Pydantic schemas, Instructor, native JSON-schema modes.
- Validation, retries and graceful fallback on malformed output.
- Streaming: Server-Sent Events (SSE) token streams and incremental parsing of structured streams.

## Operational concerns

- Token accounting and cost estimation.
- Rate limits and retries with exponential backoff.
- Never skip output validation; the customer may prohibit certain providers, so routing must be configurable.

## Related

- [[FDE/Phase8/LLM|LLM]]
- [[FDE/Phase8/AI Workflow|AI Workflow]]
- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/Agentic Workflows|Agentic Workflows]]
