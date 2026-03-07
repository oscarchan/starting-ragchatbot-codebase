# GitHub Copilot Instructions

## Documentation Standards

### Document Organization

- All documents should be stored under the `/docs` folder using the following structure:
  - `docs/requirements/` — requirements documents
  - `docs/designs/` — design documents
  - `docs/adr/` — architecture decision records
  - `docs/implementation/` — implementation plans
  - `docs/api/` — API specifications
  - `docs/data-model/` — data model documents
- API specifications should always have their own dedicated files
- All diagrams should be Mermaid diagrams and stored in their own separate files

### Document Format

- All documents must be written in AsciiDoc format (.adoc)

### Mermaid Diagram Theme

All Mermaid diagrams must use the following theme configuration:

```
---
config:
  theme: neutral
  themeVariables:
    fontSize: 16px
    fontFamily: 'Arial, Helvetica, sans-serif'
  flowchart:
    curve: basis
    htmlLabels: true
  look: neo
---
```

**Note:** Use `<br/>` tags for line breaks in node labels when `htmlLabels: true` is enabled.
