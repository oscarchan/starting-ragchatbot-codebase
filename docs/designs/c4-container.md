---
config:
  theme: neutral
  themeVariables:
    fontSize: 16px
    fontFamily: "Arial, Helvetica, sans-serif"
  look: neo
---

```mermaid
C4Container
  title Container Diagram — Course Materials RAG Assistant

  Person(learner, "Learner", "Asks questions about course content")

  System_Boundary(cms, "Course Materials Assistant") {
    Container(frontend, "Frontend", "HTML / CSS / JavaScript", "Single-page chat UI served as<br/>static files. Renders AI responses<br/>as Markdown, displays course stats<br/>and suggested questions.")

    Container(backend, "Backend API", "Python / FastAPI", "REST API server. Orchestrates<br/>the RAG pipeline: session management,<br/>document retrieval, and AI generation.")

    ContainerDb(chromadb, "Vector Store", "ChromaDB (SQLite)", "Persists sentence-embedding vectors<br/>for course metadata and chunked<br/>course content. Enables semantic search.")
  }

  System_Ext(anthropic, "Anthropic Claude API", "Generates responses;<br/>invokes search tools via<br/>Anthropic tool-use protocol")

  SystemDb_Ext(courseDocs, "Course Document Files", "Plain-text course transcripts<br/>on the server file system")

  Rel(learner, frontend, "Interacts via chat", "Browser / HTTP")
  Rel(frontend, backend, "POST /api/query<br/>GET /api/courses", "HTTP / JSON")
  Rel(backend, chromadb, "Store and query<br/>embedding vectors", "ChromaDB Python SDK")
  Rel(backend, anthropic, "LLM inference &<br/>tool-use calls", "HTTPS / REST")
  Rel(backend, courseDocs, "Parse and chunk<br/>documents on startup", "File I/O")
```
