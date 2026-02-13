# Architecture Diagram: Capital Markets Regulatory Compliance Assistant

```mermaid
graph TB
    %% Frontend Layer
    subgraph "Frontend Layer"
        UI[Web UI]
        UI --> |HTTP/WebSocket| JS[JavaScript App]
        JS --> |REST API| Flask
        UI -.-> |Static Files| CSS[CSS Styles]
        UI -.-> |Templates| HTML[HTML Templates]
    end

    %% Backend Layer
    subgraph "Backend Layer - Flask Application"
        Flask[Flask App]
        Flask --> API1[/api/chat]
        Flask --> API2[/api/chat/stream]
        Flask --> API3[/api/new-session]
        Flask --> Static[Static Files]
        Flask --> Templates[Templates]
    end

    %% Core Business Logic
    subgraph "Core Components"
        Config[Configuration Manager]
        SessionMgr[Session Manager]
        PIIChecker[PII Detector]
        PromptBuilder[Prompt Builder]
        Guardrails[Guardrails Engine]
    end

    %% AI/LLM Integration
    subgraph "AI/LLM Layer"
        LangChain[LangChain Client]
        LLM[External LLM API]
        LangChain --> |API Calls| LLM
    end

    %% Data Layer
    subgraph "Data Layer"
        Context[Context.json<br/>Knowledge Base]
        ConfigFile[config.py<br/>Settings]
        Memory[In-Memory<br/>Session Store]
    end

    %% Connections
    JS --> API1
    JS --> API2
    JS --> API3
    
    API1 --> PIIChecker
    API2 --> PIIChecker
    API3 --> SessionMgr
    
    PIIChecker --> |Clean Message| SessionMgr
    SessionMgr --> |Session Data| Memory
    SessionMgr --> |System Prompt| PromptBuilder
    
    PromptBuilder --> |Complete Prompt| LangChain
    PromptBuilder --> |Context| Context
    PromptBuilder --> |Guardrails| Guardrails
    
    Config --> |Load Config| ConfigFile
    
    Flask --> |Initialize| Config
    Flask --> |Initialize| SessionMgr

    %% Styling
    classDef frontend fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef backend fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef core fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    classDef ai fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef data fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    
    class UI,JS,CSS,HTML frontend
    class Flask,API1,API2,API3,Static,Templates backend
    class Config,SessionMgr,PIIChecker,PromptBuilder,Guardrails core
    class LangChain,LLM ai
    class Context,ConfigFile,Memory data
```

## Component Overview

### Frontend Layer
- **Web UI**: HTML-based chat interface
- **JavaScript App**: Handles user interactions, streaming responses, markdown formatting
- **CSS Styles**: Modern UI with animations and responsive design
- **HTML Templates**: Jinja2 templates for rendering

### Backend Layer - Flask Application
- **Flask App**: Main web application server
- **API Endpoints**:
  - `/api/chat`: Standard chat endpoint
  - `/api/chat/stream`: Streaming chat endpoint
  - `/api/new-session`: Session management
- **Static Files**: Serves CSS, JS, and other assets
- **Templates**: Renders HTML pages

### Core Components
- **Configuration Manager**: Loads and manages application settings
- **Session Manager**: Handles user sessions and conversation history
- **PII Detector**: Scans for personally identifiable information
- **Prompt Builder**: Constructs system prompts with context and guardrails
- **Guardrails Engine**: Enforces safety and compliance rules

### AI/LLM Layer
- **LangChain Client**: Interfaces with external LLM APIs
- **External LLM API**: The actual language model service

### Data Layer
- **Context.json**: Knowledge base with regulatory information
- **config.py**: Application configuration settings
- **In-Memory Store**: Session data and conversation history

## Data Flow

1. **User Input** → JavaScript captures message
2. **PII Check** → Message scanned for sensitive data
3. **Session Management** → Retrieve/create session context
4. **Prompt Building** → Combine system prompt, context, and guardrails
5. **LLM Processing** → Send to external LLM via LangChain
6. **Response Streaming** → Real-time response back to frontend
7. **UI Updates** → Display formatted response with markdown, copy buttons, timestamps

## Key Features

- **Real-time Streaming**: Word-by-word response streaming
- **PII Protection**: Automatic detection and blocking of sensitive information
- **Session Management**: Persistent conversation context
- **Guardrails**: Safety and compliance enforcement
- **Rich Formatting**: Markdown support with syntax highlighting
- **Responsive UI**: Modern design with animations and transitions
