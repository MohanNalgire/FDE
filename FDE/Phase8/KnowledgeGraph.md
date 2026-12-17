# Knowledge Graph

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for the Knowledge Graph / GraphRAG bullets in [[FDE/syllabus/Phase8#8.8 Stage 8 · AI Architecture (Week 29)|Phase 8.8]].

## What a knowledge graph adds

A knowledge graph stores **entities** (nodes), **relationships** (edges) and **metadata/properties** explicitly, so retrieval can follow connections rather than only match vector similarity. Use it when relationships matter more than raw text similarity.

## Core concepts

- **Entities / nodes:** typed things (people, providers, products, documents, concepts).
- **Relationships / edges:** typed, directed links between entities; multi-hop traversal.
- **Metadata & semantic modeling:** properties on nodes/edges, schemas/ontologies, taxonomies; property graphs (Neo4j) vs. RDF/triplestores and SPARQL.
- **Entity resolution:** dedupe and link records that refer to the same real-world entity.

## Retrieval patterns

- **Graph queries / traversal:** Cypher-style multi-hop queries; graph + metadata filtering for access control.
- **Semantic search over graphs:** combine embeddings with graph structure; retrieve subgraphs as grounded context.
- **GraphRAG vs. vector RAG:** graph excels at connected, relational questions; vector RAG at broad unstructured similarity. Hybrid patterns use both.
- **Knowledge-graph construction:** extraction from documents, ingestion pipelines, graph quality and lineage — see [[FDE/syllabus/Phase8#8.6 Stage 6 · Vector Embeddings and Search (Week 26)|Phase 8.6]] for the retrieval evaluation side.

## FDE framing

- Choose graph when the client's questions are about relationships and provenance; choose vector RAG when they are about semantic similarity over text.
- Keep graph access behind permission-aware tools (see [[FDE/syllabus/Phase12|Phase 12]]) and record the choice in an ADR (Phase 8.8).

## See also

- [[FDE/syllabus/Phase8#8.8 Stage 8 · AI Architecture (Week 29)|Phase 8 · AI Architecture (GraphRAG)]]
- [[FDE/Phase8/RAG|RAG note]]
