# Data Model — Course Materials RAG Assistant

This document describes the primary data models used by the system, as defined in [backend/models.py](../../backend/models.py) and [backend/session_manager.py](../../backend/session_manager.py).

---

## Domain Models

### `Course`

Represents a complete course ingested from a course document file.

| Field         | Type             | Required | Description                                                                   |
| ------------- | ---------------- | -------- | ----------------------------------------------------------------------------- |
| `title`       | `string`         | Yes      | Full course title. Serves as the **unique identifier** across the system      |
| `course_link` | `string \| null` | No       | URL to the course homepage (parsed from `Course Link:` header in source file) |
| `instructor`  | `string \| null` | No       | Instructor name (parsed from `Course Instructor:` header in source file)      |
| `lessons`     | `Lesson[]`       | No       | Ordered list of lessons within the course (default: empty list)               |

---

### `Lesson`

Represents a single lesson within a course.

| Field           | Type             | Required | Description                                                      |
| --------------- | ---------------- | -------- | ---------------------------------------------------------------- |
| `lesson_number` | `integer`        | Yes      | Sequential 0-based lesson number as found in the source document |
| `title`         | `string`         | Yes      | Lesson title (parsed from `Lesson N: <title>` markers)           |
| `lesson_link`   | `string \| null` | No       | URL to the lesson video/content page                             |

---

### `CourseChunk`

A text fragment of course content prepared for vector storage. Created by the `DocumentProcessor` during ingestion.

| Field           | Type              | Required | Description                                                                  |
| --------------- | ----------------- | -------- | ---------------------------------------------------------------------------- |
| `content`       | `string`          | Yes      | The actual text of the chunk (800 chars by default, with 100-char overlap)   |
| `course_title`  | `string`          | Yes      | Title of the parent course — used as a foreign key for filtering in ChromaDB |
| `lesson_number` | `integer \| null` | No       | Lesson number the chunk belongs to, or `null` if in the course preamble      |
| `chunk_index`   | `integer`         | Yes      | Sequential index of this chunk within the course document                    |

---

## Session Models

### `Message`

A single message in a conversation session, held in memory by `SessionManager`.

| Field     | Type     | Description                      |
| --------- | -------- | -------------------------------- |
| `role`    | `string` | Either `"user"` or `"assistant"` |
| `content` | `string` | The text content of the message  |

---

## API Transfer Objects

These Pydantic models are used exclusively for HTTP request/response serialization in [backend/app.py](../../backend/app.py).

### `QueryRequest`

| Field        | Type             | Required | Description                                          |
| ------------ | ---------------- | -------- | ---------------------------------------------------- |
| `query`      | `string`         | Yes      | The user's natural language question                 |
| `session_id` | `string \| null` | No       | Existing session token; `null` creates a new session |

### `QueryResponse`

| Field        | Type       | Description                                                               |
| ------------ | ---------- | ------------------------------------------------------------------------- |
| `answer`     | `string`   | Markdown-formatted AI-generated answer                                    |
| `sources`    | `string[]` | Source citations from the search tool (e.g., `"Course Title - Lesson 3"`) |
| `session_id` | `string`   | Session identifier for follow-up queries                                  |

### `CourseStats`

| Field           | Type       | Description                           |
| --------------- | ---------- | ------------------------------------- |
| `total_courses` | `integer`  | Number of courses indexed in ChromaDB |
| `course_titles` | `string[]` | List of all course title strings      |

---

## Vector Store Collections

ChromaDB stores two persistent collections, populated during application startup and document ingestion.

### `course_catalog`

Stores one document per course for semantic course-name resolution.

| ChromaDB Field         | Value                                  |
| ---------------------- | -------------------------------------- |
| `id`                   | Course title string (unique)           |
| `document`             | Course title (used for embedding)      |
| `metadata.title`       | Course title                           |
| `metadata.instructor`  | Instructor name                        |
| `metadata.course_link` | Course URL                             |
| `metadata.lessons`     | JSON-serialized list of lesson objects |

### `course_content`

Stores one document per `CourseChunk` for semantic content search.

| ChromaDB Field           | Value                                   |
| ------------------------ | --------------------------------------- |
| `id`                     | `"<course_title>_chunk_<chunk_index>"`  |
| `document`               | Chunk text content (used for embedding) |
| `metadata.course_title`  | Parent course title                     |
| `metadata.lesson_number` | Lesson number (integer or -1 if none)   |
| `metadata.chunk_index`   | Positional index of the chunk           |

---

## Entity Relationship

```mermaid
---
config:
  theme: neutral
  themeVariables:
    fontSize: 16px
    fontFamily: 'Arial, Helvetica, sans-serif'
  look: neo
---
erDiagram
    COURSE {
        string title PK
        string course_link
        string instructor
    }
    LESSON {
        int lesson_number PK
        string course_title FK
        string title
        string lesson_link
    }
    COURSE_CHUNK {
        string id PK
        string course_title FK
        int lesson_number FK
        int chunk_index
        string content
    }
    SESSION {
        string session_id PK
    }
    MESSAGE {
        string session_id FK
        string role
        string content
    }

    COURSE ||--o{ LESSON : "has"
    COURSE ||--o{ COURSE_CHUNK : "chunked into"
    LESSON ||--o{ COURSE_CHUNK : "contains"
    SESSION ||--o{ MESSAGE : "holds"
```
