---
name: spec-driven-development
description: >-
  Enforce spec-driven development (SDD) across any domain. Use before and during non-trivial
  work — new initiatives, structural changes, external contracts, safety or trust decisions, or
  irreversible commitments — to confirm a plan/spec exists, stays current, and justifies the
  why. Triggers when the user asks to "plan", "write a spec", "review", or when work spans
  multiple surfaces, carries live design risk, or changes an external promise with no spec.
  Enforces a strict time-box so planning never replaces doing. Reads `.agents/profile.md` for
  what counts as spec-worthy in this workspace.
---

# Spec-Driven Development

The spec is the source of truth for *how* we execute; the ticket is the source of truth for *what* and *why*. If reality and the spec disagree, one of them is wrong.

Run `ticket-writing` first when defining new work.

Time-box every spec so planning never replaces doing.

## When this skill does not apply

**If `.agents/profile.md` says `Specs: none`, this workspace does not write specs.** Stop the spec gate here.

One rule survives `Specs: none`: **the *why* still matters.** Ask the question; skip the document.

## Where specs live

`.agents/profile.md` names the specs directory; `docs/specs/` is the default. **Match the naming already in that directory** instead of inventing a scheme:

- `spec-<slug>-<year>q<n>.md` for quarter- or initiative-scoped work
- `<area>-<topic>.md` for work scoped to one surface

Never rename an existing spec to satisfy a naming rule. Mirror the closest neighbour.

**Pick one kebab-case slug and carry it everywhere.** The spec filename, working branch or draft folder, and every review share that slug. With no extra tooling, `ls` reconstructs the full history.

Reference the ticket ID in the spec header when a tracker exists. Name external dependencies — vendors, collaborators, APIs, approvals, materials — explicitly with their owner and ticket instead of assuming delivery.

---

## The gate: is this work spec-worthy?

**`.agents/profile.md`'s "Spec-worthy here" list wins.** Use the criteria below only to fill gaps or when no profile exists.

**Spec-worthy** when the work involves any of:

- **An external contract or promise.** A public interface, schema, pricing rule, syllabus, SLA, legal commitment, or physical spec something outside this work depends on.
- **High-stakes data, state, or integrity.** Migrations, retention rules, experimental protocols, financial calculations, or anything that can corrupt records or invalidate results.
- **Safety, trust, privacy, or access.** Permissions, credentials, physical safety bounds, compliance obligations, or anything crossing a trust boundary.
- **A new external dependency.** A vendor, partner, tool, dataset, supplier, or service we do not rely on today.
- **Multi-part seams.** Work spanning several disciplines, modules, or surfaces that must agree at the boundary.
- **Live design choices.** Two or more credible approaches where picking wrong wastes real time or budget.
- **Irreversible actions.** A physical tooling cut, an irreversible migration, a published announcement, a sent campaign, or anything you cannot undo once released.
- **Uncharted ground.** Something nobody in this workspace has done before.

**Not spec-worthy.** Build or act from the ticket alone: copy edits, minor visual tweaks, single-unit fixes, routine updates following an established template, test/practice additions, or anything you can finish in an afternoon and undo in ten minutes.

When genuinely unsure, ask rather than defaulting to yes. When a tie remains, **build a small slice and learn** — real contact with the problem beats another page of speculation.

If the work fails the gate, say "this doesn't need a spec" and stop. Never gold-plate.

---

## The time-box

Size the planning budget to the problem and stop when the clock runs out.

| Problem size | Spec budget |
|---|---|
| Small | Skip the spec |
| Medium | 1 hour |
| Large or unclear | 1 day |
| Genuinely novel, high blast radius | 3 days, and split it |

When time expires, finish the spec or defer the work. "A bit more research" is not a third option.

**The overthinking check.** You have crossed from useful planning into avoidance if any of these happen:

- You are on pass three of the same section with no new facts.
- You are inventing "what if" edge cases instead of committing to a choice.
- You are researching instead of deciding.
- The spec is getting longer without getting clearer.

Any one of those signals means **stop planning and start executing** — or name the real blocker: a missing decision, an unstarted action, or a conversation with a specific person.

**Keep levels separate.** The spec holds approach, constraints, trade-offs, and sequence; execution handles tactical details discovered on contact.

---

## Behaviour

### 1. Missing spec on spec-worthy work: stop and ask

Say plainly that the change spans contracts, seams, or irreversible choices and needs a spec before moving forward. Ask the user to point you to the spec, or offer to draft one after confirming the *why*.

### 2. Spec exists: check it is current

Read the spec alongside the actual deliverable. Flag **drift** by naming the exact section or line:

- The deliverable introduces behaviour, claims, or scope absent from the spec → stale spec or scope creep.
- The spec promises something the deliverable omits → incomplete work or aspirational spec.
- **Date** predates the last substantive change, or **Status** misstates reality.
- **Dependencies** changed from what the spec assumes. Check this directly.
- **Part 1 no longer matches what ships.** Plain prose breaks silently, so check it first.
- **Effort** was never updated after the work proved much harder or easier than rated.

Point at the exact line. Never hand-wave "seems out of date."

### 3. Press on the *why* three times

Every spec needs a problem statement that survives "why are we doing this?" three times. Reject thin rationales ("competitors have it", "seems cool", "we always do this") and drop work without a defensible *why*.

### 4. Require concrete feedback

Engage with pushback, and ask for specific reasoning rather than hand-waves. "Looks fine" settles nothing; "skipping X is safe because Y covers it" settles the decision.

---

## Spec structure

Every spec has **frontmatter + two parts**:

1. **Part 1, for everyone.** Plain language, zero specialist jargon: what is changing, for whom, and why it matters. Anyone outside your discipline should read Part 1 and explain it back accurately.
2. **Part 2, for execution.** Scope, verifiable acceptance criteria, approach, trade-offs, failure modes, rollout/reversibility, tasks, and open questions.

### Frontmatter

```markdown
**Date**: 2026-08-09
**Status**: Draft
**Area**: Checkout flow (offline resilience, receipt sync)
**Effort**: 3 / 5 overall, driven by conflict resolution. Per piece: local queue **2**,
receipt UI **2**, conflict rules **4** (new consistency rule, no prior pattern here).
**Owner**: <name>
**Ticket**: PROJ-142
```

- **Date.** Last updated (`YYYY-MM-DD`). Bump on every revision.
- **Status.** `Draft` · `In progress` · `Shipped` · `Blocked` · `Abandoned`. Keep it true.
- **Area.** Reader-friendly surface and components, not raw internal paths.
- **Effort.** Complexity 1–5 (see below).
- **Owner** and **Ticket.** Include when present.

### Effort: 1 to 5, complexity, not time

Effort measures how hard the work is to get **right**, not hours spent. Two weeks of repetitive assembly is a 1. Three days redesigning a pricing model, a hardware tolerance stack, a proof strategy, or a session model is a 4.

| Rating | Meaning |
|---|---|
| **1** | Known and contained. Single unit, established pattern, no open choices. |
| **2** | Routine. Standard pattern applied in familiar territory. |
| **3** | Substantial. Multiple moving parts or a couple of live design choices. |
| **4** | Hard. Unfamiliar ground, critical trust/safety/accuracy rules, or external dependencies. |
| **5** | Very hard or irreversible. Novel architecture, high blast radius, or one-way release. |
| **blocked** | Not a number. Gated on an outside party or decision; name the blocker. |

Rules:
- The overall rating is driven by the hardest piece, not averaged. State what drives it.
- Break the rating down per surface or workstream when several exist.
- A **5** means split or stage the work.
- Revise Effort when reality proves the guess wrong, and bump `Date`.

### Template

```markdown
# <Initiative or feature name>

**Date**: YYYY-MM-DD
**Status**: Draft
**Area**: <domain surface> (<specific parts>)
**Effort**: <n> / 5 overall, <what drives it>. Per <part>: <X> **<n>** (<why>), <Y> **<n>** (<why>).
**Owner**: <name>
**Ticket**: PROJ-####

---

## Part 1: What's changing and why

*Plain language. No jargon. Anyone outside your craft can read this and explain it back.*

### In short
Two or three sentences: what changes once this finishes, from the recipient's perspective. Lead with
the outcome, not the internal mechanism.

### The problem today
What breaks or hurts right now, told from the moment it goes wrong. Must survive "why?" three times.

### Who this affects
Which users, customers, learners, players, readers, or operators — and roughly how often.

### What this won't do
Plain-language boundaries. Name the adjacent expectation people will assume is included and state
that it is out.

---

## Part 2: How we'll execute it

### Goals / Non-goals
- Goal: ...
- Non-goal: ... (explicitly out of scope)

### Acceptance criteria
Concrete, checkable conditions that prove the work finished without relying on vibes.

### Approach and trade-offs
State the chosen design and the alternatives rejected, with reasons. Cover whichever apply:
- **Structure & surfaces.** The new components, modules, deliverables, or touchpoints.
- **Dependencies & inputs.** External teams, vendors, datasets, materials, tools, or contracts;
  whether they exist today, and the owner/ticket if not.
- **State, data & materials.** What persists, where it lives, who owns it, and what is derived.
- **Failure modes & edge cases.** What goes wrong under poor conditions, bad input, interruption,
  or partial completion — and how someone recovers.
- **Safety, trust & integrity.** Trust boundaries, physical/legal/accuracy risks, and controls.
- **Rollout & reversibility.** How this ships incrementally, what old versions/audiences see, and
  how to roll back (or why step X is one-way).
- **Risks.** Specific symptoms to watch for.

### Tasks
Ordered execution steps someone can start immediately without asking three clarifying questions.

### Open questions
At most four unresolved decisions blocking or shaping the work, including unconfirmed dependencies.
```

### Writing Part 1 and Part 2

- **Active voice, direct stance.** Recommend the approach; own the call. Cut hedge words (*probably*, *might want to*, *lean toward*, *seamless*, *robust*, *unlock*).
- **Specifics over adjectives.** Name dates, counts, tolerances, thresholds, and owners.
- **Honest downsides.** If the change adds friction, cost, or latency somewhere, say so in Part 1 rather than burying it.
- **Keep it short.** A medium spec fits on one page; two pages is the ceiling. Match ceremony to scope, and update the spec in the same pass as the deliverable.

---

## Guardrails

- Never gold-plate: trivial work skips specs, and small specs drop empty sections.
- House rules named in `.agents/profile.md` win on style and process conflicts; this skill gates *intent, scope, and alignment*.
- Never block sound work solely because spec prose is imperfect; flag the gap and let execution continue.

## Downstream

This gate runs **first** in every review (`reviewer` checks the spec before grading the deliverable), and reviews share the same kebab-case slug. Stale specs become headline review findings.
