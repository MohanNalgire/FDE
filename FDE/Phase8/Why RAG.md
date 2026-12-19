# Why RAG

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.19]].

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

- Stable knowledge and strict latency/cost needs may fit [[FDE/Phase8/RAG Comparisons|CAG]] better.
- Relationship-heavy multi-hop reasoning may need [[FDE/Phase8/RAG Comparisons|KAG]] / GraphRAG.
- Tasks requiring new behavior/style may need fine-tuning (sometimes with RAG).

## Limitations / Challenges

- **Data quality dependency:** poor or outdated sources produce poor answers.
- **Retrieval latency:** real-time retrieval adds response time.
- **Context mismatch:** retrieved chunks may not fully match the question.
- **Infra/maintenance cost:** indexes, embeddings, and source updates need ongoing care.
- **Scaling complexity:** larger knowledge bases require better retrieval/ranking.

## Related

- [[FDE/Phase8/What is RAG|What is RAG]]
- [[FDE/Phase8/Benefits of RAG|Benefits of RAG]]
- [[FDE/Phase8/Applications of RAG|Applications of RAG]]
- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/RAG Comparisons|RAG Comparisons]]

## Sources

- [[FDE/syllabus/Phase8|Phase 8 syllabus]]
- [Meilisearch — RAG types](https://www.meilisearch.com/blog/rag-types)
- [Jagadeesan Ganesh — A Comprehensive Guide to RAG (Medium)](https://medium.com/@jagadeesan.ganesh/a-comprehensive-guide-to-retrieval-augmented-generation-rag-what-it-is-and-how-to-use-it-ebd5a0ca8a83)
