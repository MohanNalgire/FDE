# Generative UI

> [← Prompt Engineering and Structured Outputs](Prompt%20Engineering%20and%20Structured%20Outputs.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.16]].

Generative UI is a pattern where an LLM helps produce user interface content or UI structure dynamically (text, components, forms, cards, actions) based on user intent and context.

## What It Is

- Traditional UI: developers predefine screens and flows.
- Generative UI: the model generates parts of the interface at runtime (within constraints).
- Usually combined with structured outputs so the app can render safely.

## Common Patterns

| Pattern | How it works | Example |
|---|---|---|
| Streamed text UI | Stream tokens into chat/answer view | Chat assistant responses |
| Structured UI blocks | Model returns JSON schema for cards/forms/tables | "Show order status card" |
| Tool-driven UI | Model calls tools, UI renders tool results | Search results + filters |
| Hybrid template + generation | App owns layout; model fills safe slots | Email draft in fixed form |

## Implementation Basics

1. Define allowed UI components/schema (whitelist).
2. Ask model for structured output (JSON) matching schema.
3. Validate output before rendering.
4. Render with trusted component mapper (no raw HTML/JS execution).
5. Stream partial states for responsiveness.

## Why Use It

- Faster, more flexible user experiences.
- Natural-language to UI/actions.
- Good for copilots, assistants, and dynamic workflows.

## Risks and Guardrails

- **Invalid output:** schema validation + retries/fallback UI.
- **Unsafe rendering:** never execute model-generated code/HTML blindly.
- **Prompt injection:** treat retrieved/tool data as untrusted.
- **Inconsistent UX:** constrain with design system components.
- **Latency:** stream and show skeleton/progressive states.

## FDE Checklist

- Use schema-first UI payloads (Pydantic/JSON Schema).
- Whitelist components and actions.
- Log prompt/version + rendered component types for debugging.
- Provide deterministic fallback when generation fails.

## Related

- [[FDE/Phase8/Prompt Engineering and Structured Outputs|Prompt Engineering and Structured Outputs]]
- [[FDE/Phase8/LLM|LLM]]
- [[FDE/Phase8/Agentic Workflows|Agentic Workflows]]
- [[FDE/Phase8/AI Workflow|AI Workflow]]

## Sources

- [[FDE/syllabus/Phase8|Phase 8 syllabus]]