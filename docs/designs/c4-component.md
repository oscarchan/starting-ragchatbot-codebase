---
config:
  theme: neutral
  themeVariables:
    fontSize: 16px
    fontFamily: "Arial, Helvetica, sans-serif"
  look: neo
---

```mermaid
C4Component
  title Component Diagram — Backend API (FastAPI Server)

  Container_Ext(frontend, "Frontend", "HTML/JS", "Sends HTTP requests to the API")
  ContainerDb_Ext(chromadb, "Vector Store", "ChromaDB", "Persists embedding vectors")
  System_Ext(anthropic, "Anthropic Claude API", "LLM inference & tool-use")
  SystemDb_Ext(courseDocs, "Course Document Files", "Plain-text transcripts on disk")

  Container_Boundary(backend, "Backend API") {
    Component(appPy, "FastAPI App", "app.py", "HTTP entry point. Defines REST endpoints,<br/>handles CORS, serves static frontend,<br/>and triggers document loading on startup.")

    Component(ragSystem, "RAG System", "rag_system.py", "Central orchestrator. Coordinates<br/>document ingestion, query processing,<br/>tool invocation, and session updates.")

    Component(docProcessor, "Document Processor", "document_processor.py", "Parses raw course text files into<br/>structured Course and CourseChunk<br/>objects. Splits text into overlapping chunks.")

    Component(vectorStore, "Vector Store", "vector_store.py", "Manages two ChromaDB collections:<br/>course_catalog (metadata) and<br/>course_content (chunks). Performs<br/>semantic search with course/lesson filters.")

    Component(aiGenerator, "AI Generator", "ai_generator.py", "Calls Anthropic Claude API.<br/>Handles multi-turn tool-use loops:<br/>sends tool results back to Claude<br/>until a final text response is returned.")

    Component(sessionMgr, "Session Manager", "session_manager.py", "Maintains in-memory conversation<br/>history per session. Caps history<br/>to MAX_HISTORY exchanges.")

    Component(toolMgr, "Tool Manager", "search_tools.py", "Registry of AI-callable tools.<br/>Executes tools by name and<br/>aggregates source citations.")

    Component(searchTool, "Course Search Tool", "search_tools.py", "Implements the search_course_content<br/>tool exposed to Claude. Delegates<br/>to VectorStore and formats ranked results.")
  }

  Rel(frontend, appPy, "HTTP requests", "POST /api/query, GET /api/courses")
  Rel(appPy, ragSystem, "query() /<br/>add_course_folder() /<br/>get_course_analytics()")
  Rel(ragSystem, docProcessor, "process_course_document()")
  Rel(ragSystem, vectorStore, "add_course_metadata() /<br/>add_course_content() /<br/>search()")
  Rel(ragSystem, aiGenerator, "generate_response()")
  Rel(ragSystem, sessionMgr, "get/add conversation history")
  Rel(ragSystem, toolMgr, "get_tool_definitions() /<br/>execute_tool()")
  Rel(toolMgr, searchTool, "execute(query, course_name, lesson_number)")
  Rel(searchTool, vectorStore, "search()")
  Rel(aiGenerator, anthropic, "messages.create()", "HTTPS")
  Rel(vectorStore, chromadb, "query() / add()", "ChromaDB SDK")
  Rel(docProcessor, courseDocs, "read files", "File I/O")
```
