---
name: <kebab-case-name>
description: >-
  <One sentence: what standard this enforces and for what domain.> Use when creating, refining, or
  reviewing <deliverable type>. Covers <three to six concrete areas>. Triggers on <phrases users
  actually type>, or any work touching <paths, artifacts, or topics>. <House rules named in
  .agents/profile.md win on any conflict.>
---

<!--
  SCAFFOLD. Delete every HTML comment block before committing.

  This is a RUBRIC skill: a standard personas apply while creating (Adhere) and while reviewing
  (Validate). For a PROCEDURE skill (running a fixed sequence rather than grading work), keep
  the frontmatter and guardrails, replace the two modes with numbered steps, and state its output.

  Name the directory and `name:` for the standard, not a vague helper (`game-economy-balance`, not
  `game-helper`). That name is what `.agents/profile.md` wires into its Lenses table.

  Target 150-250 lines. Push dense catalogs and reference tables into references/.
-->

# <Skill name>

Two modes. **Adhere** while creating or revising. **Validate** when reviewing completed work.

<!--
  Define this skill's territory and neighbours in one short paragraph so a persona holding three
  lenses knows which wins where. Always name `.agents/profile.md` house rules as top authority.
-->

This skill is the rubric for **<the single dimension it owns>**. `<neighbour skill>` governs `<its dimension>`. When they overlap, **prefer the more specific skill**. The house rules named in `.agents/profile.md` **win on any conflict**.

<!--
  Include this paragraph when the domain relies on versioned, external, or primary sources.
  Delete if this rubric is purely internal.
-->

**<Domain / standard> changes, and this workspace pins specific sources.** Verify claims against the authoritative reference listed in `references/canon.md` instead of relying on memory.

---

## The ladder, ranked

<!--
  THE MOST IMPORTANT SECTION. Findings compete, and unranked reviews open with whatever is easiest
  to spot (formatting or tone). Rank by consequence using failures that actually happened here.

  1. Start from real incidents, missed commitments, or broken outcomes — not an abstract style list.
  2. Rank by consequence, not frequency. A rare safety, truth, or data-loss failure outranks a
     common phrasing nit.
  3. Cap at seven rungs so anyone can hold the order in their head.
  4. Put polish/formatting last and mark it "not a finding".
  5. Keep each rung checkable: name the SYMPTOM, the CONSEQUENCE, and WHERE IT APPEARS.

    BAD:  Sources should be checked.
    GOOD: Quantitative or factual claim with no cited measurement, calculation, or primary source.
          Shows up in executive summaries and specs; misleads decisions and collapses in review.
-->

When findings compete, grade in this order:

1. **<Rung 1: core truth, safety, or irreversible failure.>** <Specific symptoms, concrete consequence, where it appears.>
2. **<Rung 2.>** <...>
3. **<Rung 3.>** <...>
4. **<Rung 4.>** <...>
5. **<Rung 5.>** <...>
6. **<Rung 6: naming, framing, documentation.>** <Real findings, graded below correctness and safety.>
7. **Polish and formatting.** Not a finding. Automated formatters or final layout passes own it.

---

## Adhere: checklist while creating

<!--
  Group by the natural units of your craft (e.g., for code: modules/functions/errors/tests; for
  hardware: geometry/BOM/tolerances/tests; for curriculum: objectives/pacing/exercises/rubric; for
  editorial: thesis/evidence/structure/voice). Every rule must be checkable on a real deliverable.
-->

### <Area 1>

- <Checkable imperative rule.>
- <Rule with concrete reason attached.>

### <Area 2>

- <...>

### <Area 3>

- <...>

---

## Validate: reviewing a submission

Produce **findings, not a rewrite**.

1. Inspect the submission **and** its surrounding context or inputs.
2. Check **Adhere** against the work, only where applicable.
3. Grade findings by **the ladder**, worst first.
4. Skip polish or formatting issues already owned by automated checks.
5. Format each finding: `file:line` (or section), rule broken, concrete failure mode, exact fix.
6. If the work is clean, say so without manufacturing findings.

### Smells to flag

<!--
  List 8-15 concrete patterns you have actually seen go wrong in this domain.
-->

- <Recognizable failure shape, concrete enough to spot immediately.>
- <...>

---

## Guardrails

<!--
  Always state limits: when NOT to apply this skill, what overrides it, and what over-engineering
  it must not justify.
-->

- **House rules override every rule here.**
- **Leave unrelated work alone during a focused task.** Note it separately and move on.
- Prefer the smallest fix that resolves the finding; never rebuild an entire deliverable to satisfy one rule.
- <Domain-specific limit preventing over-engineering or false precision.>

<!--
  BEFORE COMMITTING:
  - Delete all HTML comment blocks.
  - Wire the skill into `.agents/profile.md`'s Lenses table with its trigger condition.
  - Fill in `references/canon.md` if external primary sources exist; otherwise delete it.
  - Test the rubric on real work before trusting it.
-->
