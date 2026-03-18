# API Specification

## Overview

The Course Materials RAG System exposes a REST API via **FastAPI** running on **Uvicorn** at `http://localhost:8000`. The API provides two endpoints for querying course content and retrieving course statistics.

Interactive API documentation is auto-generated at `http://localhost:8000/docs` (Swagger UI).

---

## Base URL

```
http://localhost:8000/api
```

---

## Endpoints

### 1. Query Course Materials

Submit a natural-language question about course materials and receive an AI-generated answer with source references.

| Property           | Value              |
| ------------------ | ------------------ |
| **Method**         | `POST`             |
| **Path**           | `/api/query`       |
| **Content-Type**   | `application/json` |
| **Response Model** | `QueryResponse`    |

#### Request Body — `QueryRequest`

| Field        | Type             | Required | Description                                                                                 |
| ------------ | ---------------- | -------- | ------------------------------------------------------------------------------------------- |
| `query`      | `string`         | Yes      | The user's natural-language question                                                        |
| `session_id` | `string \| null` | No       | Session ID for conversation continuity. If omitted, a new session is created automatically. |

**Example Request:**

```json
{
  "query": "What is covered in lesson 5 of the MCP course?",
  "session_id": "session_1"
}
```

#### Response Body — `QueryResponse`

| Field        | Type       | Description                                                     |
| ------------ | ---------- | --------------------------------------------------------------- |
| `answer`     | `string`   | AI-generated answer (may contain Markdown)                      |
| `sources`    | `string[]` | List of source references (format: `"Course Title - Lesson N"`) |
| `session_id` | `string`   | Session ID for follow-up queries                                |

**Example Response:**

```json
{
  "answer": "Lesson 5 of the MCP course covers tool implementation patterns...",
  "sources": [
    "MCP: Build Rich-Context AI Apps with Anthropic - Lesson 5",
    "MCP: Build Rich-Context AI Apps with Anthropic - Lesson 4"
  ],
  "session_id": "session_1"
}
```

#### Error Response

| Status | Body                            | Condition                     |
| ------ | ------------------------------- | ----------------------------- |
| `500`  | `{"detail": "<error message>"}` | Any internal processing error |

---

### 2. Get Course Statistics

Retrieve a summary of all ingested courses.

| Property           | Value          |
| ------------------ | -------------- |
| **Method**         | `GET`          |
| **Path**           | `/api/courses` |
| **Response Model** | `CourseStats`  |

#### Response Body — `CourseStats`

| Field           | Type       | Description                             |
| --------------- | ---------- | --------------------------------------- |
| `total_courses` | `integer`  | Number of courses in the knowledge base |
| `course_titles` | `string[]` | List of all course titles               |

**Example Response:**

```json
{
  "total_courses": 4,
  "course_titles": [
    "Building Towards Computer Use with Anthropic",
    "MCP: Build Rich-Context AI Apps with Anthropic",
    "Introduction to RAG Systems",
    "Advanced Prompt Engineering"
  ]
}
```

#### Error Response

| Status | Body                            | Condition                     |
| ------ | ------------------------------- | ----------------------------- |
| `500`  | `{"detail": "<error message>"}` | Any internal processing error |

---

## Static File Serving

The FastAPI server also serves the frontend single-page application:

| Path      | Behavior                                        |
| --------- | ----------------------------------------------- |
| `/`       | Serves `frontend/index.html`                    |
| `/<path>` | Serves matching file from `frontend/` directory |

---

## CORS Configuration

The API is configured with permissive CORS to support development and proxy setups:

- **Allowed Origins:** `*`
- **Allowed Methods:** `*`
- **Allowed Headers:** `*`
- **Credentials:** Allowed

---

## Startup Behavior

On server startup, the application automatically:

1. Scans the `../docs` folder for course document files (`.txt`, `.pdf`, `.docx`)
2. Processes and ingests any new course documents into the vector store
3. Skips courses that have already been ingested (deduplication by course title)

This is handled by the `startup_event` hook in `app.py`.
