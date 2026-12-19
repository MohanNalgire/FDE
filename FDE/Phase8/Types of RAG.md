# Types of RAG

> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.18]] (RAG paradigms) and practical RAG architecture choices.

This note catalogues common RAG architectures. The three syllabus paradigms are **Naive RAG**, **Advanced RAG**, and **Modular RAG**; the remaining patterns are specialized designs that usually build on one of those paradigms.

Sources:
- [Meilisearch — 14 types of RAG (Retrieval-Augmented Generation)](https://www.meilisearch.com/blog/rag-types)
- [Meilisearch — RAPTOR RAG explained](https://www.meilisearch.com/blog/raptor-rag)

## Quick Comparison

![RAG types comparison](https://res.cloudinary.com/meilisearch/image/upload/v1766408033/blog/RAG_types_0be7d3e99b.png)

| Type | Best for | Trade-off |
|---|---|---|
| Simple RAG | Straightforward Q&A over a known corpus | Fast/simple, but single-pass retrieval can miss context |
| Simple RAG with memory | Conversational assistants | Better continuity, but needs memory/privacy controls |
| Agentic RAG | Multi-step research tasks | Strong on complex tasks, but slower and costlier |
| Graph RAG | Questions needing entity relationships | Great for connected knowledge, but graph build/maintenance is heavy |
| Self-RAG | Vague/incomplete queries needing self-checks | Higher quality control, but extra latency/cost |
| Branched RAG | Open-ended questions with multiple angles | Broader coverage, but needs synthesis and coordination |
| Multimodal RAG | Text + images/audio/video/charts | Richer answers, but higher storage/processing complexity |
| Adaptive RAG | Mixed query types in one system | Routes by query difficulty, but needs routing/eval design |
| Speculative RAG | Latency-sensitive interactions | Faster perceived responses, but wasted work on wrong predictions |
| Corrective RAG | Accuracy-critical domains | Catches weak retrieval, but can loop and add latency |
| Modular RAG | Production systems needing customization | Flexible/composable, but more integration complexity |
| Naive RAG | Small demos and baselines | Lowest effort, but brittle retrieval quality |
| Advanced RAG | Most production Q&A systems | Best common baseline, but more tuning/components |
| HyDE | Queries where keyword/embedding match is weak | Better semantic recall sometimes, but hypothetical doc can mislead |
| RAPTOR RAG | Long/multi-document corpora needing both high-level and detailed retrieval | Better multi-level context, but expensive to build and refresh |

## 1. Simple RAG (Original)

![Simple RAG diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766408112/blog/Simple_RAG_Original_b58e096a23.png)

**What it is:** The baseline RAG pattern. Retrieve relevant documents once, add them to the prompt, and generate an answer.

**How it works:**
1. Convert the user query into an embedding (or search query).
2. Search a vector/database index for similar content.
3. Retrieve top matching documents/chunks.
4. Pass the question + retrieved context to the LLM.
5. Return the generated answer.

**Use when:** FAQ bots, basic internal Q&A, straightforward knowledge-base lookup.

**Pros**
- Fast response times.
- Easy to implement and reason about.
- Low computational cost.

**Cons**
- Struggles with questions requiring multiple sources or hops.
- No feedback loop after generation.
- Poor retrieval quality directly degrades the answer.

## 2. Simple RAG with Memory

![Simple RAG with memory diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766408115/blog/Simple_RAG_but_With_Memory_2d48540c41.png)

**What it is:** Simple RAG plus conversation memory so follow-up questions can use prior context.

**How it works:**
1. Store relevant parts of prior conversation (questions, answers, entities, or summaries).
2. Combine new query with memory/context.
3. Retrieve documents using the enriched query/context.
4. Generate a response that is consistent with the conversation.

**Use when:** Conversational chatbots, customer support, tutoring, personal assistants.

**Pros**
- Handles follow-ups ("its population", "that policy") naturally.
- Reduces repetitive explanations.
- More personalized, human-like interaction.

**Cons**
- Higher processing/storage cost than stateless RAG.
- Risk of carrying stale or incorrect memory forward.
- Requires privacy, retention, and data-deletion controls.

## 3. Agentic RAG

![Agentic RAG diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766407856/blog/Agentic_RAG_bc913668a1.png)

**What it is:** RAG where an agent plans retrieval/actions, uses tools, evaluates results, and iterates until it has enough evidence.

**How it works:**
1. Break the task into sub-questions/steps.
2. Decide which source/tool to query (vector search, web, SQL, APIs, etc.).
3. Retrieve and inspect evidence.
4. Check if the question is answered; if not, refine and search again.
5. Synthesize a final grounded response.

**Use when:** Legal research, financial analysis, incident investigations, multi-source enterprise questions.

**Pros**
- Good for multi-step reasoning and research workflows.
- Can choose tools/sources dynamically.
- Better on complex questions than single-pass retrieval.

**Cons**
- Higher latency and token/tool cost.
- Harder to build, debug, and evaluate (needs trajectory evals).
- Needs guardrails: iteration caps, allowed tools, approvals for writes.

## 4. Graph RAG

![Graph RAG diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766407964/blog/Graph_RAG_b6ffce03d4.png)

**What it is:** RAG that uses a knowledge graph (entities and relationships) to retrieve connected facts, not just similar text chunks.

**How it works:**
1. Extract entities/relationships from documents into a graph (or use an existing graph).
2. Map the query to entities/relations.
3. Traverse the graph to find connected nodes and supporting documents.
4. Use retrieved graph context + text evidence for generation.

**Use when:** Investigations, compliance, biomedical/enterprise knowledge bases, questions like "how is X related to Y?".

**Pros**
- Captures relationships and multi-hop connections.
- Can surface relevant context even when exact keywords differ.
- Useful for explainable "why these things are connected" answers.

**Cons**
- Knowledge graph construction and entity resolution are expensive.
- Graph quality and freshness become critical dependencies.
- Slower and more operationally complex than basic vector RAG.

See also: [[FDE/Phase8/KnowledgeGraph|Knowledge Graph]].

## 5. Self-RAG

![Self-RAG diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766408107/blog/Self_RAG_44c6d5034a.png)

**What it is:** RAG that critiques its own retrieval and generation, deciding when to retrieve, whether evidence supports the answer, and when to revise.

**How it works:**
1. Interpret/rewrite the query if needed.
2. Retrieve candidate evidence.
3. Generate a draft answer.
4. Self-evaluate: is retrieval relevant? is the answer supported?
5. Retrieve again or revise if confidence/support is weak.

**Use when:** Ambiguous questions, high-accuracy Q&A, systems where unsupported answers are costly.

**Pros**
- Catches weak retrieval or unsupported drafts before responding.
- Improves robustness on vague or incomplete queries.
- Adds a quality-control loop.

**Cons**
- Extra model calls increase cost and latency.
- Can become overly cautious and abstain.
- Needs clear stopping criteria to avoid loops.

## 6. Branched RAG

![Branched RAG diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766407874/blog/Branched_RAG_a2d1bf0ffd.png)

**What it is:** RAG that explores multiple interpretations or sub-queries in parallel, then synthesizes/selects the best answer.

**How it works:**
1. Generate multiple plausible query branches/interpretations.
2. Retrieve evidence for each branch.
3. Draft or score candidate answers.
4. Compare/synthesize into a final response.

**Use when:** Open-ended research, market analysis, product comparisons, questions with multiple valid angles.

**Pros**
- Covers more of a complex question.
- Less likely to miss important aspects.
- Useful when the initial query is underspecified.

**Cons**
- More coordination and synthesis complexity.
- Can overwhelm users if not filtered/ranked well.
- Higher compute cost due to parallel branches.

## 7. Multimodal RAG

![Multimodal RAG diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766408011/blog/Multimodal_RAG_2c097525a4.png)

**What it is:** RAG over multiple modalities (text, images, audio, video, charts, tables, PDFs).

**How it works:**
1. Ingest and represent different content types (text chunks, image embeddings/captions, transcripts, table extracts).
2. Retrieve relevant items across modalities.
3. Provide multimodal evidence to a multimodal model (or a text model with extracted descriptions).
4. Generate an answer grounded in the retrieved media.

**Use when:** Technical manuals with diagrams, medical imaging + notes, video/document analysis, product catalogs.

**Pros**
- Can answer questions that require visual or audio evidence.
- Provides richer, more complete context.
- Useful for real-world documents that are not text-only.

**Cons**
- Harder to parse, index, and evaluate across modalities.
- Requires more storage and processing power.
- Quality depends on extraction/representation of non-text content.

## 8. Adaptive RAG

![Adaptive RAG diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766407850/blog/Adaptive_RAG_60242702c1.png)

**What it is:** RAG that classifies the query and chooses a strategy (no retrieval, single-pass, iterative, or tool/agent path) based on complexity.

**How it works:**
1. Analyze the query (simple fact, multi-hop, ambiguous, out-of-scope).
2. Route to the appropriate retrieval/generation path.
3. Optionally escalate if confidence is low.
4. Learn from feedback/evals to improve routing.

**Use when:** Assistants handling mixed workloads, customer support with both simple and complex tickets.

**Pros**
- Balances speed and depth.
- Avoids over-spending on easy questions.
- Can improve relevance by matching strategy to query type.

**Cons**
- Routing logic adds system complexity.
- Early routing mistakes can send queries down the wrong path.
- Needs evaluation data for calibration.

## 9. Speculative RAG

![Speculative RAG diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766408118/blog/Speculative_RAG_4c1f083ea9.png)

**What it is:** RAG that anticipates likely follow-up needs and prefetches or drafts in parallel to reduce latency.

**How it works:**
1. Analyze the current query and conversation state.
2. Predict likely follow-up questions or needed evidence.
3. Prefetch documents / draft candidate responses in the background.
4. Use prefetched results when the user asks the predicted follow-up.

**Use when:** Real-time chat, autocomplete/search assistants, high-traffic support systems.

**Pros**
- Lower perceived latency.
- Smoother conversational flow.
- Helpful for exploratory, multi-turn sessions.

**Cons**
- Wasted compute when predictions are wrong.
- Risk of surfacing irrelevant prefetched context.
- More moving parts (caching, invalidation, prediction quality).

## 10. Corrective RAG

![Corrective RAG diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766407915/blog/Corrective_RAG_fa0994f373.png)

**What it is:** RAG that evaluates retrieved evidence quality and triggers corrective actions (re-query, broader search, fallback) when evidence is weak.

**How it works:**
1. Retrieve initial documents.
2. Score/evaluate relevance and support.
3. If evidence is poor/ambiguous, rewrite query, search again, or use fallback sources.
4. Generate only after evidence passes a quality threshold.

**Use when:** Legal, policy, medical, and enterprise settings where wrong answers are expensive.

**Pros**
- Filters out weak retrieval before generation.
- Improves reliability and faithfulness.
- Adds explicit quality control.

**Cons**
- Additional retrieval/evaluation steps add latency.
- Can loop if thresholds are poorly tuned.
- Higher computational cost.

## 11. Modular RAG

![Modular RAG diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766408007/blog/Modular_RAG_f45a20e140.png)

**What it is:** A composable RAG architecture where retrieval, reranking, memory, routing, generation, and evaluation are independent modules.

**How it works:**
1. Split the pipeline into modules (query processor, retriever, reranker, generator, evaluator, memory, etc.).
2. Configure modules per use case.
3. Swap or upgrade modules without rebuilding the whole system.
4. Add specialized modules (web search, SQL tool, graph retriever) as needed.

**Use when:** Production AI platforms, multi-domain products, teams iterating on RAG components independently.

**Pros**
- Highly customizable and extensible.
- Easy to optimize/replace individual components.
- Supports hybrid and agentic patterns.

**Cons**
- More integration and orchestration complexity.
- Requires clear interfaces, observability, and evals per module.
- Can become over-engineered for simple use cases.

## 12. Naive RAG

![Naive RAG diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766408015/blog/Naive_RAG_2535319547.png)

**What it is:** The simplest RAG paradigm: one retrieval pass, no query optimization, no reranking, no self-check.

**How it works:**
1. Convert query to a basic search/embedding.
2. Retrieve top-k chunks.
3. Stuff them into the prompt.
4. Generate an answer.

**Use when:** Prototypes, demos, small corpora, baseline for evaluation.

**Pros**
- Very simple to build.
- Fast and low cost.
- Good baseline to measure improvements against.

**Cons**
- Weak on ambiguous or multi-part questions.
- No retrieval verification or answer grounding checks.
- Often retrieves irrelevant chunks.

## 13. Advanced RAG

![Advanced RAG diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766407852/blog/Advanced_RAG_9b806ab383.png)

**What it is:** RAG with pre-retrieval and post-retrieval optimizations to improve retrieval quality and grounded generation.

**How it works:**
1. **Pre-retrieval:** query rewriting/expansion, better chunking, metadata-aware indexing.
2. **Retrieval:** hybrid search (dense + BM25), filters.
3. **Post-retrieval:** reranking, context compression/selection, citation formatting.
4. **Generation/eval:** structured prompts, faithfulness checks, retries/fallbacks.

**Use when:** Most real production RAG systems.

**Pros**
- Significantly better relevance than naive RAG.
- Handles complex questions more reliably.
- Offers practical control points for quality.

**Cons**
- More components to tune and monitor.
- Higher latency/cost than naive RAG.
- Requires evaluation datasets to tune properly.

## 14. HyDE (Hypothetical Document Embeddings)

![HyDE diagram](https://res.cloudinary.com/meilisearch/image/upload/v1766407997/blog/Hy_De_c9bf688f29.png)

**What it is:** A query-transformation technique that generates a hypothetical answer/document, embeds it, then retrieves real documents similar to that hypothetical answer.

**How it works:**
1. LLM generates a hypothetical answer to the user query.
2. Embed the hypothetical answer (not just the raw query).
3. Retrieve real documents close to that embedding.
4. Generate the final answer using retrieved real documents.

**Use when:** Short/vague queries, domains where semantic intent matters more than keyword overlap.

**Pros**
- Can improve recall when the original query lacks detail.
- Focuses on semantic meaning rather than literal term matching.
- Useful in technical or specialized corpora.

**Cons**
- Hypothetical answer may be wrong and bias retrieval.
- Extra generation step adds latency/cost.
- Harder to debug why retrieval drifted.

## 15. RAPTOR RAG (Recursive Abstractive Processing for Tree-Organized Retrieval)

![RAPTOR tree structure](https://res.cloudinary.com/meilisearch/image/upload/v1790086468/blog/raptor-rag-tree-structure.png)

**What it is:** A hierarchical RAG method that organizes chunks into a tree of clustered summaries, so retrieval can use both high-level abstractions and fine-grained details.

**How it works:**
1. **Chunk documents:** split source documents into chunks (fixed, recursive, or semantic chunking).
2. **Embed chunks:** convert chunks into vectors (leaf nodes).
3. **Cluster similar chunks:** group related chunks (e.g., UMAP + Gaussian Mixture Models for soft clustering).
4. **Summarize clusters:** use an LLM to summarize each cluster into a parent node.
5. **Build recursively:** repeat clustering/summarization upward until a compact tree is formed.
6. **Retrieve:** query across tree levels (collapsed-tree retrieval) or traverse top-down, then generate an answer from selected nodes.

![RAPTOR index pipeline](https://res.cloudinary.com/meilisearch/image/upload/v1790086471/blog/raptor-rag-index-pipeline.png)

**Use when:** Long documents, knowledge bases where answers span multiple sections/documents, and queries that need both "big picture" and detail.

**Pros**
- Handles multi-document, multi-hop context better than flat chunk retrieval.
- Balances abstract summaries with detailed leaf evidence.
- Can improve accuracy for long-document question answering.

**Cons**
- Expensive to build (many embeddings + summarization calls).
- Summary errors can propagate up the tree.
- Needs rebuilding/reindexing strategy for frequently changing data.
- Overkill for simple single-fact queries.

## How to Choose

- Start with **Naive RAG** as a baseline and instrument evaluation.
- Move to **Advanced RAG** (hybrid search + reranking + metadata filters) for most production systems.
- Use **Modular RAG** when you need pluggable components and multiple retrieval strategies.
- Add **Adaptive/Corrective/Self-RAG** when query quality varies or accuracy requirements are high.
- Use **Agentic RAG** only when the task truly needs multi-step tool use and iteration.
- Use **Graph RAG** when relationships between entities are central to the question.
- Use **Multimodal RAG** when evidence lives in images/audio/video/tables, not just text.
- Consider **HyDE** as a retrieval tactic for vague queries, but measure it against normal query embeddings.
- Use **RAPTOR RAG** for long, multi-document corpora where questions need both summary-level and detail-level evidence.

## FDE Checklist

- Define the baseline and eval set before adding complexity.
- Log retrieved chunk IDs, scores, prompt version, and model output.
- Enforce access control at retrieval time.
- Return citations to source chunks.
- Add cost/latency budgets for iterative patterns (Agentic/Self/Corrective/Branched).

## Related

- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/Vector Embeddings and Search|Vector Embeddings and Search]]
- [[FDE/Phase8/AI Architecture|AI Architecture]]
- [[FDE/Phase8/Agentic Workflows|Agentic Workflows]]
- [[FDE/Phase8/KnowledgeGraph|Knowledge Graph]]
- [[FDE/Phase8/AI SDLC and Evals|AI SDLC and Evals]]

---
> [← RAG](RAG.md) | [↑ FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)
