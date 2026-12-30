# Mermaid Canon: Primary Sources & Syntax Reference

Renderers (GitHub, GitLab, Obsidian, IDE extensions, CLI tools) lag behind the latest Mermaid release in different ways. Stick to **universal constructs** that parse reliably everywhere.

## Primary Sources

| Source | Covers | URL |
|---|---|---|
| Mermaid Official Docs | Full reference and grammar rules | <https://mermaid.js.org/> |
| Mermaid Live Editor | Interactive parser check | <https://mermaid.live/> |
| Flowcharts | Nodes, shapes, arrows, subgraphs | <https://mermaid.js.org/syntax/flowchart.html> |
| Sequence Diagrams | Actors, participants, loops, `alt`/`else` | <https://mermaid.js.org/syntax/sequenceDiagram.html> |
| State Diagrams v2 | State machines, composite states, transitions | <https://mermaid.js.org/syntax/stateDiagram.html> |
| Entity-Relationship | Entities, relationships, cardinalities | <https://mermaid.js.org/syntax/entityRelationshipDiagram.html> |
| Class Diagrams | Types, structures, relationships | <https://mermaid.js.org/syntax/classDiagram.html> |

---

## High-Risk Syntax Traps

These five mistakes cause most failed renders:

### 1. Special characters in node labels
Any label containing `()`, `[]`, `{}`, `"`, `/`, or `<>` **must be double-quoted inside the node shape**:

```mermaid
%% BAD: breaks parser
node1[Review Step (Phase 1)]

%% GOOD: safely quoted
node1["Review Step (Phase 1)"]
```

### 2. Reserved words as node IDs
Never use `end`, `subgraph`, `graph`, `style`, `class`, `click`, or `default` as bare node IDs. Prefix them: `stepEnd["End"]`, `nodeDefault["Default path"]`.

### 3. `flowchart` over `graph`
Declare `flowchart TD` or `flowchart LR` rather than legacy `graph TD`. `flowchart` supports modern subgraphs, shapes, and link routing.

### 4. Sequence diagram arrows
- `->>`: Synchronous request or handoff (solid line, filled arrowhead)
- `-->>`: Reply or return (dashed line, filled arrowhead)
- `-)`: Async message or event (solid line, open arrowhead)
- `--)`: Async notification (dashed line, open arrowhead)

### 5. Multi-line labels
Use `<br/>` inside quoted strings instead of literal line breaks:
```mermaid
node2["Primary Review<br/>(Spec + Gates)"]
```
