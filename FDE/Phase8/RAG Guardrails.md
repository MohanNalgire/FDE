# RAG Guardrails

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.18]].

RAG guardrails are controls that keep retrieval-augmented systems safe, grounded, and reliable. RAG reduces hallucinations, but it does not eliminate them.

## Why Guardrails Are Needed

- Retrieved context can be irrelevant, stale, or malicious.
- The model can ignore evidence or fabricate citations.
- Sensitive data can leak across tenants without proper filters.
- High-stakes domains need deterministic safety rules.

## Guardrail Layers

| Layer | Control | Purpose |
|---|---|---|
| Input | Query validation, intent/risk classification | Block or route unsafe/unsupported requests |
| Retrieval | ACL/tenant filters, metadata filters, relevance thresholds | Prevent leakage and noisy evidence |
| Context | Prompt instructions, context delimiters, source allowlists | Reduce prompt injection and misuse |
| Generation | "Answer only from context", citation required, abstain/fallback | Improve grounding |
| Output | PII redaction, policy checks, schema validation | Prevent unsafe or malformed responses |
| Operations | Logging, eval gates, monitoring, human review | Detect regressions and incidents |

## Key Practices

- **Grounding contract:** answer from retrieved evidence; say "not found in sources" when evidence is missing.
- **Citation checks:** verify claims map to retrieved chunks.
- **Access control at retrieval:** enforce permissions before context reaches the model.
- **Prompt-injection defense:** treat retrieved text as untrusted data, not instructions.
- **Thresholds/fallbacks:** abstain, clarify, or escalate when confidence/relevance is low.
- **Evidence gate (confidence gate):** after retrieval/reranking, check whether evidence is strong enough; if not, refuse, ask for clarification, or retrieve again. (The DEV.to article labels a similar filter-rerank-gate flow as "Jev".)
- **Provenance:** keep chunk source/page/section/version so citations can be inspected.
- **Human-in-the-loop:** require review for high-stakes actions or low-confidence outputs.

## FDE Checklist

- Never rely on prompts alone for tenant isolation.
- Log retrieved chunk IDs and model outputs for audits.
- Test jailbreak/prompt-injection cases in the eval set.
- Add deterministic gates for regulated/high-risk decisions.

## Related

- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/RAG Evaluation|RAG Evaluation]]
- [[FDE/Phase8/AI Architecture|AI Architecture]]
- [[FDE/Phase8/AI SDLC and Evals|AI SDLC and Evals]]

## Sources

- [Meilisearch — RAG guardrails](https://www.meilisearch.com/blog/rag-guardrails)
- [Meilisearch — What is RAG?](https://www.meilisearch.com/blog/what-is-rag)
- [DEV.to — RAG, CAG, KAG and Jev](https://dev.to/leolanese/rag-cag-kag-and-jev-from-rag-to-agentic-ai-systems-49bh)
