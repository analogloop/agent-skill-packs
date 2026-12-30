---
name: ticket-writing
description: >-
  Write a work ticket: one task with a clear, defined outcome, in plain language, with no
  execution detail. Follows Linear's method: issues, not user stories. Use whenever work is being
  defined across any domain — product, design, content, research, operations, or engineering.
  Triggers on "write a ticket", "define this", "what are we actually making", "scope this", or
  before any spec is written. A ticket comes first and a spec comes second; most work needs only
  the ticket. Minimal by default, often a title and nothing else. Asks whether to split into
  sub-tickets by work stream in the same file. Reads `.agents/profile.md` for where tickets live.
---

# Ticket Writing

This follows [Linear's method](https://linear.app/method/write-issues-not-user-stories): write issues, not user stories. No "As a user, I want…", no ceremony.

We say *ticket* where Linear says *issue*. Same artifact.

## What a ticket is

**One task with a clear, defined outcome** — a prototype, a curriculum module, an article, a calculation, a policy, a code change, an action someone takes. If it has no concrete finish line, it does not belong in the tracker. "Investigate why signups dropped" is a question, not a ticket. "Look into pricing" is not one either.

Two outcomes mean two tickets. Split by default, not as a last resort.

When a ticket spans multiple streams or disciplines, ask whether to break it into sub-tickets by stream in the same markdown file.

If an open question blocks the work, resolve it before filing.

## Title

The title does the work. State the task plainly and briefly so someone scanning the backlog knows what this is without opening it.

> `Indicate when draft edits save automatically`

Not "Save state improvements", not "Drafts". No bracketed area prefix; the tracker carries the project and labels.

**A title is a task, not a topic.** `Workshop slides: Beginner track` names a subject and leaves the reader guessing what happens next. `Write the 20-minute beginner workshop deck on probability` states the task. Start with a verb so ambiguity has nowhere to hide.

Most tickets finish right here.

## Description

Optional, and short. Write what someone needs to execute the work, then stop.

**The outcome comes first, with no heading above it.** A few standalone lines state what will be true when this finishes. Put one idea per line, and cut any line that only sets up the next one. For literal copy, measurements, or layout, a quoted or code block beats a paragraph describing one.

**At most two headings in the main body, only when they apply:** `Not in scope` and `Open question(s)`, in that order, each a numbered list (followed by `## Sub-tickets` when split by stream). Nothing else gets a heading — no problem statement, no "who this affects", no "solution", no "what should happen".

**Effort sits on the last line** (for standalone tickets), after everything else. One line, no heading. When a ticket has sub-tickets, omit Effort from the parent ticket so trackers never double-count; only sub-tickets carry estimates.

The whole shape:

> # Make personal notes private to the author
>
> You see your own notes and nobody else's. Private by default, and for now the only setting.
>
> Each note shows a "Private to you" label.
>
> The index drops date grouping for one flat list, most recently updated first.
>
> ## Not in scope
>
> 1. No sharing. No way to send a note to someone else, no workspace-wide view. If sharing arrives later, the owner triggers it explicitly.
> 2. No per-role visibility rules. We will map what an admin, a manager, and a member each need separately.
>
> ## Open question(s)
>
> 1. Can an administrator ever read someone's notes for compliance, or when a team member leaves?
>
> **Effort: 3** — the permission rule is one live decision; the rest is contained.

The heading above shows the title; it is not part of the body. Put the title in your tracker's title field and start the body at the first outcome line.

`Not in scope` records every split. When work comes out of a ticket, put it here in one line so nobody assumes it ships with the rest.

**State decisions, not rationale.** The why belonged in the conversation where you made the call. In the ticket it is padding, and that padding almost always invents a hypothetical person having a hypothetical feeling.

> **Rationale clause:** People tracking early ideas don't know whether their manager reads them, so they keep those notes in a separate app.
>
> **Decision:** You see your own notes and nobody else's.

Watch for the tells: an invented user doing an invented thing, a list of examples where none is needed, any clause answering "why does this matter?", and any paragraph arriving before the actual change.

Write the problem only when the outcome does not imply it — a defect report needs the broken behaviour in one plain sentence. A settled decision needs no argument.

**Link, don't summarize.** Paste the URL or path to the conversation, prototype, brief, or related ticket. A link stays accurate and costs a line; a summary goes stale and costs a paragraph. Quote feedback directly instead of paraphrasing it.

**One departure from Linear.** Linear descriptions can stay sparse because teams talk the context through in the same room. Readers outside that room — and agents with no room at all — need one or two extra lines: the open question, the boundary out of scope, the reference link. That never buys a problem statement or a heading per thought.

## Sub-tickets by stream

When work crosses multiple streams or disciplines, **ask the user whether to split the ticket into sub-tickets by stream and type of work**. Never split silently, and never assume one monolithic ticket without asking.

Name streams for the domain you are in:
- **Physical product**: Mechanical / CAD, Firmware, Sourcing / BOM, Testing / Compliance, Packaging.
- **Content & marketing**: Research / Brief, Copy / Editorial, Visual Design, Distribution, Analytics.
- **Education & research**: Hypothesis / Protocol, Data / Proof, Curriculum / Exercises, Peer Review.
- **Game design**: Mechanics / Economy, Narrative, Art / Audio, Engine / Tooling, Playtesting.
- **Software**: Backend, Frontend, Infrastructure, Design, QA.

### Same ticket file

**Keep sub-tickets in the same markdown file**, directly beneath the main ticket. Never scatter them across separate files. Keeping them together preserves the whole initiative in one place without splitting context.

### Structure of a sub-ticket

**Parent tickets carry no estimate.** The parent defines the overarching outcome and omits `Effort`. Each sub-ticket carries its own estimate, preventing double-counting in trackers that roll up totals.

Put each sub-ticket under `## Sub-tickets` using the same rules as the top-level ticket:
- An `###` heading naming the stream and a task starting with a verb (e.g. `### Packaging: Update insert card dimensions for revised foam tray`).
- Standalone lines stating what is true when that stream finishes.
- Stream-specific `Not in scope` or `Open question(s)`, only when needed.
- An individual `Effort` line for that piece.
- Zero execution steps — describe what that stream delivers, not how the specialist builds it.

### Shape with sub-tickets

> # Launch the Q3 beginner workshop kit
>
> Attendees receive a printed 12-page field guide and access to three self-paced practice exercises.
>
> Registration closes 48 hours before the live session so kits ship on time.
>
> ## Not in scope
>
> 1. No intermediate track this quarter.
> 2. No live recording editing; raw replay goes out as-is.
>
> ## Sub-tickets
>
> ### Editorial: Finalize the 12-page field guide copy
>
> Guide covers setup, three worked examples, and a one-page troubleshooting table.
>
> All examples match the current product terminology.
>
> **Effort: 2** — draft exists; needs terminology pass and example verification.
>
> ### Print & Fulfillment: Confirm print proof and 48-hour shipping cutoff
>
> Print vendor approves bleed and binding proof on 100lb matte stock.
>
> Fulfillment workflow triggers shipping labels automatically when registration closes.
>
> **Effort: 3** — new print vendor; requires checking cutoff timing with warehouse.

## Not the spec

No implementation, no architecture, no step-by-step execution plan. The moment you prescribe *how* to build, calculate, manufacture, or compose the thing, you have left the ticket. Splitting into sub-tickets separates outcomes across disciplines; it does not list execution steps.

Execution design and research belong in the spec, when the work earns one. Most work does not. Run `spec-driven-development` *after* the ticket exists, never before.

## Where tickets live

**The tracker is the system of record, not this workspace.** It owns the identifier, status, labels, assignee, and dates.

Everything above works identically in any tracker: Linear, GitHub Issues, Jira, Notion, Asana, or a folder of markdown files. Write the ticket first, then file it.

`.agents/profile.md` names the tracker and ticket prefix. If it names none, ask which tracker this workspace uses instead of guessing — filing into the wrong tracker hides the work where nobody looks.

Write the title and body only. Never invent a ticket identifier or hand-author tracker metadata.

| Tracker | File with | Identifier | Effort |
|---|---|---|---|
| GitHub Issues | `gh issue create`, `gh issue edit` | assigned number, `#412` | last line of the body |
| Linear | CLI, MCP server, or API | team prefix, `PROJ-412` | estimate field |
| Jira | CLI, MCP server, or REST API | project key, `PROJ-412` | story-point field, if used |
| Workspace folder / other | profile's path or tool | assigned ID, or filename slug | estimate field, or last line |

**Never write tickets into repository files** unless `.agents/profile.md` states the workspace itself is the tracker. Otherwise, the file drifts from the real tracker immediately.

Once filed, carry the ticket identifier into the spec, branch or draft name, and review so anyone can trace the work from any artifact.

## Effort — 1 to 5, complexity, not time

Effort rates how hard something is to get **right**, not how long it takes. Two weeks of routine production is a 1. Three days rethinking a pricing model, game economy, or proof structure is a 4.

| Rating | Meaning |
|---|---|
| **1** | Known and contained. No open decisions. |
| **2** | Routine. Follows an established pattern used here before. |
| **3** | Substantial. Several moving parts, or a couple of live design choices. |
| **4** | Hard. New ground, or touching money, safety, trust, or external commitments. |
| **5** | Very hard or irreversible. Novel approach or high blast radius. |
| **blocked** | Not a number. Name the blocker; do not estimate. |

The number is set by the hardest part, not by summing or averaging. Name what drives it, break it down per stream when work spans several, and omit it from the parent when using sub-tickets. A 5 signals a split.

> **Effort: 4** — vendor lead time is unconfirmed and the tolerance spec has no prior benchmark.

The clause after the dash names what sets the rating. Without it, the number is unfalsifiable.

## Voice

Direct, active, short. The thinking is done — state the conclusion in as few words as it takes.

- **Active voice.** "The label stays hidden until the first edit", not "nothing is shown".
- **No hedging.** Cut *lean*, *probably*, *likely*, *worth considering*, *might want to*, *my instinct is*, *arguably*, *seems like* on sight. If you are unsure enough to hedge, write it as an open question.
- **No storytelling.** Save narrative for conversations and Part 1 of a spec. State what will be true, then stop.
- **Cut padding.** "In order to" becomes "to". "Currently unable to" becomes "cannot". Delete words that add no meaning and sentences that announce the next sentence.
- **No jargon, no corporate buzzwords, no checkboxes, no fake enthusiasm.**
- **For audience-facing copy**, defer to the tone guide named in `.agents/profile.md`.

## Guardrails

- **The house rules named in `.agents/profile.md` win on any conflict**, including over any tracker template.
- **Always ask before creating sub-tickets.** When work spans multiple streams, ask before splitting.
- **Keep sub-tickets in the same markdown file.** Never scatter them across multiple files.
- **Omit Effort from parent tickets when sub-tickets exist.** Estimate only the sub-tickets.
- Never gold-plate. Most tickets are a title alone.
- Never file a ticket for a question, reminder, or raw note. Without a defined outcome, it is not a ticket.
- Never invent a ticket ID, status, or assignee.
