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
  participant FastAPI as FastAPI App<br/>(app.py)
  participant RAG as RAG System<br/>(rag_system.py)
  participant VS as Vector Store<br/>(vector_store.py)
  participant DP as Document Processor<br/>(document_processor.py)
  participant DB as ChromaDB
  participant FS as File System<br/>(docs/ folder)

  Note over FastAPI: @app.on_event("startup") fires

  FastAPI->>RAG: add_course_folder("../docs", clear_existing=False)
  RAG->>VS: get_existing_course_titles()
  VS->>DB: course_catalog.get()
  DB-->>VS: existing title IDs
  VS-->>RAG: set of known course titles

  loop For each .txt / .pdf / .docx file in docs/
    RAG->>DP: process_course_document(file_path)
    DP->>FS: read file content (UTF-8)
    FS-->>DP: raw text

    DP->>DP: Parse header lines<br/>(Course Title, Course Link, Instructor)
    DP->>DP: Detect lesson markers<br/>(Lesson N: <title> / Lesson Link: <url>)
    DP->>DP: chunk_text() — sentence-aware<br/>chunking with overlap

    DP-->>RAG: (Course object, List[CourseChunk])

    alt Course title NOT in existing titles
      RAG->>VS: add_course_metadata(course)
      VS->>DB: course_catalog.add(course_text, metadata, id=title)

      RAG->>VS: add_course_content(course_chunks)
      loop For each CourseChunk
        VS->>DB: course_content.add(chunk_text, metadata)
      end

      Note over RAG: Increments total_courses & total_chunks
    else Course title already indexed
      Note over RAG: Skip — avoid duplicate ingestion
    end
  end

  RAG-->>FastAPI: (total_courses_added, total_chunks_added)
  Note over FastAPI: Logs "Loaded N courses with M chunks"
```
