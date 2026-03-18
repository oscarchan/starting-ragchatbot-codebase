# System Overview — Course Materials RAG Assistant

> **Audience:** New engineers onboarding to this codebase.
> **Last updated:** 2026-03-18

---

## Table of Contents

1. [Product Purpose](#1-product-purpose)
2. [Major Use Cases](#2-major-use-cases)
3. [Product Features](#3-product-features)
4. [High-Level Architecture](#4-high-level-architecture)
5. [Component Summary](#5-component-summary)
6. [API Entry Points](#6-api-entry-points)
7. [Data Models](#7-data-models)
8. [Sequence Diagrams](#8-sequence-diagrams)

---

## 1. Product Purpose

The **Course Materials RAG Assistant** is an AI-powered chat application that lets learners ask natural language questions about a library of pre-loaded educational course materials. It uses **Retrieval-Augmented Generation (RAG)** to ground Claude's answers in the actual course transcripts, ensuring responses are factual, citation-backed, and narrowly scoped to the available content rather than general internet knowledge.

The system currently supports courses delivered as plain-text transcripts (`.txt`) with a structured header format. On startup it indexes all documents in the `docs/` folder into a local ChromaDB vector store, making them instantly queryable through a chat interface.

---

## 2. Major Use Cases

### UC-1 — Ask a question about a specific course

> **As a learner**, I want to ask a natural language question about a specific course so that I can quickly understand what is covered without reading through every lesson transcript myself.

**Acceptance criteria:**

- The system retrieves the most relevant course content chunks.
- The response is grounded in actual course material and cites its sources.
- The learner sees which course and lesson the answer came from.

---

### UC-2 — Ask about a specific lesson

> **As a learner**, I want to ask what was covered in a particular lesson (e.g., "What was in Lesson 5 of the MCP course?") so that I can decide whether to watch or revisit that lesson.

**Acceptance criteria:**

- The system filters the vector search to the specified lesson number.
- The answer summarises that lesson's content accurately.

---

### UC-3 — Discover courses covering a topic

> **As a learner**, I want to ask "Are there any courses that cover RAG?" so that I can find relevant courses across the whole catalogue without browsing manually.

**Acceptance criteria:**

- The system searches across all indexed courses.
- The response lists relevant courses with enough context to judge their relevance.

---

### UC-4 — Have a multi-turn conversation

> **As a learner**, I want to ask follow-up questions in the same chat session so that I can progressively dig deeper into a topic without repeating context each time.

**Acceptance criteria:**

- Conversation history is maintained across messages in the same session.
- Follow-up questions that reference earlier answers are answered correctly.
- History is capped at a configurable number of exchanges to control token usage.

---

### UC-5 — Browse the course catalogue

> **As a learner**, I want to see which courses are loaded in the system when I open the app so that I know what I can ask about.

**Acceptance criteria:**

- The sidebar displays a count and list of all indexed course titles on page load.
- The list is always in sync with what is actually indexed in the vector store.

---

### UC-6 — Get help with suggested questions

> **As a first-time user**, I want to see example questions I can ask so that I know how to get value from the assistant quickly.

**Acceptance criteria:**

- A "Try asking" panel displays curated example questions.
- Clicking a suggestion populates the input and submits it automatically.

---

## 3. Product Features

| #   | Feature                           | Description                                                                                                                                        |
| --- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| F1  | **Semantic course search**        | Uses sentence-transformer embeddings (`all-MiniLM-L6-v2`) to find the most relevant content chunks for any query, regardless of exact wording      |
| F2  | **Fuzzy course-name matching**    | Users can refer to a course by partial name (e.g., `"MCP"` or `"computer use"`) and the system resolves the best matching full course title        |
| F3  | **Lesson-level filtering**        | Searches can be scoped to a specific lesson number, reducing noise in results                                                                      |
| F4  | **AI tool-use loop**              | Claude autonomously decides if a search is necessary and invokes the `search_course_content` tool at most once per query, preventing over-fetching |
| F5  | **Multi-turn conversation**       | Session IDs persist abbreviated conversation history (last N exchanges), enabling coherent follow-up questions                                     |
| F6  | **Source citations**              | Each answer surfaces the course and lesson numbers the content was retrieved from, displayed in a collapsible sources panel                        |
| F7  | **Markdown rendering**            | AI responses are rendered as formatted Markdown in the chat UI (via `marked.js`)                                                                   |
| F8  | **Incremental document indexing** | On startup, only new (previously unseen) course documents are indexed — existing courses are skipped to avoid duplicates                           |
| F9  | **Course stats panel**            | The sidebar shows a live count and list of all indexed courses fetched from the vector store                                                       |
| F10 | **Suggested questions**           | Pre-populated example questions guide first-time users                                                                                             |

---

## 4. High-Level Architecture

### C4 Level 1 — System Context

See [c4-context.md](c4-context.md)

The assistant sits between the learner and two external systems:

- **Anthropic Claude API** — generates answers and decides which tools to call
- **Course Document Files** — plain-text transcripts read from disk on startup

### C4 Level 2 — Containers

See [c4-container.md](c4-container.md)

Three runtime containers:

| Container        | Technology               | Role                                                |
| ---------------- | ------------------------ | --------------------------------------------------- |
| **Frontend**     | HTML / CSS / Vanilla JS  | Single-page chat application served as static files |
| **Backend API**  | Python / FastAPI         | REST API + RAG orchestration engine                 |
| **Vector Store** | ChromaDB (SQLite-backed) | Persisted embedding storage for semantic search     |

### C4 Level 3 — Components

See [c4-component.md](c4-component.md)

The backend is composed of six focused components wired together by the RAG System orchestrator.

---

## 5. Component Summary

| Component              | File(s)                                                           | Purpose                                                                                                                                                                                        |
| ---------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **FastAPI App**        | `backend/app.py`                                                  | HTTP entry point. Defines `POST /api/query` and `GET /api/courses`. Mounts the frontend as static files. Triggers document loading on startup.                                                 |
| **RAG System**         | `backend/rag_system.py`                                           | Central orchestrator. Coordinates: document ingestion → vector indexing, query → AI generation → session update. Owns all component references.                                                |
| **Document Processor** | `backend/document_processor.py`                                   | Parses course `.txt` files into `Course` + `List[CourseChunk]` objects. Extracts metadata headers, detects lesson boundaries, and splits content into sentence-aware overlapping chunks.       |
| **Vector Store**       | `backend/vector_store.py`                                         | Manages two ChromaDB collections (`course_catalog`, `course_content`). Resolves fuzzy course names via vector search. Applies course/lesson metadata filters during content search.            |
| **AI Generator**       | `backend/ai_generator.py`                                         | Wraps the Anthropic Python SDK. Builds the system prompt (with optional conversation history) and runs the synchronous tool-use loop until Claude returns a final text answer.                 |
| **Session Manager**    | `backend/session_manager.py`                                      | In-memory store of `session_id → List[Message]`. Issues new session IDs, appends exchanges, and formats history as a string for the system prompt. Caps history at `MAX_HISTORY * 2` messages. |
| **Tool Manager**       | `backend/search_tools.py` (`ToolManager`)                         | Registry of AI-callable tools. Provides Anthropic tool definitions to the AI Generator and dispatches `execute_tool()` calls by name.                                                          |
| **Course Search Tool** | `backend/search_tools.py` (`CourseSearchTool`)                    | Implements the `search_course_content` tool. Delegates to `VectorStore.search()`, formats the ranked results as labelled chunks, and tracks source citations for the UI.                       |
| **Config**             | `backend/config.py`                                               | Dataclass holding all tunable constants: model names, chunk sizes, history limits, ChromaDB path. Reads secrets from `.env`.                                                                   |
| **Frontend**           | `frontend/index.html`, `frontend/script.js`, `frontend/style.css` | Browser SPA. Manages session state, sends queries, renders Markdown responses, displays sources and course stats.                                                                              |
| **Data Models**        | `backend/models.py`                                               | Pydantic models: `Course`, `Lesson`, `CourseChunk`. Also `SearchResults` in `vector_store.py` and `Message` in `session_manager.py`.                                                           |

---

## 6. API Entry Points

Full specification: [../api/api-spec.md](../api/api-spec.md)

| Method | Path           | Description                                                                    |
| ------ | -------------- | ------------------------------------------------------------------------------ |
| `POST` | `/api/query`   | Submit a natural language question; returns AI answer, sources, and session ID |
| `GET`  | `/api/courses` | Returns total course count and list of course titles                           |
| `GET`  | `/`            | Serves the frontend SPA (static files from `frontend/`)                        |

### Quick Example

```bash
# Ask a question
curl -X POST http://localhost:8000/api/query \
  -H "Content-Type: application/json" \
  -d '{"query": "What is RAG?", "session_id": null}'

# Get course list
curl http://localhost:8000/api/courses
```

---

## 7. Data Models

Full documentation: [../data-model/data-model.md](../data-model/data-model.md)

### Core domain models

| Model           | File                         | Description                                                    |
| --------------- | ---------------------------- | -------------------------------------------------------------- |
| `Course`        | `backend/models.py`          | Course metadata: title (PK), link, instructor, lessons list    |
| `Lesson`        | `backend/models.py`          | Lesson metadata: number, title, link                           |
| `CourseChunk`   | `backend/models.py`          | 800-char text fragment with course/lesson foreign keys         |
| `Message`       | `backend/session_manager.py` | A single `user` or `assistant` message in a session            |
| `SearchResults` | `backend/vector_store.py`    | Container for ChromaDB results: documents, metadata, distances |

### API transfer objects (Pydantic)

| Model           | Direction                            | Fields                              |
| --------------- | ------------------------------------ | ----------------------------------- |
| `QueryRequest`  | Request body for `POST /api/query`   | `query`, `session_id?`              |
| `QueryResponse` | Response body for `POST /api/query`  | `answer`, `sources[]`, `session_id` |
| `CourseStats`   | Response body for `GET /api/courses` | `total_courses`, `course_titles[]`  |

---

## 8. Sequence Diagrams

### UC-1 / UC-2 / UC-3 / UC-4 — Asking a question (main RAG flow)

See [seq-ask-question.md](seq-ask-question.md)

Key steps:

1. Frontend `POST /api/query`
2. RAGSystem fetches session history from SessionManager
3. AIGenerator calls Claude with the query, history, and tool definitions
4. Claude optionally invokes `search_course_content` → VectorStore → ChromaDB
5. Tool results are fed back to Claude; Claude produces a final text answer
6. Session history updated; response + sources returned to the browser

---

### Application startup — Document loading

See [seq-document-loading.md](seq-document-loading.md)

Key steps:

1. FastAPI `startup` event fires
2. RAGSystem scans `docs/` for `.txt` / `.pdf` / `.docx` files
3. DocumentProcessor parses each file into `Course` + `CourseChunk` objects
4. New courses are indexed into ChromaDB (`course_catalog` + `course_content`)
5. Already-indexed courses are skipped (idempotent)

---

### UC-5 — Loading course stats

See [seq-load-course-stats.md](seq-load-course-stats.md)

Key steps:

1. Browser `DOMContentLoaded` → `GET /api/courses`
2. RAGSystem queries ChromaDB for course count and titles
3. Sidebar updated with live course list
