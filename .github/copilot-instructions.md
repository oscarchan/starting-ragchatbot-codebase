# Copilot Instructions - Course Materials RAG System

## Build & Run Commands

### Development Server

```bash
# Quick start (recommended)
./run.sh

# Manual start
cd backend
uv run uvicorn app:app --reload --port 8000
```

### Installation

```bash
# Install dependencies
uv sync
```

### Access Points

- Web Interface: http://localhost:8000
- API Docs: http://localhost:8000/docs

## High-Level Architecture

This is a **Retrieval-Augmented Generation (RAG) system** for course materials, combining semantic search with AI generation.

### Core Flow

1. **Document Ingestion**: Course documents → chunked → embedded → stored in ChromaDB
2. **Query Processing**: User query → semantic search → retrieve relevant chunks → augment LLM prompt → generate response
3. **Session Management**: Conversation history maintained per session (last 2 exchanges by default)

### Key Components

| Component             | Purpose                                                                                                              | Location                        |
| --------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| **RAGSystem**         | Main orchestrator coordinating all components                                                                        | `backend/rag_system.py`         |
| **VectorStore**       | ChromaDB interface for semantic search with 2 collections: `course_catalog` (metadata) and `course_content` (chunks) | `backend/vector_store.py`       |
| **AIGenerator**       | Claude API client with tool-use support                                                                              | `backend/ai_generator.py`       |
| **DocumentProcessor** | Parses course documents and creates chunks                                                                           | `backend/document_processor.py` |
| **SessionManager**    | Manages conversation history (max 2 exchanges)                                                                       | `backend/session_manager.py`    |
| **CourseSearchTool**  | Anthropic tool definition for course search with smart name matching                                                 | `backend/search_tools.py`       |

### Data Flow for Query

```
User Query → FastAPI endpoint → RAGSystem.query()
  → SessionManager (get history)
  → AIGenerator.generate_response()
    → Claude calls CourseSearchTool if needed
      → VectorStore.search() → ChromaDB semantic search
    → Claude generates final response with context
  → SessionManager (save exchange)
  → Return answer + sources
```

### Collections in ChromaDB

- **course_catalog**: Stores course metadata (title, instructor) for smart course name resolution
- **course_content**: Stores text chunks with metadata (course_title, lesson_number, chunk_index)

## Key Conventions

### Data Models (Pydantic)

- **Course**: title, instructor, lessons, course_link
- **Lesson**: lesson_number, title, lesson_link
- **CourseChunk**: content, course_title, lesson_number, chunk_index
- Models live in `backend/models.py`

### Configuration

- All config in `backend/config.py` as dataclass
- Environment variables loaded from `.env` file
- Key settings:
  - `CHUNK_SIZE`: 800 characters
  - `CHUNK_OVERLAP`: 100 characters
  - `MAX_RESULTS`: 5 search results
  - `MAX_HISTORY`: 2 conversation exchanges
  - `EMBEDDING_MODEL`: "all-MiniLM-L6-v2"
  - `ANTHROPIC_MODEL`: "claude-sonnet-4-20250514"

### ChromaDB Querying Pattern

The VectorStore uses a two-step search pattern:

1. **Course name resolution**: If user provides partial course name, search `course_catalog` collection to find exact title match
2. **Content search**: Query `course_content` collection with optional filters (course_title, lesson_number)

Example:

```python
# User searches with "MCP" → resolved to exact title "Introduction to MCP"
results = self.course_content.query(
    query_texts=[query],
    n_results=5,
    where={"course_title": "Introduction to MCP"}  # Built from resolution
)
```

### Tool Use Pattern (Claude API)

The AI can use the `search_course_content` tool defined in `search_tools.py`:

- Tool is registered via `ToolManager`
- Claude decides when to call it based on query
- AIGenerator handles tool execution loop automatically
- Only ONE tool call allowed per query (enforced by system prompt)

### Session Management

- Each conversation has a unique session_id
- Session stores Message objects with role ("user"/"assistant") and content
- History trimmed to last `MAX_HISTORY * 2` messages (user+assistant pairs)
- Format for Claude: `"Previous conversation:\nUser: ...\nAssistant: ..."`

### FastAPI Endpoints

- **POST /api/query**: Main query endpoint (accepts QueryRequest, returns QueryResponse)
- **GET /api/courses**: Returns course statistics (total count, titles list)
- **GET /**: Serves static frontend (index.html)

### Frontend Integration

Simple static files in `frontend/`:

- `index.html`: Chat interface
- `script.js`: API calls to `/api/query`
- `style.css`: UI styles

CORS is wide open (`allow_origins=["*"]`) for development.

## Mermaid Diagrams

### Diagram Standards

All Mermaid diagrams in documentation SHALL use the **handDrawn style** with a consistent theme for visual coherence.

### Standard Mermaid Configuration

Every Mermaid diagram MUST include the following initialization block:

```mermaid
%%{init: {'theme':'dark','themeVariables': { 'background':'#0f172a','primaryColor':'#2563eb','primaryTextColor':'#ffffff','primaryBorderColor':'#334155','lineColor':'#94a3b8','secondaryColor':'#0b1220','tertiaryColor':'#0b1220','fontSize':'16px','fontFamily':'Inter, system-ui, -apple-system, "Segoe UI", Roboto'},'flowchart':{'curve':'basis','htmlLabels':false},'look':'handDrawn'}}%%
```

### Diagram Types and Examples

#### 1. Flowchart (Process Flow)

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#fff','primaryTextColor':'#000','primaryBorderColor':'#000','lineColor':'#000','secondaryColor':'#fff','tertiaryColor':'#fff','fontSize':'16px','fontFamily':'Comic Sans MS, cursive'},'flowchart':{'curve':'basis','htmlLabels':false},'look':'handDrawn'}}%%
graph TD
    A["Start Process"] --> B["Process Data"]
    B --> C{Decision?}
    C -->|Yes| D["Output Result"]
    C -->|No| E["Handle Error"]
    D --> F["End"]
```

#### 2. Sequence Diagram (Interactions)

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#fff','primaryTextColor':'#000','primaryBorderColor':'#000','lineColor':'#000','secondaryColor':'#fff','tertiaryColor':'#fff','fontSize':'16px','fontFamily':'Comic Sans MS, cursive'},'look':'handDrawn'}}%%
sequenceDiagram
    User->>API: Query Request
    API->>RAGSystem: Process Query
    RAGSystem->>VectorStore: Search Documents
    VectorStore-->>RAGSystem: Return Results
    RAGSystem->>AIGenerator: Generate Response
    AIGenerator-->>RAGSystem: Return Response
    RAGSystem-->>API: Final Answer
    API-->>User: Query Response
```

#### 3. Entity Relationship Diagram (Data Models)

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#fff','primaryTextColor':'#000','primaryBorderColor':'#000','lineColor':'#000','secondaryColor':'#fff','tertiaryColor':'#fff','fontSize':'16px','fontFamily':'Comic Sans MS, cursive'},'look':'handDrawn'}}%%
erDiagram
    COURSE ||--o{ LESSON : contains
    LESSON ||--o{ CHUNK : contains
    COURSE {
        string title PK
        string instructor
        string course_link
    }
    LESSON {
        int lesson_number
        string title
        string lesson_link
    }
    CHUNK {
        string id PK
        string content
        int chunk_index
    }
```

#### 4. Architecture/Context Diagram (System Overview)

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#fff','primaryTextColor':'#000','primaryBorderColor':'#000','lineColor':'#000','secondaryColor':'#fff','tertiaryColor':'#fff','fontSize':'16px','fontFamily':'Comic Sans MS, cursive'},'flowchart':{'curve':'basis','htmlLabels':false},'look':'handDrawn'}}%%
graph TB
    User["👤 User"]
    System["RAG Chatbot System"]
    LLM["🤖 LLM Provider<br/>(Claude)"]
    VectorDB["🗄️ Vector Database<br/>(ChromaDB)"]

    User -->|Queries| System
    System -->|API Calls| LLM
    System -->|Semantic Search| VectorDB
    LLM -->|Responses| System
```

### Diagram Placement in AsciiDoc

Store all Mermaid diagrams in `docs/diagrams/` with `.mmd` extension and reference them in AsciiDoc files:

```asciidoc
=== Architecture Overview

mermaid::diagrams/architecture-context.mmd[]
```

### Common Diagram Locations

| Diagram                     | Location       | Purpose                                    |
| --------------------------- | -------------- | ------------------------------------------ |
| architecture-context.mmd    | docs/diagrams/ | System context and external dependencies   |
| architecture-container.mmd  | docs/diagrams/ | High-level container/service decomposition |
| architecture-component.mmd  | docs/diagrams/ | Component-level architecture               |
| component-interactions.mmd  | docs/diagrams/ | Component message flows                    |
| usecase-\*.mmd              | docs/diagrams/ | User interaction flows                     |
| data-models-erd.mmd         | docs/diagrams/ | Entity relationships                       |
| deployment-architecture.mmd | docs/diagrams/ | Environment setup                          |
| cicd-pipeline.mmd           | docs/diagrams/ | Build and deployment pipeline              |
| query-performance-flow.mmd  | docs/diagrams/ | Query processing optimization              |

### Diagram Conventions

1. **Labeling**: Use clear, descriptive labels in nodes
2. **Icons**: Include emoji for visual identification (👤 User, 🤖 AI, 🗄️ Database, etc.)
3. **Colors**: Use primary colors consistently (defined in init block)
4. **Direction**: Use `graph TD` (top-down) or `graph LR` (left-right) for clarity
5. **Connections**: Use descriptive edge labels for clarity
6. **Size**: Keep diagrams focused; split complex flows into multiple diagrams

### Example: Adding a New Diagram

When creating a new diagram in documentation:

```asciidoc
=== Query Processing Flow

mermaid::diagrams/query-processing-flow.mmd[]

This diagram shows the complete flow from user input to final response.
```

**File: docs/diagrams/query-processing-flow.mmd**

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#fff','primaryTextColor':'#000','primaryBorderColor':'#000','lineColor':'#000','secondaryColor':'#fff','tertiaryColor':'#fff','fontSize':'16px','fontFamily':'Comic Sans MS, cursive'},'flowchart':{'curve':'basis','htmlLabels':false},'look':'handDrawn'}}%%
graph TD
    A["User Query"] --> B["FastAPI Endpoint"]
    B --> C["RAGSystem.query"]
    C --> D["Get Session History"]
    D --> E["AIGenerator.generate_response"]
    E --> F{Tool Use?}
    F -->|Yes| G["VectorStore.search"]
    G --> H["Return Results"]
    H --> I["Generate Final Response"]
    F -->|No| I
    I --> J["Update Session"]
    J --> K["Return to User"]
```

## Technical Notes

### Warnings Suppression

`backend/app.py` suppresses resource_tracker warnings from multiprocessing at module top

### ChromaDB Persistence

- Database stored at `./chroma_db` (configurable via `CHROMA_PATH`)
- Uses SentenceTransformer embedding function
- Anonymized telemetry disabled

### Error Handling

- API errors raise HTTPException with 500 status
- VectorStore returns SearchResults with optional error field
- Empty results handled gracefully with descriptive messages

### Adding Course Documents

Two methods in RAGSystem:

1. `add_course_document(file_path)`: Single file
2. `add_course_folder(folder_path, clear_existing=False)`: Batch processing
   - Skips already-processed courses by checking existing titles
   - Optional `clear_existing` flag for fresh rebuild

## Documentation

See `docs/` folder for detailed guides (AsciiDoc format):

- `SYSTEM_OVERVIEW.adoc`: Architecture diagrams and use cases
- `DEVELOPMENT_GUIDE.adoc`: Development workflows
- `TESTING.adoc`: Testing strategies
- `API.adoc`, `DEPLOYMENT_GUIDE.adoc`, `OPERATIONS_GUIDE.adoc`, `SECURITY.adoc`

All documentation uses **Mermaid diagrams in handDrawn style** for consistency and visual appeal.
