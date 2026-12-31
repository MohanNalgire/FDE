# Why RAG

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.6](../syllabus/Phase8b.md#86-stage-6--rag-systems--vector-search-week-26).

## Why RAG

Use RAG when an LLM needs knowledge that is private, changing, large, or must be traceable to sources.

- **LLM knowledge can be stale:** training data has a cutoff.
- **Hallucinations:** models may guess when evidence is missing.
- **Private/domain data:** internal docs and customer data are not in model weights.
- **Changing facts:** updating an index is easier than retraining/fine-tuning.
- **Context limits/cost:** you can't paste every document into every prompt.

## When RAG Is a Good Fit

- Knowledge changes often (policies, docs, tickets, product specs).
- Answers must be grounded with citations.
- You need access control over source data.
- You want faster iteration than model retraining.

## When Not to Use RAG Alone

- Stable knowledge and strict latency/cost needs may fit [CAG](RAG%20Comparisons.md) better.
- Relationship-heavy multi-hop reasoning may need [KAG](RAG%20Comparisons.md) / GraphRAG.
- Tasks requiring new behavior/style may need fine-tuning (sometimes with RAG).

## Limitations / Challenges

- **Data quality dependency:** poor or outdated sources produce poor answers.
- **Retrieval latency:** real-time retrieval adds response time.
- **Context mismatch:** retrieved chunks may not fully match the question.
- **Infra/maintenance cost:** indexes, embeddings, and source updates need ongoing care.
- **Scaling complexity:** larger knowledge bases require better retrieval/ranking.

## Related

- [What is RAG](What%20is%20RAG.md)
- [Benefits of RAG](Benefits%20of%20RAG.md)
- [Applications of RAG](Applications%20of%20RAG.md)
- [RAG](RAG.md)
- [RAG Comparisons](RAG%20Comparisons.md)

## Sources

- [Phase 8 syllabus](../syllabus/Phase8.md)
- [Meilisearch — RAG types](https://www.meilisearch.com/blog/rag-types)
- [Jagadeesan Ganesh — A Comprehensive Guide to RAG (Medium)](https://medium.com/@jagadeesan.ganesh/a-comprehensive-guide-to-retrieval-augmented-generation-rag-what-it-is-and-how-to-use-it-ebd5a0ca8a83)
