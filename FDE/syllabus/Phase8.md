# Phase 8: AI Engineering

> ← Phase 7 | ↑ FDE Index | Phase 9 →

- This phase is split into three parts: Phase 8A (8.1–8.4), Phase 8B (8.5–8.9), and Phase 8C (8.10–8.15).
    
- Use **AI Engineering** (Chip Huyen) as the primary end-to-end guide for modern applied AI, then go deeper with the specialized books per stage.
    

## Book-Guided Coverage Map

### Part A — Phase 8A: AI Foundations & Data Pipeline (8.1–8.4)

|Stage|Primary Book(s)|What to Take from the Book|
|---|---|---|
|8.1 Foundations|AIMA (Russell & Norvig); Huyen Ch. 1–2|AI landscape, ML basics, problem framing, probabilistic thinking; how foundation models changed AI engineering.|
|8.2 Deep Learning & Transformers|Raschka (full); Jurafsky SLP3 (neural/transformer/LM chapters); AIMA (deep learning chapters)|From-scratch transformer mechanics (Raschka); linguistic/LM foundations (Jurafsky); conceptual breadth (AIMA).|
|8.3 Data Ingestion & Cleaning|Huyen (dataset engineering, data quality)|Data-centric AI, source handling, quality, and pipeline concerns for production AI.|
|8.4 Labeling & Active Learning|Huyen (dataset engineering, annotation)|Annotation guidelines, data augmentation, active learning, and data flywheel.|

### Part B — Phase 8B: LLM Apps, RAG & Architecture (8.5–8.9)

|Stage|Primary Book(s)|What to Take from the Book|
|---|---|---|
|8.5 Language Model, LLM, Prompting & Knowledge Augmentation|Huyen (language models, prompt engineering, model selection, structured outputs, knowledge augmentation)|LM/LLM fundamentals, tokenization, context windows, sampling, prompting, structured outputs, provider adapters, RAG/CAG/KAG/Zero-Indexing decisions.|
|8.6 RAG Systems & Vector Search|Huyen (RAG, retrieval); Jurafsky SLP3 (embeddings/information retrieval)|RAG concepts, paradigms and pipeline; chunking, embeddings, retrieval, reranking, hybrid search, vector stores, evaluation.|
|8.7 Tool Calling, MCP & Agent Workflows|Huyen (agents, tool use); Alammar & Grootendorst (tools, MCP, workflows)|Function calling, tool design, planning, memory, MCP, agent workflows.|
|8.8 AI Architecture|Huyen (architecture, evaluation, inference, finetuning decisions); AIMA (search/planning/reasoning)|RAG vs fine-tuning vs long context, routing, system design trade-offs, defensible ADRs.|
|8.9 Model Customization|Huyen (finetuning, dataset engineering); Raschka (pretraining/finetuning/alignment)|LoRA/QLoRA, SFT/DPO/RLHF, data curation, evaluation, serving.|

### Part C — Phase 8C: Agentic Systems, AI SDLC & Production RAG (8.10–8.15)

|Stage|Primary Book(s)|What to Take from the Book|
|---|---|---|
|8.10 Gen AI, AI Agent & Agentic AI: Architecture and SDLC|Alammar & Grootendorst (reasoning, memory, multi-agent concepts); AIMA (agents/search/planning); Huyen (compound AI systems)|Gen AI compound architecture and GLOE, Agent = Model + Harness and agent lifecycle, agentic architectures, orchestration, governance and assurance.|
|8.11 AI Agentic Workflows|Alammar & Grootendorst (full, hands-on patterns); Huyen (agents)|ReAct, planning/reflection, tool use, MCP, multi-agent patterns, memory, evaluation, production concerns.|
|8.12 AI SDLC|Huyen (evaluation, deployment, monitoring, feedback)|Eval-driven development, release/rollback, monitoring, governance, AI product lifecycle.|
|8.13 Connectors, Plugins & Copilot Extensions|Huyen (tool use/agents); Alammar & Grootendorst (MCP/tools)|Connector contracts, MCP servers, tool/action safety, lifecycle, integration patterns.|
|8.14 Real-Time Multimodal & Voice AI|Huyen (multimodal/production considerations); Jurafsky SLP3 (speech/dialogue)|Streaming STT/TTS, latency, multimodal inputs, speech/dialogue foundations.|
|8.15 Production RAG Systems Engineering|Huyen (RAG, evals, deployment); Jurafsky SLP3 (retrieval/embeddings); Phase 8.3/8.6/8.11 notes|End-to-end production RAG: ingestion, embeddings/indexing, retrieval/reranking, orchestration, evals, security, deployment.|