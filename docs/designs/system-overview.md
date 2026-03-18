# System Overview — Course Materials RAG System

## 1. Product Summary

The **Course Materials RAG System** is a full-stack web application that enables users to ask natural-language questions about a library of course materials and receive AI-generated, context-aware answers grounded in actual course content. It combines **Retrieval-Augmented Generation (RAG)** with **Anthropic Claude** to deliver accurate, sourced responses rather than pure hallucination.

### Target Users

- **Learners** reviewing or exploring course content
- **Educators** verifying what topics are covered across courses
- **Developers** building on or extending the RAG platform

---

## 2. Major Use Cases & Product Features

### Use Cases (User Story Format)

| ID   | User Story                                                                                                                                                                          | Feature                                    |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| UC-1 | **As a learner**, I want to ask a free-form question about course content **so that** I receive an accurate, AI-generated answer with references to the specific course and lesson. | Natural-language Q&A with source citations |
| UC-2 | **As a learner**, I want to ask follow-up questions in the same session **so that** the assistant remembers my previous questions and provides contextual answers.                  | Conversation history & session management  |
| UC-3 | **As a learner**, I want to filter my question to a specific course or lesson **so that** I get targeted answers from the exact material I'm studying.                              | Course & lesson-level search filtering     |
| UC-4 | **As an educator**, I want to see a list of all available courses **so that** I know what content is indexed and available.                                                         | Course catalog & statistics dashboard      |
| UC-5 | **As an educator**, I want new course documents to be automatically ingested when the server starts **so that** the knowledge base stays up-to-date without manual intervention.    | Automatic document ingestion on startup    |
| UC-6 | **As a learner**, I want to click suggested questions **so that** I can quickly explore the system's capabilities without composing my own query.                                   | Suggested question shortcuts               |

### Key Product Features

- **AI-Powered Q&A** — Claude generates answers grounded in retrieved course content
- **Semantic Search** — Vector similarity search across all course material using sentence embeddings
- **Tool-Based RAG** — Claude autonomously decides when to search and what to search for via Anthropic tool calling
- **Source Attribution** — Every answer includes references to the course and lesson it was drawn from
- **Session Memory** — Conversation history is maintained per session for contextual follow-ups
- **Auto-Ingestion** — Course documents are automatically processed and indexed on server startup
- **Web Chat Interface** — Clean, responsive chat UI with Markdown rendering and collapsible sources

---

## 3. High-Level Architecture

The system follows a layered architecture with clear separation between the frontend presentation, API layer, RAG orchestration, and infrastructure components.

### C4 Context Diagram — System in its environment

Shows the system as a black box interacting with its users and external dependencies.

```mermaid
---
config:
  theme: neutral
  themeVariables:
    fontSize: 16px
    fontFamily: 'Arial, Helvetica, sans-serif'
  flowchart:
    curve: basis
    htmlLabels: true
  look: neo
---
graph TB
    User["<b>User</b><br/>(Learner / Educator)<br/>Asks questions about<br/>course materials via<br/>web browser"]
    System["<b>Course Materials RAG System</b><br/>(Software System)<br/>Provides AI-powered Q&amp;A<br/>over ingested course content<br/>using retrieval-augmented generation"]
    Anthropic["<b>Anthropic Claude API</b><br/>(External Service)<br/>Large language model<br/>for generating natural<br/>language responses"]
    CourseDocs["<b>Course Documents</b><br/>(File System)<br/>Plain-text course scripts<br/>stored in /docs folder"]

    User -- "Asks questions about<br/>course materials" --> System
    System -- "Returns AI-generated<br/>answers with sources" --> User
    System -- "Sends prompts &amp;<br/>tool calls" --> Anthropic
    Anthropic -- "Returns generated<br/>text responses" --> System
    System -- "Reads &amp; processes<br/>on startup" --> CourseDocs

    classDef person fill:#08427B,stroke:#052E56,color:#fff
    classDef system fill:#1168BD,stroke:#0B4884,color:#fff
    classDef external fill:#999999,stroke:#6B6B6B,color:#fff

    class User person
    class System system
    class Anthropic,CourseDocs external
```

> Standalone diagram file: [c4-context-diagram.mmd](c4-context-diagram.mmd)

### C4 Container Diagram — Major containers and how they interact

Shows the internal containers (deployable units) of the system and their communication paths.

```mermaid
---
config:
  theme: neutral
  themeVariables:
    fontSize: 16px
    fontFamily: 'Arial, Helvetica, sans-serif'
  flowchart:
    curve: basis
    htmlLabels: true
  look: neo
---
graph TB
    User["<b>User</b><br/>(Learner / Educator)"]

    subgraph SystemBoundary["Course Materials RAG System"]
        direction TB
        Frontend["<b>Frontend SPA</b><br/>(HTML / CSS / JS)<br/>Chat interface for<br/>querying courses"]
        API["<b>FastAPI Server</b><br/>(Python / Uvicorn)<br/>REST API handling<br/>requests &amp; static files"]
        RAG["<b>RAG Orchestrator</b><br/>(Python)<br/>Coordinates document<br/>processing, search,<br/>&amp; AI generation"]
        DocProcessor["<b>Document Processor</b><br/>(Python)<br/>Parses course files,<br/>extracts metadata,<br/>chunks text"]
        VectorDB["<b>Vector Store</b><br/>(ChromaDB)<br/>Stores embeddings for<br/>course catalog &amp;<br/>course content"]
        AIGen["<b>AI Generator</b><br/>(Anthropic SDK)<br/>Manages Claude API<br/>calls &amp; tool execution"]
        SessionMgr["<b>Session Manager</b><br/>(Python / In-Memory)<br/>Tracks conversation<br/>history per session"]
        SearchTools["<b>Search Tools</b><br/>(Python)<br/>Tool abstraction for<br/>AI-driven semantic search"]
    end

    Anthropic["<b>Anthropic Claude API</b><br/>(External Service)"]
    CourseDocs["<b>Course Documents</b><br/>(/docs/*.txt)"]

    User -- "HTTPS" --> Frontend
    Frontend -- "REST API calls<br/>(JSON)" --> API
    API -- "Delegates queries<br/>&amp; startup loading" --> RAG
    RAG --> DocProcessor
    RAG --> VectorDB
    RAG --> AIGen
    RAG --> SessionMgr
    RAG --> SearchTools
    SearchTools -- "Semantic search" --> VectorDB
    AIGen -- "API calls<br/>(HTTPS/JSON)" --> Anthropic
    DocProcessor -- "Reads files" --> CourseDocs
    API -- "Serves static<br/>files" --> Frontend

    classDef person fill:#08427B,stroke:#052E56,color:#fff
    classDef container fill:#438DD5,stroke:#2E6295,color:#fff
    classDef external fill:#999999,stroke:#6B6B6B,color:#fff

    class User person
    class Frontend,API,RAG,DocProcessor,VectorDB,AIGen,SessionMgr,SearchTools container
    class Anthropic,CourseDocs external
```

> Standalone diagram file: [c4-container-diagram.mmd](c4-container-diagram.mmd)

### C4 Component Diagram — Internal components and their relationships

Shows the key classes/modules within each container and how they interact at the code level.

```mermaid
---
config:
  theme: neutral
  themeVariables:
    fontSize: 16px
    fontFamily: 'Arial, Helvetica, sans-serif'
  flowchart:
    curve: basis
    htmlLabels: true
  look: neo
---
graph TB
    subgraph Frontend["Frontend (HTML/CSS/JS)"]
        direction LR
        ChatUI["<b>Chat UI</b><br/>index.html + script.js<br/>Message display,<br/>input handling"]
        Sidebar["<b>Sidebar</b><br/>Course stats,<br/>suggested questions"]
    end

    subgraph API["FastAPI Server (app.py)"]
        direction LR
        QueryEndpoint["<b>POST /api/query</b><br/>Process user question,<br/>return AI answer + sources"]
        CoursesEndpoint["<b>GET /api/courses</b><br/>Return course count<br/>&amp; titles"]
        StartupHook["<b>Startup Event</b><br/>Auto-load course docs<br/>from /docs folder"]
        StaticMount["<b>Static File Mount</b><br/>Serve frontend at /"]
    end

    subgraph RAGSystem["RAG Orchestrator (rag_system.py)"]
        direction LR
        QueryMethod["<b>query()</b><br/>Orchestrate search<br/>&amp; AI generation"]
        AddCourseFolder["<b>add_course_folder()</b><br/>Bulk-load course docs"]
        Analytics["<b>get_course_analytics()</b><br/>Aggregate stats"]
    end

    subgraph Components["Core Components"]
        direction TB
        DP["<b>DocumentProcessor</b><br/>document_processor.py<br/>- read_file()<br/>- chunk_text()<br/>- process_course_document()"]
        VS["<b>VectorStore</b><br/>vector_store.py<br/>- search()<br/>- add_course_metadata()<br/>- add_course_content()"]
        AI["<b>AIGenerator</b><br/>ai_generator.py<br/>- generate_response()<br/>- _handle_tool_execution()"]
        SM["<b>SessionManager</b><br/>session_manager.py<br/>- create_session()<br/>- add_exchange()<br/>- get_conversation_history()"]
        TM["<b>ToolManager</b><br/>search_tools.py<br/>- register_tool()<br/>- execute_tool()"]
        CST["<b>CourseSearchTool</b><br/>search_tools.py<br/>- execute(query, ...)<br/>- _format_results()"]
    end

    ChatUI -- "POST /api/query" --> QueryEndpoint
    Sidebar -- "GET /api/courses" --> CoursesEndpoint
    QueryEndpoint --> QueryMethod
    CoursesEndpoint --> Analytics
    StartupHook --> AddCourseFolder

    QueryMethod --> SM
    QueryMethod --> AI
    QueryMethod --> TM
    AddCourseFolder --> DP
    AddCourseFolder --> VS
    Analytics --> VS
    TM --> CST
    CST --> VS
    AI -- "Anthropic API" --> AnthropicExt["<b>Claude API</b>"]

    classDef frontend fill:#B8D4E3,stroke:#7BA7C2,color:#333
    classDef api fill:#438DD5,stroke:#2E6295,color:#fff
    classDef rag fill:#85BBF0,stroke:#5A8AC0,color:#333
    classDef component fill:#438DD5,stroke:#2E6295,color:#fff
    classDef external fill:#999999,stroke:#6B6B6B,color:#fff

    class ChatUI,Sidebar frontend
    class QueryEndpoint,CoursesEndpoint,StartupHook,StaticMount api
    class QueryMethod,AddCourseFolder,Analytics rag
    class DP,VS,AI,SM,TM,CST component
    class AnthropicExt external
```

> Standalone diagram file: [c4-component-diagram.mmd](c4-component-diagram.mmd)

---

## 4. Component Summary

| Component              | Primary Purpose                                                                                                                            | Key Files / Packages                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| **Frontend SPA**       | Chat-based web interface for asking questions and viewing course stats                                                                     | `frontend/index.html`, `frontend/script.js`, `frontend/style.css` |
| **FastAPI Server**     | REST API layer — exposes endpoints and serves static frontend files                                                                        | `backend/app.py`                                                  |
| **RAG Orchestrator**   | Central coordinator — wires together document processing, search, AI generation, and session management                                    | `backend/rag_system.py`                                           |
| **Document Processor** | Reads course document files, extracts metadata (title, instructor, lessons), and splits content into overlapping text chunks               | `backend/document_processor.py`                                   |
| **Vector Store**       | Manages ChromaDB collections for course catalog and content; provides semantic search with optional course/lesson filtering                | `backend/vector_store.py`, `backend/chroma_db/`                   |
| **AI Generator**       | Interfaces with Anthropic Claude API; manages prompt construction, tool calling, and response extraction                                   | `backend/ai_generator.py`                                         |
| **Session Manager**    | Maintains in-memory conversation history per session; formats history for AI context injection                                             | `backend/session_manager.py`                                      |
| **Search Tools**       | Tool abstraction layer — defines `CourseSearchTool` for AI-driven vector search; manages tool registration, execution, and source tracking | `backend/search_tools.py`                                         |
| **Configuration**      | Centralized configuration via dataclass; loads API keys from `.env`                                                                        | `backend/config.py`                                               |
| **Data Models**        | Pydantic models for domain entities: `Course`, `Lesson`, `CourseChunk`                                                                     | `backend/models.py`                                               |

---

## 5. Entry Points

### Application Entry Point

| Entry Point         | File             | How to Run                                                  | Description                                                    |
| ------------------- | ---------------- | ----------------------------------------------------------- | -------------------------------------------------------------- |
| Shell script        | `run.sh`         | `./run.sh`                                                  | Creates `docs/` dir if missing, then starts the backend server |
| Direct server start | `backend/app.py` | `cd backend && uv run uvicorn app:app --reload --port 8000` | Starts FastAPI with Uvicorn on port 8000                       |

### API Endpoints

| Method | Path           | Handler              | Description                                      |
| ------ | -------------- | -------------------- | ------------------------------------------------ |
| `POST` | `/api/query`   | `query_documents()`  | Submit a question, get an AI answer with sources |
| `GET`  | `/api/courses` | `get_course_stats()` | Get total course count and list of titles        |
| `GET`  | `/`            | Static file mount    | Serves the frontend SPA                          |

> Full API documentation: [docs/api/api-specification.md](../api/api-specification.md)

---

## 6. Primary Data Models

The system uses three core domain models and two ChromaDB collections:

| Model           | File                         | Purpose                                                                       |
| --------------- | ---------------------------- | ----------------------------------------------------------------------------- |
| `Course`        | `backend/models.py`          | Represents a course with title, link, instructor, and lessons                 |
| `Lesson`        | `backend/models.py`          | Represents a single lesson (number, title, link) within a course              |
| `CourseChunk`   | `backend/models.py`          | A text chunk from a course lesson, ready for vector embedding                 |
| `SearchResults` | `backend/vector_store.py`    | Container for ChromaDB search results with documents, metadata, and distances |
| `Message`       | `backend/session_manager.py` | A single conversation message (role + content)                                |

### ChromaDB Collections

| Collection       | Content                                          | Key                     |
| ---------------- | ------------------------------------------------ | ----------------------- |
| `course_catalog` | One document per course (title text + metadata)  | Course title            |
| `course_content` | One document per text chunk (content + metadata) | `{title}_{chunk_index}` |

> Full data model documentation: [docs/data-model/data-model.md](../data-model/data-model.md)

---

## 7. Sequence Diagrams for Major Use Cases

### UC-1: User Asks a Question (Query Flow)

This is the primary use case — the complete journey from user input through AI-powered retrieval and generation back to the displayed answer.

```mermaid
---
config:
  theme: neutral
  themeVariables:
    fontSize: 16px
    fontFamily: 'Arial, Helvetica, sans-serif'
  look: neo
---
sequenceDiagram
    actor User
    participant FE as Frontend<br/>(script.js)
    participant API as FastAPI<br/>(app.py)
    participant RAG as RAGSystem<br/>(rag_system.py)
    participant SM as SessionManager
    participant AI as AIGenerator
    participant TM as ToolManager
    participant CST as CourseSearchTool
    participant VS as VectorStore<br/>(ChromaDB)
    participant Claude as Anthropic<br/>Claude API

    User->>FE: Types question & presses Enter
    FE->>API: POST /api/query<br/>{query, session_id}

    alt No session_id provided
        API->>SM: create_session()
        SM-->>API: new session_id
    end

    API->>RAG: query(query, session_id)
    RAG->>SM: get_conversation_history(session_id)
    SM-->>RAG: conversation history (or null)

    RAG->>AI: generate_response(query, history,<br/>tool_definitions, tool_manager)
    AI->>Claude: messages.create(messages, tools,<br/>system_prompt + history)
    Claude-->>AI: Response with tool_use<br/>(search_course_content)

    Note over AI: stop_reason == "tool_use"

    AI->>TM: execute_tool("search_course_content",<br/>{query, course_name?, lesson_number?})
    TM->>CST: execute(query, course_name, lesson_number)
    CST->>VS: search(query, course_name, lesson_number)

    alt course_name provided
        VS->>VS: _resolve_course_name()<br/>semantic match in course_catalog
    end

    VS->>VS: query course_content collection<br/>with optional filters
    VS-->>CST: SearchResults
    CST->>CST: _format_results()
    CST-->>TM: formatted text results
    TM-->>AI: tool_result content

    AI->>Claude: messages.create(messages +<br/>tool_results, no tools)
    Claude-->>AI: Final text response
    AI-->>RAG: response text

    RAG->>TM: get_last_sources()
    TM-->>RAG: source list
    RAG->>TM: reset_sources()
    RAG->>SM: add_exchange(session_id,<br/>query, response)
    RAG-->>API: (response, sources)

    API-->>FE: {answer, sources, session_id}
    FE->>FE: Render markdown response<br/>& collapsible sources
    FE-->>User: Displays answer
```

> Standalone diagram file: [seq-query-flow.mmd](seq-query-flow.mmd)

**Key observations:**

- Claude decides **autonomously** whether to use the search tool based on the question
- The search tool supports optional `course_name` and `lesson_number` filters — Claude decides what to pass
- Course name resolution uses **semantic matching** (not exact string match) against the catalog
- Two Claude API calls occur per query: one to decide tool use, one to generate the final answer
- Sources are tracked at the `CourseSearchTool` level and retrieved after generation

---

### UC-5: Automatic Document Ingestion on Startup

Shows how course documents are processed and indexed when the server starts.

```mermaid
---
config:
  theme: neutral
  themeVariables:
    fontSize: 16px
    fontFamily: 'Arial, Helvetica, sans-serif'
  look: neo
---
sequenceDiagram
    participant App as FastAPI<br/>startup_event
    participant RAG as RAGSystem
    participant DP as DocumentProcessor
    participant VS as VectorStore<br/>(ChromaDB)

    Note over App: Server starts (uvicorn)

    App->>RAG: add_course_folder("../docs",<br/>clear_existing=False)

    RAG->>VS: get_existing_course_titles()
    VS-->>RAG: existing_titles set

    loop For each .txt/.pdf/.docx file in /docs
        RAG->>DP: process_course_document(file_path)

        DP->>DP: read_file(file_path)
        DP->>DP: Parse metadata<br/>(title, link, instructor)
        DP->>DP: Parse lesson markers<br/>& extract content
        DP->>DP: chunk_text() per lesson<br/>(800 chars, 100 overlap)

        DP-->>RAG: (Course, List[CourseChunk])

        alt Course title NOT in existing_titles
            RAG->>VS: add_course_metadata(course)
            Note over VS: Embeds course title<br/>into course_catalog collection
            RAG->>VS: add_course_content(chunks)
            Note over VS: Embeds each chunk<br/>into course_content collection
            RAG->>RAG: Update existing_titles set
        else Course already exists
            Note over RAG: Skip — already ingested
        end
    end

    RAG-->>App: (total_courses, total_chunks)
    Note over App: "Loaded N courses<br/>with M chunks"
```

> Standalone diagram file: [seq-document-loading.mmd](seq-document-loading.mmd)

**Key observations:**

- Ingestion is **idempotent** — existing courses are detected and skipped
- Each course document is parsed for structured metadata (title, instructor, link, lessons)
- Content is split into **sentence-aware chunks** with configurable size (800 chars) and overlap (100 chars)
- Two ChromaDB collections are populated: `course_catalog` (one entry per course) and `course_content` (one entry per chunk)

---

### UC-4: View Course Statistics

Shows the flow when the frontend loads course information for the sidebar.

```mermaid
---
config:
  theme: neutral
  themeVariables:
    fontSize: 16px
    fontFamily: 'Arial, Helvetica, sans-serif'
  look: neo
---
sequenceDiagram
    actor User
    participant FE as Frontend<br/>(script.js)
    participant API as FastAPI<br/>(app.py)
    participant RAG as RAGSystem
    participant VS as VectorStore<br/>(ChromaDB)

    Note over FE: Page loads (DOMContentLoaded)
    FE->>FE: createNewSession()<br/>Show welcome message

    FE->>API: GET /api/courses
    API->>RAG: get_course_analytics()
    RAG->>VS: get_course_count()
    VS-->>RAG: count (int)
    RAG->>VS: get_existing_course_titles()
    VS-->>RAG: titles (List[str])
    RAG-->>API: {total_courses, course_titles}
    API-->>FE: {total_courses, course_titles}

    FE->>FE: Render sidebar<br/>course count & titles
    FE-->>User: Displays course stats<br/>in sidebar
```

> Standalone diagram file: [seq-course-stats.mmd](seq-course-stats.mmd)

---

## 8. Technology Stack

| Layer              | Technology            | Version                    | Purpose                                      |
| ------------------ | --------------------- | -------------------------- | -------------------------------------------- |
| Runtime            | Python                | ≥ 3.13                     | Application runtime                          |
| Package Manager    | uv                    | Latest                     | Dependency management                        |
| Web Framework      | FastAPI               | 0.116.1                    | REST API & static file serving               |
| ASGI Server        | Uvicorn               | 0.35.0                     | HTTP server                                  |
| LLM Provider       | Anthropic SDK         | 0.58.2                     | Claude API client                            |
| LLM Model          | Claude Sonnet 4       | `claude-sonnet-4-20250514` | Natural-language generation                  |
| Vector Database    | ChromaDB              | 1.0.15                     | Embedding storage & similarity search        |
| Embeddings         | Sentence Transformers | 5.0.0                      | `all-MiniLM-L6-v2` model for text embeddings |
| Frontend           | HTML / CSS / JS       | —                          | Single-page chat interface                   |
| Markdown Rendering | marked.js             | CDN                        | Client-side Markdown → HTML                  |
