# Phase 8: Applied AI

> [← Phase 7](Phase7.md) | [↑ FDE Index](../../README.md) | [Phase 9 →](Phase9.md)

## 8.21 Stage 21 · Data Ingestion and Cleaning (Week 21)

> **Prerequisite:** Stages 5, 6, 16, 20
> **Core technologies:** pandas, Docling, Unstructured
> **Hands-on deliverable:** Build pluggable document adapters triggered by queue events that extract text, mask PII, and store rows.

- **8.21.1** Parsing PDFs/CSVs/HTML
- **8.21.2** deduplication
- **8.21.3** regex/NER PII redaction
- **8.21.4** idempotent batch/stream ETL pipelines

## 8.22 Stage 22 · Data Labeling, Annotation & Active Learning (Week 22)

> **Prerequisite:** Stage 21
> **Core technologies:** Label Studio, Argilla, Snorkel
> **Hands-on deliverable:** Set up an SME annotation workflow that captures human corrections on edge-case documents into a versioned dataset.

- **8.22.1** SME annotation guidelines
- **8.22.2** inter-annotator agreement (Cohen's Kappa)
- **8.22.3** programmatic labeling
- **8.22.4** active learning feedback loops

## 8.23 Stage 23 · LLM APIs and Structured Outputs (Week 23)

> **Prerequisite:** Stages 5, 11
> **Core technologies:** OpenAI API, Anthropic API, Instructor
> **Hands-on deliverable:** Build a provider-agnostic LLM adapter that classifies tickets and returns guaranteed Pydantic JSON objects.

- **8.23.1** Tokenization
- **8.23.2** context windows
- **8.23.3** temperature
- **8.23.4** system prompts
- **8.23.5** Strategy pattern for multi-LLM routing
- **8.23.6** JSON outputs

## 8.24 Stage 24 · Vector Embeddings and Search (Week 24)

> **Prerequisite:** Stages 6, 8, 21, 23
> **Core technologies:** pgvector, Qdrant, Cohere Rerank
> **Hands-on deliverable:** Add a vector repository adapter in pgvector to run hybrid dense + keyword search with citations.

- **8.24.1** Dense embeddings
- **8.24.2** semantic chunking
- **8.24.3** cosine similarity
- **8.24.4** HNSW indexing
- **8.24.5** BM25 keyword search
- **8.24.6** reranking

## 8.25 Stage 25 · Tool Calling and MCP Servers (Week 25)

> **Prerequisite:** Stages 11, 23
> **Core technologies:** MCP Python SDK, JSON-RPC
> **Hands-on deliverable:** Build a local MCP server exposing your domain services as callable tools for an LLM.

- **8.25.1** JSON schema function calling
- **8.25.2** safe read/write tool execution
- **8.25.3** Model Context Protocol (MCP) server architecture

## 8.26 Stage 26 · Stateful Agent Workflows (Weeks 26–27)

> **Prerequisite:** Stages 24, 25
> **Core technologies:** LangGraph
> **Hands-on deliverable:** Build a multi-step agent using the State pattern that searches docs, calls SQL tools, and pauses for approval.

- **8.26.1** Directed cyclic graphs
- **8.26.2** state machines
- **8.26.3** conditional routing
- **8.26.4** reflection loops
- **8.26.5** human-in-the-loop interrupts

## 8.27 Stage 27 · AI Architecture (System-Level) (Week 28)

> **Prerequisite:** Stages 20, 24, 26
> **Core technologies:** Mermaid, LangGraph, Neo4j (GraphRAG)
> **Hands-on deliverable:** Draft an AI Architecture Decision Record (ADR) comparing single-agent RAG vs. multi-agent supervisor routing.

- **8.27.1** RAG vs. Fine-Tuning vs. Long-Context matrix
- **8.27.2** Multi-Agent Supervisor/Swarm topologies
- **8.27.3** GraphRAG
- **8.27.4** memory hierarchies

## 8.28 Stage 28 · Fine-Tuning & Model Customization (Week 29)

> **Prerequisite:** Stages 22, 23, 27
> **Core technologies:** Hugging Face PEFT, Unsloth, OpenAI Fine-Tuning
> **Hands-on deliverable:** Fine-tune a small open-weights model (e.g., Llama/Qwen) on your Stage 22 annotated dataset and benchmark vs. base.

- **8.28.1** LoRA / QLoRA parameter-efficient fine-tuning
- **8.28.2** DPO alignment
- **8.28.3** synthetic dataset curation
- **8.28.4** knowing when RAG hits a ceiling
