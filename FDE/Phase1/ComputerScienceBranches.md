# Computer Science Branches

> [← Foundation & learn languages](Foundation%20%26%20learn%20languages.md) | [↑ FDE Index](../README.md) | [Data Structure →](Data%20Structure.md)

Computer science is a broad field. This page maps its major branches into four top-level groups so you can see where each topic fits — and, as an FDE, which branches you will actually touch in customer deployments.

## Branch map

```mermaid
graph TD
    CS["<b>Computer Science</b>"]

    CS --> Core["<b>1. Core Foundations & Systems</b>"]
    CS --> Soft["<b>2. Software & Infrastructure</b>"]
    CS --> DataAI["<b>3. Data, AI & Security</b>"]
    CS --> Emerg["<b>4. Emerging & Interdisciplinary</b>"]

    %% Core Foundations
    Core --> Algo["Theoretical CS<br/>(Algorithms, Data Structures, Automata)"]
    Core --> Arch["Computer Architecture & Hardware<br/>(Digital Logic, Microprocessors, Embedded)"]
    Core --> OS["Operating Systems & Compilers<br/>(Memory, Processes, Language Design)"]
    Core --> Net["Networking & Distributed Systems<br/>(Protocols, Parallel Computing)"]

    %% Software & Infrastructure
    Soft --> SE["Software Engineering<br/>(SDLC, System Design, Testing)"]
    Soft --> Web["Web & Mobile Development<br/>(Frontend, Backend, APIs)"]
    Soft --> Cloud["Cloud Computing & DevOps<br/>(Containers, CI/CD, Infrastructure)"]
    Soft --> HCI["HCI & Computer Graphics<br/>(UI/UX, 3D Rendering, Game Dev)"]

    %% Data, AI & Security
    DataAI --> AI["Artificial Intelligence & ML<br/>(Deep Learning, NLP, Computer Vision)"]
    DataAI --> DS["Data Science & Databases<br/>(SQL/NoSQL, Big Data, Analytics)"]
    DataAI --> Sec["Cybersecurity & Cryptography<br/>(Network Security, Encryption, Forensics)"]

    %% Emerging
    Emerg --> IoT["IoT & Edge Computing"]
    Emerg --> Block["Blockchain & Web3"]
    Emerg --> Quant["Quantum Computing"]
    Emerg --> Bio["Bioinformatics & Computational Science"]
    Emerg --> XR["AR/VR & Spatial Computing"]

    %% Styling
    classDef root fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#ffffff;
    classDef cat fill:#0f172a,stroke:#818cf8,stroke-width:1.5px,color:#e2e8f0;
    classDef leaf fill:#1e293b,stroke:#475569,stroke-width:1px,color:#cbd5e1;

    class CS root;
    class Core,Soft,DataAI,Emerg cat;
    class Algo,Arch,OS,Net,SE,Web,Cloud,HCI,AI,DS,Sec,IoT,Block,Quant,Bio,XR leaf;
```

## The four groups at a glance

| Group | Branches | FDE relevance |
|---|---|---|
| **1. Core Foundations & Systems** | Theoretical CS, Architecture & Hardware, OS & Compilers, Networking & Distributed Systems | **High** — underpins debugging, performance reasoning, and distributed-system decisions |
| **2. Software & Infrastructure** | Software Engineering, Web & Mobile, Cloud & DevOps, HCI & Graphics | **Must** — this is the day-to-day work of an FDE |
| **3. Data, AI & Security** | AI & ML, Data Science & Databases, Cybersecurity & Cryptography | **Must / High** — customer data, AI deployments, and secure integration |
| **4. Emerging & Interdisciplinary** | IoT & Edge, Blockchain & Web3, Quantum, Bioinformatics, AR/VR | **Awareness only** — relevant when a customer domain demands it |

## Branch detail

### 1. Core Foundations & Systems
- **Theoretical CS:** algorithms, data structures, automata — see [Data Structure](Data%20Structure.md) and [Algorithmic complexity](Algorithmic%20complexity.md).
- **Computer Architecture & Hardware:** digital logic, microprocessors, embedded systems.
- **Operating Systems & Compilers:** memory, processes, language design — the model behind runtime behavior.
- **Networking & Distributed Systems:** protocols and parallel computing — see [System Design](../Phase6/System%20Design.md) and [System architecture](../Phase6/System%20architecture.md).

### 2. Software & Infrastructure
- **Software Engineering:** SDLC, system design, testing — see [SDLC](SDLC.md) and [Software Engineer](Software%20Engineer.md).
- **Web & Mobile Development:** frontend, backend, APIs — see [API](../Phase3/API.md).
- **Cloud Computing & DevOps:** containers, CI/CD, infrastructure — see [Cloud](../Phase7/Cloud.md), [DevOps](../Phase14/DevOps.md), and [Microservices](../Phase6/Microservices.md).
- **HCI & Computer Graphics:** UI/UX, 3D rendering, game development.

### 3. Data, AI & Security
- **Artificial Intelligence & ML:** deep learning, NLP, computer vision — see [Artificial Intelligence](../Phase8/AI.md).
- **Data Science & Databases:** SQL/NoSQL, big data, analytics — see [DataOps](../Phase8/DataOps.md).
- **Cybersecurity & Cryptography:** network security, encryption, forensics.

#### Data Science topics — detailed map

The mind map below expands the **Data Science & Databases** and **AI & ML** leaves into the full set of topics. It complements the [branch map](#branch-map) above.

![Data Science Topics Overview mind map](DataScienceTopicsMindMap.jpg)

*Source: [Data Science Topics Overview mindmap — Prathap Reddy](https://prathapmindmaps.com/datasciencetopicsoverview/). Used here as a study reference.*

| Area | Topics from the map | FDE relevance |
|---|---|---|
| Foundations | Introduction to data science, business analytics with Excel, basic statistics | Useful |
| Programming | Basics of Python, Python for data science, introduction to R, R for data science | Must ([Python](Python.md)) |
| Machine Learning | ML algorithms, supervised / unsupervised / reinforcement learning, regression, classification, clustering, recommender engines | High |
| Advanced ML | Text mining, time series, deep learning | High ([Artificial Intelligence](../Phase8/AI.md), [NLP](../Phase8/NLP.md)) |
| Data storage | SQL, NoSQL | High ([DataOps](../Phase8/DataOps.md)) |

This detail maps to the FDE index topics [Machine Learning](../Phase8/Machine%20Learning.md), [Deep Learning](../Phase8/Deep%20Learning.md), [NLP](../Phase8/NLP.md), and [DataOps](../Phase8/DataOps.md).

### 4. Emerging & Interdisciplinary
- **IoT & Edge Computing**, **Blockchain & Web3**, **Quantum Computing**, **Bioinformatics & Computational Science**, **AR/VR & Spatial Computing**.
- Treat these as domain awareness: learn them when a customer engagement requires them, not as a default FDE prerequisite.

## FDE preparation focus

Prioritize in this order:

1. **Software & Infrastructure** (group 2) — the core of FDE delivery.
2. **Data, AI & Security** (group 3) — customer data and AI deployments.
3. **Core Foundations & Systems** (group 1) — interviews and architecture judgment.
4. **Emerging & Interdisciplinary** (group 4) — only as the customer domain requires.

See the at-a-glance priority table in [README_old](../README.md) for the topic-by-topic breakdown.

## Related
- [Foundation & learn languages](Foundation%20%26%20learn%20languages.md)
- [Data Structure](Data%20Structure.md) · [System Design](../Phase6/System%20Design.md) · [System architecture](../Phase6/System%20architecture.md)
- [Microservices](../Phase6/Microservices.md) · [API](../Phase3/API.md) · [Cloud](../Phase7/Cloud.md) · [DevOps](../Phase14/DevOps.md)
- [Artificial Intelligence](../Phase8/AI.md) · [DataOps](../Phase8/DataOps.md)

---

> [← Foundation & learn languages](Foundation%20%26%20learn%20languages.md) | [↑ FDE Index](../README.md) | [Data Structure →](Data%20Structure.md)
