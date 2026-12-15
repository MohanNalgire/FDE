---
epoch: 1797285641348
mode: agent
backendId: opencode
sessionId: "ses_d896e3e87ffevpdliWctXkZTa2"
model: '{"baseModelId":"opencode/big-pickle","effort":null}'
tags:
  - copilot-conversation
topic: "Linked notes for FDE index"
usage: '{"usedTokens":61762,"contextWindow":200000,"updatedAt":1797290480567}'
---

**user**: i want to create notes in only FDE folder with the open file index so create proper linked pages for index in FDE folder
<!-- copilot-message {"notes":["FDE/index.md"]} -->
[Timestamp: 2026/12/15 03:30:41]

**ai**: Updated [[FDE/index|index]] to use consistent wikilinks and created linked starter notes for every index item in the `FDE` folder only.

**Changed files (script-created/updated; no diff preview for script writes):**
- `FDE/index.md` (updated structure/links)
- `FDE/AI.md` (filled empty)
- `FDE/AI Agents.md` (filled empty)
- `FDE/Agentic AI.md`
- `FDE/Language Model.md`
- `FDE/LLM.md`
- `FDE/RAG.md`
- `FDE/AI Chatbots.md`
- `FDE/Design Architecture.md`
- `FDE/Design Patterns.md`
- `FDE/Microservices.md`
- `FDE/Microservices Patterns.md`
- `FDE/Microservice Architectures.md`
- `FDE/API.md`
- `FDE/API Architectures.md`
- `FDE/API Types.md`
- `FDE/REST.md`
- `FDE/GraphQL.md`
- `FDE/gRPC.md`
- `FDE/Cloud.md`
- `FDE/Multi-Cloud.md`
- `FDE/Azure.md`
- `FDE/GCP.md`
- `FDE/AWS.md`
- `FDE/DevOps.md`
- `FDE/DevSecOps.md`
- `FDE/GitOps.md`
- `FDE/SysOps.md`
- `FDE/NoOps.md`
- `FDE/CloudOps.md`
- `FDE/FinOps.md`
- `FDE/Pipeline.md`
- `FDE/Data, AI and Specialized Domain Ops.md`
- `FDE/DataOps.md`
- `FDE/MLOps.md`
- `FDE/AIOps.md`
- `FDE/GenAIOps.md`
- `FDE/LLMOps.md`
- `FDE/NetOps.md`
- `FDE/BizOps.md`
- `FDE/Software Engineer.md`
- `FDE/Software Architecture.md`
- `FDE/Software Product Engineer.md`
- `FDE/Platform Engineer.md`
- `FDE/Solution Engineer.md`
- `FDE/SDLC.md`
- `FDE/Enterprise Software Architecture.md`
- `FDE/AI Workflow.md`
- `FDE/Automation.md`
- `FDE/Augmentation.md` (filled empty)
- `FDE/Agency.md` (filled empty)

**Left unchanged (already had content):** `FDE/Types of AI.md`, `FDE/Ways to interact with AI.md`.
<!-- copilot-message {"tools":["read (read): FDE/index.md","glob (search)","read (read): FDE/AI.md","read (read): FDE/AI Agents.md","read (read): FDE/Automation.md","read (read): FDE/Ways to interact with AI.md","read (read): FDE/Types of AI.md","read (read): FDE/Augmentation.md","read (read): FDE/Agency.md","edit (edit): FDE/index.md","@' import os base = r\"FDE\" notes = { \"AI.md\": \"\"\"# AI Artificial Intelligence (AI) is the field of building systems that can perform tasks that normally require human intelligence, such as reasoning, learning, perception, and language understanding. ## Key Ideas - **Goal:** Make machines perform cognitive tasks. - **Core methods:** Rules, machine learning, deep learning, and foundation models. - **Related:** [[Types of AI]], [[AI Agents]], [[Agentic AI]], [[Language Model]] ## Common Applications - [[AI Chatbots]] - Recommendation systems - Computer vision and speech recognition - Automation and decision support \"\"\", \"AI Agents.md\": \"\"\"# AI Agents An AI agent is a system that can perceive context, reason, and take actions to achieve a goal. ## Core Components - **Goal/Task:** What the agent is trying to accomplish. - **Perception/Input:** Data, prompts, or environment signals. - **Reasoning/Planning:** Decides next steps. - **Tools/Actions:** APIs, code, search, or workflows it can use. - **Memory/State:** Keeps context across steps. ## Related - [[Agentic AI]] - [[AI Workflow]] - [[Ways to interact with AI]] \"\"\", \"Agentic AI.md\": \"\"\"# Agentic AI Agentic AI refers to AI systems that can plan, take actions, use tools, and adapt over multiple steps to achieve a goal with limited human intervention. ## Characteristics - Goal-driven behavior - Multi-step planning and execution - Tool use (APIs, search, code, systems) - Feedback loops and self-correction - Human oversight for high-stakes decisions ## Related - [[AI Agents]] - [[Agency]] - [[AI Workflow]] \"\"\", \"Language Model.md\": \"\"\"# Language Model A language model is an AI model trained to understand and generate human language by predicting tokens based on context. ## Types - Statistical language models (n-gram) - Neural language models - Large Language Models ([[LLM]]) ## Common Uses - Text generation and summarization - Question answering - Code generation - Chat interfaces ([[AI Chatbots]]) \"\"\", \"LLM.md\": \"\"\"# LLM A Large Language Model (LLM) is a language model trained on large amounts of text (and sometimes other data) to perform a wide range of language tasks. ## Key Concepts - **Tokens:** Units of text the model processes. - **Context window:** How much input the model can consider at once. - **Prompting:** Instructions and context given to the model. - **Fine-tuning / adaptation:** Customizing behavior for specific tasks. ## Related - [[Language Model]] - [[RAG]] - [[LLMOps]] - [[AI Chatbots]] \"\"\", \"RAG.md\": \"\"\"# RAG Retrieval-Augmented Generation (RAG) is a pattern where a model retrieves relevant information from external sources and uses it to generate a grounded response. ## How It Works 1. User asks a question. 2. System retrieves relevant documents/data. 3. Retrieved context is added to the prompt. 4. [[LLM]] generates an answer using that context. ## Benefits - More up-to-date and domain-specific answers - Reduces hallucinations by grounding responses - Can cite sources ## Related - [[AI Agents]] - [[AI Workflow]] \"\"\", \"AI Chatbots.md\": \"\"\"# AI Chatbots AI chatbots are conversational systems that interact with users through text or voice to answer questions, complete tasks, or provide support. ## Types - Rule-based chatbots - LLM-powered chatbots - [[RAG]]-based chatbots - Agentic chatbots ([[AI Agents]]) ## Use Cases - Customer support - Internal knowledge assistants - Sales and onboarding - IT/helpdesk automation \"\"\", \"Design Architecture.md\": \"\"\"# Design Architecture Design architecture defines the high-level structure of a system, its components, and how they interact. ## Key Concerns - Components and responsibilities - Communication and data flow - Scalability, reliability, and security - Trade-offs and constraints ## Related - [[Design Patterns]] - [[Software Architecture]] - [[Microservice Architectures]] - [[API Architectures]] \"\"\", \"Design Patterns.md\": \"\"\"# Design Patterns Design patterns are reusable solutions to common software design problems. ## Common Categories - **Creational:** Factory, Builder, Singleton - **Structural:** Adapter, Facade, Proxy - **Behavioral:** Strategy, Observer, Command ## Related - [[Design Architecture]] - [[Microservices Patterns]] - [[Software Architecture]] \"\"\", \"Microservices.md\": \"\"\"# Microservices Microservices are an architectural style where an application is built as a collection of small, independent services that communicate over APIs. ## Characteristics - Independently deployable services - Owned by small teams - Loosely coupled, highly cohesive - Decentralized data management ## Trade-offs - **Pros:** Scalability, flexibility, independent deployment - **Cons:** Operational complexity, distributed-system challenges ## Related - [[Microservice Architectures]] - [[Microservices Patterns]] - [[API]] \"\"\", \"Microservices Patterns.md\": \"\"\"# Microservices Patterns Microservices patterns are common solutions to recurring problems in microservice-based systems. ## Common Patterns - **API Gateway:** Single entry point for clients - **Service Discovery:** Locate services dynamically - **Circuit Breaker:** Prevent cascading failures - **Saga:** Manage distributed transactions - **CQRS:** Separate read and write models - **Strangler Fig:** Incremental migration from monolith ## Related - [[Microservices]] - [[Microservice Architectures]] - [[Design Patterns]] \"\"\", \"Microservice Architectures.md\": \"\"\"# Microservice Architectures Microservice architectures describe how microservices are structured, deployed, and integrated within a system. ## Key Elements - Service boundaries and domain ownership - Inter-service communication ([[API]], messaging) - Data per service - Observability and resilience - Deployment and orchestration ## Related - [[Microservices]] - [[Microservices Patterns]] - [[Cloud]] - [[DevOps]] \"\"\", \"API.md\": \"\"\"# API An API (Application Programming Interface) is a contract that allows software systems to communicate with each other. ## Key Concepts - **Endpoint:** A specific URL/function exposed by the API. - **Request/Response:** How clients and servers exchange data. - **Authentication:** Verifies identity (API keys, OAuth, etc.). - **Rate limits:** Controls usage. ## Related - [[API Types]] - [[API Architectures]] - [[REST]] - [[GraphQL]] - [[gRPC]] \"\"\", \"API Architectures.md\": \"\"\"# API Architectures API architectures define the style and structure used to design and expose APIs. ## Common Styles - [[REST]] - [[GraphQL]] - [[gRPC]] - SOAP - Event-driven APIs (webhooks, async messaging) ## Design Considerations - Consistency and versioning - Security and authentication - Performance and caching - Documentation and developer experience \"\"\", \"API Types.md\": \"\"\"# API Types APIs can be categorized by audience, protocol/style, and access level. ## By Audience - **Public/Open APIs:** Available to external developers. - **Partner APIs:** Shared with specific partners. - **Private/Internal APIs:** Used within an organization. ## By Style - [[REST]] - [[GraphQL]] - [[gRPC]] - Webhooks / event-driven APIs \"\"\", \"REST.md\": \"\"\"# REST REST (Representational State Transfer) is an API architectural style that uses standard HTTP methods and resource-based URLs. ## Principles - Resources identified by URLs - Standard methods: GET, POST, PUT, PATCH, DELETE - Stateless communication - Cacheable responses when possible ## Related - [[API]] - [[API Architectures]] - [[API Types]] \"\"\", \"GraphQL.md\": \"\"\"# GraphQL GraphQL is a query language and API runtime that lets clients request exactly the data they need. ## Key Ideas - Single endpoint - Strongly typed schema - Client-defined queries - Mutations for writes, subscriptions for real-time updates ## Related - [[API]] - [[API Architectures]] - [[REST]] \"\"\", \"gRPC.md\": \"\"\"# gRPC gRPC is a high-performance RPC (Remote Procedure Call) framework that uses Protocol Buffers and HTTP/2. ## Key Ideas - Contract-first with `.proto` files - Efficient binary serialization (Protobuf) - Streaming support - Strongly typed service definitions ## Related - [[API]] - [[API Architectures]] - [[Microservices]] \"\"\", \"Cloud.md\": \"\"\"# Cloud Cloud computing delivers computing resources (servers, storage, databases, networking, software) over the internet on demand. ## Service Models - **IaaS:** Infrastructure as a Service - **PaaS:** Platform as a Service - **SaaS:** Software as a Service ## Deployment Models - Public cloud - Private cloud - Hybrid cloud - [[Multi-Cloud]] ## Related - [[AWS]] - [[Azure]] - [[GCP]] - [[DevOps]] \"\"\", \"Multi-Cloud.md\": \"\"\"# Multi-Cloud Multi-cloud is a strategy that uses services from more than one cloud provider. ## Why Use It - Avoid vendor lock-in - Resilience and redundancy - Best-of-breed services - Regulatory or data residency needs ## Challenges - Operational complexity - Security and identity consistency - Cost management ([[FinOps]]) ## Related - [[Cloud]] - [[AWS]] - [[Azure]] - [[GCP]] \"\"\", \"Azure.md\": \"\"\"# Azure Microsoft Azure is a cloud computing platform offering services for compute, storage, networking, data, AI, and DevOps. ## Common Services - Compute: Virtual Machines, App Service, AKS - Storage: Blob Storage - Data: Azure SQL, Cosmos DB - AI: Azure OpenAI, Azure AI services ## Related - [[Cloud]] - [[Multi-Cloud]] - [[DevOps]] \"\"\", \"GCP.md\": \"\"\"# GCP Google Cloud Platform (GCP) is Google's cloud computing platform for building, deploying, and scaling applications and data workloads. ## Common Services - Compute: Compute Engine, GKE, Cloud Run - Storage: Cloud Storage - Data: BigQuery, Cloud SQL - AI: Vertex AI ## Related - [[Cloud]] - [[Multi-Cloud]] - [[DevOps]] \"\"\", \"AWS.md\": \"\"\"# AWS Amazon Web Services (AWS) is a cloud computing platform providing a broad set of infrastructure and application services. ## Common Services - Compute: EC2, Lambda, ECS/EKS - Storage: S3 - Data: RDS, DynamoDB - Networking: VPC, CloudFront ## Related - [[Cloud]] - [[Multi-Cloud]] - [[DevOps]] \"\"\", \"DevOps.md\": \"\"\"# DevOps DevOps is a set of practices that combines software development and IT operations to deliver software faster and more reliably. ## Core Practices - CI/CD ([[Pipeline]]) - Infrastructure as Code - Monitoring and observability - Collaboration and automation ## Related Areas - [[DevSecOps]] - [[GitOps]] - [[SysOps]] - [[NoOps]] - [[CloudOps]] - [[FinOps]] \"\"\", \"DevSecOps.md\": \"\"\"# DevSecOps DevSecOps integrates security practices into every stage of the DevOps lifecycle. ## Key Practices - Shift-left security - Automated security testing in CI/CD - Dependency and vulnerability scanning - Secrets management and least privilege - Compliance as code ## Related - [[DevOps]] - [[Pipeline]] \"\"\", \"GitOps.md\": \"\"\"# GitOps GitOps is an operational model where Git is the source of truth for infrastructure and application configuration. ## Key Principles - Declarative configuration - Versioned and auditable changes in Git - Automated reconciliation - Pull requests for change management ## Related - [[DevOps]] - [[Pipeline]] - [[Cloud]] \"\"\", \"SysOps.md\": \"\"\"# SysOps SysOps (Systems Operations) focuses on deploying, managing, and monitoring IT systems and infrastructure. ## Responsibilities - System provisioning and configuration - Monitoring and incident response - Patching and backups - Performance and availability management ## Related - [[DevOps]] - [[CloudOps]] \"\"\", \"NoOps.md\": \"\"\"# NoOps NoOps is an approach where infrastructure operations are highly automated, reducing the need for manual operations work. ## Idea - Heavy automation and managed services - Developers can deploy without dedicated ops intervention - Often relies on PaaS/serverless platforms ## Related - [[DevOps]] - [[Cloud]] - [[Platform Engineer]] \"\"\", \"CloudOps.md\": \"\"\"# CloudOps CloudOps is the practice of managing and optimizing cloud infrastructure and services. ## Focus Areas - Provisioning and configuration - Monitoring and incident management - Cost and performance optimization - Security and compliance in cloud environments ## Related - [[DevOps]] - [[Cloud]] - [[FinOps]] \"\"\", \"FinOps.md\": \"\"\"# FinOps FinOps is a practice that brings finance, engineering, and business teams together to manage and optimize cloud costs. ## Core Principles - Visibility into cloud spend - Accountability for usage - Optimization and cost control ## Related - [[Cloud]] - [[CloudOps]] - [[Multi-Cloud]] - [[Pipeline]] \"\"\", \"Pipeline.md\": \"\"\"# Pipeline A pipeline is an automated sequence of steps that builds, tests, and delivers software or data. ## Common Types - **CI/CD pipeline:** Build, test, deploy code - **Data pipeline:** Ingest, transform, and move data - **ML pipeline:** Train, evaluate, and deploy models ## Related - [[DevOps]] - [[GitOps]] - [[MLOps]] \"\"\", \"Data, AI and Specialized Domain Ops.md\": \"\"\"# Data, AI and Specialized Domain Ops This group covers operational practices for managing data, AI systems, and other specialized domains. ## Areas - [[DataOps]] - [[MLOps]] - [[AIOps]] - [[GenAIOps]] - [[LLMOps]] - [[NetOps]] - [[BizOps]] ## Related - [[DevOps]] - [[AI]] \"\"\", \"DataOps.md\": \"\"\"# DataOps DataOps applies agile and DevOps practices to data management to improve the quality, speed, and reliability of data pipelines and analytics. ## Key Practices - Automated data pipelines - Data quality checks and monitoring - Version control for data workflows - Collaboration across data teams ## Related - [[Pipeline]] - [[DevOps]] - [[MLOps]] \"\"\", \"MLOps.md\": \"\"\"# MLOps MLOps is the practice of deploying, monitoring, and maintaining machine learning models in production reliably. ## Lifecycle - Data preparation - Model training and evaluation - Deployment - Monitoring and retraining ## Related - [[DataOps]] - [[LLMOps]] - [[DevOps]] - [[Pipeline]] \"\"\", \"AIOps.md\": \"\"\"# AIOps AIOps uses AI and machine learning to automate and improve IT operations. ## Use Cases - Anomaly detection - Event correlation and noise reduction - Incident prediction and root-cause analysis - Automated remediation ## Related - [[DevOps]] - [[CloudOps]] - [[AI]] \"\"\", \"GenAIOps.md\": \"\"\"# GenAIOps GenAIOps focuses on operating and governing generative AI applications in production. ## Focus Areas - Prompt and model versioning - Evaluation and quality monitoring - Safety, guardrails, and compliance - Cost and latency optimization ## Related - [[LLMOps]] - [[MLOps]] - [[RAG]] \"\"\", \"LLMOps.md\": \"\"\"# LLMOps LLMOps is the set of practices and tools for deploying, monitoring, and maintaining LLM-powered applications. ## Key Concerns - Prompt management and evaluation - [[RAG]] pipeline quality - Latency, cost, and token usage - Hallucination, safety, and guardrails - Observability and feedback loops ## Related - [[LLM]] - [[GenAIOps]] - [[MLOps]] \"\"\", \"NetOps.md\": \"\"\"# NetOps NetOps (Network Operations) focuses on managing, monitoring, and optimizing network infrastructure. ## Responsibilities - Network configuration and provisioning - Performance monitoring - Troubleshooting and incident response - Security and policy enforcement ## Related - [[DevOps]] - [[AIOps]] \"\"\", \"BizOps.md\": \"\"\"# BizOps BizOps (Business Operations) connects business goals with data, operations, and execution to improve decision-making and outcomes. ## Focus Areas - Metrics and performance tracking - Cross-functional alignment - Process optimization - Data-driven decision support ## Related - [[DevOps]] - [[DataOps]] \"\"\", \"Software Engineer.md\": \"\"\"# Software Engineer A software engineer designs, builds, tests, and maintains software systems. ## Core Skills - Programming and debugging - System design and [[Design Patterns]] - Testing and code review - Collaboration and documentation ## Related - [[Software Architecture]] - [[SDLC]] - [[Software Product Engineer]] \"\"\", \"Software Architecture.md\": \"\"\"# Software Architecture Software architecture defines the fundamental structure of a software system and the principles guiding its design and evolution. ## Key Concerns - System components and boundaries - Quality attributes (scalability, reliability, security) - Trade-offs and technical decisions - Standards and patterns ## Related - [[Design Architecture]] - [[Design Patterns]] - [[Enterprise Software Architecture]] - [[Microservice Architectures]] \"\"\", \"Software Product Engineer.md\": \"\"\"# Software Product Engineer A software product engineer builds software with strong focus on product outcomes, user needs, and business impact. ## Focus - End-to-end feature ownership - User experience and product thinking - Collaboration with product/design stakeholders - Shipping and iterating based on feedback ## Related - [[Software Engineer]] - [[SDLC]] \"\"\", \"Platform Engineer.md\": \"\"\"# Platform Engineer A platform engineer builds and maintains internal platforms that help developers ship software efficiently and safely. ## Responsibilities - Developer platforms and golden paths - CI/CD and infrastructure tooling - Self-service environments - Reliability and security guardrails ## Related - [[DevOps]] - [[CloudOps]] - [[NoOps]] \"\"\", \"Solution Engineer.md\": \"\"\"# Solution Engineer A solution engineer designs and demonstrates technical solutions that solve customer or business problems, often bridging sales, product, and engineering. ## Responsibilities - Understand requirements and constraints - Design solution architectures - Build demos and proofs of concept - Communicate technical value and trade-offs ## Related - [[Software Engineer]] - [[Software Architecture]] - [[Enterprise Software Architecture]] \"\"\", \"SDLC.md\": \"\"\"# SDLC SDLC (Software Development Life Cycle) is the process used to plan, build, test, deploy, and maintain software. ## Common Phases 1. Requirements and planning 2. Design 3. Implementation 4. Testing 5. Deployment 6. Maintenance ## Common Models - Waterfall - Agile - Scrum - DevOps-oriented lifecycle ## Related - [[DevOps]] - [[Software Engineer]] - [[Software Architecture]] \"\"\", \"Enterprise Software Architecture.md\": \"\"\"# Enterprise Software Architecture Enterprise software architecture aligns technology systems with business goals across an organization. ## Focus Areas - Business capability alignment - Integration across systems - Standards, governance, and security - Scalability and long-term maintainability ## Related - [[Software Architecture]] - [[Design Architecture]] - [[Microservice Architectures]] - [[Cloud]] \"\"\", \"AI Workflow.md\": \"\"\"# AI Workflow An AI workflow is a structured sequence of steps that uses AI models and tools to complete a task or process. ## Typical Components - Input/context collection - Prompting or model inference - Tool calls / integrations - Validation and human review - Output or action ## Related - [[AI Agents]] - [[Agentic AI]] - [[RAG]] - [[Pipeline]] - [[Ways to interact with AI]] \"\"\", \"Automation.md\": \"\"\"# Automation Automation uses technology to perform repeatable tasks with minimal human intervention. ## In AI Context - Run predefined steps quickly and consistently - Best for routine, predictable workflows - Needs clear rules and guardrails ## Related - [[Ways to interact with AI]] - [[Augmentation]] - [[Agency]] - [[AI Workflow]] \"\"\", \"Augmentation.md\": \"\"\"# Augmentation Augmentation is a human-AI collaboration mode where AI assists and amplifies human thinking rather than fully replacing it. ## In AI Context - Human and AI work iteratively - AI helps brainstorm, analyze, draft, and debug - Human keeps judgment, context, and final decision ## Related - [[Ways to interact with AI]] - [[Automation]] - [[Agency]] \"\"\", \"Agency.md\": \"\"\"# Agency Agency is the ability of an AI system to take goal-directed actions across multiple steps with limited supervision. ## In AI Context - AI plans and executes tasks toward a goal - Uses tools and feedback to adapt - Humans set goals, constraints, and approvals ## Related - [[Ways to interact with AI]] - [[Automation]] - [[Augmentation]] - [[Agentic AI]] - [[AI Agents]] \"\"\", } created = [] skipped = [] for name, content in notes.items(): path = os.path.join(base, name) if os.path.exists(path): # overwrite only if empty/whitespace with open(path, 'r', encoding='utf-8', errors='ignore') as f: existing = f.read() if existing.strip() == \"\": with open(path, 'w', encoding='utf-8', newline='\\n') as f: f.write(content) created.append(name + \" (filled empty)\") else: skipped.append(name) else: with open(path, 'w', encoding='utf-8', newline='\\n') as f: f.write(content) created.append(name) print(\"CREATED/UPDATED:\") for n in created: print(\" - \" + n) print(\"SKIPPED (already had content):\") for n in skipped: print(\" - \" + n) '@ | python - (execute)"]} -->
[Timestamp: 2026/12/15 03:30:41]

**user**: create proper page link on index page for each page from the FDE folder with .md file
<!-- copilot-message {"notes":["FDE/index.md"]} -->
[Timestamp: 2026/12/15 03:34:50]

**ai**: Added a proper wikilink for every `.md` page in `FDE` to [[FDE/index|index]] (including `[[FDE]]`), so the index now covers all pages in the folder (except the index note itself).
<!-- copilot-message {"tools":["glob (search)","read (read): FDE/FDE.md","edit (edit): FDE/index.md","read (read): FDE/index.md"]} -->
[Timestamp: 2026/12/15 03:34:50]

**user**: I have updated page with FDE link but its not working why
<!-- copilot-message {"notes":["FDE/index.md"]} -->
[Timestamp: 2026/12/15 03:40:29]

**ai**: `[[FDE]]` is ambiguous because your folder is also named `FDE`. Obsidian can confuse the folder name with the note name.

I updated the index to use an explicit path link:

- `1. [[FDE/FDE|FDE]]` in [[FDE/index|index]]

This points directly to `FDE/FDE.md`.

If it still seems "not working," it's likely because `FDE/FDE.md` is empty (opening it gives a blank note). Add content or delete that note if you don't need it.
<!-- copilot-message {"tools":["read (read): FDE/index.md","glob (search)","edit (edit): FDE/index.md"]} -->
[Timestamp: 2026/12/15 03:40:29]

**user**: but why it is not working like other links from 2nd link
<!-- copilot-message {"notes":["FDE/index.md"]} -->
[Timestamp: 2026/12/15 03:43:17]

**ai**: Because `FDE` is also the **folder** name. For the other links (like `[[AI]]`), there’s no folder with the same name, so Obsidian resolves them to the note unambiguously. For `[[FDE]]`, the name collides with the `FDE/` folder, so Obsidian may not resolve it the same way.

That’s why the explicit path works:

```md
1. [[FDE/FDE|FDE]]
```

It tells Obsidian exactly which note to open (`FDE/FDE.md`). If you want it to behave like the others, the clean fix is to avoid the name collision (e.g., rename the note to something like `FDE Overview.md` and link `[[FDE Overview]]`).
[Timestamp: 2026/12/15 03:43:17]

**user**: update the FDE definition and details about FDE in relevant page
<!-- copilot-message {"notes":["FDE/index.md"]} -->
[Timestamp: 2026/12/15 03:45:16]

**ai**: Updated `FDE/FDE.md` with a Forward Deployed Engineer (FDE) definition, responsibilities, core skills, and related-role comparisons.

**Changed file:** `FDE/FDE.md`
<!-- copilot-message {"tools":["grep (search): .","read (read): FDE/FDE.md","write (edit): FDE/FDE.md"]} -->
[Timestamp: 2026/12/15 03:45:16]

**user**: Create difference  related tables with 2 column for each role in table format with one extra column as difference point for FDE comparison with each previous role or current Software development role
<!-- copilot-message {"notes":["FDE/FDE.md"]} -->
[Timestamp: 2026/12/15 03:49:48]

**ai**: Added comparison tables to [[FDE/FDE|FDE]] for FDE vs Software Engineer, Solution Engineer, Platform Engineer, and Software Product Engineer. Each table uses 3 columns: `Difference Point`, `FDE (Forward Deployed Engineer)`, and the compared role.
<!-- copilot-message {"tools":["edit (edit): FDE/FDE.md"]} -->
[Timestamp: 2026/12/15 03:49:48]

**user**: for the Types of AI page create detailed notes on each point and add proper page links for each and every sub and relevant ai point in details properly
<!-- copilot-message {"notes":["FDE/Types of AI.md"]} -->
[Timestamp: 2026/12/15 03:52:20]

**ai**: Expanded [[FDE/Types of AI|Types of AI]] with detailed notes for each point (capability, functionality, practical use/technology), comparison table, and wikilinks to every sub-topic/relevant AI page. Also created the missing sub-topic pages in `FDE` and linked them under `Types of AI` in [[FDE/index|index]].

**Changed files:**
- `FDE/Types of AI.md` (rewritten with detailed sections + links)
- `FDE/index.md` (added sub-page links under Types of AI)
- `FDE/Narrow AI.md`
- `FDE/AGI.md`
- `FDE/ASI.md`
- `FDE/Reactive Machines.md`
- `FDE/Limited Memory AI.md`
- `FDE/Theory of Mind AI.md`
- `FDE/Self-Aware AI.md`
- `FDE/Generative AI.md`
- `FDE/Predictive AI.md`
- `FDE/Machine Learning.md`
- `FDE/Deep Learning.md`
- `FDE/NLP.md`
- `FDE/Computer Vision.md` (created via script; no diff preview for script-created files)
<!-- copilot-message {"tools":["write (edit): FDE/Types of AI.md","@' import os base = r\"FDE\" notes = { \"Narrow AI.md\": \"\"\"# Narrow AI Narrow AI (also called Weak AI) is AI designed to perform a specific task or a limited set of tasks. ## Key Characteristics - Task-specific intelligence - Trained for a defined domain - No general reasoning across unrelated tasks - Most current [[AI]] systems are Narrow AI ## Examples - Spam detection - Recommendation systems - Voice assistants - Image classification - [[AI Chatbots]] ## Strengths - High accuracy in specific tasks - Efficient and practical for business use - Easier to train and deploy than general systems ## Limitations - Cannot transfer skills to new domains - Breaks outside its training/task scope - Lacks human-like general understanding ## Related - [[Types of AI]] - [[AGI]] - [[Machine Learning]] - [[LLM]] \"\"\", \"AGI.md\": \"\"\"# AGI (Artificial General Intelligence) Artificial General Intelligence (AGI), sometimes called Strong AI, is a theoretical form of AI that can understand, learn, and apply knowledge across any intellectual task that a human can perform. ## Key Characteristics - General-purpose reasoning - Transfer learning across domains - Ability to adapt to new problems without task-specific redesign - Human-level cognitive flexibility (theoretical) ## Current Status - AGI does **not** exist today. - Modern systems like [[LLM]]s are powerful but still considered [[Narrow AI]] in most classifications. ## Potential Capabilities - Cross-domain problem solving - Planning and reasoning in unfamiliar contexts - Learning new skills with minimal data ## Challenges - Reliable reasoning and alignment - Safety and control - Evaluation of true general intelligence ## Related - [[Types of AI]] - [[Narrow AI]] - [[ASI]] - [[AI]] \"\"\", \"ASI.md\": \"\"\"# ASI (Artificial Superintelligence) Artificial Superintelligence (ASI) is a hypothetical form of AI that would surpass human intelligence across virtually all fields, including creativity, decision-making, and social intelligence. ## Key Characteristics - Beyond human-level performance in most domains - Rapid self-improvement potential (theoretical) - Superior reasoning and problem-solving ## Current Status - ASI is purely hypothetical. - It is often discussed in long-term AI strategy and ethics. ## Potential Benefits - Major advances in science, medicine, and engineering - Complex global problem solving ## Risks and Concerns - Alignment and control - Safety and governance - Societal and economic disruption ## Related - [[Types of AI]] - [[AGI]] - [[Narrow AI]] \"\"\", \"Reactive Machines.md\": \"\"\"# Reactive Machines Reactive Machines are AI systems that respond to current inputs without storing memories or learning from past experiences. ## Key Characteristics - No memory of past events - No learning over time - Designed for specific tasks - Same input leads to behavior based on predefined rules/models ## Examples - IBM Deep Blue (chess) - Simple rule-based game-playing systems ## Strengths - Predictable behavior - Useful in controlled environments ## Limitations - Cannot improve from experience - Not suitable for complex, changing contexts ## Related - [[Types of AI]] - [[Limited Memory AI]] - [[Narrow AI]] \"\"\", \"Limited Memory AI.md\": \"\"\"# Limited Memory AI Limited Memory AI systems use recent or historical data to make better decisions. ## Key Characteristics - Uses short-term or stored historical data - Can improve performance with data - Most practical modern AI systems belong here ## Examples - Self-driving vehicle perception systems - [[AI Chatbots]] - Recommendation systems - [[LLM]]-based applications - Fraud detection models ## Strengths - More adaptive than [[Reactive Machines]] - Supports real-world, dynamic tasks ## Limitations - Memory is limited and task-specific - Does not imply human-like understanding ## Related - [[Types of AI]] - [[Reactive Machines]] - [[Machine Learning]] - [[Generative AI]] \"\"\", \"Theory of Mind AI.md\": \"\"\"# Theory of Mind AI Theory of Mind AI is a theoretical type of AI that would understand human emotions, beliefs, intentions, and mental states. ## Key Characteristics - Models human thoughts and emotions - Supports more natural social interaction - Can adapt responses based on human intent ## Current Status - Not fully realized. - Some systems simulate aspects (sentiment/emotion detection), but true theory of mind is still theoretical. ## Potential Use Cases - Human-centered assistants - Healthcare and education support - Collaborative robots and social AI ## Challenges - Accurate modeling of human mental states - Bias, privacy, and ethical concerns ## Related - [[Types of AI]] - [[Limited Memory AI]] - [[Self-Aware AI]] - [[NLP]] \"\"\", \"Self-Aware AI.md\": \"\"\"# Self-Aware AI Self-Aware AI is a hypothetical AI stage where a system would have consciousness, self-awareness, and an understanding of its own internal states. ## Key Characteristics - Sense of self - Awareness of internal states - Potential understanding of others' mental states (beyond theory of mind) ## Current Status - No self-aware AI exists. - This concept is mostly discussed in philosophy, ethics, and science fiction. ## Open Questions - Can consciousness be engineered? - How would self-awareness be tested? - What rights/responsibilities would apply? ## Related - [[Types of AI]] - [[Theory of Mind AI]] - [[ASI]] \"\"\", \"Generative AI.md\": \"\"\"# Generative AI Generative AI is a type of AI that creates new content such as text, images, code, audio, or video. ## How It Works - Learns patterns from training data - Generates outputs based on prompts/context - Often uses [[Deep Learning]] and foundation models ## Common Examples - Text generation with [[LLM]]s - Image generation - Code assistants - Audio/video generation ## Use Cases - Content drafting and summarization - Brainstorming and design - Software development assistance - Knowledge assistants ([[RAG]], [[AI Chatbots]]) ## Risks and Limitations - Hallucinations/inaccurate outputs - Bias and copyright concerns - Data privacy and security risks ## Related - [[Types of AI]] - [[Predictive AI]] - [[Agentic AI]] - [[NLP]] - [[Computer Vision]] \"\"\", \"Predictive AI.md\": \"\"\"# Predictive AI Predictive AI uses historical data and models to forecast outcomes, trends, or anomalies. ## How It Works - Trains on historical data - Learns patterns and relationships - Produces predictions or risk scores ## Common Examples - Demand forecasting - Fraud detection - Predictive maintenance - Customer churn prediction ## Use Cases - Finance and risk management - Operations and supply chain - Healthcare risk prediction - IT anomaly detection ([[AIOps]]) ## Limitations - Depends on data quality - Can inherit bias from data - Predictions are probabilistic, not certain ## Related - [[Types of AI]] - [[Machine Learning]] - [[Deep Learning]] - [[DataOps]] \"\"\", \"Machine Learning.md\": \"\"\"# Machine Learning Machine Learning (ML) is a subset of [[AI]] where systems learn patterns from data to make predictions or decisions without being explicitly programmed for every rule. ## Core Types - **Supervised learning:** Learns from labeled data. - **Unsupervised learning:** Finds patterns in unlabeled data. - **Reinforcement learning:** Learns by trial and reward. ## Common Tasks - Classification - Regression - Clustering - Recommendation ## Examples - Spam filtering - Fraud detection - Recommendation engines - [[Predictive AI]] systems ## Related - [[Deep Learning]] - [[Types of AI]] - [[MLOps]] - [[DataOps]] \"\"\", \"Deep Learning.md\": \"\"\"# Deep Learning Deep Learning is a subset of [[Machine Learning]] that uses neural networks with multiple layers to learn complex patterns. ## Key Characteristics - Multi-layer neural networks - Learns features automatically from data - Performs well on large, complex datasets ## Common Uses - Image recognition ([[Computer Vision]]) - Speech recognition - Language tasks ([[NLP]], [[LLM]]) - Generative models ([[Generative AI]]) ## Challenges - Requires large data and compute - Harder to interpret/explain - Can be costly to train and deploy ## Related - [[Machine Learning]] - [[NLP]] - [[Computer Vision]] - [[LLM]] \"\"\", \"NLP.md\": \"\"\"# NLP (Natural Language Processing) Natural Language Processing (NLP) is a field of [[AI]] focused on enabling machines to understand, interpret, and generate human language. ## Core Tasks - Text classification - Named entity recognition - Sentiment analysis - Machine translation - Summarization - Question answering ## Examples - [[AI Chatbots]] - Search and autocomplete - Voice assistants - Document processing ## Key Technologies - [[Machine Learning]] - [[Deep Learning]] - [[Language Model]] - [[LLM]] ## Related - [[Types of AI]] - [[Generative AI]] - [[RAG]] \"\"\", \"Computer Vision.md\": \"\"\"# Computer Vision Computer Vision is a field of [[AI]] that enables machines to interpret and understand visual information from images and videos. ## Core Tasks - Image classification - Object detection - Image segmentation - Optical character recognition (OCR) - Face recognition - Pose estimation ## Examples - Self-driving perception - Medical image analysis - Quality inspection in manufacturing - Document scanning ## Key Technologies - [[Machine Learning]] - [[Deep Learning]] - Convolutional neural networks (CNNs) - Vision transformers ## Related - [[Types of AI]] - [[Generative AI]] - [[NLP]] \"\"\", } created = [] skipped = [] for name, content in notes.items(): path = os.path.join(base, name) if os.path.exists(path): with open(path, 'r', encoding='utf-8', errors='ignore') as f: existing = f.read() if existing.strip() == \"\": with open(path, 'w', encoding='utf-8', newline='\\n') as f: f.write(content) created.append(name + \" (filled empty)\") else: skipped.append(name) else: with open(path, 'w', encoding='utf-8', newline='\\n') as f: f.write(content) created.append(name) print(\"CREATED/UPDATED:\") for n in created: print(\" - \" + n) print(\"SKIPPED (already had content):\") for n in skipped: print(\" - \" + n) '@ | python - (execute)","edit (edit): FDE/index.md"]} -->
[Timestamp: 2026/12/15 03:52:20]

**user**: on index page use properl markdown to syntax and represent all shortform details in long form in paranthesis like  Forward Deployed Enginner (FDE) like this for all sortforms propelry with updating page links for each index item
<!-- copilot-message {"notes":["FDE/index.md"]} -->
[Timestamp: 2026/12/15 03:59:58]

**ai**: Updated [[FDE/index|index]] with proper Markdown structure and alias-style wikilinks so short forms show as long form + acronym (e.g., `[[FDE/FDE|Forward Deployed Engineer (FDE)]]`, `[[LLM|Large Language Model (LLM)]]`) while keeping links pointed to the existing note pages.
<!-- copilot-message {"tools":["write (edit): FDE/index.md"]} -->
[Timestamp: 2026/12/15 03:59:58]

**user**: ASI Defination add some space and make it proper
<!-- copilot-message {"notes":["FDE/index.md"]} -->
[Timestamp: 2026/12/15 04:01:50]

**ai**: Added a proper `## Definition` section and spacing in [[FDE/ASI|ASI]] (and linked `[[AI]]` in the definition).
<!-- copilot-message {"tools":["read (read): FDE/ASI.md","grep (search): FDE/Types of AI.md","edit (edit): FDE/ASI.md"]} -->
[Timestamp: 2026/12/15 04:01:50]

**user**: multi clod is sub part of cloud
<!-- copilot-message {"notes":["FDE/index.md"]} -->
[Timestamp: 2026/12/15 04:03:01]

**ai**: Moved [[Multi-Cloud]] under [[Cloud]] in [[FDE/index|index]] (and renumbered the following top-level items to keep the list consistent).
<!-- copilot-message {"tools":["edit (edit): FDE/index.md"]} -->
[Timestamp: 2026/12/15 04:03:01]

**user**: so here add all the points related to cloud and also metion all the cloud related details as 
1) what is cloud 
2) types of cloud
3) cloud providers 
4) cloud services 
etc.... in details for this topic in very very detail use the internet for this
<!-- copilot-message {"notes":["FDE/index.md"]} -->
[Timestamp: 2026/12/15 04:05:30]

**ai**: Updated [[FDE/Cloud|Cloud]] with a detailed, structured guide covering:

1. What is cloud (definition, characteristics, why used)
2. Types of cloud / deployment models (Public, Private, Hybrid, Multi-Cloud, Community + comparison)
3. Cloud service models (IaaS, PaaS, SaaS, FaaS/XaaS + responsibility comparison)
4. Cloud providers (AWS, Azure, GCP and others, selection criteria)
5. Cloud services (compute, storage, networking, database, security, DevOps, data/AI, integration)
6. Key architecture concepts, benefits, challenges, use cases, and migration (6 Rs)
7. Related links and web sources

**Changed file:** `FDE/Cloud.md`
<!-- copilot-message {"tools":["read (read): FDE/Cloud.md","websearch (other)","write (edit): FDE/Cloud.md"]} -->
[Timestamp: 2026/12/15 04:05:30]

**user**: as per my knowledge Azure, GCP, AWS are cloud providers so metion that all cloud providers in index fileand then methioon all names here
<!-- copilot-message {"notes":["FDE/index.md"]} -->
[Timestamp: 2026/12/15 04:08:54]

**ai**: Grouped them under `Cloud Providers` in [[FDE/index|index]]:

- `Cloud`
  - `Multi-Cloud`
  - `Cloud Providers`
    - `Amazon Web Services (AWS)`
    - `Microsoft Azure (Azure)`
    - `Google Cloud Platform (GCP)`
<!-- copilot-message {"tools":["edit (edit): FDE/index.md"]} -->
[Timestamp: 2026/12/15 04:08:54]

**user**: you forgot to create the page with all the details for cloud providers
<!-- copilot-message {"notes":["FDE/index.md"]} -->
[Timestamp: 2026/12/15 04:09:35]

**ai**: Created [[FDE/Cloud Providers|Cloud Providers]] with detailed notes (what a cloud provider does, Big Three: AWS/Azure/GCP, other providers like OCI/IBM/Alibaba/DigitalOcean, service categories, selection criteria, and sources) and updated [[FDE/index|index]] to link to it.

**Changed files:**
- `FDE/Cloud Providers.md` (created)
- `FDE/index.md` (updated Cloud Providers link)
<!-- copilot-message {"tools":["websearch (other)","write (edit): FDE/Cloud Providers.md","edit (edit): FDE/index.md"]} -->
[Timestamp: 2026/12/15 04:09:35]

**user**: add the FDE roles as 
1 Assoicate FDE to lead and other from 
https://gsdcdata.gsdcouncil.org/gsdc/pdf/final-the-complete-guide-to-becoming-a-forward-deployed-engineer.pdf for FDE page
<!-- copilot-message {"notes":["FDE/index.md"]} -->
[Timestamp: 2026/12/15 04:27:29]

**ai**: Added an **FDE Roles / Career Progression** section to [[FDE/FDE|FDE]] (Associate/Entry FDE → Mid FDE → Senior FDE → Staff/Principal FDE → Lead/Manager FDE → Head/Director/VP), plus common career paths and sources.

**Note:** I couldn’t extract text directly from the PDF URL (the fetch tool can’t parse PDF content), so I included your GSDC PDF link as a source and used web sources (including GSDC/FDE career references) to structure the roles.

**Changed file:** `FDE/FDE.md`
<!-- copilot-message {"tools":["webfetch (fetch)","websearch (other)","edit (edit): FDE/FDE.md"]} -->
[Timestamp: 2026/12/15 04:27:29]