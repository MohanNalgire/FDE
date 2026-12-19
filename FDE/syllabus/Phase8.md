# Phase 8: AI Engineering

> [← Phase 7](Phase7.md) | [↑ FDE Index](../../README.md) | [Phase 9 →](Phase9.md)

- This phase is defined in detail using the reference books below.
- Use **AI Engineering** (Chip Huyen) as the primary end-to-end guide for modern applied AI, then go deeper with the specialized books per stage.

## Book-guided coverage map

| Stage                                         | Primary book(s)                                                                                     | What to take from the book                                                                                      |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| [8.1 Foundations](#81-stage-1--ai-engineering-foundations-week-21) | AIMA (Russell & Norvig); Huyen Ch. 1-2 | AI landscape, ML basics, problem framing, probabilistic thinking; how foundation models changed AI engineering. |
| [8.2 Deep Learning & Transformers](#82-stage-2--deep-learning-and-transformers-week-22) | Raschka (full); Jurafsky SLP3 (neural/transformer/LM chapters); AIMA (deep learning chapters) | From-scratch transformer mechanics (Raschka); linguistic/LM foundations (Jurafsky); conceptual breadth (AIMA). |
| [8.3 Data Ingestion & Cleaning](#83-stage-3--data-ingestion-and-cleaning-week-23) | Huyen (dataset engineering, data quality) | Data-centric AI, source handling, quality, and pipeline concerns for production AI. |
| [8.4 Labeling & Active Learning](#84-stage-4--data-labeling-data-annotation--active-learning-week-24) | Huyen (dataset engineering, annotation) | Annotation guidelines, data augmentation, active learning, and data flywheel. |
| [8.5 LLM APIs, Prompting & Structured Outputs](#85-stage-5--lm-llm-rag-llm-apis-prompting--structured-outputs-week-25) | Huyen (prompt engineering, model selection, structured outputs) | Prompting, sampling, structured output, provider/model selection trade-offs. |
| [8.6 Vector Embeddings & Search / Building RAG systems](#86-stage-6--building-rag-systems--vector-search-week-26) | Huyen (RAG, retrieval); Jurafsky SLP3 (embeddings/information retrieval) | Chunking, embeddings, retrieval, reranking, hybrid search, evaluation. |
| [8.7 Tool Calling, MCP & Agent Workflows](#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728) | Huyen (agents, tool use); Alammar & Grootendorst (tools, MCP, workflows) | Function calling, tool design, planning, memory, MCP, agent workflows. |
| [8.8 AI Architecture](#88-stage-8--ai-architecture-week-29) | Huyen (architecture, evaluation, inference, finetuning decisions); AIMA (search/planning/reasoning) | RAG vs fine-tuning vs long context, routing, system design trade-offs, defensible ADRs. |
| [8.9 Model Customization](#89-stage-9--model-customization-week-30) | Huyen (finetuning, dataset engineering); Raschka (pretraining/finetuning/alignment) | LoRA/QLoRA, SFT/DPO/RLHF, data curation, evaluation, serving. |
| [8.10 Agentic AI Concepts](#810-stage-10--agentic-ai-concepts-week-31) | Alammar & Grootendorst (reasoning, memory, multi-agent concepts); AIMA (agents/search/planning) | Agent definitions, planning, memory, reasoning under uncertainty, multi-agent coordination, safety. |
| [8.11 AI Agentic Workflows](#811-stage-11--ai-agentic-workflows-week-32) | Alammar & Grootendorst (full, hands-on patterns); Huyen (agents) | ReAct, planning/reflection, tool use, MCP, multi-agent patterns, memory, evaluation, production concerns. |
| [8.12 AI SDLC](#812-stage-12--ai-sdlc-week-33) | Huyen (evaluation, deployment, monitoring, feedback) | Eval-driven development, release/rollback, monitoring, governance, AI product lifecycle. |
| [8.13 Connectors, Plugins & Copilot Extensions](#813-stage-13--ai-connectors-plugins--copilot-extensions-week-34) | Huyen (tool use/agents); Alammar & Grootendorst (MCP/tools) | Connector contracts, MCP servers, tool/action safety, lifecycle, integration patterns. |
| [8.14 Real-Time Multimodal & Voice AI](#814-stage-14--real-time-multimodal--voice-ai-week-37) | Huyen (multimodal/production considerations); Jurafsky SLP3 (speech/dialogue) | Streaming STT/TTS, latency, multimodal inputs, speech/dialogue foundations. |
| [8.15 Production RAG Systems Engineering](#815-stage-15--production-rag-systems-engineering-capstone) | Huyen (RAG, evals, deployment); Jurafsky SLP3 (retrieval/embeddings); Phase 8.3/8.6/8.11 notes | End-to-end production RAG: ingestion, embeddings/indexing, retrieval/reranking, orchestration, evals, security, deployment. |

## 8.1 Stage 1 · AI Engineering Foundations (Week 21)

> **Why:** Required for every FDE — you cannot set a baseline, judge a model claim, or defend an AI decision without ML literacy; depth needed is working intuition plus honest evaluation, not research-level math.
>
> **Can ignore:** derivations, proofs, and advanced optimization theory; keep only intuition for linear algebra, probability and gradient descent.
>
> **Prerequisite:** Phase 1 · Stages 1–2
>
> **Core technologies (what is covered in this topic):**
> 1. Python
>    - ML scripting, model training/evaluation glue code
> 2. NumPy
>    - arrays, vectorization, linear-algebra intuition
> 3. pandas
>    - loading, cleaning, joins, group-bys for datasets
> 4. scikit-learn
>    - splits, cross-validation, baselines, metrics, regularization
> 5. Matplotlib/Seaborn
>    - exploratory analysis and metric visualization
>
> **Hands-on deliverable:** Train and evaluate a classical ML baseline (e.g., churn classifier) with proper train/validation/test splits and a metrics report.
>
> **Book reference:** AIMA (Russell & Norvig) — foundations of AI, search/logic/probability/ML overview; Chip Huyen, *AI Engineering* Ch. 1-2 — from ML to foundation models and AI engineering mindset.

- **8.1.1** AI, ML, DL and generative AI landscape
	- what is AI: [AI](../Phase8/AI.md), [Types of AI](../Phase8/Types of AI.md)
	- what is ML: [Machine Learning](../Phase8/Machine Learning.md)
	- what is DL: [Deep Learning](../Phase8/Deep Learning.md)
	- what is generative AI / foundation models: [Generative AI](../Phase8/Generative AI.md)
	- where LLMs sit: [LLM](../Phase8/LLM.md)
- **8.1.2** AI models: algorithms vs. models: [AI Models](../Phase8/AI Models.md)
- **8.1.3** Math for AI: [Math for AI](../Phase8/Math for AI.md)
- **8.1.4** Data manipulation: [Data Manipulation](../Phase8/Data Manipulation.md)
- **8.1.5** ML problem framing: [Machine Learning](../Phase8/Machine Learning.md)
- **8.1.6** Generative vs. discriminative models: [Generative AI](../Phase8/Generative AI.md), [Predictive AI](../Phase8/Predictive AI.md)
- **8.1.7** Classical ML with scikit-learn: [Machine Learning](../Phase8/Machine Learning.md)
- **8.1.8** Model evaluation, validation and metrics: [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md), [Machine Learning](../Phase8/Machine Learning.md)
- **8.1.9** FDE application: [AI Engineering Foundations](../Phase8/AI Engineering Foundations.md)

## 8.2 Stage 2 · Deep Learning and Transformers (Week 22)

> **Why:** Required for any FDE working with LLMs — you cannot debug, defend or price a model choice you don't understand beneath the API; depth needed is architecture literacy and hands-on small-model work, not pretraining at scale.
>
> **Can ignore:** training large models from scratch and low-level CUDA tuning; focus on tokenization, attention intuition and critical model-card reading.
>
> **Prerequisite:** Phase 1 · Stage 2; Phase 8 · Stage 1
>
> **Core technologies (what is covered in this topic):**
> 1. PyTorch
>     - tensors, layers, forward/backprop, training loop, GPU utilization
> 2. Hugging Face Transformers
>     - tokenizers, pretrained models, pipelines, embedding extraction
> 3. Weights & Biases
>     - experiment runs, metric tracking, artifact versioning
>
> **Hands-on deliverable:** Train and evaluate a small transformer-based text classifier in PyTorch with tracked experiments.
>
> **Book reference:** Sebastian Raschka, *Build a Large Language Model (From Scratch)* — tokenization, attention, GPT architecture, pretraining, finetuning; Jurafsky & Martin, *SLP3* — neural nets, transformers, pretrained LMs; AIMA — deep learning background.

- **8.2.1** Neural network fundamentals
	- tensors,
	- layers,
	- activation functions,
	- loss functions
	- forward pass,
	- backpropagation,
	- optimizers,
	- learning rate
- **8.2.2** Training engineering
	- data loaders,
	- batching,
	- GPU utilization
	- overfitting controls:
		- dropout,
		- early stopping,
		- augmentation
- **8.2.3** Architecture landscape
	- MLPs,
	- CNNs (vision),
	- RNNs/LSTMs (sequence) and why attention won
	- object detection for vision:
		- YOLO-family single-shot detectors,
		- bounding boxes/IoU,
		- and when detection beats classification
	- generative model families:
		- VAEs,
		- GANs,
		- diffusion models and autoregressive transformers
- **8.2.4** Transformers in ML
	- what is transformers in ML?/ What is a transformer model?
	- transformer models importance
	- benefits of transformer model
	- use cases of transformer model
	- How transformer model work?
		- tokenization,
		- embeddings,
		- positional encoding
		- self-attention,
		- multi-head attention,
		- feed-forward blocks
	- Types of transformer model
		- bidirectional transformers
		- generative pre-trained transformers
		- autoregressive transformers
		- transformers for multimodal tasks
		- vision transformers
	- transformer variants
		- encoder only
		- decoder only
		- encoder-decoder
		- encoder vs. decoder vs. encoder–decoder
- **8.2.5** Model training
	- what is model training?
	- Pretrained model
		- model hubs
			- where to find the pretrained models
	- pretrained model workflows
		- Hugging Face pipelines, model hub and tokenizers
		- transfer learning and embedding extraction
		- model families in practice:
			- Gemma (open-weights Google) alongside Gemini,
			- Llama,
			- Mistral and
			- GPT-class models
		- framework landscape:
			- PyTorch as the default,
			- TensorFlow/Keras as the other major stack (read and port a Keras model, don't maintain both)
- **8.2.6** Experiment tracking
	- Weights & Biases runs, metrics and artifact versioning
- **8.2.7** FDE application
	- read model cards and benchmark claims critically
	- know when to train vs. when to call an API

## 8.3 Stage 3 · Data Ingestion and Cleaning (Week 23)

> **Why:** Required for every customer-facing AI build — ingestion quality caps everything downstream; you must be able to build pluggable, idempotent adapters for dirty legacy data.
>
> **Can ignore:** exotic source systems until a customer has one; start with PDF/CSV/HTML/Office plus one CDC source.
>
> **Prerequisite:** Phase 1 · Stage 5; Phase 2 · Stage 1; Phase 6 · Stage 4; Phase 7 · Stage 4
>
> **Core technologies (what is covered in this topic):**
> 1. pandas
>     - tabular cleaning, schema checks, deduplication
> 2. Docling
>     - layout-aware PDF/Office parsing, tables and headings
> 3. Unstructured
>     - multi-format document loading and OCR fallback
> 4. Debezium
>     - Change Data Capture (CDC) for incremental sync
> 5. regex/NER + PII vaults
>     - redaction, reversible de-identification and entity extraction
> 6. queue/object-storage events
>     - idempotent, retry-safe ingestion triggers
>
> **Hands-on deliverable:** Build pluggable document adapters triggered by queue events that extract text, mask PII, and store rows.
>
> **Book reference:** Chip Huyen, *AI Engineering* — dataset engineering, data quality, data processing for foundation models.

- **8.3.1** Data sources and formats for AI
	- structured (tables/SQL),
	- semi-structured (JSON/CSV/XML),
	- unstructured (PDF, Office, HTML, images, audio)
	- enterprise sources: document stores, warehouses, CRM/ERP, queues, object storage
	- why AI ingestion differs from classic ETL: layout and metadata must survive into retrieval chunks
	- lineage: every chunk must trace back to its source document
- **8.3.2** Parsing PDFs/CSVs/HTML and Office documents
	- layout-aware extraction (tables, headers, code blocks, forms)
	- Office docs (Word/Excel/PowerPoint) alongside PDFs; OCR fallback for scanned documents
- **8.3.3** deduplication
	- exact-match hashing and near-duplicate detection
- **8.3.4** regex/NER PII redaction
	- masking vs. tokenization vaults (reversible de-identification)
- **8.3.5** Entity extraction and named-entity recognition
	- identify named entities (people, organisations, locations, dates, IDs) and domain-specific entities in unstructured text — see [NLP](../Phase8/NLP.md)
	- approaches: regex/dictionaries, rule-based taggers, sequence-tagging ML models and LLM-based extraction with a typed output contract
	- relation extraction: link entities into facts that feed [knowledge graphs](../Phase8/KnowledgeGraph.md) and GraphRAG (8.8.3)
	- confidence scores, human review of low-confidence extractions and a versioned entity schema
	- distinction from 8.3.4: extraction captures value from entities; redaction removes them for safety — the same pipeline often does both
- **8.3.6** idempotent batch/stream ETL pipelines
	- retries, checkpoints and exactly-once-by-key semantics
- **8.3.7** Metadata extraction
	- source document, section heading, page number, parent chunk ID
	- citation traceability and metadata filtering downstream
- **8.3.8** Incremental sync from customer systems
	- Change Data Capture (CDC) with Debezium
	- SFTP drops, object-storage events and queue-triggered ingestion
- **8.3.9** Data quality
	- schema validation and quarantine of malformed records
	- freshness, completeness and drift checks
- **8.3.10** FDE application
	- customer data arrives dirty, in legacy formats, through channels you do not control
	- adapters must be pluggable per customer and safe under retries
	- every stored row must trace back to its source document

## 8.4 Stage 4 · Data Labeling, Data Annotation & Active Learning (Week 24)

> **Why:** Required for every FDE shipping measured AI — golden sets and SME corrections are what make quality auditable; you must design the loop even if you don't run the labeling at scale.
>
> **Can ignore:** heavyweight annotation tooling at small volume — spreadsheets work until scale demands Label Studio or Argilla.
>
> **Prerequisite:** Phase 8 · Stage 3
>
> **Core technologies (what is covered in this topic):**
> 1. Label Studio / Argilla
>     - SME annotation workflows and disagreement review
> 2. Snorkel
>     - labeling functions and weak supervision
> 3. Cohen's Kappa
>     - inter-annotator agreement measurement
> 4. Hugging Face Datasets / DVC
>     - versioned golden datasets
>
> **Hands-on deliverable:** Set up an SME annotation workflow that captures human corrections on edge-case documents into a versioned dataset.
>
> **Book reference:** Chip Huyen, *AI Engineering* — data annotation, synthesis, active learning, and data-centric iteration.

- **8.4.1** Data labeling
	- data annotations
	- data annotations guidelines
	- types of data annotation
		- image annotation
		- video annotation
		- text annotation
		- audio annotation
		- sensor data annotation
		- video and image segmentation
		- 3D point cloud annotation
		- textual intent annotation
		- sentimental annotation
	- data annotation common challenges
		- Addressing the management sensitive data
		- role of subjective and bias interpretation
		- clarifying class overlap
	- SME annotation guidelines
		- clear label schemas, examples and decision boundaries
- **8.4.2** inter-annotator agreement (Cohen's Kappa)
	- disagreement triage and adjudication
- **8.4.3** programmatic labeling
	- labeling functions and weak supervision
- **8.4.4** active learning feedback loops
	- uncertainty sampling to spend expert time where it matters
- **8.4.5** Golden dataset curation
	- representative samples, edge cases and adversarial examples
	- versioned datasets (Hugging Face datasets, DVC)
- **8.4.6** Annotation quality audits
	- spot-check re-annotation
	- label-schema evolution without breaking history
- **8.4.7** FDE application
	- the customer's domain experts are the labelers; respect their time
	- corrections on edge cases become a versioned data flywheel, not one-off fixes

## 8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)

> **Why:** Required for almost every FDE engagement — reliable, provider-agnostic LLM calls with validated structured output are the basic unit of AI feature work.
>
> **Can ignore:** provider-specific quirks — keep an adapter that abstracts them; never skip output validation.
>
> **Prerequisite:** Phase 1 · Stage 5; Phase 3 · Stage 3
>
> **Core technologies (what is covered in this topic):**
> 1. OpenAI API / Anthropic API / Google Gemini API
>     - model calls, prompts, sampling parameters
> 2. Strategy pattern
>     - swappable provider adapters
> 3. Pydantic + Instructor
>     - guaranteed JSON-schema outputs and validation/retries
> 4. SSE
>     - token streaming and incremental structured parsing
>
> **Hands-on deliverable:** Build a provider-agnostic LLM adapter that classifies tickets and returns guaranteed Pydantic JSON objects.
>
> **Book reference:** Chip Huyen, *AI Engineering* — prompt engineering, model selection, sampling, structured outputs, defensive prompting.

- **8.5.1** [Language model](../Phase8/Language Model.md)
- **8.5.2** [Large language model](../Phase8/LLM.md)
	- Video walkthroughs: [LLM video references](#llm-video-references)
- **8.5.3** [Conversational AI and chatbots](../Phase8/AI Chatbots.md)
- **8.5.4** [Working of LLM](../Phase8/LLM.md)
- **8.5.5** [LLM architecture](../Phase8/LLM.md)
- **8.5.6** [Tokenization](../Phase8/Tokenization, Context Windows and Parameters.md)
- **8.5.7** [context windows](../Phase8/Tokenization, Context Windows and Parameters.md)
- **8.5.8** [temperature](../Phase8/Tokenization, Context Windows and Parameters.md)
- **8.5.9** [system prompts](../Phase8/Prompt Engineering and Structured Outputs.md)
- **8.5.10** [Strategy pattern for multi-LLM routing](../Phase8/Foundation Model Selection and Multi-LLM Routing.md)
- **8.5.11** [JSON outputs](../Phase8/Prompt Engineering and Structured Outputs.md)
- **8.5.12** [Foundation model selection](../Phase8/Foundation Model Selection and Multi-LLM Routing.md)
- **8.5.13** [Prompt engineering](../Phase8/Prompt Engineering and Structured Outputs.md)
- **8.5.14** [Structured output reliability](../Phase8/Prompt Engineering and Structured Outputs.md)
- **8.5.15** [Streaming](../Phase8/Prompt Engineering and Structured Outputs.md)
- **8.5.16** [Generative UI](../Phase8/Generative UI.md)
- **8.5.17** [Operational concerns](../Phase8/Prompt Engineering and Structured Outputs.md)
- **8.5.18** [Knowledge Augmentation in Agentic AI system](../Phase8/Knowledge Augmentation in Agentic AI system.md)
	- Ref: https://dev.to/leolanese/rag-cag-kag-and-jev-from-rag-to-agentic-ai-systems-49bh
- **8.5.19** [RAG (Retrieval-Augmented Generation)](../Phase8/RAG.md)
	- [What is RAG](../Phase8/What is RAG.md)
	- [Why RAG](../Phase8/Why RAG.md)
	- [Benefits of RAG](../Phase8/Benefits of RAG.md)
	- [Limitations of RAG](../Phase8/Limitations of RAG.md)
	- [Applications of RAG](../Phase8/Applications of RAG.md)
	- [Building RAG systems](../Phase8/Building RAG Systems.md)
	- [RAG paradigms](../Phase8/RAG Paradigms.md): 
		- Naive RAG, 
		- Advanced RAG, 
		- Modular RAG
	- RAG types / architectures: see [Types of RAG](../Phase8/Types of RAG.md)
	- [RAG pipeline and optimization](../Phase8/RAG Pipeline and Optimization.md)
		- [Chunking strategies](../Phase8/RAG Chunking Strategies.md)
		- [Query rewriting](../Phase8/RAG Query Rewriting.md)
		- [Reranking](../Phase8/RAG Reranking.md)
		- [Hybrid search RAG](../Phase8/Hybrid Search RAG.md)
		- [RAG indexing](../Phase8/RAG Indexing.md)
		- [RAG evaluation](../Phase8/RAG Evaluation.md)
		- [RAG guardrails and grounding](../Phase8/RAG Guardrails.md)
	- RAG comparisons and use cases: see [RAG Comparisons](../Phase8/RAG Comparisons.md)
		- RAG vs fine-tuning / long-context LLMs / prompt engineering
		- RAG vs CAG / KAG / MCP
		- GraphRAG vs Vector RAG
		- RAG for structured data (benefits, challenges, examples)
		- RAG for customer support / business / medical data
	- Ref: https://www.meilisearch.com/blog/tag/ai
	- Video walkthroughs: [RAG video references](#rag-video-references)
- **8.5.20** [CAG (Cache-Augmented Generation)](../Phase8/RAG Comparisons.md)
- **8.5.21** [KAG (Knowledge-Augmented Generation)](../Phase8/RAG Comparisons.md)
- **8.5.22** FDE application
	- model-agnostic adapters from day one; the model that starts an engagement rarely ships
	- the customer may prohibit certain providers; routing must be configurable
	- validate the same Pydantic schema against OpenAI, Gemini, and Anthropic before committing to a provider

## 8.6 Stage 6 · Building RAG Systems & Vector Search (Week 26)

> **Why:** Required for any FDE building RAG — retrieval quality is the usual ceiling, and hybrid search plus reranking is the highest-return fix you must be able to implement and evaluate.
>
> **Can ignore:** large-scale vector-store benchmarking — pgvector is the default until a measurement says otherwise.
>
> **Prerequisite:** Phase 2 · Stages 1, 3; Phase 8 · Stages 3, 5
>
> **Core technologies (what is covered in this topic):**
> 1. pgvector
>     - default vector storage, HNSW indexing, metadata filtering
> 2. Qdrant / Pinecone / FAISS / Chroma / Weaviate
>     - alternative store trade-offs
> 3. Cohere Rerank / cross-encoders
>     - reranking retrieved candidates
> 4. BM25 + dense embeddings + Reciprocal Rank Fusion
>     - hybrid retrieval
> 5. Full-text search engines (PostgreSQL FTS / Elasticsearch / Tantivy)
>     - inverted indexes, stemming/lemmatization and fuzzy matching
> 6. recall@k, MRR, nDCG
>     - labeled retrieval evaluation
>
> **Hands-on deliverable:** Add a vector repository adapter in pgvector to run hybrid dense + keyword search with citations.
>
> **Book reference:** Chip Huyen, *AI Engineering* — RAG architecture, retrieval algorithms, chunking, reranking; Jurafsky & Martin, *SLP3* — embeddings, vector semantics, information retrieval.

- **8.6.1** Vectors and embeddings fundamentals
	- vector: text mapped to a numeric point in semantic space
	- embeddings: learned representations where semantic similarity ≈ geometric proximity
	- dense vs sparse; dimensionality and model choice; the same text embeds differently per model
	- similarity measures: cosine (default), dot product, Euclidean; normalization
- **8.6.2** Dense embeddings
	- embedding model selection and domain evaluation
- **8.6.3** semantic chunking
	- 500–1000 tokens per chunk with 10–20% overlap for unstructured text
	- structure-aware chunking for contracts, tables and code
- **8.6.4** cosine similarity
	- vector similarity scoring on normalized embeddings; the default similarity measure for dense retrieval
- **8.6.5** HNSW indexing
	- index parameters and the recall/latency trade-off
- **8.6.6** Full-text search and inverted indexes
	- inverted index: term → postings list of document IDs; the foundation of lexical search — see [Vector Embeddings and Search](../Phase8/Vector Embeddings and Search.md)
	- query forms: phrase, wildcard, prefix, fielded and boolean queries; exact matching on identifiers, codes and names
	- fuzzy search: edit distance (Levenshtein), n-gram overlap and typo tolerance to match misspellings and name variants
	- when lexical/fuzzy search beats dense retrieval: rare terms, exact IDs, compliance lookups — complement, not competitor, to embeddings
	- ranking layer: BM25 scores lexical candidates (8.6.8) before fusion with dense results
- **8.6.7** Stemming and text normalization
	- normalization steps: case folding, Unicode normalization, stop-word removal, stemming (Porter/Snowball) and lemmatization
	- stemming is crude rule-based suffix stripping; lemmatization uses vocabulary and morphology to produce the dictionary form
	- effect on retrieval: higher recall (walk ≈ walking) but possible precision loss; choose analyzers per language and corpus
	- n-grams and compound handling for identifiers and domain jargon
	- distinct from LLM sub-word tokenization (8.5.6): one prepares lexical indexes, the other defines model cost and context
- **8.6.8** BM25 keyword search
	- lexical term-frequency/IDF matching for exact identifiers and rare terms; complement to dense retrieval
- **8.6.9** reranking
	- cross-encoder: retrieve ~50 candidates, rerank to the top 5
- **8.6.10** Hybrid retrieval
	- parallel dense + keyword search fused with Reciprocal Rank Fusion
- **8.6.11** Metadata filtering and access control
	- per-tenant / per-department filters enforced at query time
- **8.6.12** Retrieval evaluation
	- recall@k, MRR, nDCG on a labeled query set
- **8.6.13** Vector store selection
	- pgvector as the default under ~5M vectors when PostgreSQL already exists
	- Qdrant for latency-critical, metadata-heavy filtering; managed stores when the customer approves SaaS
	- Pinecone as the managed vector-DB option when the customer prefers zero-ops infra (namespace/tenant isolation, metadata filtering, cost vs. control trade-off)
	- library-first and lightweight stores: FAISS (in-process ANN index, no server), Chroma (local/dev-friendly embedded store), Weaviate (schema'd, hybrid search, managed option) — choose by ops model, hybrid-search need and scale
	- choose managed (Pinecone) vs. self-hosted (pgvector/Qdrant) on residency, budget and ops ownership, not novelty
- **8.6.14** FDE application
	- hybrid search and reranking are the highest-return improvements
	- citations back to source chunks are a product requirement, not a nice-to-have
	- choose managed (Pinecone) vs. self-hosted (pgvector/Qdrant) on residency, budget and ops ownership, not novelty

## 8.7 Stage 7 · Tool Calling, MCP & Agent Workflows (Weeks 27–28)

> **Why:** Required for FDEs building action-taking AI — agents are how AI reaches customer systems; you must know when to use them and how to keep actions safe, auditable and interruptible.
>
> **Can ignore:** heavy agent frameworks for simple chains — earn complexity from the problem.
>
> **Prerequisite:** Phase 3 · Stage 3; Phase 8 · Stages 5, 6
>
> **Core technologies (what is covered in this topic):**
> 1. MCP Python SDK / FastMCP
>     - MCP servers, tools/resources/prompts, transports
> 2. JSON-RPC
>     - MCP protocol messaging
> 3. LangGraph
>     - state machines, cycles, conditional routing, durable execution, HITL interrupts
> 4. LangChain / LlamaIndex / Pydantic AI
>     - framework-selection trade-offs
> 5. ReAct / planning / reflection / subagents
>     - agentic patterns
> 6. trajectory evals
>     - evaluating the steps, not just the answer
>
> **Hands-on deliverable:** Build a multi-step agent using the State pattern that searches docs, calls SQL tools through an MCP server, and pauses for approval. Include a trajectory eval that scores each step, not only the final answer.
>
> **Book reference:**
> 1) MCP the illustrated guide book - [MCP book](https://www.rivista.ai/wp-content/uploads/2025/12/1765468370834.pdf)
> 2) Build your first MCP server - https://eliosai.com/blog/what-is-an-mcp-server/build-your-first-mcp-server.pdf
> 3) Chip Huyen, *AI Engineering* — agents, tool use, agent evaluation; Jay Alammar & Maarten Grootendorst, *An Illustrated Guide to AI Agents* — tools, MCP, workflows.

- **8.7.1** Tool calling (function calling) fundamentals: [Tool Calling and MCP](../Phase8/Tool Calling and MCP.md)
	- tool schemas, typed arguments, model-chosen calls and tool results in the loop
	- parallel calls, error results and retry handling
- **8.7.2** Tool design and safety
	- clear names/descriptions, bounded inputs, idempotent operations
	- least privilege, approval gates for writes, audit logging and sandboxing
- **8.7.3** About MCP
	- the N×M integration problem; one protocol between hosts and servers
	- standardized discovery of tools, resources and prompts
- **8.7.4** MCP concepts: host, client, server
	- MCP host: the app the model runs in (e.g., IDE, chat app)
	- MCP client: the connector inside the host that talks to servers, one per server
	- MCP server: exposes tools, resources and prompts over the protocol
- **8.7.5** MCP layers and primitives
	- layers: data layer (JSON-RPC 2.0 messaging) over transport layer (stdio, streamable HTTP)
	- primitives: tools, resources, prompts (server); sampling, roots, elicitation (client)
- **8.7.6** MCP specification and JSON-RPC
	- initialize handshake, capability negotiation and lifecycle
	- requests, responses and notifications; versioning the spec
- **8.7.7** MCP SDK and development toolkit
	- Python SDK / FastMCP and the TypeScript SDK
	- MCP Inspector and reference servers for local debugging
- **8.7.8** MCP architecture and servers
	- local (stdio) vs. remote (HTTP) servers; authentication and deployment
	- writing, testing and shipping a first MCP server
- **8.7.9** MCP security and limitations: [MCP Security and Limitations](../Phase8/MCP Security and Limitations.md)
	- prompt injection, tool poisoning, confused deputy, token handling
- **8.7.10** MCP alternatives and protocol landscape: [MCP Alternatives and Protocol Landscape](../Phase8/MCP Alternatives and Protocol Landscape.md)
	- [Universal Tool Calling Protocol](../Phase8/Universal Tool Calling Protocol.md), [Agent2Agent Protocol](../Phase8/Agent2Agent Protocol.md), [Agent Communication Protocol](../Phase8/Agent Communication Protocol.md)
- **8.7.11** Agent workflows and state machines (LangGraph)
	- nodes/edges, cycles, conditional routing, durable execution and human-in-the-loop interrupts
- **8.7.12** Agent frameworks
	- LangGraph vs. CrewAI vs. AutoGen vs. LangChain Agents vs. Pydantic AI; framework-selection trade-offs
- **8.7.13** Agentic patterns
	- ReAct, planning, reflection and subagents
- **8.7.14** Trajectory evaluation
	- evaluating the steps, not just the answer; tool-call accuracy and cost
- **8.7.15** FDE application
	- every tool the agent can call is a security boundary; design for approval, audit and rollback
	- keep MCP servers thin adapters over customer systems with least-privilege credentials
	- earn complexity: a fixed workflow until the problem demands an agent

## 8.8 Stage 8 · AI Architecture (Week 29)

> **Why:** Required for senior/lead FDEs — architecture choices are challenged in security reviews and renewals, and ADRs are how you defend them; depth needed is the ability to compare alternatives and justify the chosen route.
>
> **Can ignore:** nothing outright in the decision framework — deep-dive only the alternatives actually in play for the engagement.
>
> **Prerequisite:** Phase 7 · Stage 4; Phase 8 · Stages 4–7
>
> **Core technologies (what is covered in this topic):**
> 1. Mermaid
>     - drawing and defending architectures/ADRs
> 2. Neo4j
>     - GraphRAG, knowledge graphs, entity/relationship modeling
> 3. LangGraph
>     - multi-agent supervisor/swarm topologies and routing
> 4. embedding routers / small LLMs
>     - intent classification, confidence thresholds, fallbacks
> 5. ADRs
>     - documented alternatives, trade-offs and rationale
>
> **Hands-on deliverable:** Draft an AI Architecture Decision Record (ADR) comparing single-agent RAG vs. multi-agent supervisor routing.
>
> **Book reference:** Chip Huyen, *AI Engineering* — evaluation, RAG vs finetuning, inference optimization, architecture trade-offs; AIMA (Russell & Norvig) — search, planning, knowledge representation, reasoning.

- **8.8.1** RAG vs. Fine-Tuning vs. Long-Context matrix
	- decision axes: freshness, data volume, style/format, latency and cost — RAG for facts, fine-tuning for behaviour, long-context for small corpora
- **8.8.2** Multi-Agent Supervisor/Swarm topologies
	- supervisor routes to specialists; peer swarm agents hand off — choose by coordination overhead and task independence
- **8.8.3** GraphRAG & knowledge graphs
	- entities/nodes, typed relationships/edges, entity resolution; metadata and semantic modeling (property graphs like Neo4j vs. RDF/triplestores)
	- graph construction/ingestion, traversal queries, semantic search and multi-hop retrieval; GraphRAG vs. vector-RAG trade-offs
	- see [Knowledge Graph note](../Phase8/KnowledgeGraph.md)
- **8.8.4** memory hierarchies
	- in-context → short-term store → long-term/episodic memory → external knowledge; what lives where and why
- **8.8.5** Capability escalation ladder
	- prompt engineering → RAG → fine-tuning → distillation
	- escalate only when the cheaper rung has plateaued
- **8.8.6** Model routing and cascading
	- small-to-frontier routing, fallbacks and cost caps
- **8.8.7** Trade-off analysis
	- latency, cost per resolution, data residency, accuracy, operability
- **8.8.8** Build vs. buy
	- AI gateway, vector store, eval platform, observability
- **8.8.9** Grounding and hallucination control
	- hallucinations: fluent but unsupported output — causes include knowledge gaps, ambiguous prompts, retrieval misses and decoding randomness
	- grounding: tie answers to retrieved/cited sources or tool results and abstain when evidence is insufficient — see [RAG](../Phase8/RAG.md)
	- techniques: retrieval with citations, "answer only from context" constraints, confidence thresholds, tool-grounded facts, verification/self-check passes
	- evaluation: faithfulness/groundedness metrics and hallucination rate on golden sets; gate releases on them (Stage 8.12)
	- FDE rule: ungrounded claims must never reach high-stakes decisions; deterministic rule gates override probabilistic reasoning (8.10.11)
- **8.8.10** Knowing when RAG hits a ceiling
	- symptoms: retrieval recall plateaus, contradictory sources, style/format mismatch — the trigger to escalate the ladder
- **8.8.11** Hybrid pattern
	- fine-tune for style and format, layer RAG for fresh facts
- **8.8.12** Intent routing: RAG vs. MCP vs. workflow — the defining hybrid-orchestration decision for an agentic platform
	- knowledge/natural-language questions → retrieve from RAG (grounded answers with citations)
	- actions or live/authoritative data → call MCP tools (read and write, with approval gates)
	- deterministic, high-volume or rule-bound requests → a fixed workflow/state machine (no LLM in the hot path)
	- classify intent with a cheap router (rules / embedding classifier / small LLM), use confidence thresholds, and fall back to clarification or human hand-off on low confidence
	- escalate along the ladder (workflow → RAG → tool/action → model) only as needed; do not over-orchestrate — earn complexity from the problem
	- record the routing decision and rationale in the ADR; keep routes configurable per client
- **8.8.13** Intent Resolver pattern (worked example: intent classification)
	- embedding-based routing and semantic-similarity matching over a labeled intent set; extract typed entities into a structured JSON contract (e.g. provider names, specialties, product codes)
	- calibrate confidence thresholds on a held-out set — raw cosine scores are not probabilities; define the abstain/clarify band explicitly
	- small-LLM fallback for low-confidence or ambiguous queries; graceful degradation to a safe default; timeout handling
	- see [Phase 20](Phase20.md) for the healthcare provider-recommendation application
- **8.8.14** Specialty/domain reasoning engine pattern (hybrid deterministic + LLM)
	- deterministic rules grounded in a domain taxonomy as the first, auditable layer; LLM reasoning only for cases the rules cannot resolve
	- multi-class handling and controlled clarification: ask one targeted question instead of guessing when several routes fit
	- structured JSON output contracts, confidence gates and fail-safe responses at every handoff
- **8.8.15** FDE application
	- architecture decisions are written as ADRs with alternatives and rationale
	- every customization proposal first shows RAG and long-context baselines
	- lead architecture across all AI layers (RAG, MCP connectors, orchestration) as the client's primary technical interface; guide offshore AI/ML and data engineers while leveraging existing client APIs to minimise custom build

## 8.9 Stage 9 · Model Customization (Week 30)

> **Why:** Conditionally required for FDEs — you may not fine-tune on every engagement, but you must know when RAG has plateaued and be able to justify or reject customization.
>
> **Can ignore:** actually training adapters until a project justifies it — the concepts and the eval gate are what matter.
>
> **Prerequisite:** Phase 1 · Stage 2; Phase 8 · Stages 4–5, 8
>
> **Core technologies (what is covered in this topic):**
> 1. Hugging Face PEFT
>     - LoRA/QLoRA adapters, rank/alpha, versioned artifacts
> 2. Unsloth
>     - memory-efficient fine-tuning runs
> 3. vLLM
>     - inference/serving of customized models
> 4. PPO / DPO tooling
>     - RLHF vs. DPO alignment concepts
> 5. Flower / TensorFlow Federated
>     - training across data silos without centralizing customer data
> 6. golden eval sets
>     - benchmark-then-ship gate for fine-tuned models
>
> **Hands-on deliverable:** Fine-tune a small open-weights model (e.g., Llama/Qwen) on your Stage 4 annotated dataset, benchmarking vs. base.
>
> **Book reference:** Chip Huyen, *AI Engineering* — finetuning, dataset engineering, inference optimization; Sebastian Raschka, *Build a Large Language Model (From Scratch)* — pretraining, finetuning, preference alignment (SFT/DPO/RLHF concepts).

- **8.9.1** Model training lifecycle fundamentals
	- pretraining vs adaptation: general base model vs task/domain-specific customization
	- SFT on instruction/response pairs; alignment via RLHF/DPO
	- checkpoints, weights and adapters: the artifact actually versioned and deployed
	- when adaptation is justified: style/format/domain behaviour prompts and RAG cannot fix
	- guardrail: eval gate before a customized model replaces the baseline
- **8.9.2** Fine-tuning strategy
	- full fine-tuning vs. PEFT; when each is justified
- **8.9.3** LoRA / QLoRA parameter-efficient fine-tuning
	- rank, alpha and target modules; adapters as versioned artifacts
- **8.9.4** Alignment: RLHF vs. DPO
	- RLHF: reward model plus PPO
	- DPO: preference pairs without a separate reward model
- **8.9.5** Synthetic dataset curation
	- deduplication, contamination checks, train/validation/test hygiene
- **8.9.6** Federated learning and privacy-preserving customization
	- training loop: local updates on each data silo/device; only weight updates, not raw data, are aggregated centrally
	- federated averaging (FedAvg), secure aggregation and differential privacy; homomorphic encryption as a heavier option
	- cross-device vs. cross-silo settings; communication rounds, stragglers and non-IID data
	- when an FDE needs it: residency or privacy rules forbid centralizing customer data
	- trade-offs: slower convergence and more orchestration vs. centralized fine-tuning; quality/privacy balance
- **8.9.7** Distillation
	- open-weight teacher only; closed-model distillation violates provider terms
- **8.9.8** Evaluation of fine-tuned models
	- benchmark against base on the golden eval set before shipping
	- watch for catastrophic forgetting
- **8.9.9** Quantization and serving
	- 4-bit/8-bit serving, vLLM inference, GPU sizing
	- when self-hosting pays off
- **8.9.10** FDE application
	- fine-tuning is rarely the first move; justify it against cost, data volume and maintenance burden
	- adapters ship behind the same eval gate as prompts
	- federated learning is a constraint-driven choice, not a default upgrade

## 8.10 Stage 10 · Agentic AI Concepts (Week 31)

> **Why:** Required for FDEs in design reviews and customer conversations — precise agent vocabulary is needed to say what an agent can/cannot do and to justify the chosen architecture.
>
> **Can ignore:** academic taxonomies and history — keep only what changes a design decision.
>
> **Prerequisite:** Phase 8 · Stages 5–8
>
> **Core technologies (what is covered in this topic):**
> 1. Mermaid
>     - agent topology and oversight diagrams
> 2. LLM APIs
>     - reasoning loop, tool calling, reflection, model fallbacks
> 3. embedding search / vector stores
>     - agent memory as retrieval
> 4. confidence calibration tools
>     - uncertainty, abstain, escalation gates
> 5. deterministic rule engines
>     - safety overrides in high-stakes domains
>
> **Hands-on deliverable:** Write a one-page agent design brief: for a customer workflow, choose an agent architecture (single vs. multi-agent) and justify it against a fixed pipeline, including a safety and oversight plan.
>
> **Book reference:** Jay Alammar & Maarten Grootendorst, *An Illustrated Guide to AI Agents* — reasoning models, memory, planning, multi-agent systems; AIMA (Russell & Norvig) — intelligent agents, search, planning, uncertainty, multi-agent foundations.

- **8.10.1** Agentic AI foundations
	- what makes a system agentic: goals, initiative, persistence, adaptation — see [Agentic AI](../Phase8/Agentic AI.md), [Agency](../Phase8/Agency.md)
	- traditional AI vs. autonomous systems vs. agentic AI — see [Automation](../Phase8/Automation.md)
	- narrow vs. general AI (weak vs. strong AI); where today's agents sit — [Narrow AI](../Phase8/Narrow AI.md), [AGI](../Phase8/AGI.md) and [ASI](../Phase8/ASI.md) are aspirational labels, not shipped capabilities
	- when an agent beats a fixed pipeline – and when it doesn't
- **8.10.2** Agent concepts and types
	- goals, planning, self-reflection, situatedness
	- agent taxonomies: reactive, deliberative, BDI, hybrid
- **8.10.3** Agent systems
	- single agent system
		- one autonomous agent works independently in its environment toward specific goals; centralised control, no peer agents — see [AI Agents](../Phase8/AI Agents.md)
		- excels at well-defined problems with minimal external interaction (recommendation, fraud detection, support triage): simpler to build, cheaper, more predictable outcomes
		- limits: one reasoning loop and one context window cap what it can tackle; no division of labour or parallelism
	- multi agent system
		- multiple autonomous, interacting agents in a shared environment that collaborate, coordinate, negotiate or compete toward individual or collective goals; control and decision-making are distributed rather than centralised — Google Cloud, *Guide to multi-agent systems*: https://cloud.google.com/discover/what-is-a-multi-agent-system
		- core components: agents (autonomous, role-specific decision-makers), the shared environment (resources, constraints, medium for indirect communication) and interaction mechanisms (message formats such as JSON/XML, transports such as HTTP/MQTT, ACLs such as FIPA ACL and KQML, coordination by bidding, voting or contract nets)
		- how it works: perception → reasoning/decision-making (an LLM acts as the agent's "brain") → action → interaction with peers → orchestration (a supervisor or graph sequences agents and routes information; frameworks: CrewAI, AutoGen, LangGraph)
		- benefits: specialised problem-solving, scalability, robustness when one agent fails, adaptability, parallelism and shared learning — see [Agentic AI](../Phase8/Agentic AI.md)
		- challenges: communication overload, emergent and unexpected behaviour, safety and data leakage between agents, high LLM/API cost, hard debugging and evaluation, and hallucination/grounding risk — needs trajectory tracing and eval gates (Stage 8.12)
		- use cases: multi-step workflows (supply chain, customer service, software development), dynamic environments (traffic, warehouses, robotics) and simulation/modelling (trading, healthcare resources, social behaviour)
		- implementation steps: define goals → design agent roles/capabilities/independence → model the environment → choose communication and coordination → integrate tools → build with a framework → test and validate → deploy and monitor
		- FDE rule: start with a single agent; add agents only when roles are genuinely separable and the extra cost, latency and failure modes are justified
- **8.10.4** Planning and task decomposition
	- classical planning: state-space search and operator schemas
	- hierarchical task networks (HTN) for decomposition
- **8.10.5** Agent memory
	- memory types: working, episodic, semantic, procedural
	- memory as a retrieval and context-engineering problem
- **8.10.6** Reasoning, uncertainty and meta-cognition
	- symbolic vs. statistical reasoning; hybrid architectures
	- decision-making under uncertainty; confidence estimation and calibration
	- self-reflection and meta-cognition as guardrail inputs
- **8.10.7** Agent architectures
	- Belief-Desire-Intention (BDI)
	- RAG as an agent architecture
	- LLM-based agent frameworks
	- symbolic vs. sub-symbolic trade-offs
	- cognitive architectures (SOAR, ACT-R) as reference models
- **8.10.8** Cognitive computing
	- what the term means: systems that emulate human reasoning, perception, learning and natural-language interaction — the older umbrella for today's AI/ML capabilities
	- characteristics: adaptive, interactive, iterative and context-aware; decision support with explanations rather than a single opaque answer
	- relation to agent concepts: cognitive architectures (SOAR, ACT-R in 8.10.7) as reference models; modern LLM agents as the current implementation of the same ambition
	- enterprise framing (Watson-style decision support) vs. generative-AI agents — what carried over and what changed
	- FDE use: translate vague "cognitive" customer requirements into concrete capabilities, data needs and eval criteria
- **8.10.9** Multi-agent coordination
	- MAS topologies, roles and coordination
	- communication, handoffs and delegation
	- game-theoretic framing of agent interaction
- **8.10.10** Safety, governance and oversight
	- value misalignment and specification gaming
	- interpretability, value learning and corrigibility
	- fairness, bias and transparency requirements
	- oversight and governance of autonomous agents
	- technical risks and mitigation
- **8.10.11** Application domains and decision safety
	- robotics, education and large-scale automation
	- autonomous vehicles and decision safety
	- high-stakes domains (healthcare, finance): deterministic rule gates that override probabilistic reasoning — e.g. red-flag detection on every interaction with emergency routing away from the normal path (see [Phase 20](Phase20.md))
- **8.10.12** Domain applications: finance, healthcare and retail
	- banking/finance: fraud detection, credit scoring, AML/KYC and document processing — with explainability and regulatory constraints
	- healthcare: clinical decision support, medical imaging, triage and patient records — with red-flag deterministic gates
	- retail: recommendation, demand forecasting, personalisation, customer service and inventory
	- cross-cutting: sensitive data, regulated approvals, human oversight, and how an FDE maps generic patterns to domain constraints
	- customer-facing deployments draw on [AI Chatbots](../Phase8/AI Chatbots.md); sequencing choices on [Ways to interact with AI](../Phase8/Ways to interact with AI.md)
- **8.10.13** FDE application
	- pick the simplest architecture that satisfies the workflow
	- map the safety and oversight topics to the customer's risk review

## 8.11 Stage 11 · AI Agentic Workflows (Week 32)

> **Why:** Required for FDEs who ship agentic features — this is the implementation layer that turns concepts into working, evaluated workflows; depth needed per project, not exhaustive mastery of every pattern.
>
> **Can ignore:** patterns outside the current project's scope — consult the catalogue per project.
>
> **Prerequisite:** Phase 8 · Stages 5–10
>
> **Core technologies (what is covered in this topic):**
> 1. Python + LLM APIs
>     - workflow loop, prompting, tool use, context engineering
> 2. MCP Python SDK
>     - MCP tools in the workflow
> 3. LangGraph / CrewAI / AutoGen / LangChain Agents
>     - orchestration framework trade-offs
> 4. RAG + rerankers
>     - agentic RAG, router/supervisor/corrective patterns
> 5. tracing / telemetry stacks
>     - trajectory evals, token/cost telemetry, drift monitoring
>
> **Hands-on deliverable:** Build a small agentic RAG assistant following the handbook's progression (simple agent → context engineering → MCP tools → multimodal RAG), recording which pattern each iteration implements and an eval result per iteration.
>
> **Book reference:** Jay Alammar & Maarten Grootendorst, *An Illustrated Guide to AI Agents* — end-to-end agent patterns, memory, MCP, multi-agent, coding agents; Chip Huyen, *AI Engineering* — agent evaluation and production considerations.

- **8.11.1** Agentic workflows vs. traditional automation
	- RPA and rule-based pipelines: static decision trees, predefined responses
	- agentic workflows: dynamic, multistep and iterative, adapting to real-time data and unexpected conditions
	- pre-planned (AOT) vs. dynamic (JIT) workflows: determinism vs. adaptability
	- when a deterministic pipeline is the right answer
- **8.11.2** The agentic workflow loop
	- understand the problem → execute steps → adaptive tool use → iterate on results → finalize and learn
	- worked example: multi-step IT troubleshooting vs. a rule-based support chatbot
- **8.11.3** Components of agentic workflows
	- LLM core and its parameters (e.g., temperature)
	- tools: external datasets, web search, APIs
	- feedback mechanisms: human-in-the-loop and agent-to-agent
	- prompt engineering: chain-of-thought, few-shot, self-reflection
	- multi-agent collaboration with specialized roles
	- integrations: data integration and orchestration frameworks (LangGraph, LangChain Agents, crewAI, AutoGen, BeeAI)
	- how the multi-agent frameworks differ: LangGraph (graph/state machine), CrewAI (role-based crews), AutoGen (conversational multi-agent), LangChain Agents (tool-driven chains) — pick per problem, not preference
- **8.11.4** The handbook's design-pattern catalogue
	- map each pattern to a concrete implementation
- **8.11.5** Implementation guidelines
	- start from the simplest pattern that works
- **8.11.6** When not to use an agent
	- cost, latency and reliability arguments against agency
- **8.11.7** Context engineering for agents
	- curate what enters the window: task state, retrieved facts, tool schemas, memory and instructions; prioritize, compact and trim to control cost and drift
- **8.11.8** Simple → advanced agentic systems
	- the agentic harness: RAG, orchestration, observability, tools and skills
- **8.11.9** Agentic RAG and multimodal agents
	- multi-agent RAG: router, supervisor and corrective RAG patterns
- **8.11.10** Deploying, monitoring and evaluating agentic systems
	- trajectory evals and production telemetry
- **8.11.11** Agent infrastructure and observability
	- agent gateways, sandboxed execution, queues and scaling
	- managed agent platforms (hosted runtimes / agent services) vs. self-hosted orchestration: control, data residency, cost and lock-in trade-offs
	- scaling agents: infrastructure scaling plus per-agent execution-environment scaling
	- monitoring agents: host and infrastructure telemetry plus the agent's internal execution environment
	- observability: traces and spans, token/cost telemetry, drift and hallucination monitoring
- **8.11.12** FDE application
	- use the pattern catalogue to justify agent architecture choices in ADRs
	- treat the handbook as a conceptual lens; validate its patterns against your Stage 7 implementation and evals

## 8.12 Stage 12 · AI SDLC (Week 33)

> **Why:** Required for every FDE — the AI lifecycle changes the SDLC (data as dependency, evals as gates, model upgrades as releases) and FDEs must speak both languages to customers.
>
> **Can ignore:** org-specific RACI details — what matters is the artifact each phase produces and the gate that blocks promotion.
>
> **Prerequisite:** Phase 8 · Stages 3–11
>
> **Core technologies (what is covered in this topic):**
> 1. GitHub Actions
>     - eval-gated CI/CD, rollout gates
> 2. RAGAS / golden sets / LLM-as-judge
>     - evaluation gates
> 3. Docker + Kubernetes + vLLM/LiteLLM
>     - served model/agent artifacts with rollback
> 4. MLflow / W&B
>     - model registry and prompt/model versioning
> 5. Kubeflow Pipelines
>     - portable, containerized ML workflows on Kubernetes
> 6. ADRs + runbooks
>     - design and handover artifacts
>
> **Hands-on deliverable:** Take your Stage 7 agent and write its full AI-SDLC delivery packet: intent spec, eval report, release plan (shadow → canary → rollout) and operational runbook.
>
> **Book reference:** Chip Huyen, *AI Engineering* — evaluation methodology, AI-as-judge, inference optimization, observability, feedback loops, and AI system design.

### UNIT 1: AI SDLC Foundations & Lifecycle

- **1.1 AI SDLC vs. classic SDLC** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.1.1 what changes: data as a dependency, probabilistic outputs, model upgrades as releases
	- 1.1.2 evals instead of unit tests; drift instead of bit-rot
- **1.2 Lifecycle phases** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.2.1 discovery and intent → data → build → evaluate → release → operate → retire
	- 1.2.2 gates between phases and who signs each one
- **1.3 Artifacts per phase** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.3.1 intent spec, data card, model card, ADR, eval report, runbook
- **1.4 Eval-driven development** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.4.1 golden sets and regression gates; eval-gated CI/CD
- **1.5 Release strategy** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.5.1 dev/staging/prod; shadow mode → canary → progressive rollout
	- 1.5.2 rollback plan for model and prompt changes
- **1.6 Responsible AI gates** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.6.1 security review, PII handling, bias and fairness checks, governance sign-off
- **1.7 Roles and RACI** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 1.7.1 FDE, ML engineer, data engineer, security, customer SME

### UNIT 2: Agentic SDLC & AI-Assisted Delivery

- **2.1 Agentic SDLC** — [AI Workflow](../Phase8/AI Workflow.md)
	- 2.1.1 agents across the dev lifecycle: spec-driven development, AI IDEs, agent review loops
	- 2.1.2 enterprise AI tools in daily delivery: GitHub Copilot / Microsoft 365 Copilot / GenAI platforms for coding, code review, documentation, analysis, and productivity workflows
	- 2.1.3 guardrails: human review, secret/PII handling, license/IP checks, and prompt/log retention policies for AI-assisted work

### UNIT 3: XOps Landscape & Operating Models

- **3.1 The XOps landscape** — [Data, AI and Specialized Domain Ops](../Phase8/Data, AI and Specialized Domain Ops.md)
	- 3.1.1 DevOps: application delivery automation — detailed in 3.2
	- 3.1.2 MLOps and ModelOps: model lifecycle and governance — detailed in 3.3
	- 3.1.3 AIOps: operations intelligence for IT incidents — detailed in 3.4
	- 3.1.4 Agentic AIOps: autonomous detection-to-resolution — detailed in 3.5
	- 3.1.5 LLMOps: LLM application runtime operations — detailed in 3.6
	- 3.1.6 GenAIOps (FMOps): generative-AI governance and multimodal operations — detailed in 3.7
	- 3.1.7 AgentOps:
		- trajectory tracing,
		- tool-call telemetry,
		- loop limits, memory state,
		- HITL gates — detailed in 3.8
	- 3.1.8 DataOps:
		- pipeline reliability,
		- lineage and RAG chunking;
	- 3.1.9 AISecOps:
		- prompt-injection defense,
		- PII redaction,
		- jailbreak guardrails,
		- RBAC tool permissions;
	- 3.1.10 AI FinOps (TokenOps):
		- token tracking,
		- dynamic model routing,
		- caching,
		- quota limits,
		- cost per resolved task
	- 3.1.11 framing: these are parallel problem spaces for different teams, not stages on one maturity curve — LogicMonitor, *Ops Explained: AIOps vs. DevOps vs. MLOps vs. Agentic AIOps*: https://www.logicmonitor.com/blog/aiops-devops-mlops-and-agentic-aiops
- **3.2 DevOps** — [DevOps](../Phase13/DevOps.md)
	- 3.2.1 what it is: cultural and technical movement joining software development and operations to build, test and deploy code reliably; CI/CD, Infrastructure as Code (IaC) and container orchestration replaced slow manual release processes
	- 3.2.2 focus area: application delivery automation; primary users: developers and DevOps engineers; core purpose: automate and accelerate code releases
	- 3.2.3 key tools: Jenkins, GitLab CI/CD, Terraform, Kubernetes
	- 3.2.4 why it matters:
		- automates the build-and-release cycle,
		- reduces errors,
		- accelerates deployments and lets teams ship with confidence and consistency
	- 3.2.5 interacts with other Ops:
		- MLOps adapts DevOps principles (CI/CD, versioning) to model workflows;
		- AIOps consumes the telemetry (metrics, events, logs, traces) that DevOps pipelines generate — but DevOps itself does not run ML workflows or manage IT incidents
	- 3.2.6 FDE lens: application-delivery automation is the baseline; AI work adds model and prompt artifacts on top of it, not a replacement for it
- **3.3 MLOps** — [MLOps](../Phase8/MLOps.md)
	- 3.3.1 what it is: disciplined build/deploy/maintain loop for custom ML models trained on the customer's own data; focus area: ML lifecycle management; primary users: ML engineers and data scientists; core purpose: deploy, monitor and retrain models
	- 3.3.2 core use cases: fraud detection, recommendation engines, demand forecasting, computer-vision quality control
	- 3.3.3 workflow: define business objective → gather structured/unstructured data → clean and transform → feature engineering → select algorithm → train and tune → deploy → monitor and retrain → scale and automate
	- 3.3.4 key components: data versioning and lineage (DVC), experiment tracking (MLflow, Weights & Biases), feature stores for consistent transforms, model registry, A/B testing for gradual rollout, drift detection with retraining triggers; typical toolchain also includes Kubeflow, TFX and SageMaker
	- 3.3.5 why it matters: keeps models accurate, stable and useful over time by making a one-off ad hoc process governed, repeatable and production-ready
	- 3.3.6 interacts with other Ops: adapts DevOps principles such as pipeline automation and versioning; supplies trained models that AIOps uses for anomaly detection — but is neither an extension of DevOps nor a prerequisite for AIOps (LogicMonitor)
	- 3.3.7 when NOT to use: API-based or pretrained-LLM work needs no feature-engineering or training infrastructure — forcing MLOps there adds weeks of needless complexity
	- 3.3.8 implementation roadmap: data versioning → experiment tracking → reproducible training pipelines → registry and deployment automation → drift/performance monitoring
	- 3.3.9 FDE lens: use it for genuine trained-model work, not by default for prompting/RAG engagements
- **3.4 AIOps** — [AIOps](../Phase16/AIOps.md)
	- 3.4.1 what it is: software platforms applying machine learning and analytics to IT operations data — focus area: IT operations and incident intelligence; primary users: IT operations, SREs and NOC teams; core purpose: reduce alert fatigue, detect anomalies and predict outages — see [Ops landscape](../Phase8/Data, AI and Specialized Domain Ops.md)
	- 3.4.2 mindset shift: from "monitor everything" to "understand what matters"; surfaces the problem and accelerates root-cause analysis, but often stops short of action — a human still decides what to do
	- 3.4.3 primary applications: anomaly detection across distributed systems, predictive maintenance, automated root-cause analysis, intelligent alert correlation/noise reduction, capacity planning and resource optimisation
	- 3.4.4 pipeline: define scope → ingest logs/metrics → preprocess/clean/normalise → select algorithm → build models → anomaly detection and RCA → automate remediation → deploy and monitor → optimise continuously
	- 3.4.5 key capabilities: correlation engines, real-time telemetry stream processing, unsupervised learning for unknown failure patterns, time-series forecasting for capacity, natural-language incident summarisation, integration with existing monitoring stacks
	- 3.4.6 AI-system signals: logs, metrics and traces from LLM calls, tools, queues and serving infrastructure; tie latency/cost/error spikes to the release or prompt version that caused them
	- 3.4.7 interacts with other Ops: ingests telemetry from DevOps-managed environments but operates independently of DevOps workflows; may use built-in, third-party or homegrown ML models without requiring an internal MLOps process
	- 3.4.8 value: cuts alert fatigue and mean time to resolution (the Medium guide reports large MTTR and false-positive reductions); enable auto-remediation gradually with human oversight
	- 3.4.9 feed incidents back into eval gates and drift monitoring
	- 3.4.10 implementation roadmap: integrate with current monitoring → baseline normal behaviour → anomaly detection on critical metrics → alert correlation → gradual auto-remediation
	- 3.4.11 FDE lens: without AIOps the customer reports the AI incident before the delivery team sees it
- **3.5 Agentic AIOps** — [AIOps](../Phase16/AIOps.md)
	- 3.5.1 what it is: the next evolution inside IT operations — context-aware, goal-driven AI agents that move from insight to autonomous action, closing the loop between detection and resolution rather than running rule-based scripts or rigid automations
	- 3.5.2 focus area: autonomous incident response; primary users: IT operations, platform teams, SREs and NOC; core purpose: automate real-time resolution and enable self-managing systems
	- 3.5.3 key capabilities: intelligent automation, safe autonomy and policy-driven guardrails
	- 3.5.4 example actions: scale resources during a traffic spike, isolate a failing microservice, rebalance workloads to optimise cost — before users notice an issue
	- 3.5.5 interacts with other Ops: extends AIOps by acting on its insights; operates on telemetry from DevOps-managed environments; may incorporate homegrown, third-party or built-in ML models — an extension of the AIOps category, not a convergence of DevOps, MLOps and AIOps
	- 3.5.6 distinct from AgentOps (3.8): Agentic AIOps automates operation of the customer's IT environment; AgentOps operates the autonomous AI product being delivered
	- 3.5.7 human role: removes repetitive low-value toil rather than replacing teams, so they spend less time firefighting and more time architecting, scaling and innovating
	- 3.5.8 FDE lens: propose guarded autonomy — scope, policy guardrails, approval gates and rollback — before letting agents act on production infrastructure
- **3.6 LLMOps** — [LLMOps](../Phase8/LLMOps.md)
	- 3.6.1 what it is: practices and tools for deploying, monitoring and maintaining LLM-powered applications — the LLM application runtime: prompts, retrieval, tokens and feedback loops
	- 3.6.2 core concerns: prompt management and evaluation, RAG pipeline quality, latency/cost/token usage, hallucination and safety guardrails, observability and feedback loops
	- 3.6.3 use cases: domain chatbots, document analysis/extraction, code assistance, semantic search
	- 3.6.4 workflow: define task → choose hosted or open-weights model → prepare context documents → prompt engineering and optional fine-tuning → integrate RAG/tools → test accuracy and bias → deploy → monitor quality and cost → detect drift and response-quality issues → iterate
	- 3.6.5 essential components: prompt versioning and A/B tests, RAG pipelines, vector database management, hallucination/factuality checks, token and cost monitoring, response-quality metrics with human feedback
	- 3.6.6 cost dimension: costs accumulate per API call — a 2,000-token prompt can cost roughly four times a 500-token one; track token patterns, compress prompts and cache aggressively
	- 3.6.7 differentiators from MLOps: no training infrastructure, prompts replace feature engineering, evaluation is partly qualitative, latency and cost per request are first-class metrics, versioning covers prompts and context rather than weights
	- 3.6.8 implementation roadmap: prompt versioning/testing → cost and token monitoring → eval framework with test cases → RAG for domain knowledge → feedback loops
	- 3.6.9 relation to GenAIOps (3.7): LLMOps owns the LLM application runtime; GenAIOps adds the wider generative surface (multimodal outputs, content safety, governance and compliance)
	- 3.6.10 FDE lens: the unit of release is prompt + retrieval + model + tools, not just code; even "simple" chatbots need this discipline from day one
- **3.7 GenAIOps (FMOps)** — [GenAIOps](../Phase8/GenAIOps.md)
	- 3.7.1 what it is: operating and governing generative-AI applications in production — the broader discipline around LLM and foundation-model applications, including multimodal output and the compliance surface
	- 3.7.2 focus areas: prompt and model versioning, evaluation and quality monitoring, safety/guardrails/compliance, cost and latency optimisation
	- 3.7.3 use cases: content-generation pipelines, multimodal generation (text, image, audio, video), enterprise generative assistants
	- 3.7.4 production concerns: multimodal serving, GPU orchestration, content-safety and moderation layers, output validation, license/IP and PII controls
	- 3.7.5 governance: quality gates before release, audit trails of prompts/models/context, regulatory and customer-policy sign-off — tied to responsible-AI gates (1.6) and AISecOps (3.1)
	- 3.7.6 differentiators from LLMOps (3.6): LLMOps centres on the LLM runtime and its feedback loops; GenAIOps centres on governing generative output at scale — moderation, provenance, multimodal serving and compliance
	- 3.7.7 implementation roadmap: eval framework with test cases → safety filters and output validation → quality monitoring → cost and latency optimisation → governance sign-off gates
	- 3.7.8 FDE lens: treat generative output as a governed artifact — version it, evaluate it, moderate it and prove compliance before release
- **3.8 AgentOps** — [Agentic Workflows](../Phase8/Agentic Workflows.md)
	- 3.8.1 what it is: operating autonomous, multi-step AI systems that choose tools and actions at runtime
	- 3.8.2 emerging applications: research agents, DevOps remediation agents, sales qualification, data-analysis agents, multi-step personal assistants
	- 3.8.3 framework: define goal → design architecture → select tools and LLM → develop logic → prompt templates and function calls → test/debug → accuracy and bias gates → deploy → monitor execution traces → trace/log and evaluate results → iterate
	- 3.8.4 unique challenges: monitoring reasoning chains and decision paths, tool-usage and failure patterns, state across long interactions, evaluating complex tasks, debugging emergent behaviour, autonomy vs. human oversight
	- 3.8.5 observability gap: conventional monitoring shows what happened, not why — AgentOps needs full execution traces (tools considered, facts retrieved, strategy changes)
	- 3.8.6 reality check: most teams do not need AgentOps yet; it becomes necessary with dynamic tool selection, unscripted multi-step planning, self-correction/retries or ambiguous goals — otherwise LLMOps is enough
	- 3.8.7 implementation roadmap: clear task boundaries and success criteria → execution tracing → HITL approval workflows → agent-specific eval metrics → rollback and recovery procedures
	- 3.8.8 FDE lens: master LLMOps before adding agency; earn AgentOps complexity from the workflow
- **3.9 Choosing the ops stack (decision framework)** — [Data, AI and Specialized Domain Ops](../Phase8/Data, AI and Specialized Domain Ops.md)
	- 3.9.1 decision tree: training a model from scratch on your own data → MLOps; using AI to manage infrastructure/operations → AIOps or Agentic AIOps if the goal is autonomous resolution; building on existing LLMs → LLMOps; governing generative/multimodal output at scale → GenAIOps; autonomous multi-step product behaviour → AgentOps
	- 3.9.2 common mismatches: applying MLOps to LLM projects (feature pipelines and training infra for API calls — weeks of waste); skipping LLMOps for "simple" chatbots (degraded answers, spiralling cost, unchecked hallucination); rushing to AgentOps before LLMOps maturity; treating the Ops areas as a maturity ladder to "graduate" through (LogicMonitor)
	- 3.9.3 evolution path: MLOps (custom prediction models) → LLMOps (LLM integration) → GenAIOps (generative governance) → AIOps (AI-managed infrastructure) → Agentic AIOps (autonomous resolution) → AgentOps (autonomous agents) — a useful investment sequence, but each area still solves a distinct problem for a distinct team
	- 3.9.4 questions to ask: what is the AI actually doing; is it training, adapting or calling a model; what are today's operational pain points; what capability is genuinely needed
	- 3.9.5 FDE lens: record the choice in the ADR and show why the simpler stack is insufficient before promoting
- **3.10 How the disciplines stack** — [Data, AI and Specialized Domain Ops](../Phase8/Data, AI and Specialized Domain Ops.md)
	- 3.10.1 foundation layer: DevOps, DataOps and AIOps; agentic extension of that layer: Agentic AIOps
	- 3.10.2 model layer: MLOps, ModelOps, LLMOps and GenAIOps
	- 3.10.3 autonomy layer: AgentOps
	- 3.10.4 cross-cutting controls: AISecOps and AI FinOps
	- 3.10.5 caveat: this stack view is a teaching aid — in practice (LogicMonitor) these are parallel problem spaces for different teams, not layers to be climbed in order
	- 3.10.6 Phase 8 owns this map; Phases 12, 15 and 16 own the security, cost and observability deep-dives

### UNIT 4: Deployment, Pipelines & DevSecOps

- **4.1 Model deployment & MLOps pipeline (hands-on)** — [MLOps](../Phase8/MLOps.md)
	- 4.1.1 model registry (MLflow/W&B), prompt/model artifact versioning, eval-gated promotion
	- 4.1.2 containerized model/agent serving (Docker/Kubernetes, vLLM/LiteLLM) with rollback
	- 4.1.3 deliverable: CI/CD pipeline that versions prompt+model, runs golden/RAGAS evals, deploys to staging → prod, and can roll back
- **4.2 Kubeflow and portable ML pipelines** — [MLOps](../Phase8/MLOps.md)
	- 4.2.1 Kubeflow Pipelines: declarative, containerized ML workflows on Kubernetes; each step is a reusable component with typed inputs/outputs
	- 4.2.2 artifacts, caching and reproducibility; lineage across data prep, training, evaluation and deployment
	- 4.2.3 related tooling: KServe for model serving, Katib for hyperparameter tuning, feature stores for reusable features
	- 4.2.4 Kubeflow vs. generic CI/CD (GitHub Actions): use a dedicated ML pipeline platform when the customer has the Kubernetes estate and MLOps maturity; avoid platform sprawl
	- 4.2.5 FDE lens: portable pipelines make handover and re-runs reproducible across client environments
- **4.3 DevSecOps** — [DevSecOps](../Phase13/DevSecOps.md)
	- 4.3.1 embed security, compliance and governance controls in every SDLC gate
	- 4.3.2 shift-left security automation: SAST/DAST, dependency and SBOM scanning, secret scanning, policy-as-code
	- 4.3.3 compliance-driven development: evidence and approvals as pipeline gates, linked to the responsible-AI gates (1.6) and AISecOps (3.1) — see [Phase 12](Phase12.md)
	- 4.3.4 no promotion without security, license/IP and governance sign-off

### UNIT 5: Emerging Tech Evaluation & FDE Application

- **5.1 Emerging-technology evaluation** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 5.1.1 maintain a tech radar (adopt / trial / assess / hold) for new AI tools, models and frameworks
	- 5.1.2 run time-boxed evaluations with explicit success criteria and a publish/decide step; avoid novelty-driven adoption
- **5.2 FDE application** — [AI SDLC and Evals](../Phase8/AI SDLC and Evals.md)
	- 5.2.1 map your engagement to the customer's SDLC gates: design review, security review, UAT, go-live
	- 5.2.2 every AI deliverable needs its eval report and runbook before handover
	- 5.2.3 measure AI-adoption impact (cycle time, defect rate, PR lead time) and publish a developer enablement playbook for the customer team
	- 5.2.4 mentor teams on AI-assisted development tools, coding copilots, automated testing and intelligent workflow automation

## 8.13 Stage 13 · AI Connectors, Plugins & Copilot Extensions (Week 34)

> **Why:** Highly required for FDEs — connectors/plugins are a common deliverable, bringing GenAI into the enterprise tools developers already use; depth needed is secure contract, auth and lifecycle, not every platform's marketplace steps.
>
> **Can ignore:** platform-specific marketplace publishing steps until a customer targets that platform.
>
> **Prerequisite:** Phase 3 · Stage 3; Phase 5 · Stages 1, 5; Phase 8 · Stages 5, 7, 12
>
> **Core technologies (what is covered in this topic):**
> 1. MCP Python SDK / FastMCP
>     - MCP connectors and tool/action servers
> 2. GitHub Copilot Extensions / Agent Skills
>     - developer-tool integrations
> 3. Microsoft 365 Copilot
>     - Graph connectors, actions, Teams manifests
> 4. OpenAI Actions / Apps SDK
>     - action/tool contracts
> 5. OAuth2/OIDC + Secret Managers
>     - scoped auth, least privilege, secret rotation
> 6. REST/GraphQL/webhooks
>     - adapter patterns behind a stable interface
>
> **Hands-on deliverable:** Build one reusable AI connector (MCP server + REST action) and expose it as a GitHub Copilot extension/skill and a Microsoft 365 Copilot/Teams-compatible action, with OAuth2, audit logs, versioned schema, and an enablement README.
>
> **Book reference:** Chip Huyen, *AI Engineering* — tool use and agent interfaces; Jay Alammar & Maarten Grootendorst, *An Illustrated Guide to AI Agents* — MCP and tool-use patterns.

- **8.13.1** Connector & extension concepts
	- AI connector vs. plugin vs. extension vs. agent skill vs. action/tool
	- manifest/schema contract (inputs, outputs, errors, auth, permissions)
	- versioning, backward compatibility, deprecation and tenant configuration
- **8.13.2** Microsoft 365 Copilot & enterprise platform integrations
	- Microsoft 365 Copilot extensibility: Graph connectors, plugins/actions, Teams message extension/agent surfaces
	- grounding on enterprise data (SharePoint/OneDrive/ServiceNow/Jira/SQL) with permission trimming
	- admin consent, tenant policies, data boundary and compliance review
- **8.13.3** GitHub Copilot extensions & developer-tool integrations
	- GitHub Copilot extensions/skills, chat participants, repo/context grounding
	- integrating AI into SDLC workflows: PR review, issue triage, docs generation, test generation, CI failure analysis
	- safe tool use: read-only by default, explicit approval for writes
- **8.13.4** Reusable connector engineering
	- REST/GraphQL/webhook/MCP adapters behind a stable domain interface
	- idempotency, retries, rate limits, pagination, DLQ/replay, schema mapping
	- connector observability: structured logs, traces, usage/cost metrics, health checks
	- FastMCP for rapid Python MCP servers; low-level SDK when custom transports/sessions are needed
	- enterprise connector targets in client estates: workflow platforms (Appian-style), ERP suites, CRM/deal platforms (DealCloud, Backstop CRM-style), data warehouses (Snowflake) and Graph DBs — apply the same auth / schema-mapping / read-vs-write-scope / least-privilege pattern to each, preferring existing APIs over custom build
	- Snowflake as an AI data platform: least-privilege roles/role-transfer, semantic layer and business metadata, structured retrieval and query-backed tools, result-to-context grounding, caching/cost governance; see [Phase 21](Phase21.md)
- **8.13.5** Security & lifecycle management
	- OAuth 2.0/OIDC, scoped tokens, least privilege, secret rotation, workload identity
	- secure credential management (vault-backed secrets, no hardcoded keys, scanning)
	- MCP server supply chain (vet, pin, scope credentials, audit tool calls): see [MCP Security and Limitations](../Phase8/MCP Security and Limitations.md)
	- integration lifecycle: sandbox → pilot → rollout, versioned releases, deprecation, support/runbook
- **8.13.6** FDE application
	- package field-built integrations as reusable core connectors, not one-off scripts
	- provide docs, sample prompts, troubleshooting, and enablement sessions for dev teams adopting the connector

## 8.14 Stage 14 · Real-Time Multimodal & Voice AI (Week 37)

> **Why:** Conditionally required for FDEs on multimodal/voice engagements — low-latency voice/vision is the product there; depth needed is streaming integration, not model training.
>
> **Can ignore:** training speech/vision models themselves — integrate providers and focus on the sub-500ms streaming pipeline.
>
> **Prerequisite:** Phase 8 · Stage 3; Phase 9 · Stage 2
>
> **Core technologies (what is covered in this topic):**
> 1. LiveKit / Pipecat
>     - real-time media transport and agent orchestration
> 2. Deepgram
>     - streaming Speech-to-Text
> 3. TTS providers
>     - low-latency speech synthesis
> 4. WebSockets / WebRTC
>     - real-time transport
> 5. barge-in logic
>     - interruption handling in the voice loop
>
> **Hands-on deliverable:** Build a sub-500ms real-time voice/vision assistant that answers queries over your knowledge base with interruption handling.
>
> **Book reference:** Chip Huyen, *AI Engineering* — multimodal and production latency considerations; Jurafsky & Martin, *SLP3* — speech, ASR/TTS, dialogue systems.

- **8.14.1** Multimodal AI fundamentals
	- modalities: text, speech/audio, images/video; "real-time" adds streaming plus low latency
	- voice pipeline: STT → LLM → TTS, with barge-in and feedback loops
	- vision in the loop: frames/images parsed and grounded into the LLM context
	- latency is the product: turn-taking expectations, time-to-first-token/byte budgets
	- FDE scope: integrate provider models and orchestrate the pipeline; do not train speech/vision models
- **8.14.2** Low-latency WebSockets / WebRTC
	- duplex transport for streaming audio/video; backpressure, reconnection and jitter handling
- **8.14.3** streaming Speech-to-Text (STT)
	- partial transcripts, endpointing, provider latency vs. accuracy trade-offs
- **8.14.4** Text-to-Speech (TTS)
	- streaming synthesis, voice consistency and time-to-first-byte budget
- **8.14.5** barge-in interruption
	- detect user speech during playback, cancel in-flight TTS and re-plan the turn
- **8.14.6** vision parsing
	- frame/screen capture, OCR and object parsing in the live loop; ground answers in what the camera sees
	- frame sampling vs. streaming video models; temporal context and event detection — see [Computer Vision](../Phase8/Computer Vision.md)
- **8.14.7** Agentic video understanding
	- video as sampled frames/clips; the agent decides when to sample, what to inspect and when to act or answer
	- temporal reasoning across frames (sequence of actions, changes, anomalies) rather than a single still image
	- latency, bandwidth and privacy trade-offs; blur or redact by default and log only what the workflow needs
	- use cases: live monitoring, visual QA and remote assistance — and where a fixed rule beats an agent
- **8.14.8** FDE application
	- integrate provider STT/TTS rather than training models; measure end-to-end latency, handle interruption safely, and ground answers in enterprise data

## 8.15 Stage 15 · Production RAG Systems Engineering (Capstone)

> **Why:** End-to-end production RAG requires combining ingestion, retrieval, generation, evaluation, security, and deployment into one reliable system.
>
> **Prerequisite:** Phase 8 · Stages 3, 5, 6, 7, 10, 11
>
> **See also:** [Building RAG Systems](../Phase8/Building RAG Systems.md), [RAG Pipeline and Optimization](../Phase8/RAG Pipeline and Optimization.md), [Data Ingestion and Cleaning](../Phase8/Data Ingestion and Cleaning.md), [Vector Embeddings and Search](../Phase8/Vector Embeddings and Search.md), [LLMOps](../Phase8/LLMOps.md), [RAG Guardrails](../Phase8/RAG Guardrails.md)

### UNIT 1: Foundations of Retrieval-Augmented Generation & Data Ingestion

- **1.1 RAG Architecture Fundamentals**
	- 1.1.1 Parametric vs. Non-Parametric Memory
	- 1.1.2 Fine-Tuning vs. RAG vs. Long-Context Windows (Trade-offs & Cost Analysis)
	- 1.1.3 End-to-End RAG Lifecycle (Offline Ingestion Pipeline vs. Online Inference Pipeline)
- **1.2 Document Parsing & Unstructured Data Extraction**
	- 1.2.1 File Format Challenges (Native PDFs, Scanned PDFs, DOCX, HTML, Markdown, CSV/JSON)
	- 1.2.2 Layout-Aware Parsing & Table Extraction (Docling, Unstructured.io, LlamaParse, PyMuPDF)
	- 1.2.3 Optical Character Recognition (OCR) & Vision-Language Model (VLM) Parsing
- **1.3 Chunking & Text Segmentation Strategies**
	- 1.3.1 Tokenization & Context Window Budgeting
	- 1.3.2 Fixed-Size & Recursive Character Splitting with Overlap
	- 1.3.3 Document-Structure-Aware Chunking (Markdown Headers, HTML Tags, Code ASTs)
	- 1.3.4 Semantic Chunking & Late Chunking
	- 1.3.5 Hierarchical Indexing: Parent-Child (Small-to-Big) & Sentence-Window Retrieval
- **1.4 Metadata Engineering**
	- 1.4.1 Structural Metadata (Source URI, Page Numbers, Section Headers, Timestamps)
	- 1.4.2 LLM-Generated Metadata (Automated Summaries, Keywords, Entity Extraction)
- **1.5 Practical Lab 1:** Building a Multi-Format Document Ingestion & Metadata Tagging Pipeline

### UNIT 2: Vector Representations, Embeddings & Vector Databases

- **2.1 Vector Space & Embedding Models**
	- 2.1.1 Dense Embeddings vs. Sparse Vectors
	- 2.1.2 Similarity Metrics: Cosine Similarity, Dot Product, and Euclidean Distance (L2)
	- 2.1.3 Embedding Model Selection & Benchmarking (MTEB Leaderboard, Dimensionality, Matryoshka Embeddings)
	- 2.1.4 Proprietary vs. Open-Weight Embeddings (OpenAI text-embedding-3, Cohere embed-v3, BGE-M3, E5)
- **2.2 Vector Indexing Algorithms**
	- 2.2.1 Exact Search (Flat / KNN) vs. Approximate Nearest Neighbor (ANN)
	- 2.2.2 Graph-Based Indexing: HNSW (Hierarchical Navigable Small World)
	- 2.2.3 Partition-Based & Compression Indexing: IVF (Inverted File Index) & Product Quantization (PQ)
- **2.3 Vector Storage Systems**
	- 2.3.1 Dedicated Vector Databases (Qdrant, Pinecone, Weaviate, Milvus)
	- 2.3.2 Relational & Hybrid Extensions (PostgreSQL + pgvector, MongoDB Atlas, Elasticsearch/OpenSearch)
	- 2.3.3 Local & Embedded Stores (ChromaDB, FAISS, LanceDB)
	- 2.3.4 Metadata Filtering Mechanics (Pre-Filtering vs. Post-Filtering)
- **2.4 Practical Lab 2:** Deploying a Vector Store with HNSW Indexing & Metadata Pre-Filtering

### UNIT 3: Advanced Retrieval & Query Optimization

- **3.1 Hybrid Search Architecture**
	- 3.1.1 Lexical / Keyword Search Mechanics (TF-IDF, BM25, SPLADE)
	- 3.1.2 Combining Dense & Sparse Results via Reciprocal Rank Fusion (RRF)
- **3.2 Query Transformation & Routing**
	- 3.2.1 Query Rewriting & Decomposition (Sub-Query Generation)
	- 3.2.2 Multi-Query Expansion
	- 3.2.3 Hypothetical Document Embeddings (HyDE) & Step-Back Prompting
	- 3.2.4 Semantic & Logical Query Routing (Vector Store vs. SQL vs. Web Search)
- **3.3 Post-Retrieval Processing & Reranking**
	- 3.3.1 Bi-Encoders vs. Cross-Encoders (Two-Stage Retrieval Architecture)
	- 3.3.2 Reranking Models & APIs (Cohere Rerank, BGE-Reranker, FlashRank)
	- 3.3.3 Context Compression & Lost-in-the-Middle Mitigation
- **3.4 GraphRAG (Knowledge Graph + Vector Retrieval)**
	- 3.4.1 Entity-Relationship Extraction & Graph Construction (Neo4j, Microsoft GraphRAG)
	- 3.4.2 Multi-Hop Reasoning over Subgraphs + Vector Chunks
- **3.5 Practical Lab 3:** Implementing Hybrid Search (BM25 + Dense) with Cross-Encoder Reranking

### UNIT 4: Orchestration Frameworks, Generation & Agentic RAG

- **4.1 RAG Orchestration Frameworks**
	- 4.1.1 Data-Centric Orchestration (LlamaIndex)
	- 4.1.2 Chain & Graph-Based Workflows (LangChain, LangGraph, Haystack)
	- 4.1.3 Full-Stack TypeScript / Web Integration (Vercel AI SDK, LangChain.js)
	- 4.1.4 Raw SDK Implementation (Building Zero-Dependency Pipelines)
- **4.2 Grounded Generation & Prompt Engineering**
	- 4.2.1 System Prompting for Strict Context Adherence & Hallucination Prevention
	- 4.2.2 Inline Source Citations & Verifiable Attribution
	- 4.2.3 Handling Unanswerable Queries & Abstention Logic
	- 4.2.4 Structured Outputs (JSON Schema / Pydantic Enforcement)
- **4.3 Conversational Memory & State Management**
	- 4.3.1 Contextualizing Follow-Up Questions (History-Aware Retrievers)
	- 4.3.2 Short-Term Session Memory vs. Long-Term User Memory
- **4.4 Agentic RAG Patterns**
	- 4.4.1 Tool-Calling Retrievers & Multi-Source Federation
	- 4.4.2 Self-Reflective RAG (Self-RAG) & Corrective RAG (CRAG)
	- 4.4.3 Human-in-the-Loop (HITL) Verification Workflows
- **4.5 Practical Lab 4:** Building a Stateful, Citation-Backed Agentic RAG Pipeline with Corrective Fallback

### UNIT 5: Evaluation, Benchmarking & LLMOps Observability

- **5.1 Evaluation Dataset Engineering**
	- 5.1.1 Curating Golden Datasets (Question, Ground-Truth Context, Ground-Truth Answer)
	- 5.1.2 Automated Synthetic Test Data Generation
- **5.2 Quantitative RAG Evaluation Metrics**
	- 5.2.1 Retrieval Metrics: Hit Rate, MRR (Mean Reciprocal Rank), NDCG, Context Precision, Context Recall
	- 5.2.2 Generation Metrics: Faithfulness (Groundedness), Answer Relevance, Answer Correctness
	- 5.2.3 LLM-as-a-Judge Frameworks (Ragas, DeepEval, TruLens)
- **5.3 Production Tracing & Observability**
	- 5.3.1 Distributed Tracing of Retrieval & Generation Spans
	- 5.3.2 Monitoring Token Usage, Cost per Query, and Time-to-First-Token (TTFT)
	- 5.3.3 Observability Platforms (Langfuse, LangSmith, Arize Phoenix, OpenTelemetry)
- **5.4 Practical Lab 5:** Setting Up Automated Ragas Evaluation & End-to-End Query Tracing

### UNIT 6: Enterprise Security, Governance & Guardrails

- **6.1 Identity & Access Control**
	- 6.1.1 Document-Level Role-Based Access Control (RBAC) & Attribute-Based Access Control (ABAC)
	- 6.1.2 Syncing Enterprise Permissions (Okta / Active Directory) into Vector Metadata
- **6.2 Data Privacy & Compliance**
	- 6.2.1 PII Detection & Redaction Pipelines (Microsoft Presidio, AWS Comprehend)
	- 6.2.2 Encryption at Rest and in Transit; Zero-Data-Retention (ZDR) LLM Endpoints
- **6.3 AI Safety & Guardrails**
	- 6.3.1 Defending Against Direct & Indirect Prompt Injection in Retrieved Documents
	- 6.3.2 Topical Guardrails & Output Moderation (NeMo Guardrails, Guardrails AI, Llama Guard)
- **6.4 Practical Lab 6:** Enforcing Multi-Tenant RBAC Filtering & Prompt Injection Guardrails

### UNIT 7: Cloud Architecture, Scaling & Production Deployment

- **7.1 Backend API & Asynchronous Ingestion Architecture**
	- 7.1.1 Streaming APIs via Server-Sent Events (SSE) (FastAPI, NestJS)
	- 7.1.2 Event-Driven Document Ingestion Workers (Celery, BullMQ, Kafka, AWS SQS)
	- 7.1.3 Change Data Capture (CDC), File Hashing (SHA-256), and Incremental Upserts/Deletions
- **7.2 Performance & Cost Optimization (FinOps)**
	- 7.2.1 Semantic Caching (Redis / GPTCache)
	- 7.2.2 Prompt Caching & Model Routing (Small Models for Routing/Grading, Large Models for Synthesis)
	- 7.2.3 Vector Quantization & Storage Tiering
- **7.3 Cloud-Native RAG Reference Architectures**
	- 7.3.1 AWS Stack: Amazon Bedrock (Models & Knowledge Bases), OpenSearch Serverless / Aurora pgvector, ECS Fargate, S3 Event Notifications
	- 7.3.2 Azure Stack: Azure AI Foundry, Azure AI Search (Hybrid + Semantic Ranker), Azure Container Apps, Blob Storage
	- 7.3.3 GCP Stack: Vertex AI, AlloyDB (pgvector) / Vertex AI Search, Cloud Run, Cloud Storage
	- 7.3.4 Self-Hosted / Private Cloud Stack: vLLM / Ollama, Qdrant, PostgreSQL, Kubernetes
- **7.4 Practical Lab 7:** Containerizing & Deploying a Full-Stack Cloud RAG Service with Semantic Caching and Async Ingestion

## References

### Core books used to define this syllabus

| Sr | Book | Author(s) | Year / edition | Publisher | Focus / best for | URL |
|---:|---|---|---|---|---|---|
| 1 | *AI Engineering: Building Applications with Foundation Models* | Chip Huyen | 2024 | O'Reilly Media | Primary guide: end-to-end modern AI systems, LLMs, RAG, fine-tuning, evaluation, inference optimization; production trade-offs such as latency, cost, AI-as-judge. Limitation: not low-level neural-net math or training from scratch. | [O'Reilly](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) |
| 2 | *An Illustrated Guide to AI Agents* | Jay Alammar, Maarten Grootendorst | 2026 | O'Reilly Media | 2026 agentic patterns, reasoning LLMs, memory, Model Context Protocol (MCP), test-time compute, planning, reflection, multi-agent systems, coding agents (visual + code). Limitation: assumes basic LLM familiarity. | [O'Reilly](https://www.oreilly.com/library/view/an-illustrated-guide/9798341662681/) · [O'Reilly Radar](https://www.oreilly.com/radar/beyond-the-book-an-illustrated-guide-to-ai-agents/) |
| 3 | *Build a Large Language Model (From Scratch)* | Sebastian Raschka | 2024 | Manning | Transformer internals, attention, tokenization, pretraining, fine-tuning and alignment in PyTorch; coding a GPT-style model step by step. Limitation: model architecture/training, not cloud deployment/RAG/multi-agent. | [Google Books/knowledge panel](https://www.google.com/search?q=Build+a+Large+Language+Model+From+Scratch+Sebastian+Raschka) |
| 4 | *Artificial Intelligence: A Modern Approach* (4th Edition) | Stuart J. Russell, Peter Norvig | 2020 / 4e | Pearson | Academic breadth: search, logic, probabilistic reasoning, planning, robotics, machine learning and NLP; standard comprehensive textbook for full-field CS fundamentals. Limitation: no post-2020 generative-AI workflows, RAG or modern agent frameworks. | [Google Books/knowledge panel](https://www.google.com/search?q=Artificial+Intelligence+A+Modern+Approach+4th+edition) |
| 5 | *Speech and Language Processing* (3rd Edition Draft, continuously updated) | Daniel Jurafsky, James H. Martin | 3e draft (updates through 2026) | Freely available online (Stanford authors) | Linguistic and algorithmic NLP foundations, transformers and LLMs; rigorous NLP/LLM theory. Limitation: academic style with heavier math and fewer production/cloud patterns. | [Online draft](https://web.stanford.edu/~jurafsky/slp3/) |

### Supporting references already integrated into the syllabus

|  Sr | Name                                                                      | Author(s) / source           | URL                                                                                              |
| --: | ------------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------ |
|   6 | The Agentic AI Handbook: Concepts, Design Patterns, and Future Directions | Kaushik Bar                  | [SSRN paper page](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5980914)                   |
|   7 | What are agentic workflows?                                               | Anna Gutowska, Cole Stryker  | https://www.ibm.com/think/topics/agentic-workflows                                               |
|   8 | Agentic AI concept map (Instagram)                                        | aifolksorg                   | https://www.instagram.com/p/DanfURUvmS6/                                                         |
|   9 | AI Agents — article series (Medium list)                                  | 0s & 1s — All About Software | https://medium.com/@0s.and.1s/list/agentic-ai-669a20b6e38b                                       |
|  10 | What is artificial intelligence (AI)?                                     | Cole Stryker, Eda Kavlakoglu | https://www.ibm.com/think/topics/artificial-intelligence                                         |
|  11 | Guide to multi-agent systems (MAS)                                        | Google Cloud                 | https://cloud.google.com/discover/what-is-a-multi-agent-system                                   |
|  12 | The Complete Guide to MLOps, AIOps, LLMOps and AgentOps                   | nraman.n6 (Medium)           | https://medium.com/@nraman.n6/the-complete-guide-to-mlops-aiops-llmops-and-agentops-544ff89e5ee1 |
|  13 | Ops Explained: AIOps vs. DevOps vs. MLOps vs. Agentic AIOps               | Margo Poda, LogicMonitor     | https://www.logicmonitor.com/blog/aiops-devops-mlops-and-agentic-aiops                           |
|  14 | Hands-On Large Language Models                                            | Jay Alammar, Maarten Grootendorst | https://rexresearch1.com/LargeLanguageModelsLibrary/HandsOn%20Large%20Language%20Models%20LanguageAlammar.pdf |
|  15 | LLM Course                                                                | Hugging Face                 | https://huggingface.co/learn/llm-course/chapter1/1                                                |
|  16 | MCP Alternatives Landscape Analysis                                       | Kord Campbell (LinkedIn)     | https://www.linkedin.com/pulse/mcp-alternatives-landscape-analysis-kord-campbell-xdigc/           |

### LLM video references

Curated video walkthroughs for the LLM material in this phase (8.2, 8.5 and 8.9). Titles and channels were checked against YouTube's oEmbed metadata.

| Sr | Level | Focus | Video (click to watch) | Channel |
|---:|---|---|---|---|
| 1 | Beginner | Visual intuition: chatbots, pretraining, RLHF and attention | [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs) | 3Blue1Brown |
| 2 | Beginner | LLM concepts, use cases, prompting and fine-tuning overview | [Introduction to Large Language Models](https://www.youtube.com/watch?v=RBzXsQHjptQ) | Google Cloud |
| 3 | Beginner | Tokens, context, sampling, training and fine-tuning end to end | [How Large Language Models (LLMs) Work - Full Explanation \| Chapter 04](https://www.youtube.com/watch?v=FCMNnOQiG-k) | Ease With Data |
| 4 | Beginner | Complete intuition: tokens → embeddings → attention → sampling | [How LLMs Actually Work? \| Tokens, Attention & Transformers \| FDE Full Course #2](https://www.youtube.com/watch?v=vZRE_jhA3Qc) | Coder Army |
| 5 | Beginner | 13-minute simple explanation of the transformer stack | [Large Language Models Explained Simply (In 13 Minutes)](https://www.youtube.com/watch?v=UgvrrHc5BRY) | The Gradient Descent |
| 6 | Intermediate | The current model landscape: GPT, Claude, Gemini, Llama, Qwen and more | [Every Large Language Model Explained in 17 Minutes!](https://www.youtube.com/watch?v=9UpLmjlDgPg) | Codist |
| 7 | Hands-on | Build GPT from scratch in code | [Let's build GPT: from scratch, in code, spelled out.](https://www.youtube.com/watch?v=kCc8FmEb1nY) | Andrej Karpathy |
| 8 | Hands-on | Long-form Python course building an LLM from scratch | [Create a Large Language Model from Scratch with Python – Tutorial](https://www.youtube.com/watch?v=UU1WVnMk4E8) | freeCodeCamp.org |
| 9 | Hands-on | Coding attention mechanisms chapter by chapter | [Build an LLM from Scratch 3: Coding attention mechanisms](https://www.youtube.com/watch?v=-Ll8DtpNtvk) | Sebastian Raschka |
| 10 | Hands-on | Full transformer implementation in PyTorch, training and inference | [Coding a Transformer from scratch on PyTorch, with full explanation, training and inference.](https://www.youtube.com/watch?v=ISNdQcPhsts) | Umar Jamil |
| 11 | Fine-tuning | SFT → RLHF → DPO concepts with a worked DPO example | [Fine-tuning LLMs on Human Feedback (RLHF + DPO)](https://www.youtube.com/watch?v=bbVoDXoPrPM) | Shaw Talebi |
| 12 | Fine-tuning | LoRA fine-tune a small model on one GPU, then evaluate it | [Fine-Tuning LLM on Custom Dataset with Single GPU (Complete Tutorial) \| Sentiment Analysis](https://www.youtube.com/watch?v=jftzWenANnw) | Venelin Valkov |
| 13 | Fine-tuning | Unsloth/Transformers fine-tuning across Gemma, Qwen, Llama, Phi and Mistral with vLLM evals | [Fine tune Gemma 3, Qwen3, Llama 4, Phi 4 and Mistral Small with Unsloth and Transformers](https://www.youtube.com/watch?v=Ik6nbAjxLk4) | Trelis Research |
| 14 | Evaluation | Unit tests, human/model evals, LLM-as-a-judge and A/B testing | [How to Systematically Setup LLM Evals (Metrics, Unit Tests, LLM-as-a-Judge)](https://www.youtube.com/watch?v=a3SMraZWNNs) | Dave Ebbelaar |

### RAG video references

Curated video walkthroughs for the RAG material in this phase (8.5.19, 8.6 and 8.11). Titles and channels were checked against YouTube's oEmbed metadata.

| Sr | Level | Focus | Video (click to watch) | Channel |
|---:|---|---|---|---|
| 1 | Beginner | RAG end-to-end with LangChain | [RAG Explained for Beginners \| Complete Flow from Documents to AI Answers \| LangChain Tutorial](https://www.youtube.com/watch?v=OiY8M_sVszY) | Durga Software Solutions |
| 2 | Beginner | RAG concepts in one sitting | [RAG Explained For Beginners](https://www.youtube.com/watch?v=_HQ2H_0Ayy0) | KodeKloud |
| 3 | Beginner | Hands-on RAG crash course with labs | [RAG Crash Course for Beginners](https://www.youtube.com/watch?v=swvzKSOEluc) | KodeKloud |
| 4 | Hands-on | Ingestion → vector DB pipeline | [Build RAG Pipeline From Scratch - Data Ingestion to Vector DB Pipeline - Part 1](https://www.youtube.com/watch?v=MykcjWPJ6T4) | Krish Naik |
| 5 | Hands-on | Full LangChain RAG build | [Retrieval Augmented Generation (RAG) with Langchain: A Complete Tutorial](https://www.youtube.com/watch?v=YLPNA1j7kmQ) | Kody Simpson |
| 6 | Hands-on | RAG over CSV/PDF with citations, hybrid search and Azure AI Search | [Python + AI: Retrieval Augmented Generation](https://www.youtube.com/watch?v=DHebceyjCbk) | Microsoft Reactor |
| 7 | Hands-on | Full RAG course for data engineers | [RAG Tutorial For Data Engineers (From ZERO To PRO)](https://www.youtube.com/watch?v=71MW5WeHdz8) | Ansh Lamba |
| 8 | Intermediate | Sparse vs. dense vs. hybrid retrieval | [Top 3 RAG Retrieval Strategies: Sparse, Dense, & Hybrid Explained](https://www.youtube.com/watch?v=r0Dciuq0knU) | IBM Technology |
| 9 | Intermediate | Survey of RAG strategies (reranking, contextual retrieval, query expansion) | [Every RAG Strategy Explained in 13 Minutes (No Fluff)](https://www.youtube.com/watch?v=tLMViADvSNE) | Cole Medin |
| 10 | Advanced | Academic tour: chunking, HNSW, BM25/DPR, rerankers, Self-RAG/CRAG | [RAG Explained: From BM25 to Agentic RAG \| Stanford CS329Z Lecture 3 with Diyi Yang](https://www.youtube.com/watch?v=psLc-46GqY0) | Stanford Online |
| 11 | Agentic | What agentic RAG adds | [What is Agentic RAG?](https://www.youtube.com/watch?v=0z9_MhcYvcY) | IBM Technology |
| 12 | Agentic | Build an agentic RAG pipeline with LangGraph + ChromaDB | [Build an Agentic RAG Pipeline with LangGraph + ChromaDB (Step-by-Step Tutorial)](https://www.youtube.com/watch?v=oo4OeE3yVBI) | AI Bites |
| 13 | Agentic | Agentic RAG + knowledge graphs template | [Introducing RAG 2.0: Agentic RAG + Knowledge Graphs (FREE Template)](https://www.youtube.com/watch?v=p0FERNkpyHE) | Cole Medin |
| 14 | Evaluation | RAGAS metrics and workflow | [RAGAS: How to Evaluate a RAG Application Like a Pro for Beginners](https://www.youtube.com/watch?v=5fp6e5nhJRk) | Mervin Praison |
| 15 | Evaluation | RAGAS on a LangChain agent | [AI Agent Evaluation with RAGAS](https://www.youtube.com/watch?v=-_52DIIOsCE) | James Briggs |
| 16 | Production | Production RAG on Google Cloud (pgvector, Beam, Cloud Run) | [How to Build a production-ready RAG AI agent](https://www.youtube.com/watch?v=Ni1P8TITtE8) | Google Cloud Tech |
| 17 | Infrastructure | RAG with OpenSearch (hybrid search, HNSW) | [RAG with OpenSearch: A Crash Course for Building RAG Applications](https://www.youtube.com/watch?v=5gNpCdqAA9I) | BigData Boutique |
