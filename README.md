```mermaid

graph TD
    %% Styling Definitions
    classDef input fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#000
    classDef process fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000
    classDef storage fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#000
    classDef output fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#000
 
    subgraph Input_Layer ["Input Layer"]
        direction TB
        Figma[("🎨 Figma Design<br/>(Image/JSON)")]:::input
        Story[("📝 User Story<br/>(Requirements)")]:::input
        SchemaDump[("🗄️ Current Schema<br/>(DDL Dump)")]:::input
    end
 
    subgraph Knowledge_Base ["Knowledge Base (RAG)"]
        VectorDB[("🗃️ Vector Store<br/>(Table Embeddings)")]:::storage
        SchemaDump -->|Ingest & Index| VectorDB
    end
 
    subgraph Processing_Layer ["Agent Orchestration"]
        direction TB
        
        %% Agents
        VisionAgent("👁️ Visual Analyst<br/>(Multimodal LLM)"):::process
        RetrievalAgent("🔍 Schema Guardian<br/>(Context Retriever)"):::process
        ModelerAgent("🧠 The Modeler<br/>(Logic & Synthesis)"):::process
        Validator("🛡️ Enterprise Validator<br/>(Naming Conventions/3NF)"):::process
 
        %% Data Flow
        Figma --> VisionAgent
        Story --> RetrievalAgent
        VectorDB <-->|Query Existing Objects| RetrievalAgent
        
        VisionAgent -->|Extracted UI Entities| ModelerAgent
        RetrievalAgent -->|Relevant Table Definitions| ModelerAgent
        Story -->|Business Rules| ModelerAgent
        
        ModelerAgent -->|Draft Schema| Validator
        Validator -.->|Feedback Loop| ModelerAgent
    end
 
    subgraph Output_Layer ["Deliverables"]
        DDL["📜 SQL DDL Script<br/>(PostgreSQL/Oracle)"]:::output
        ERD["📊 ER Diagram Code<br/>(Mermaid/PlantUML)"]:::output
        
        Validator -->|Approved| DDL
        Validator -->|Approved| ERD
    end
```
