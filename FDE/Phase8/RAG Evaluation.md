# RAG Evaluation

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.18]].

RAG evaluation measures whether the system retrieves the right evidence and generates a faithful, useful answer. Evaluate retrieval and generation separately.

## What to Evaluate

### Retrieval quality
- Did we retrieve relevant chunks?
- Were the best chunks ranked highly?
- Did filters/permissions remove required evidence?

### Generation quality
- Is the answer faithful to retrieved context?
- Does it answer the user's question?
- Are citations correct and useful?

### System quality
- Latency, cost, reliability, and abstain behavior.

## Common Metrics

| Layer | Metric | What it measures |
|---|---|---|
| Retrieval | Recall@k | Whether relevant evidence appears in top-k |
| Retrieval | MRR | Rank position of first relevant result |
| Retrieval | nDCG | Ranking quality across relevant results |
| Generation | Faithfulness / groundedness | Answer supported by context |
| Generation | Answer relevance | Answer addresses the question |
| Generation | Citation accuracy | Cited chunks actually support claims |
| System | Latency / cost / error rate | Operational performance |

## Evaluation Workflow

1. Build a golden set of questions, expected evidence, and acceptable answers.
2. Log query, rewritten query, retrieved chunk IDs, rerank scores, prompt version, answer, and citations.
3. Score retrieval and generation separately.
4. Slice by query type, domain, document source, and tenant.
5. Run evals before prompt/model/index changes ship.

## Practical Tips

- Don't blame the LLM first; check retrieval misses/noise.
- Use LLM-as-judge carefully with rubrics and spot-checks.
- Include adversarial, ambiguous, and no-answer cases.
- Gate releases on eval thresholds (see [[FDE/Phase8/AI SDLC and Evals|AI SDLC and Evals]]).

## Related

- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/RAG Guardrails|RAG Guardrails]]
- [[FDE/Phase8/Vector Embeddings and Search|Vector Embeddings and Search]]
- [[FDE/Phase8/AI Architecture|AI Architecture]]

## Sources

- [Meilisearch — RAG evaluation](https://www.meilisearch.com/blog/rag-evaluation)
- [Meilisearch — RAG techniques](https://www.meilisearch.com/blog/rag-techniques)
