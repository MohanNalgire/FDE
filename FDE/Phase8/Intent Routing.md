# Intent Routing

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.8 Stage 8 · AI Architecture (Week 29)|Phase 8.8]] (intent routing and Intent Resolver bullets).

Intent routing is the defining hybrid-orchestration decision for an agentic platform: which capability should handle this request?

## Routes

- **RAG** for knowledge/natural-language questions → grounded answers with citations.
- **MCP tools** for actions or live/authoritative data → read and write, with approval gates.
- **Fixed workflow / state machine** for deterministic, high-volume or rule-bound requests → no LLM in the hot path.

## Classifying intent

- Use a cheap router first: rules, an embedding classifier, or a small LLM.
- Calibrate confidence thresholds on a held-out set - raw cosine scores are not probabilities.
- Define the abstain/clarify band explicitly; fall back to a targeted clarification or human hand-off on low confidence.
- Escalate along the ladder (workflow → RAG → tool/action → model) only as needed; do not over-orchestrate.

## Intent Resolver pattern

- Embedding-based routing and semantic-similarity matching over a labeled intent set.
- Extract typed entities into a structured JSON contract (e.g. provider names, specialties, product codes).
- Small-LLM fallback for ambiguous queries; graceful degradation to a safe default; timeout handling.
- Worked example: healthcare provider recommendation in [[FDE/syllabus/Phase20#20.6 Stage 6 · Healthcare: Intent, Reasoning & Safety in a Healthcare Agent (Week 58)|Phase 20.6]].

## Specialty/domain reasoning engine

- Deterministic rules grounded in a domain taxonomy as the first, auditable layer; LLM reasoning only for cases the rules cannot resolve.
- Controlled clarification: ask one targeted question instead of guessing when several routes fit.
- Structured JSON output contracts, confidence gates and fail-safe responses at every handoff.

## FDE framing

- Record the routing decision and rationale in the ADR; keep routes configurable per client.
- Log which route was chosen and why - routing is the first thing to debug in production.

## Related

- [[FDE/Phase8/AI Architecture|AI Architecture]]
- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/Tool Calling and MCP|Tool Calling and MCP]]
- [[FDE/Phase8/Agentic Workflows|Agentic Workflows]]
