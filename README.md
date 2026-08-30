<div align="center">

# 🕵️‍♂️ Intel-Forge
### *Next-Gen Multi-Modal Criminal Network Analysis & Autonomous Intelligence Platform*

[![SIH 2026](https://img.shields.io/badge/Smart_India_Hackathon-2026-FF9933?style=for-the-badge&logo=hackerearth&logoColor=white)](https://sih.gov.in/)
[![Problem Statement](https://img.shields.io/badge/Problem_Statement-26189-138808?style=for-the-badge&logo=white)](#)
[![Environment](https://img.shields.io/badge/Environment-Air--Gapped%20Secure-000080?style=for-the-badge&logo=shield&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)](#)

<br/>

```
  ██████╗ ███╗   ██╗████████╗███████╗██╗          ███████╗ ██████╗ ██████╗  ██████╗ ███████╗
  ██╔══██╗████╗  ██║╚══██╔══╝██╔════╝██║          ██╔════╝██╔═══██╗██╔══██╗██╔════╝ ██╔════╝
  ██████╔╝██╔██╗ ██║   ██║   █████╗  ██║    █████╗█████╗  ██║   ██║██████╔╝██║  ███╗█████╗  
  ██╔══██╗██║╚██╗██║   ██║   ██╔══╝  ██║    ╚════╝██╔══╝  ██║   ██║██╔══██╗██║   ██║██╔══╝  
  ██████╔╝██║ ╚████║   ██║   ███████╗███████╗     ██║     ╚██████╔╝██║  ██║╚██████╔╝███████╗
  ╚═════╝ ╚═╝  ╚═══╝   ╚═╝   ╚══════╝╚══════╝     ╚═╝      ╚═════╝ ╚═╝  ╚═╝ ╚═════╝ ╚══════╝
```

<p align="center">
  <b>Transforming Raw Multi-Modal Evidence into Structured Intelligence & Explainable Leads in Strict Air-Gapped Environments</b>
</p>

---

</div>

<br/>

## 📖 Executive Summary

**Intel-Forge** is an advanced, fully sovereign criminal network analysis workflow engineered from the ground up for high-security, **air-gapped environments** and law enforcement agencies, developed as a solution for the **Smart India Hackathon (SIH)** problem statement under the **Ministry of Home Affairs (MHA)**.

In contemporary criminal investigations, intelligence is fragmented across heterogeneous, multi-modal sources—such as handwritten First Information Reports (FIRs), chargesheets, Call Detail Records (CDR), forensic witness testimonies, and surveillance CCTV footage. **Intel-Forge** bridges these silos through a unified AI intelligence pipeline:
1. Ingesting and digitizing unstructured documents with state-of-the-art **OCR & Document Parsing**.
2. Extracting deep visual signatures, suspect re-identification (Re-ID), and spatio-temporal trajectories with **Computer Vision**.
3. Mapping multi-entity links in a **Hybrid Knowledge Tri-Store** (Neo4j Graph Database + Qdrant Vector Search + MongoDB).
4. Orchestrating proactive, natural language investigative leads via **LangGraph Agentic Workflows** powered by quantized, on-premises **Local LLMs (`llama.cpp`)**.
5. Serving intelligence through a unified **Electron.js Desktop Command Center**.

---

## 👥 Meet the Team & Role Architecture

<div align="center">

| Avatar | Name | Core Domain | Key Responsibilities |
| :---: | :--- | :--- | :--- |
| 👑 | **Sutanu Kumar Das**<br/>*(Team Leader)* | **Agentic AI & Knowledge Graphs** | Agentic Workflow Orchestration (`LangGraph`), Neo4j Graph DB & Qdrant Vector DB Architecture, Vision Model Integration, and Overall Technical Supervision. |
| ⚡ | **Shruti** | **Agentic Intelligence & DB Pipeline** | Multi-Agent Workflow Engineering (`LangGraph`), Graph & Vector Data Store Integration, Agent Tooling & Schema Synchronization. |
| 🔬 | **Divit Singh** | **Vision Systems & Local Inference** | Computer Vision Models (YOLOv8, DeepSORT/ByteTrack), Local LLM Quantization & Inference Pipeline (`llama.cpp`), Tech Stack Optimization, and Ingestion Model Supervision. |
| 💻 | **Adarsh Singh** | **Vision Pipeline & Desktop UI** | Vision Model Processing & Feature Extraction, Database Operations, and Electron.js Desktop Investigator Dashboard Development. |
| 📊 | **Aayush Grover** | **Domain Research & Workflows** | Product Research, Law Enforcement Workflow Analysis, Case Study Modeling, and Operational Requirement Specifications. |
| 🔗 | **Manav Garg** | **Data Integration & Ingestion Bridge** | Database Schema Management, Data Retrieval Pipelines, Manual Data Fixtures, Vector DB Ingestion, and Cross-Team Pipeline Coordination between Ingestion (Vision/OCR) and Agent Endpoints. |

</div>

<br/>

### 🎯 Detailed Responsibilities & Ownership Matrix

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                   TEAM LEADERSHIP                                      │
│                                 Sutanu Kumar Das                                       │
│          [LangGraph Agent Orchestration • Knowledge Graphs • Core System Arch]         │
└──────────────────────────────────────────┬─────────────────────────────────────────────┘
                                           │
         ┌─────────────────────────────────┼─────────────────────────────────┐
         ▼                                 ▼                                 ▼
┌──────────────────┐             ┌──────────────────┐              ┌──────────────────┐
│ AGENTS & GRAPH   │             │ VISION & LLM     │              │ INGESTION & DATA │
│ Shruti           │             │ Divit Singh      │              │ Manav Garg       │
│ • LangGraph Flow │             │ • YOLOv8 / Re-ID │              │ • OCR / DB Bridge│
│ • Graph Queries  │             │ • llama.cpp LLM  │              │ • Vector Ingest  │
│ • Vector Routing │             │ • CV Supervision │              │ • Endpoint Align │
└────────┬─────────┘             └────────┬─────────┘              └────────┬─────────┘
         │                                │                                 │
         └────────────────────────────────┼─────────────────────────────────┘
                                          │
                        ┌─────────────────┴─────────────────┐
                        ▼                                   ▼
              ┌──────────────────┐                ┌──────────────────┐
              │ DASHBOARD & CV   │                │ DOMAIN RESEARCH  │
              │ Adarsh Singh     │                │ Aayush Grover    │
              │ • Electron.js UI │                │ • Law SOPs & POC │
              │ • Graph Viewer   │                │ • Case Studies   │
              │ • Vision Engine  │                │ • User Workflows │
              └──────────────────┘                └──────────────────┘
```

* **Sutanu Kumar Das**:
  * Directs core system architecture, ensuring zero-leak air-gapped compliance.
  * Leads LangGraph multi-agent orchestrator design, stateful conversation trees, and agentic tool integration.
  * Architectures the Neo4j schema (Entity-Relation-Event) and Qdrant dense vector semantic search layer.
  * Supervises cross-functional vision model integration and overall delivery.

* **Shruti**:
  * Implements dynamic LangGraph node routers for investigative query decomposition.
  * Engineers automated Cypher query generators and Qdrant hybrid retrieval pipelines.
  * Validates agent decision paths and evidence attribution mechanisms.

* **Divit Singh**:
  * Oversees computer vision pipelines for suspect tracking, license plate recognition, and clothing attribute tagging.
  * Quantizes and benchmarks high-efficiency open-source models (e.g., LLaMA-3-8B-Instruct via `llama.cpp` GGUF) for pure offline hardware.
  * Superintends raw input ingestion pipelines, ensuring high-throughput data processing.

* **Adarsh Singh**:
  * Develops the high-performance desktop application interface using **Electron.js** with interactive WebGL graph canvas.
  * Integrates real-time video surveillance feeds with visual bounding-box overlays and trajectory rendering.
  * Builds local cache and database synchronization layers inside the desktop client.

* **Aayush Grover**:
  * Analyzes standard operating procedures (SOPs) of central and state criminal investigation departments.
  * Synthesizes real-world criminal case studies to build realistic evaluation scenarios and benchmark datasets.
  * Formalizes operational user journeys for field officers, analysts, and supervisory officers.

* **Manav Garg**:
  * Manages database setup, migrations, manual data input interfaces, and high-integrity data sanitization.
  * Implements automated extraction-to-database ingestion bridges connecting OCR and Vision outputs directly to Neo4j and MongoDB.
  * Manages vector database population and ensures data schemas strictly align with the LangGraph agent endpoints and query parameters.

---

## 🛠️ Technology Stack

<div align="center">

| Layer | Technologies & Frameworks |
| :--- | :--- |
| **Agentic AI & LLM** | ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-121212?style=flat-square&logo=chainlink&logoColor=white) ![llama.cpp](https://img.shields.io/badge/llama.cpp-GGUF-blue?style=flat-square) ![LLaMA 3](https://img.shields.io/badge/LLaMA_3-0467DF?style=flat-square&logo=meta&logoColor=white) |
| **Computer Vision** | ![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?style=flat-square) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![ByteTrack](https://img.shields.io/badge/ByteTrack-Tracking-green?style=flat-square) ![DeepSORT](https://img.shields.io/badge/DeepSORT-ReID-orange?style=flat-square) |
| **OCR & NLP** | ![PaddleOCR](https://img.shields.io/badge/PaddleOCR-Multilingual-red?style=flat-square) ![Tesseract](https://img.shields.io/badge/Tesseract_OCR-5.0-blue?style=flat-square) ![SpaCy](https://img.shields.io/badge/spaCy-NER-09A3D5?style=flat-square&logo=spacy&logoColor=white) ![BGE-M3](https://img.shields.io/badge/BGE--M3-Embeddings-purple?style=flat-square) |
| **Knowledge & Data** | ![Neo4j](https://img.shields.io/badge/Neo4j-Graph_DB-4581C3?style=flat-square&logo=neo4j&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-Document_Store-4EA94B?style=flat-square&logo=mongodb&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-Vector_DB-DC2626?style=flat-square&logo=qdrant&logoColor=white) |
| **Frontend & Desktop** | ![Electron](https://img.shields.io/badge/Electron.js-47848F?style=flat-square&logo=electron&logoColor=white) ![React](https://img.shields.io/badge/React.js-61DAFB?style=flat-square&logo=react&logoColor=black) ![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white) ![Vis.js](https://img.shields.io/badge/Vis.js-Network_Graph-FF5722?style=flat-square) |
| **Runtime & Core** | ![Python](https://img.shields.io/badge/Python_3.10+-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-Offline_Containers-2496ED?style=flat-square&logo=docker&logoColor=white) |

</div>

---

## 🏗️ End-to-End System Architecture

```mermaid
flowchart TB
    subgraph INGESTION["📥 1. MULTI-MODAL EVIDENCE INGESTION"]
        direction TB
        F1["📄 Scanned FIRs & Case Diaries"]
        F2["📞 Call Detail Records (CDR CSV/Excel)"]
        F3["📹 CCTV Streams & Surveillance Feeds"]
        F4["👤 Suspect Profiles & Witness Statements"]
    end

    subgraph PROCESSING["🧠 2. DEEP AI PROCESSING & EXTRACTION"]
        direction TB
        subgraph OCR_ENGINE["📄 Advanced OCR & Document Engine"]
            O1["Preprocessing: Denoising & Deskewing"]
            O2["Layout Analysis & Table Extraction"]
            O3["PaddleOCR / Tesseract 5 / TrOCR Engine"]
            O4["Multilingual Hindi/English Text Recognition"]
            O5["NER Extraction (Names, IPC Codes, Locations, Dates)"]
        end
        subgraph CV_ENGINE["👁️ Vision & Surveillance Engine"]
            V1["YOLOv8 Person & Vehicle Detection"]
            V2["Visual Attribute Extraction (Colors, Clothing, Bags)"]
            V3["ByteTrack / DeepSORT Temporal Tracking"]
            V4["Face & License Plate Recognition (ANPR)"]
        end
        subgraph CDR_ENGINE["📞 CDR & Telecom Analytics Engine"]
            C1["Tower Dump Parser & Geolocation Mapper"]
            C2["Frequency, Co-Location & Burst Call Analysis"]
        end
    end

    subgraph ENTITY_RES["🔗 3. ENTITY RESOLUTION & BRIDGE (Manav Garg)"]
        ER1["Entity Deduplication & Fuzzy Matching"]
        ER2["Cross-Modal Linkage (Phone ↔ Face ↔ FIR Record)"]
        ER3["Confidence Scoring & Validation"]
    end

    subgraph STORAGE["🗄️ 4. HYBRID KNOWLEDGE TRI-STORE"]
        direction LR
        DB_GRAPH[("🕸️ Neo4j Graph DB\n• Suspect Nodes\n• Phone Calls\n• Association Edges\n• GDS Analytics")]
        DB_VEC[("🗂️ Qdrant Vector DB\n• BGE-M3 Embeddings\n• FIR Semantic Search\n• Visual Feature Embeddings")]
        DB_DOC[("🍃 MongoDB\n• Raw Documents\n• CCTV Metadata\n• Ingestion Logs")]
    end

    subgraph AGENT_LAYER["🤖 5. AGENTIC INVESTIGATION CORE (Sutanu & Shruti)"]
        direction TB
        ORCH["🕵️‍♂️ LangGraph Multi-Agent Orchestrator"]
        LLM["🧠 Local Quantized LLM (llama.cpp / LLaMA-3 GGUF)"]
        TOOLS["🛠️ Tool Suite:\n• CypherQueryTool\n• VectorSearchTool\n• TimelineFilterTool\n• CDRPathFinderTool"]
    end

    subgraph PRESENTATION["🖥️ 6. INVESTIGATOR COMMAND CENTER (Adarsh Singh)"]
        UI1["📊 Electron.js Desktop GUI"]
        UI2["🕸️ Interactive Network Graph Visualizer"]
        UI3["⏱️ Spatio-Temporal Timeline View"]
        UI4["📑 Automated Evidence Dossier Generator"]
    end

    INGESTION --> PROCESSING
    PROCESSING --> ENTITY_RES
    ENTITY_RES --> STORAGE
    STORAGE <--> AGENT_LAYER
    AGENT_LAYER <--> PRESENTATION
```

---

## 🔬 Core Subsystems Breakdown

### 1. 📄 Advanced Document OCR & Raw File Ingestion Engine

Criminal records, First Information Reports (FIRs), and forensic dossiers in India often consist of degraded, stamped, handwritten, and bilingual documents (English + Hindi/regional scripts). **Intel-Forge** deploys a specialized multi-stage OCR pipeline:

```
[Raw Document / PDF / Scan]
            │
            ▼
┌───────────────────────────────────────┐
│ 1. Document Image Preprocessing       │
│    • Adaptive Binarization (Otsu)     │
│    • Deskewing & Perspective Correction│
│    • Background Noise & Stamp Removal │
└──────────────────┬────────────────────┘
                   ▼
┌───────────────────────────────────────┐
│ 2. Layout & Structure Segmentation    │
│    • Header & Police Station Detection│
│    • Tabular Section Separation       │
│    • Accused / Complainant Field Slicing
└──────────────────┬────────────────────┘
                   ▼
┌───────────────────────────────────────┐
│ 3. Deep Multilingual OCR Engine       │
│    • PaddleOCR (Bilingual Devanagari) │
│    • TrOCR for Handwritten Field Crops│
│    • Tesseract 5.0 fallback           │
└──────────────────┬────────────────────┘
                   ▼
┌───────────────────────────────────────┐
│ 4. NLP Named Entity & IPC Extractor   │
│    • Extract Names, Aliases, Ages     │
│    • Extract IPC / BNS Sections       │
│    • Extract Incident Dates/Locations │
└──────────────────┬────────────────────┘
                   ▼
[Structured JSON Output ➔ Entity Resolution Pipeline]
```

* **OCR Features:**
  * **Multilingual Recognition**: Accurately transcribes mixed Hindi and English FIR text.
  * **Layout-Aware Parsing**: Distinguishes between complainant details, accused information, seized items, and officer signatures.
  * **IPC/BNS Section Tagging**: Automatically detects legal penal codes (e.g., IPC 302, 395, 420 or modern Bharatiya Nyaya Sanhita equivalents) and correlates with crime taxonomies.
  * **Confidence-Driven Review**: Marks low-confidence text segments for human-in-the-loop verification via the manual data entry portal.

---

### 2. 👁️ Computer Vision & Surveillance Analytics

* **Object Detection & Tracking**: Real-time bounding-box generation using `YOLOv8x` for pedestrians, motorbikes, cars, bags, and weapons.
* **Tracking by Detection**: Uses `ByteTrack` and `DeepSORT` with visual embedding extractors to track persons across multiple camera feeds.
* **Attribute Extraction**: Automatic zero-shot and classification-based identification of clothing colors (e.g., "red shirt", "black helmet"), vehicle make, and license plates (ANPR).
* **Cross-Camera Trajectory Generation**: Reconstructs suspect movements across time-stamped CCTV camera coordinates.

---

### 3. 🗄️ Tri-Store Knowledge Architecture

```
                                  ┌───────────────────────────────┐
                                  │      INTEL-FORGE DATABASE     │
                                  │           TRI-STORE           │
                                  └───────────────┬───────────────┘
                                                  │
                ┌─────────────────────────────────┼─────────────────────────────────┐
                ▼                                 ▼                                 ▼
   ┌────────────────────────┐        ┌────────────────────────┐        ┌────────────────────────┐
   │    🕸️ NEO4J (Graph)    │        │   🗂️ QDRANT (Vector)   │        │   🍃 MONGODB (Docs)    │
   ├────────────────────────┤        ├────────────────────────┤        ├────────────────────────┤
   │ • Suspect & Group Nodes│        │ • BGE-M3 1024-dim Vecs │        │ • Raw Scanned Docs     │
   │ • CALLS / MET Edges    │        │ • FIR Semantic Search  │        │ • Full OCR Text Blobs  │
   │ • Graph Data Science   │        │ • Suspect Image Re-ID  │        │ • CCTV Frame Cache     │
   │ • Community Detection  │        │ • Natural Lang Queries │        │ • Audit Trail Logs     │
   └────────────────────────┘        └────────────────────────┘        └────────────────────────┘
```

* **Neo4j Graph Model**:
  * `(:Suspect)-[:COMMUNICATED_WITH {timestamp, duration}]->(:Suspect)`
  * `(:Suspect)-[:ASSOCIATE_OF]->(:Suspect)`
  * `(:Suspect)-[:MENTIONED_IN]->(:FIR {ipc_sections})`
  * `(:Suspect)-[:SPOTTED_AT {time, camera_id}]->(:Location)`
* **Graph Algorithms Executed**:
  * *Louvain Community Detection*: Uncovers hidden criminal rings and sub-syndicates.
  * *Betweenness & Degree Centrality*: Identifies gang kingpins, couriers, and primary coordinators.
  * *Shortest Path (Dijkstra/A\*)*: Connects indirect links between unknown suspects and verified kingpins.

---

### 4. 🤖 LangGraph Multi-Agent Orchestrator

The intelligence layer is driven by an autonomous stateful multi-agent system executing on top of local LLMs:

```mermaid
stateDiagram-v2
    [*] --> InvestigatorPrompt: Officer asks question
    InvestigatorPrompt --> QueryDecomposer: LangGraph State Machine
    QueryDecomposer --> RouterNode: Determine Intent
    
    state RouterNode {
        [*] --> CheckEntities
        CheckEntities --> QueryNeo4j: Graph Relationship Query
        CheckEntities --> QueryQdrant: Semantic / Text Similarity
        CheckEntities --> QueryVision: Video Bounding Box & Re-ID
    }

    QueryNeo4j --> ResultSynthesizer
    QueryQdrant --> ResultSynthesizer
    QueryVision --> ResultSynthesizer

    ResultSynthesizer --> EvidenceValidator: Cross-Check Source Citations
    EvidenceValidator --> FinalLeadReport: Generate Lead Dossier
    FinalLeadReport --> [*]
```

* **Offline LLM Engine**: Powered by `llama.cpp` hosting quantized models (e.g., `Llama-3-8B-Instruct-Q5_K_M`), guaranteeing **sub-second tool calling without ever transmitting a single packet over the WAN**.
* **Self-Refining Cypher Queries**: The agent generates, tests, and corrects Cypher queries against the Neo4j schema dynamically.
* **Evidence Chain of Custody**: Every statement produced by the agent is linked back to an exact FIR paragraph, CDR timestamp, or CCTV frame index.

---

### 5. 🖥️ Desktop Command Center (Electron.js)

* **Interactive Network Canvas**: Hardware-accelerated dynamic graph rendering with zoom, filter by gang, filter by degree, and timeline playback.
* **Multi-Camera Playback Hub**: Syncs video feeds with extracted trajectories and suspect detections.
* **Natural Language Lead Terminal**: An integrated terminal where investigators can prompt:
  > *"Show all associates of Suspect X who were spotted within 500m of the crime scene between 10:00 PM and 11:30 PM on August 15th."*
* **Export Dossier**: Generates formatted, court-ready PDF investigative briefs with graphical link charts and evidence citations.

---

## 🔄 End-to-End Investigation Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Officer as 👮 Investigating Officer
    participant GUI as 🖥️ Electron Dashboard
    participant Agent as 🤖 LangGraph Agent
    participant Graph as 🕸️ Neo4j Graph DB
    participant Vector as 🗂️ Qdrant Vector DB
    participant Vision as 👁️ Video/OCR Store

    Officer->>GUI: "Who are the key contacts of Vikram seen near Cyber Hub on Monday?"
    GUI->>Agent: Send query with active case context
    Agent->>Vector: Semantic search FIRs & surveillance tags for "Cyber Hub" & "Monday"
    Vector-->>Agent: Returns Camera IDs [CAM-04, CAM-09] and Timestamp window
    Agent->>Vision: Query visual detections for suspect features & CDR tower logs
    Vision-->>Agent: Returns Match: Suspect "Vikram" (Conf: 0.94) with Phone +91-98XXXXX
    Agent->>Graph: Execute Cypher: Find 2-hop contacts of Vikram during window
    Graph-->>Agent: Returns Nodes [Ramesh, Deepak] + Edge Details (5 calls, 1 joint FIR)
    Agent->>Agent: Synthesize evidence, compute centrality & rank leads
    Agent->>GUI: Deliver structured lead report + Graph Sub-network payload
    GUI->>Officer: Display interactive relationship graph + synchronized video clips
```

---

## 📁 Repository Directory Structure

```
Intel-Forge/
├── 📁 .github/                      # CI/CD workflows and issue templates
├── 📁 apps/
│   ├── 📁 desktop-client/          # Electron.js + React.js Desktop Command Center
│   │   ├── 📁 src/
│   │   │   ├── 📁 components/      # Graph canvas, video player, chat terminal
│   │   │   ├── 📁 hooks/           # State & IPC hooks
│   │   │   └── 📄 main.js          # Electron main process
│   │   └── 📄 package.json
│   └── 📁 api-server/              # FastAPI Local Backend Server
│       ├── 📁 routers/             # Agent, Ingestion, Graph, and Vision endpoints
│       └── 📄 server.py
├── 📁 core/
│   ├── 📁 agent/                   # LangGraph Multi-Agent Workflows
│   │   ├── 📄 orchestrator.py      # StateGraph definition & execution nodes
│   │   ├── 📄 prompts.py           # Structured system prompts for criminal analytics
│   │   └── 📁 tools/               # CypherQuery, VectorSearch, CDRParser tools
│   ├── 📁 vision/                  # Computer Vision & Video Analytics
│   │   ├── 📄 detector.py          # YOLOv8 object & person detection
│   │   ├── 📄 tracker.py           # ByteTrack / DeepSORT tracking logic
│   │   └── 📄 reid.py              # Visual feature extraction & Re-ID
│   ├── 📁 ocr/                     # Document & FIR Ingestion Pipeline
│   │   ├── 📄 preprocessor.py      # Image deskewing, binarization, cleaning
│   │   ├── 📄 ocr_engine.py        # PaddleOCR / Tesseract 5 integration
│   │   ├── 📄 parser.py            # Layout analysis & FIR section splitter
│   │   └── 📄 ner.py               # Named Entity Recognition (IPC, Names, Places)
│   ├── 📁 storage/                 # Database Interfaces & Fixtures (Manav Garg)
│   │   ├── 📄 neo4j_client.py      # Graph queries & GDS algorithms
│   │   ├── 📄 qdrant_client.py     # BGE-M3 vector indexing & retrieval
│   │   ├── 📄 mongo_client.py      # Raw document and video metadata store
│   │   └── 📄 data_fixtures.py     # Seed scripts & manual ingestion endpoints
│   └── 📁 llm/                     # Local LLM Server & Quantization Scripts
│       ├── 📄 llama_runner.py      # llama.cpp Python bindings & inference loop
│       └── 📄 config.py
├── 📁 data/                        # Sample offline datasets (FIRs, CDRs, CCTV clips)
├── 📁 docs/                        # Architecture specs, SOPs, and manuals (Aayush Grover)
├── 📄 docker-compose.yml           # Complete offline container orchestration
├── 📄 requirements.txt             # Python dependencies
└── 📄 README.md                    # Project documentation
```

---

## ⚡ Setup & Offline Installation Guide

### 📦 1. Prerequisites (Air-Gapped Deployment)

Ensure the target air-gapped workstation satisfies the following requirements:
* **Operating System**: Ubuntu 22.04 LTS / Debian 12 / RHEL 9 (or Windows 11 Enterprise)
* **GPU**: NVIDIA RTX 3060 or higher (8GB+ VRAM recommended for vision + quantized LLM)
* **Memory**: 16 GB RAM minimum (32 GB recommended)
* **Software**: Docker Engine + Docker Compose, Python 3.10+, Node.js 18+

### 🚀 2. Quickstart Execution

```bash
# 1. Clone or copy the offline package into the air-gapped directory
git clone https://github.com/kumarsutanu09das/Intel-Forge.git
cd Intel-Forge

# 2. Launch local databases (Neo4j, Qdrant, MongoDB) in offline mode
docker-compose up -d

# 3. Create Python virtual environment
python3 -m venv venv
source venv/bin/activate
pip install --no-index --find-links=./offline_wheels -r requirements.txt

# 4. Initialize database schemas & test fixtures
python3 core/storage/data_fixtures.py --init

# 5. Start the backend API & Agent Server
uvicorn apps.api-server.server:app --host 127.0.0.1 --port 8000 --reload

# 6. Launch the Electron Desktop Command Center (in a separate terminal)
cd apps/desktop-client
npm install --offline
npm run start
```

---

## 🔒 Security, Integrity & Compliance

* 🛡️ **Zero WAN Transmission**: Absolutely no telemetry, outbound API calls, or external cloud dependencies.
* 🔐 **Role-Based Access Control (RBAC)**: Fine-grained permissions separating Case Officers, Intelligence Analysts, and Senior Administrators.
* 📜 **Immutable Audit Logging**: Every query, lead generation step, and manual data modification is recorded with cryptographic timestamps for legal evidentiary admissibility.
* ⚖️ **Chain of Custody**: Cryptographic hashing (SHA-256) of all uploaded evidence documents, CDR files, and raw CCTV footage upon ingestion.

---

## 🏆 Smart India Hackathon (SIH 2026)

* **Problem Statement ID**: `26189`
* **Theme**: Security & Surveillance / Law Enforcement
* **Problem Statement Organization**: Ministry of Home Affairs (MHA)
* **Team**: **Intel-Forge Team** (Lead: *Sutanu Kumar Das*)

---

<div align="center">

*Built with ❤️ and dedicated to strengthening sovereign national security infrastructure.*

</div>