# AI Architecture

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.8 Stage 8 · AI Architecture (Week 29)|Phase 8.8]].

Architecture decisions get challenged in security reviews and renewals; ADRs are how FDEs defend them.

## Choosing the pattern

- **RAG vs. fine-tuning vs. long context:** a decision matrix, not a default. Show the RAG and long-context baselines before proposing customization.
- **Capability escalation ladder:** prompt engineering → RAG → fine-tuning → distillation; escalate only when the cheaper rung has plateaued.
- **Hybrid pattern:** fine-tune for style and format, layer RAG for fresh facts.
- **Knowing when RAG hits a ceiling** is a design skill.

## System topology

- **Multi-agent supervisor/swarm topologies** and when a single agent is enough.
- **GraphRAG and knowledge graphs:** entities, typed relationships, metadata, semantic modeling, property graph vs. RDF, construction/traversal, GraphRAG vs. vector RAG (see [[FDE/Phase8/KnowledgeGraph|Knowledge Graph]]).
- **Memory hierarchies:** working, episodic, semantic, procedural; memory as retrieval.
- **Model routing and cascading:** small-to-frontier routing, fallbacks, cost caps.

## Trade-offs

- Latency, cost per resolution, data residency, accuracy, operability.
- Build vs. buy: AI gateway, vector store, eval platform, observability.
- Record alternatives and rationale in an ADR; keep routes configurable per client.

## Related

- [[FDE/Phase8/Intent Routing|Intent Routing]]
- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/KnowledgeGraph|Knowledge Graph]]
- [[FDE/Phase8/Fine-Tuning and Model Customization|Fine-Tuning and Model Customization]]
- [[FDE/syllabus/Phase8#8.8 Stage 8 · AI Architecture (Week 29)|Phase 8.8]]
