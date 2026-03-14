# GitHub Copilot Instructions

## Documentation Standards

### Document Organization

- All documents should be stored under the `/docs` folder, organized by domain or feature:
  - `docs/decisions/` — architecture decision records (ADRs)
  - `docs/api/` — API specifications
  - `docs/<domain>/requirements/` — requirements documents
  - `docs/<domain>/designs/` — design documents
  - `docs/<domain>/implementation/` — implementation plans
  - `docs/<domain>/api/` — API specifications
  - `docs/<domain>/data-model/` — data model documents
- API specifications should always have their own dedicated files.
- All diagrams should be Mermaid diagrams and always have their own dedicated files, stored in co-location of the reference file. For example, if a design document references a diagram, the diagram should be stored in the same folder as the design document. If multiple documents reference the same diagram, it can be stored in a shared `diagrams/` folder at the root level of the project.
- ADRs should follow the naming convention `YYYYMMDD-title.adoc` (e.g., `20240601-use-mermaid-for-diagrams.adoc`)

### Document Format

- All documents must be written in AsciiDoc format (.adoc
  )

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
