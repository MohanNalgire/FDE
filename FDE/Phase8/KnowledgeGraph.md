# Knowledge Graph

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for the Knowledge Graph / GraphRAG bullets in [Phase 8.8](../syllabus/Phase8b.md#88-stage-8--ai-architecture-week-29).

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
- **Knowledge-graph construction:** extraction from documents, ingestion pipelines, graph quality and lineage — see [Phase 8.6](../syllabus/Phase8b.md#86-stage-6--rag-systems--vector-search-week-26) for the retrieval evaluation side.

## FDE framing

- Choose graph when the client's questions are about relationships and provenance; choose vector RAG when they are about semantic similarity over text.
- Keep graph access behind permission-aware tools (see [Phase 12](../syllabus/Phase12.md)) and record the choice in an ADR (Phase 8.8).

## See also

- [Phase 8 · AI Architecture (GraphRAG)](../syllabus/Phase8b.md#88-stage-8--ai-architecture-week-29)
- [RAG note](RAG.md)
