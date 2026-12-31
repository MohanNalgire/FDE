# Vector Embeddings and Search

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.6 · Unit 2 (Embeddings, Chunking & Search Foundations)](../syllabus/Phase8b.md#86-stage-6--rag-systems--vector-search-week-26).

Embeddings and semantic search let retrieval match **meaning**, not just keywords. Retrieval quality caps most RAG products; hybrid search plus reranking is usually the highest-return improvement.

## 1. Embeddings: The Foundation

Embeddings transform words, sentences, or documents into **dense numerical vectors** in a high-dimensional space (typically 256–1024 dimensions). Unlike one-hot encoding (vocabulary-sized and sparse), embeddings compress meaning into a compact dense vector.

- **Semantic meaning:** similar concepts land close together ("dog" and "puppy").
- **Compositional properties:** vectors can be combined algebraically — classic analogy `King − Man + Woman ≈ Queen`.
- **Dimensionality:** much smaller than vocabulary size while retaining semantic structure.
- **Contextual understanding:** modern contextual embeddings give the same word different vectors depending on usage.

![[Embeddings and Cosine Similarity.excalidraw]]

**Quick example (Sentence Transformer):**

```python
from sentence_transformers import SentenceTransformer
import numpy as np

model = SentenceTransformer('all-MiniLM-L6-v2')
sentences = ["The cat sat on the mat", "A feline rested on the rug"]
emb = model.encode(sentences)

cos = np.dot(emb[0], emb[1]) / (np.linalg.norm(emb[0]) * np.linalg.norm(emb[1]))
print(f"Similarity: {cos:.4f}, dimension: {emb.shape[1]}")
```

## 2. Cosine Similarity

Cosine similarity measures the cosine of the angle between two vectors, returning a score from **−1 to 1**:

$$\text{cosine}(A,B) = \frac{A \cdot B}{\|A\|\,\|B\|}$$

- **1** = same direction (very similar), **0** = orthogonal (unrelated), **−1** = opposite.
- Example: `[3, 4]` vs `[4, 3]` → ≈ `0.96`.
- Normalized embeddings make cosine similarity equivalent to a dot product, which is fast at scale.

## 3. Vector Databases & ANN Search

Traditional databases cannot efficiently run similarity search over high-dimensional vectors. Vector databases use **Approximate Nearest Neighbor (ANN)** indexes that trade perfect recall for large speed gains.

| Index | Mechanism | Strength | Trade-off |
|---|---|---|---|
| **HNSW** (Hierarchical Navigable Small World) | Layered graph for greedy navigation | Very fast, high recall | Memory-heavy graph links |
| **IVF** (Inverted File Index) | Partition vectors into clusters, coarse-to-fine search | Good scale/cost balance | Recall depends on probed clusters |
| **PQ** (Product Quantization) | Compress vectors into short codes | Large memory savings | Approximation loss in distance |

![[Vector Indexing HNSW IVF PQ.excalidraw]]

**Performance perspective** (illustrative latency from the source article; measure on your own data):

| Index | 1M vectors | 10M vectors | 100M vectors |
|---|---:|---:|---:|
| Brute force | ~1000 ms | ~10000 ms | ~100000 ms |
| HNSW | ~10 ms | ~15 ms | ~25 ms |
| IVF | ~20 ms | ~30 ms | ~45 ms |
| PQ | ~15 ms | ~25 ms | ~40 ms |

## 4. Word2Vec: The Building Blocks

Word2Vec (2013) established the core techniques behind modern embeddings:

- **CBOW (Continuous Bag of Words):** predict a target word from surrounding context words.
- **Skip-gram:** predict surrounding context words from a target word.
- **Negative sampling:** update only a small subset of weights per step, making training feasible.
- **Context windows:** capture local relationships by considering nearby words.
- **Emergent properties:** learns analogies and relations without explicit programming.

Newer contextual models supersede Word2Vec for most production use, but its principles remain foundational.

![[Word2Vec CBOW and Skip-gram.excalidraw]]

## 5. Chunking & Text Normalization

- **Semantic chunking:** ~500–1000 tokens per chunk with 10–20% overlap for unstructured text; structure-aware chunking for contracts, tables and code.
- **Case folding, Unicode normalization, stop words, stemming, lemmatization:** lexical normalization for search analyzers.
- **Recall/precision trade-off:** choose analyzers per language/corpus; distinct from LLM sub-word tokenization (see [Tokenization, Context Windows and Parameters](Tokenization%2C%20Context%20Windows%20and%20Parameters.md)).

## 6. From Vector Search to RAG

1. **Offline:** chunk documents → generate embeddings → store vectors + metadata in the vector index.
2. **Online:** embed the user query → similarity search for top-k chunks (optionally filter by permissions).
3. **Generate:** build the prompt from query + retrieved context → LLM produces a grounded answer with citations.

![[Vector Search to RAG Flow.excalidraw]]

## 7. Indexing, Retrieval & Hybrid Search

- **BM25** keyword search for exact terms, IDs and rare tokens.
- **Reranking:** cross-encoder retrieve ~50 candidates, rerank to the top 5.
- **Hybrid retrieval:** parallel dense + keyword results fused with Reciprocal Rank Fusion (RRF).
- **Metadata filtering and access control:** per-tenant / per-department filters enforced at query time.

## 8. Performance & Scalability (FDE Lens)

- **System design:** distributed serving, caching frequent queries, load balancing, sharding.
- **Optimization:** vector quantization, batching, asynchronous updates, lazy loading, query-result caching.
- **Metrics:** query latency (ms), throughput (QPS), recall/latency trade-off, resource cost.
- **Evaluation:** recall@k, MRR, nDCG on a labeled query set; evaluate retrieval before blaming the generator.

## 9. Vector Store Selection

- **pgvector** default under ~5M vectors when PostgreSQL already exists.
- **Qdrant** for latency-critical, metadata-heavy filtering; **Pinecone** when the customer prefers zero-ops SaaS (namespace isolation, cost vs. control trade-off).
- **FAISS** (in-process ANN), **Chroma** (local/dev), **Weaviate** (schema'd hybrid search, managed option) — choose by ops model, hybrid-search need and scale.

## 10. FDE Framing

- Citations back to source chunks are a product requirement, not a nice-to-have.
- Choose managed vs. self-hosted on residency, budget and ops ownership, not novelty.
- Hybrid search + reranking = highest-return improvements; tune retrieval with measured evals.

## Related

- [RAG](RAG.md)
- [RAG Comparisons](RAG%20Comparisons.md)
- [Augmentation Surfaces](Augmentation%20Surfaces.md)
- [Knowledge Graph](KnowledgeGraph.md)
- [Data Ingestion and Cleaning](Data%20Ingestion%20and%20Cleaning.md)
- [Tokenization, Context Windows and Parameters](Tokenization%2C%20Context%20Windows%20and%20Parameters.md)
- [Phase 8.8 · AI Architecture](../syllabus/Phase8b.md#88-stage-8--ai-architecture-week-29)

## References

- Sushant Gaurav, [Understanding Vector Search and LLMs: From Embeddings to RAG Systems](https://sushantgaurav57.medium.com/understanding-vector-search-and-llms-from-embeddings-to-rag-systems-ea45fe63d89a) (Medium, Dec 29, 2024) — basis for this note's embeddings, cosine similarity, vector indexing, Word2Vec, and RAG flow sections.
- [Phase 8.6 syllabus](../syllabus/Phase8b.md#86-stage-6--rag-systems--vector-search-week-26)
