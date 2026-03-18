# Data Model Documentation

## Overview

The Course Materials RAG System uses a set of Pydantic and dataclass models to represent course content through its lifecycle: from raw document files, through structured metadata, to chunked vector embeddings. This document describes each model, its purpose, and how models relate to one another.

---

## Entity Relationship Diagram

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
    Course ||--o{ Lesson : contains
    Course ||--o{ CourseChunk : "chunked into"
    Lesson ||--o{ CourseChunk : "source of"
    CourseChunk }o--|| VectorStore_course_content : "stored in"
    Course }o--|| VectorStore_course_catalog : "indexed in"
    Session ||--o{ Message : contains

    Course {
        string title PK
        string course_link
        string instructor
    }

    Lesson {
        int lesson_number PK
        string title
        string lesson_link
    }

    CourseChunk {
        string content
        string course_title FK
        int lesson_number FK
        int chunk_index
    }

    Message {
        string role
        string content
    }

    Session {
        string session_id PK
        int max_history
    }

    VectorStore_course_catalog {
        string id PK
        string document
        json metadata
        vector embedding
    }

    VectorStore_course_content {
        string id PK
        string document
        json metadata
        vector embedding
    }
```

---

## Domain Models

### Course

**File:** `backend/models.py` — Class: `Course(BaseModel)`

Represents a complete course with its metadata and lesson list. The `title` field serves as the unique identifier throughout the system.

| Field         | Type           | Required           | Description                                                                    |
| ------------- | -------------- | ------------------ | ------------------------------------------------------------------------------ |
| `title`       | `str`          | Yes                | Course title — used as the unique identifier (primary key) in the vector store |
| `course_link` | `str \| None`  | No                 | URL link to the course (e.g., DeepLearning.AI)                                 |
| `instructor`  | `str \| None`  | No                 | Name of the course instructor                                                  |
| `lessons`     | `List[Lesson]` | No (default: `[]`) | Ordered list of lessons belonging to this course                               |

**Source:** Parsed from course document files by `DocumentProcessor.process_course_document()`.

---

### Lesson

**File:** `backend/models.py` — Class: `Lesson(BaseModel)`

Represents a single lesson within a course.

| Field           | Type          | Required | Description                                          |
| --------------- | ------------- | -------- | ---------------------------------------------------- |
| `lesson_number` | `int`         | Yes      | Sequential lesson number (0-based, e.g., 0, 1, 2...) |
| `title`         | `str`         | Yes      | Lesson title text                                    |
| `lesson_link`   | `str \| None` | No       | URL link to the specific lesson                      |

**Source:** Parsed from lesson markers in course documents (format: `Lesson N: Title`).

---

### CourseChunk

**File:** `backend/models.py` — Class: `CourseChunk(BaseModel)`

Represents a text chunk from a course, ready for vector embedding and storage. This is the fundamental unit of information retrieval in the RAG system.

| Field           | Type          | Required | Description                                                            |
| --------------- | ------------- | -------- | ---------------------------------------------------------------------- |
| `content`       | `str`         | Yes      | The actual text content of this chunk (includes lesson context prefix) |
| `course_title`  | `str`         | Yes      | Title of the course this chunk belongs to (foreign key)                |
| `lesson_number` | `int \| None` | No       | Lesson number this chunk originates from                               |
| `chunk_index`   | `int`         | Yes      | Global position index of this chunk within the course document         |

**Chunking Configuration (from `Config`):**

- `CHUNK_SIZE`: 800 characters per chunk
- `CHUNK_OVERLAP`: 100 characters overlap between consecutive chunks

**Content Format:** Each chunk's content is prefixed with context:

- First chunk of a lesson: `"Lesson {N} content: {text}"`
- Subsequent chunks in the last lesson: `"Course {title} Lesson {N} content: {text}"`

---

### SearchResults

**File:** `backend/vector_store.py` — Class: `SearchResults` (dataclass)

Container for vector search results returned by ChromaDB queries.

| Field       | Type                   | Description                                                                   |
| ----------- | ---------------------- | ----------------------------------------------------------------------------- |
| `documents` | `List[str]`            | Matched document text content                                                 |
| `metadata`  | `List[Dict[str, Any]]` | Metadata for each matched document (course_title, lesson_number, chunk_index) |
| `distances` | `List[float]`          | Similarity distances (lower = more similar)                                   |
| `error`     | `str \| None`          | Error message if the search failed                                            |

**Factory Methods:**

- `from_chroma(chroma_results)` — Creates from raw ChromaDB query output
- `empty(error_msg)` — Creates an empty result set with error

---

### Message

**File:** `backend/session_manager.py` — Class: `Message` (dataclass)

Represents a single message in a conversation session.

| Field     | Type  | Description                               |
| --------- | ----- | ----------------------------------------- |
| `role`    | `str` | Message sender: `"user"` or `"assistant"` |
| `content` | `str` | The message text                          |

---

## API Request/Response Models

### QueryRequest

**File:** `backend/app.py` — Class: `QueryRequest(BaseModel)`

| Field        | Type          | Required | Description                            |
| ------------ | ------------- | -------- | -------------------------------------- |
| `query`      | `str`         | Yes      | User's natural-language question       |
| `session_id` | `str \| None` | No       | Session ID for conversation continuity |

### QueryResponse

**File:** `backend/app.py` — Class: `QueryResponse(BaseModel)`

| Field        | Type        | Description                                |
| ------------ | ----------- | ------------------------------------------ |
| `answer`     | `str`       | AI-generated answer (may contain Markdown) |
| `sources`    | `List[str]` | Source references                          |
| `session_id` | `str`       | Session ID                                 |

### CourseStats

**File:** `backend/app.py` — Class: `CourseStats(BaseModel)`

| Field           | Type        | Description                |
| --------------- | ----------- | -------------------------- |
| `total_courses` | `int`       | Number of ingested courses |
| `course_titles` | `List[str]` | All course titles          |

---

## Vector Store Collections

ChromaDB stores data in two collections, both using the `all-MiniLM-L6-v2` sentence-transformer model for embeddings.

### course_catalog

Stores one document per course for semantic course-name resolution.

| Field          | Storage           | Description                             |
| -------------- | ----------------- | --------------------------------------- |
| `id`           | ChromaDB ID       | Course title (same as `Course.title`)   |
| `document`     | ChromaDB document | Course title text (used for embedding)  |
| `title`        | Metadata          | Course title                            |
| `instructor`   | Metadata          | Instructor name                         |
| `course_link`  | Metadata          | URL to the course                       |
| `lessons_json` | Metadata          | JSON-serialized array of lesson objects |
| `lesson_count` | Metadata          | Number of lessons                       |

### course_content

Stores one document per text chunk for content retrieval.

| Field           | Storage           | Description                                 |
| --------------- | ----------------- | ------------------------------------------- |
| `id`            | ChromaDB ID       | Format: `{title_underscored}_{chunk_index}` |
| `document`      | ChromaDB document | Chunk text content (used for embedding)     |
| `course_title`  | Metadata          | Course title this chunk belongs to          |
| `lesson_number` | Metadata          | Lesson number (or null)                     |
| `chunk_index`   | Metadata          | Position index of the chunk                 |

---

## Configuration Model

**File:** `backend/config.py` — Class: `Config` (dataclass)

| Field               | Type  | Default                    | Description                                  |
| ------------------- | ----- | -------------------------- | -------------------------------------------- |
| `ANTHROPIC_API_KEY` | `str` | From `.env`                | API key for Anthropic Claude                 |
| `ANTHROPIC_MODEL`   | `str` | `claude-sonnet-4-20250514` | Claude model to use                          |
| `EMBEDDING_MODEL`   | `str` | `all-MiniLM-L6-v2`         | Sentence-transformer model for embeddings    |
| `CHUNK_SIZE`        | `int` | `800`                      | Maximum characters per text chunk            |
| `CHUNK_OVERLAP`     | `int` | `100`                      | Character overlap between consecutive chunks |
| `MAX_RESULTS`       | `int` | `5`                        | Maximum search results to return per query   |
| `MAX_HISTORY`       | `int` | `2`                        | Number of conversation exchanges to retain   |
| `CHROMA_PATH`       | `str` | `./chroma_db`              | File path for ChromaDB persistent storage    |
