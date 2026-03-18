---
config:
  theme: neutral
  themeVariables:
    fontSize: 16px
    fontFamily: "Arial, Helvetica, sans-serif"
  look: neo
---

```mermaid
sequenceDiagram
  autonumber
  actor Learner
  participant FE as Frontend<br/>(Browser)
  participant API as FastAPI App<br/>(app.py)
  participant RAG as RAG System<br/>(rag_system.py)
  participant SM as Session Manager<br/>(session_manager.py)
  participant AI as AI Generator<br/>(ai_generator.py)
  participant Claude as Anthropic<br/>Claude API
  participant TM as Tool Manager<br/>(search_tools.py)
  participant ST as Course Search Tool<br/>(search_tools.py)
  participant VS as Vector Store<br/>(vector_store.py)
  participant DB as ChromaDB

  Learner->>FE: Types question and submits
  FE->>API: POST /api/query<br/>{ query, session_id }

  API->>RAG: query(query, session_id)

  alt No session_id provided
    RAG->>SM: create_session()
    SM-->>RAG: new session_id
  end

  RAG->>SM: get_conversation_history(session_id)
  SM-->>RAG: formatted history string (or null)

  RAG->>AI: generate_response(prompt, history, tools)

  AI->>Claude: messages.create(system, messages, tools)
  Note over Claude: Claude decides whether<br/>a tool call is needed

  alt Claude invokes search_course_content tool
    Claude-->>AI: stop_reason="tool_use"<br/>tool_use block (query, course_name?, lesson_number?)

    AI->>TM: execute_tool("search_course_content", ...)
    TM->>ST: execute(query, course_name, lesson_number)
    ST->>VS: search(query, course_name, lesson_number)

    VS->>DB: course_catalog.query() — resolve course name
    DB-->>VS: best-matching course title
    VS->>DB: course_content.query() — semantic search with filters
    DB-->>VS: ranked document chunks + metadata

    VS-->>ST: SearchResults (documents, metadata, distances)
    ST-->>TM: formatted results string + sources list
    TM-->>AI: tool result string

    AI->>Claude: messages.create with tool_result
    Claude-->>AI: stop_reason="end_turn"<br/>final text response
  else Claude answers directly (general knowledge)
    Claude-->>AI: stop_reason="end_turn"<br/>text response
  end

  AI-->>RAG: response text
  RAG->>TM: get_last_sources()
  TM-->>RAG: sources list
  RAG->>TM: reset_sources()

  RAG->>SM: add_exchange(session_id, query, response)

  RAG-->>API: (response, sources)
  API-->>FE: { answer, sources, session_id }

  FE->>FE: Render Markdown answer<br/>+ collapsible sources panel
  FE-->>Learner: Displays answer
```
