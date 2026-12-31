# Phase 8A: AI Foundations & Data Pipeline

> [← Phase 7](Phase7.md) | [↑ Phase 8](Phase8.md) | [↑ FDE Index](../../README.md) | [Phase 8B →](Phase8b.md)

- Part A of [Phase 8: AI Engineering](Phase8.md) (coverage map).
- Stages 8.1–8.4: foundations, deep learning, data ingestion/cleaning, and labeling.

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.1 Stage 1 · AI Engineering Foundations (Week 21)

> **Why:** Required for every FDE - you cannot set a baseline, judge a model claim, or defend an AI decision without ML literacy; depth needed is working intuition plus honest evaluation, not research-level math.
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
> **Book reference:** AIMA (Russell & Norvig) - foundations of AI, search/logic/probability/ML overview; Chip Huyen, *AI Engineering* Ch. 1-2 - from ML to foundation models and AI engineering mindset.

------------------------------------------------------------------------
### UNIT 1: AI Landscape & Core Concepts

- **1.1 AI, ML, DL and generative AI landscape**
	- 1.1.1 What is AI — [AI](../Phase8/AI.md), [Types of AI](../Phase8/Types%20of%20AI.md)
	- 1.1.2 What is ML — [Machine Learning](../Phase8/Machine%20Learning.md)
	- 1.1.3 What is DL — [Deep Learning](../Phase8/Deep%20Learning.md)
	- 1.1.4 What is generative AI / foundation models — [Generative AI](../Phase8/Generative%20AI.md)
	- 1.1.5 Where LLMs sit — [LLM](../Phase8/LLM.md)
- **1.2 AI models: algorithms vs. models** — [AI Models](../Phase8/AI%20Engineering%20Foundations.md)
- **1.3 Math for AI** — [Math for AI](../Phase8/AI%20Engineering%20Foundations.md)

------------------------------------------------------------------------
### UNIT 2: ML Workflow & Evaluation

- **2.1 Data manipulation** — [Data Manipulation](../Phase8/AI%20Engineering%20Foundations.md)
- **2.2 ML problem framing** — [Machine Learning](../Phase8/Machine%20Learning.md)
- **2.3 Generative vs. discriminative models** — [Generative AI](../Phase8/Generative%20AI.md), [Predictive AI](../Phase8/Predictive%20AI.md)
- **2.4 Classical ML with scikit-learn** — [Machine Learning](../Phase8/Machine%20Learning.md)
- **2.5 Model evaluation, validation and metrics** — [AI SDLC and Evals](../Phase8/AI%20SDLC%20and%20Evals.md), [Machine Learning](../Phase8/Machine%20Learning.md)
- **2.6 FDE application** — [AI Engineering Foundations](../Phase8/AI%20Engineering%20Foundations.md)

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.2 Stage 2 · Deep Learning and Transformers (Week 22)

> **Why:** Required for any FDE working with LLMs - you cannot debug, defend or price a model choice you don't understand beneath the API; depth needed is architecture literacy and hands-on small-model work, not pretraining at scale.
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
> **Book reference:** Sebastian Raschka, *Build a Large Language Model (From Scratch)* - tokenization, attention, GPT architecture, pretraining, finetuning; Jurafsky & Martin, *SLP3* - neural nets, transformers, pretrained LMs; AIMA - deep learning background.

------------------------------------------------------------------------
### UNIT 1: Neural Network & Training Fundamentals

- **1.1 Neural network fundamentals**
	- 1.1.1 Tensors
	- 1.1.2 Layers
	- 1.1.3 Activation functions
	- 1.1.4 Loss functions
	- 1.1.5 Forward pass
	- 1.1.6 Backpropagation
	- 1.1.7 Optimizers
	- 1.1.8 Learning rate
- **1.2 Training engineering**
	- 1.2.1 Data loaders
	- 1.2.2 Batching
	- 1.2.3 GPU utilization
	- 1.2.4 Overfitting controls (dropout, early stopping, augmentation)

------------------------------------------------------------------------
### UNIT 2: Architectures & Transformers

- **2.1 Architecture landscape**
	- 2.1.1 MLPs
	- 2.1.2 CNNs (vision)
	- 2.1.3 RNNs/LSTMs (sequence) and why attention won
	- 2.1.4 Object detection for vision (YOLO-family, bounding boxes/IoU, detection vs classification)
	- 2.1.5 Generative model families (VAEs, GANs, diffusion models, autoregressive transformers)
- **2.2 Transformers in ML**
	- 2.2.1 What is a transformer model and why it matters
	- 2.2.2 Benefits and use cases
	- 2.2.3 How transformers work (tokenization, embeddings, positional encoding, self-attention, multi-head attention, feed-forward blocks)
	- 2.2.4 Transformer types (bidirectional, GPT/generative pre-trained, autoregressive, multimodal, vision transformers)
	- 2.2.5 Transformer variants (encoder-only, decoder-only, encoder-decoder; trade-offs)

------------------------------------------------------------------------
### UNIT 3: Model Training Workflow & FDE Use

- **3.1 Model training** — [Deep Learning](../Phase8/Deep%20Learning.md)
	- 3.1.1 What is model training?
	- 3.1.2 Pretrained models and model hubs
- **3.2 Pretrained model workflows**
	- 3.2.1 Hugging Face pipelines, model hub and tokenizers
	- 3.2.2 Transfer learning and embedding extraction
	- 3.2.3 Model families in practice (Gemma/Gemini, Llama, Mistral, GPT-class)
	- 3.2.4 Framework landscape (PyTorch default; TensorFlow/Keras as secondary/read-and-port)
- **3.3 Experiment tracking**
	- 3.3.1 Weights & Biases runs, metrics and artifact versioning
- **3.4 FDE application**
	- 3.4.1 Read model cards and benchmark claims critically
	- 3.4.2 Know when to train vs. when to call an API

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.3 Stage 3 · Data Ingestion and Cleaning (Week 23)

> **Why:** Required for every customer-facing AI build - ingestion quality caps everything downstream; you must be able to build pluggable, idempotent adapters for dirty legacy data.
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
> **Book reference:** Chip Huyen, *AI Engineering* - dataset engineering, data quality, data processing for foundation models.

------------------------------------------------------------------------
### UNIT 1: Sources, Parsing & Entity/PII Handling

- **1.1 Data sources and formats for AI** — [Data Ingestion and Cleaning](../Phase8/Data%20Ingestion%20and%20Cleaning.md)
	- 1.1.1 Structured, semi-structured, unstructured formats
	- 1.1.2 Enterprise sources (document stores, warehouses, CRM/ERP, queues, object storage)
	- 1.1.3 AI ingestion vs classic ETL (layout/metadata preserved for retrieval)
	- 1.1.4 Lineage: every chunk traces to source document
- **1.2 Parsing PDFs/CSVs/HTML and Office documents**
	- 1.2.1 Layout-aware extraction (tables, headers, code blocks, forms)
	- 1.2.2 Office docs + OCR fallback for scanned documents
- **1.3 Deduplication**
	- 1.3.1 Exact-match hashing and near-duplicate detection
- **1.4 Regex/NER PII redaction**
	- 1.4.1 Masking vs. tokenization vaults (reversible de-identification)
- **1.5 Entity extraction and named-entity recognition** — [NLP](../Phase8/NLP.md)
	- 1.5.1 Named/domain entities (people, orgs, locations, dates, IDs)
	- 1.5.2 Approaches (regex/dictionaries, rule-based, ML sequence tagging, LLM typed extraction)
	- 1.5.3 Relation extraction for knowledge graphs/GraphRAG
	- 1.5.4 Confidence scores, human review, versioned entity schema
	- 1.5.5 Extraction vs redaction boundary

------------------------------------------------------------------------
### UNIT 2: Pipeline Quality, Metadata & Incremental Sync

- **2.1 Idempotent batch/stream ETL pipelines**
	- 2.1.1 Retries, checkpoints, exactly-once-by-key semantics
- **2.2 Metadata extraction**
	- 2.2.1 Source document, section heading, page number, parent chunk ID
	- 2.2.2 Citation traceability and metadata filtering downstream
- **2.3 Incremental sync from customer systems**
	- 2.3.1 Change Data Capture (CDC) with Debezium
	- 2.3.2 SFTP drops, object-storage events, queue-triggered ingestion
- **2.4 Data quality**
	- 2.4.1 Schema validation and quarantine of malformed records
	- 2.4.2 Freshness, completeness and drift checks
- **2.5 FDE application**
	- 2.5.1 Pluggable per-customer adapters; safe under retries
	- 2.5.2 Every stored row traceable to source document

------------------------------------------------------------------------
------------------------------------------------------------------------
## 8.4 Stage 4 · Data Labeling, Data Annotation & Active Learning (Week 24)

> **Why:** Required for every FDE shipping measured AI - golden sets and SME corrections are what make quality auditable; you must design the loop even if you don't run the labeling at scale.
>
> **Can ignore:** heavyweight annotation tooling at small volume - spreadsheets work until scale demands Label Studio or Argilla.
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
> **Book reference:** Chip Huyen, *AI Engineering* - data annotation, synthesis, active learning, and data-centric iteration.

------------------------------------------------------------------------
### UNIT 1: Labeling & Annotation Workflow

- **1.1 Data labeling and annotation** — [Data Labeling and Active Learning](../Phase8/Data%20Labeling%20and%20Active%20Learning.md)
	- 1.1.1 Data annotations and annotation guidelines
	- 1.1.2 Annotation types (image, video, text, audio, sensor, segmentation, 3D point cloud, intent, sentiment)
	- 1.1.3 Common challenges (sensitive data, subjective/bias interpretation, class overlap)
	- 1.1.4 SME annotation guidelines (label schema, examples, decision boundaries)

------------------------------------------------------------------------
### UNIT 2: Quality, Active Learning & Datasets

- **2.1 Inter-annotator agreement (Cohen's Kappa)**
	- 2.1.1 Disagreement triage and adjudication
- **2.2 Programmatic labeling**
	- 2.2.1 Labeling functions and weak supervision
- **2.3 Active learning feedback loops**
	- 2.3.1 Uncertainty sampling to prioritize expert time
- **2.4 Golden dataset curation**
	- 2.4.1 Representative samples, edge cases, adversarial examples
	- 2.4.2 Versioned datasets (Hugging Face Datasets, DVC)
- **2.5 Annotation quality audits**
	- 2.5.1 Spot-check re-annotation
	- 2.5.2 Label-schema evolution without breaking history
- **2.6 FDE application**
	- 2.6.1 SME corrections become a versioned data flywheel
	- 2.6.2 Respect domain-expert labeling time
