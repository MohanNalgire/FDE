# Phase 5: Applied AI, Multimodal & Rapid Prototyping (Weeks 21–31)

## 5.21 Stage 21 · Data Ingestion and Cleaning (Week 21)

> **Prerequisite:** Stages 5, 6, 16, 20
> **Core technologies:** pandas, Docling, Unstructured
> **Hands-on deliverable:** Build pluggable document adapters triggered by queue events that extract text, mask PII, and store rows.

- **5.21.1** Parsing PDFs/CSVs/HTML
- **5.21.2** deduplication
- **5.21.3** regex/NER PII redaction
- **5.21.4** idempotent batch/stream ETL pipelines

## 5.22 Stage 22 · Data Labeling, Annotation & Active Learning (Week 22)

> **Prerequisite:** Stage 21
> **Core technologies:** Label Studio, Argilla, Snorkel
> **Hands-on deliverable:** Set up an SME annotation workflow that captures human corrections on edge-case documents into a versioned dataset.

- **5.22.1** SME annotation guidelines
- **5.22.2** inter-annotator agreement (Cohen's Kappa)
- **5.22.3** programmatic labeling
- **5.22.4** active learning feedback loops

## 5.23 Stage 23 · LLM APIs and Structured Outputs (Week 23)

> **Prerequisite:** Stages 5, 11
> **Core technologies:** OpenAI API, Anthropic API, Instructor
> **Hands-on deliverable:** Build a provider-agnostic LLM adapter that classifies tickets and returns guaranteed Pydantic JSON objects.

- **5.23.1** Tokenization
- **5.23.2** context windows
- **5.23.3** temperature
- **5.23.4** system prompts
- **5.23.5** Strategy pattern for multi-LLM routing
- **5.23.6** JSON outputs

## 5.24 Stage 24 · Vector Embeddings and Search (Week 24)

> **Prerequisite:** Stages 6, 8, 21, 23
> **Core technologies:** pgvector, Qdrant, Cohere Rerank
> **Hands-on deliverable:** Add a vector repository adapter in pgvector to run hybrid dense + keyword search with citations.

- **5.24.1** Dense embeddings
- **5.24.2** semantic chunking
- **5.24.3** cosine similarity
- **5.24.4** HNSW indexing
- **5.24.5** BM25 keyword search
- **5.24.6** reranking

## 5.25 Stage 25 · Tool Calling and MCP Servers (Week 25)

> **Prerequisite:** Stages 11, 23
> **Core technologies:** MCP Python SDK, JSON-RPC
> **Hands-on deliverable:** Build a local MCP server exposing your domain services as callable tools for an LLM.

- **5.25.1** JSON schema function calling
- **5.25.2** safe read/write tool execution
- **5.25.3** Model Context Protocol (MCP) server architecture

## 5.26 Stage 26 · Stateful Agent Workflows (Weeks 26–27)

> **Prerequisite:** Stages 24, 25
> **Core technologies:** LangGraph
> **Hands-on deliverable:** Build a multi-step agent using the State pattern that searches docs, calls SQL tools, and pauses for approval.

- **5.26.1** Directed cyclic graphs
- **5.26.2** state machines
- **5.26.3** conditional routing
- **5.26.4** reflection loops
- **5.26.5** human-in-the-loop interrupts

## 5.27 Stage 27 · AI Architecture (System-Level) (Week 28)

> **Prerequisite:** Stages 20, 24, 26
> **Core technologies:** Mermaid, LangGraph, Neo4j (GraphRAG)
> **Hands-on deliverable:** Draft an AI Architecture Decision Record (ADR) comparing single-agent RAG vs. multi-agent supervisor routing.

- **5.27.1** RAG vs. Fine-Tuning vs. Long-Context matrix
- **5.27.2** Multi-Agent Supervisor/Swarm topologies
- **5.27.3** GraphRAG
- **5.27.4** memory hierarchies

## 5.28 Stage 28 · Fine-Tuning & Model Customization (Week 29)

> **Prerequisite:** Stages 22, 23, 27
> **Core technologies:** Hugging Face PEFT, Unsloth, OpenAI Fine-Tuning
> **Hands-on deliverable:** Fine-tune a small open-weights model (e.g., Llama/Qwen) on your Stage 22 annotated dataset and benchmark vs. base.

- **5.28.1** LoRA / QLoRA parameter-efficient fine-tuning
- **5.28.2** DPO alignment
- **5.28.3** synthetic dataset curation
- **5.28.4** knowing when RAG hits a ceiling

## 5.29 Stage 29 · Zero-to-One Rapid Prototyping Sprints (Week 30)

> **Prerequisite:** Stages 23, 26
> **Core technologies:** Cursor, Claude Code, SQLite, FastAPI
> **Hands-on deliverable:** Complete a timed 48-hour hackathon sprint delivering a working end-to-end POC from a raw client sample dataset.

- **5.29.1** Time-boxed 48-hour MVP scoping
- **5.29.2** ruthless scope cutting (mocking vs. building)
- **5.29.3** spec-driven coding (intent.md, CLAUDE.md)

## 5.30 Stage 30 · Interactive Frontend UI (Week 31)

> **Prerequisite:** Stages 11, 26, 29
> **Core technologies:** Streamlit or React + TypeScript
> **Hands-on deliverable:** Build a web interface that streams agent reasoning steps in real time and links to cited chunks.

- **5.30.1** Server-Sent Events (SSE) token streaming
- **5.30.2** chat state management
- **5.30.3** rendering markdown tables and source citations

## 5.31 Stage 31 · Real-Time Multimodal & Voice AI (Week 32)

> **Prerequisite:** Stages 23, 30
> **Core technologies:** LiveKit / Pipecat, Deepgram, WebSockets
> **Hands-on deliverable:** Build a sub-500ms real-time voice/vision assistant that answers queries over your knowledge base with interruption handling.

- **5.31.1** Low-latency WebSockets / WebRTC
- **5.31.2** streaming Speech-to-Text (STT)
- **5.31.3** Text-to-Speech (TTS)
- **5.31.4** barge-in interruption
- **5.31.5** vision parsing
