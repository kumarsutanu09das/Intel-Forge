<div align="center">
  
  # 🕵️‍♂️ Intel-Forge  
  ### *Comprehensive Criminal Network Analysis Workflow*
  
  [![SIH 2024](https://img.shields.io/badge/Smart_India_Hackathon-2024-orange?style=for-the-badge&logoColor=white)](https://sih.gov.in/)
  [![Problem Statement](https://img.shields.io/badge/Problem_Statement-26189-blue?style=for-the-badge&logoColor=white)](#)
  [![Environment](https://img.shields.io/badge/Environment-Air--Gapped-red?style=for-the-badge&logoColor=white)](#)
  
</div>

<br/>

> **Intel-Forge** is an advanced, fully localized criminal network analysis workflow designed specifically for air-gapped environments under Ministry of Home Affairs (MHA) control. By combining computer vision, natural language processing, and graph data science, it transforms raw multimedia evidence into actionable investigative leads.

---

## 👥 Meet the Team

| Role | Name |
| :--- | :--- |
| 👑 **Team Leader** | **Sutanu Kumar Das** |
| 💻 **Member** | **Shruti** |
| 💻 **Member** | **Divit Singh** |
| 💻 **Member** | **Aayush Grover** |
| 💻 **Member** | **Adarsh Singh** |

---

## 🛠️ Technology Stack

<div align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white" alt="Neo4j" />
  <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/LLaMA-043644?style=for-the-badge&logo=meta&logoColor=white" alt="LLaMA" />
</div>

---

## 🏗️ Architecture & Workflow

### 📥 1. Data Ingestion
Ingests diverse data sources crucial for criminal investigations:
- 📹 **CCTV Video**
- 📄 **FIRs & Reports**
- 📞 **CDR (Call Detail Record) Logs**

### 🧠 2. AI Processing Layer
Transforms raw data into structured insights:
- **Computer Vision Pipeline:**
  - `Object Detection` (YOLOv8, OpenCV)
  - `Visual Attribute Extraction` (e.g., Clothing colors, types)
  - `Object Tracking` (ByteTrack / DeepSORT)
- **Document & Text Processing:**
  - `OCR & Document Parsing` for FIRs & Reports
  - `NLP Named Entity Recognition`
  - `CDR Parsing`
- **Entity Extraction & Resolution:**
  - Cross-references extracted data (Names, Locations) using similarity metrics and supporting evidence to resolve entities with confidence scores.

### 🗄️ 3. Knowledge Storage
Persistent and robust structural storage supporting complex querying:
- 🕸️ **Graph DB (Neo4j):** Stores relationships between entities (people, places, events).
- 🍃 **MongoDB:** Stores unstructured documents and raw extracted texts.
- 🗂️ **Qdrant:** Vector Database using high-dimensional embeddings (*BGE-M3*) for semantic search capabilities.

### 📈 4. Analytics & Intelligence
Computes correlations and insights on the stored data:
- **Graph Data Science (Neo4j):** 
  - `Community Detection`
  - `Centrality Analysis`
  - `Shortest Path finding`
- **Vector Search:** Semantic Search and Hybrid Filtering across documents and attributes.
- **Multimodal Correlation:** Correlates structured and unstructured data findings across multiple modes of input.

### 🤖 5. Agentic Investigation & Dashboard
The interface and logical execution hub for investigators:
- 🕵️‍♂️ **Agent Orchestrator (LangGraph):** Handles natural language queries from officers, deciding which tools to call.
- 🧠 **Local LLM:** Powered by `llama.cpp` using a quantized model, ensuring processing stays strictly within the air-gapped system.
- 🛠️ **Tools Integrations:** Has programmatic access to query Neo4j, Vector DB, and CCTV feeds.
- 📊 **Investigator Dashboard:** Outputs explainable, evidence-backed investigative leads derived seamlessly from natural language questions.

---

## 🔒 Security
- 🛡️ **Air-Gapped Environment (MHA Control):** Fully local tools and execution (Local LLM, local databases, etc.) ensure secure operation with no external internet connection required.