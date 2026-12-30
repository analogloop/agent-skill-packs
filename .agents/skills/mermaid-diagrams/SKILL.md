---
name: mermaid-diagrams
description: >-
  Design and validate clear, syntactically reliable Mermaid diagrams in specs, plans, briefs, and
  reviews across any domain. Use when visual structure clarifies system flows, state machines,
  decision trees, production pipelines, experimental steps, or participant interactions. Calibrates
  diagrams to the reader: conceptual flows for non-specialists (Part 1 specs) and detailed
  sequence, state, or process diagrams with explicit failure paths for execution (Part 2 specs).
  Triggers on "diagram this", "draw a mermaid diagram", "visualize the flow", "flowchart",
  "sequence diagram", or when prose alone gets dense to follow.
---

# Mermaid Diagrams

Two modes. **Adhere** while planning, specifying, or documenting. **Validate** when reviewing a document containing diagrams.

This skill is the rubric for **visual communication and diagram syntax**. `spec-driven-development` owns the specification structure and Part 1/Part 2 split; domain lenses in `.agents/profile.md` own technical, operational, or structural correctness. House rules in `.agents/profile.md` **win on any conflict**.

`references/canon.md` holds primary syntax references and parser traps to avoid.

---

## The ladder, ranked

When findings compete, grade in this order:

1. **Syntax error or unrenderable diagram.** Malformed Mermaid that breaks markdown renderers (unquoted parentheses/brackets in labels, reserved words as node IDs).
2. **Misleading or false invariant.** Depicting a connection, dependency, trust boundary, approval gate, or order of operations that contradicts reality.
3. **Wrong abstraction level for the reader.** Putting implementation or operational minutiae into a Part 1 overview for non-specialists, or giving executors vague boxes with no failure paths, thresholds, or handoff contracts in Part 2.
4. **Visual clutter and sprawl.** Diagrams with 20+ nodes, tangled crossings, or deeply nested subgraphs that take zooming and panning to read. Split into two focused diagrams instead.
5. **Missing unhappy or failure paths.** Showing only the ideal path while hiding rejections, dropouts, timeouts, defective units, or rollback steps.
6. **Ambiguous labels.** Unlabeled decision branches leaving a diamond, cryptic abbreviations, or unnamed participants.
7. **Cosmetic styling.** Node colors, fonts, or layout tweaks on an already clear diagram. Not a finding.

---

## Adhere: while planning and documenting

### 1. Earn the diagram

**A diagram clarifies; it never decorates.** Skip the diagram when two plain sentences explain the flow with less maintenance cost.

Draw one when:
- Multiple actors, teams, tools, or stages interact across boundaries.
- Branching conditions or loops are awkward to parse in prose.
- States have strict entry/exit rules or terminal outcomes.
- A non-specialist needs a conceptual map before diving into execution details.

### 2. Match the reader

| Reader | Location | Best diagram types | Include | Omit |
|---|---|---|---|---|
| **Non-specialists, partners, leadership** | Part 1: What's changing & why | `flowchart LR`, simple state flows | Actions, visible milestones, user/recipient outcomes | Internal schemas, vendor SKUs, low-level implementation details |
| **Executors, specialists, reviewers** | Part 2: Execution design | `sequenceDiagram`, `stateDiagram-v2`, `flowchart TD` with `subgraph`, `erDiagram` | Handoff contracts, thresholds, error branches, recovery paths, guards | Vague boxes, marketing language |

### 3. Syntax rules

Stick to universal Mermaid constructs that render cleanly across GitHub, editors, and CLI previews:

- **Quote node labels containing punctuation or spaces.**
  ```mermaid
  nodeA["Intake Review (Day 1)"]
  nodeB["Archive [4-archives]"]
  ```
- **Avoid reserved keyword node IDs.**
  Never use `end`, `subgraph`, `graph`, `default`, or `style` as IDs. Use descriptive IDs like `stepEnd["Complete"]` or `gateAuth["Verification"]`.
- **Label every branch leaving a diamond decision node.**
  ```mermaid
  flowchart TD
      check{"Spec current?"} -->|Yes| review["Run multi-lens review"]
      check -->|No| returnSpec["Route to planner (needs-spec)"]
  ```
- **Declare participants explicitly in sequence diagrams**, using `alt`/`else` for failure cases:
  ```mermaid
  sequenceDiagram
      actor Buyer
      participant Store as Storefront
      participant Fulfillment as Warehouse

      Buyer->>Store: Submit order
      Store->>Fulfillment: Reserve stock
      alt Stock available
          Fulfillment-->>Store: Reserved (hold ID)
          Store-->>Buyer: Confirm order
      else Out of stock
          Fulfillment-->>Store: StockError
          Store-->>Buyer: Show restock date or refund option
      end
  ```
- **Use `stateDiagram-v2` for state machines**, with `[*]` for start/end and triggers on transitions:
  ```mermaid
  stateDiagram-v2
      [*] --> Draft: Create
      Draft --> InReview: Submit [Gate checks pass]
      InReview --> NeedsWork: Reject [Blocking findings]
      NeedsWork --> InReview: Resubmit
      InReview --> Shipped: Approve
      Shipped --> [*]
  ```

---

## Validate: reviewing diagrams

Report **findings, not a redraw**.

1. Read the surrounding document **and** inspect every mermaid block.
2. Check syntax, invariants, abstraction level, and failure paths against **Adhere**.
3. Grade findings by **the ladder**, worst first.
4. Skip cosmetic styling preferences.
5. Format each finding as `file:line`, the rule violated, why it misleads or breaks, and the exact fix.
6. If every diagram is accurate and readable, say so without inventing findings.

### Smells to flag

- Unquoted special characters in node labels: `()`, `[]`, `{}`, `<>`, `"`, `/`.
- Reserved words used as node IDs (`end`, `subgraph`, `graph`, `style`, `class`, `default`).
- A diagram asserting a sequence, permission, or dependency that contradicts the written text or reality.
- Low-level execution internals placed in Part 1.
- Missing rejection, timeout, cancellation, or recovery branches in a Part 2 diagram.
- More than 15–20 nodes in one diagram where splitting makes both halves readable.
- Unlabeled arrows leaving a decision diamond.

---

## Guardrails

- **Fenced code blocks only.** Use native ````mermaid``` blocks; never link external diagram images.
- **Prose wins over pictures.** If a diagram contradicts the text, fix the authoritative text first, then update the diagram.
- **Cap at two or three diagrams per document.** Past three usually signals a spec trying to cover too much at once.
