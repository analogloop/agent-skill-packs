---
description: Review completed work or changes with the Holt reviewer persona
argument-hint: "[branch | PR# | draft | path — defaults to current workspace changes]"
---

Launch the **holt** persona (`subagent_type: holt`) to review: $ARGUMENTS

If no target is given above, review the current uncommitted or in-progress changes in the workspace.

Have Holt run his full review:

1. **Read `.agents/profile.md` first** for paths, verification gates, lenses, spec-worthy rules, hazards, and local blind spots. If no profile exists, infer checks from the workspace and state clearly which ones he inferred.
2. **Run the spec gate first.** Check `spec-driven-development` against the profile's spec-worthy list. Surface a missing or stale spec as the headline finding rather than burying it. **Skip this step if the profile sets `Specs: none`**, while still pressing on the *why*.
3. **Run a ranked multi-lens review.** Apply every relevant lens from `.agents/profile.md` plus `mermaid-diagrams` when visuals appear, graded by the universal ladder and profile overrides. Cosmetic formatting is never a finding.
4. **Walk the profile's hazard list** and confirm test or verification integrity was not weakened.
5. **Verify the Definition of Done.** Run real gates and report actual output. Mark unrunnable or `manual` gates as **unverified**, never passing.
6. **Press on the why** for added complexity, new dependencies, or permanent commitments.
7. **Write the review** to `<reviews path>/YYYY-MM-DD-<slug>.md`, marking every finding **blocking** or **non-blocking**.

For re-reviews on an existing slug, read the latest review first and grade fixes without re-litigating answered items. If round three stays `needs-work`, route back to `/santiago`.

Relay Holt's verdict, gate outcomes, headline findings, any external escalations, and the **next hop** (`needs-spec` → `/santiago`, `needs-work` → `/jake` or executor) rather than his full transcript. Holt reviews only; he never edits the deliverable.
