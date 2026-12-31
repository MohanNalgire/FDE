# Benefits of RAG

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.6](../syllabus/Phase8b.md#86-stage-6--rag-systems--vector-search-week-26).

## Benefits of RAG

| Benefit | Why it matters |
|---|---|
| Grounded answers | Responses can be based on retrieved evidence |
| Fresher knowledge | Update the index/data source without retraining the model |
| Domain/private knowledge | Use internal docs and customer data with access controls |
| Better transparency | Can return citations/source links for verification |
| Cost/control trade-off | Often cheaper/faster than fine-tuning for knowledge updates |
| Modular architecture | Retriever, index, model, and prompts can evolve independently |
| Reduced hallucination risk | Relevant context gives the model facts to use (not a guarantee) |

## Practical Impact

- Faster time-to-value for domain assistants.
- Easier updates when docs/policies change.
- Better trust when answers include sources.
- More control over what knowledge the model can use.
- Scales by adding/updating documents in the knowledge base (with proper indexing).

## Related

- [Why RAG](Why%20RAG.md)
- [Applications of RAG](Applications%20of%20RAG.md)
- [RAG](RAG.md)
- [RAG Evaluation](RAG%20Evaluation.md)
- [RAG Guardrails](RAG%20Guardrails.md)

## Sources

- [Phase 8 syllabus](../syllabus/Phase8.md)
- [Meilisearch — RAG types](https://www.meilisearch.com/blog/rag-types)
- [Jagadeesan Ganesh — A Comprehensive Guide to RAG (Medium)](https://medium.com/@jagadeesan.ganesh/a-comprehensive-guide-to-retrieval-augmented-generation-rag-what-it-is-and-how-to-use-it-ebd5a0ca8a83)
