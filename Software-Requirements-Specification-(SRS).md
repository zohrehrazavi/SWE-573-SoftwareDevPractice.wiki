## 1. Introduction

### 1.1 Purpose
This document defines the functional and non-functional requirements for the research collaboration platform. The platform enables users to explore, connect, and visualize research-related data, with a focus on **graph-based visualization** and **collaborative research workflows**.

### 1.2 Scope
The system will:
- Allow users to create, connect, and disconnect research nodes.
- Support data sources such as **Wikidata** and user-generated content.
- Provide a shared **graph-based visualization** of research findings.
- Enable **persistent discussions on research topics through a messaging forum**.
- Users can create accounts and contribute under an alias, while guests can only view research boards.

### 1.3 Definitions, Acronyms, and Abbreviations
- **Node**: A data point in the research graph.
- **Edge**: A connection between two nodes.
- **Wikidata**: A free, linked database that can serve as a data source.
- **LLM**: Large Language Models (AI-powered analysis tools, optional integration).

## 2. Functional Requirements
* Users can **create research boards** by entering descriptions and titles.
* The platform **automatically extracts key details** (e.g., names, locations, objects) from user input.
* Users can **approve, edit, or remove** extracted details.
* The system **suggests relevant entries from Wikidata** where applicable.
* **Graph visualization** dynamically updates as users add new data.
* Users can **search and filter boards** by tags.
* Users can **collaborate** by adding new findings to existing boards.
* Users can **participate in discussions through a dedicated forum within each research board.**

## 3. Non-Functional Requirements
* The system should support **real-time updates** for new contributions.
* The **chat feature** should enable threaded discussions on research cases.
* The platform should be **accessible via web** with a responsive UI.

## 4. External Interfaces

### 4.1 User Interface
- **Web-based** UI with interactive graphs.
- **Homepage with search functionality**.
- **Node creation and editing panels**.

### 4.2 API Integration
- Connection to **Wikidata API** for importing external data.
- Future support for **AI-based suggestions (optional)**.

## 5. Constraints
- The platform will initially support **only English**.
- AI integration is **optional**, with priority given to Wikidata connections.
- Real-time collaboration features will be **limited to discussions** (no live chat required).