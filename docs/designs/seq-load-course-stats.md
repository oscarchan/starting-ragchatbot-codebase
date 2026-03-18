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
  participant VS as Vector Store<br/>(vector_store.py)
  participant DB as ChromaDB

  Learner->>FE: Page load / DOMContentLoaded

  FE->>API: GET /api/courses

  API->>RAG: get_course_analytics()
  RAG->>VS: get_course_count()
  VS->>DB: course_catalog.count()
  DB-->>VS: integer count
  VS-->>RAG: count

  RAG->>VS: get_existing_course_titles()
  VS->>DB: course_catalog.get(include=["metadatas"])
  DB-->>VS: list of metadata records
  VS-->>RAG: list of course title strings

  RAG-->>API: { total_courses, course_titles }
  API-->>FE: { total_courses, course_titles }

  FE->>FE: Render course count<br/>and title list in sidebar
  FE-->>Learner: Course stats panel updated
```
