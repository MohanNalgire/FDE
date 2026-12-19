# Benefits of RAG

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.19]].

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

- [[FDE/Phase8/Why RAG|Why RAG]]
- [[FDE/Phase8/Applications of RAG|Applications of RAG]]
- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/RAG Evaluation|RAG Evaluation]]
- [[FDE/Phase8/RAG Guardrails|RAG Guardrails]]

## Sources

- [[FDE/syllabus/Phase8|Phase 8 syllabus]]
- [Meilisearch — RAG types](https://www.meilisearch.com/blog/rag-types)
- [Jagadeesan Ganesh — A Comprehensive Guide to RAG (Medium)](https://medium.com/@jagadeesan.ganesh/a-comprehensive-guide-to-retrieval-augmented-generation-rag-what-it-is-and-how-to-use-it-ebd5a0ca8a83)
