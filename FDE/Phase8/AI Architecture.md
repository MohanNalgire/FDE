# AI Architecture

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.8](../syllabus/Phase8b.md#88-stage-8--ai-architecture-week-29) and [Phase 8.10 · Unit 1 (1.2 Compound AI system architecture)](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31).

Architecture decisions get challenged in security reviews and renewals; ADRs are how FDEs defend them.

## Choosing the pattern

- **RAG vs. fine-tuning vs. long context:** a decision matrix, not a default. Show the RAG and long-context baselines before proposing customization.
- **Capability escalation ladder:** prompt engineering → RAG → fine-tuning → distillation; escalate only when the cheaper rung has plateaued.
- **Hybrid pattern:** fine-tune for style and format, layer RAG for fresh facts.
- **Knowing when RAG hits a ceiling** is a design skill.

## System topology

- **Multi-agent supervisor/swarm topologies** and when a single agent is enough.
- **GraphRAG and knowledge graphs:** entities, typed relationships, metadata, semantic modeling, property graph vs. RDF, construction/traversal, GraphRAG vs. vector RAG (see [Knowledge Graph](KnowledgeGraph.md)).
- **Memory hierarchies:** working, episodic, semantic, procedural; memory as retrieval.
- **Model routing and cascading:** small-to-frontier routing, fallbacks, cost caps.

## Generative AI reference architecture

- **Compound AI system / modular microservices** rather than one monolith: data ingestion and processing (connect → clean → chunk → embed), retrieval/vector index, **AI gateway** (model abstraction, auth, key management, TPM/RPM quotas, load balancing, spillover/fallback, centralized prompt/response logging and cost tracking), orchestration service, guardrails/safety filters, frontend/backend, and feedback & logging service.
- **Two-subsystem view:** *data ingestion* (upload → parse → chunk → embed → build/update index) and *serving* (query → query embedding → vector-similarity search → augmented prompt → LLM → Responsible AI safety filters → response).
- **Asset promotion is architectural:** prompt versions + LLM version/hyperparameters + application code + eval datasets + IaC move together across dev, preproduction and production.

## Trade-offs

- Latency, cost per resolution, data residency, accuracy, operability.
- Build vs. buy: AI gateway, vector store, eval platform, observability.
- Record alternatives and rationale in an ADR; keep routes configurable per client.

## Related

- [Intent Routing](Intent%20Routing.md)
- [RAG](RAG.md)
- [Knowledge Graph](KnowledgeGraph.md)
- [Fine-Tuning and Model Customization](Fine-Tuning%20and%20Model%20Customization.md)
- [AI SDLC Evolution and Differences](AI%20SDLC%20Evolution%20and%20Differences.md)
- [Phase 8.8](../syllabus/Phase8b.md#88-stage-8--ai-architecture-week-29) · [Phase 8.10](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31)

## References

- BAIR (Berkeley AI Research), [The Shift from Models to Compound AI Systems](https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/) — why production systems combine modular retrievers, routers, code executors and verifiers instead of one monolithic model; supports [8.10 §1.2.1](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31).
- AWS Prescriptive Guidance, [Architecting generative AI applications for production](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/preprod-architecting.html) — decomposing monoliths into compound AI microservices, AI gateway, asset promotion.
- Google Cloud, [RAG infrastructure for generative AI using Agent Platform and Vector Search](https://docs.cloud.google.com/architecture/gen-ai-rag-vertex-ai-vector-search) — data ingestion and serving subsystems.
- Google Cloud, [Well-Architected Framework — AI and ML perspective](https://docs.cloud.google.com/architecture/framework/perspectives/ai-ml) — automated MLOps platform, controlled releases, continuous monitoring.
