---
config:
  theme: neutral
  themeVariables:
    fontSize: 16px
    fontFamily: "Arial, Helvetica, sans-serif"
  look: neo
---

```mermaid
C4Context
  title System Context — Course Materials RAG Assistant

  Person(learner, "Learner", "A student or professional who wants to<br/>explore and ask questions about course materials")

  System(cms, "Course Materials Assistant", "AI-powered chatbot that retrieves relevant<br/>course content and generates natural language<br/>answers using RAG (Retrieval-Augmented Generation)")

  System_Ext(anthropic, "Anthropic Claude API", "Large language model (Claude Sonnet)<br/>that generates responses and decides<br/>which search tools to invoke")

  SystemDb_Ext(courseDocs, "Course Document Files", "Text files containing course transcripts,<br/>lesson content, titles, and instructor info<br/>stored on the server file system")

  Rel(learner, cms, "Asks natural language questions<br/>about courses and lessons", "Browser / HTTP")
  Rel(cms, anthropic, "Sends query + conversation history,<br/>receives generated answer", "HTTPS / REST")
  Rel(cms, courseDocs, "Reads and indexes on startup", "File I/O")
```
