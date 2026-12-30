# Workspace profile

*Copy to `.agents/profile.md` in your workspace and fill in. Delete every section that does not apply. A short true profile beats a complete aspirational one. Personas read this at every invocation.*

**Domain / Craft**: <e.g. "B2B SaaS backend in Go", "Consumer hardware D1 prototype", "4-week calculus curriculum", "Editorial newsletter & growth">
**Authority**: `<AGENTS.md | CLAUDE.md>` wins on any conflict
**Default branch / root**: `<main | master | none>`

## Paths

| What | Where |
|---|---|
| Research briefs | `docs/research/` |
| Specs / plans | `docs/specs/`, or `none` if this workspace does not write specs |
| Reviews | `docs/reviews/` |
| Custom workspace skills | `.agents/skills/` |
| Locked / generated artifacts (never hand-edited) | `docs/INDEX.md` (regenerate via `sh .agents/templates/docs-index.sh`) |
| House rules | `<AGENTS.md | CLAUDE.md>` |
| Tickets / backlog | `<Linear team | GitHub Issues | Jira | Notion | path | none>` |
| Ticket prefix | `<PROJ-, #, or "none">` |
| Tone or style guide for audience-facing work | `<shared path, or "none">` |

## Reference work

*Optional, and the most common missing link in a greenfield workspace. Names prior work **outside this directory** that personas read as source material: an earlier edition, a physical prototype, a benchmark curriculum, a reference codebase, or a partner contract. Delete this section if none exists.*

**Path**: `<../prior-work>`
**What it is**: `<e.g. v1 hardware assembly notes; this project is the v2 cost-reduced revision>`
**Read-only**: yes. Source material only; never edit it from here.

Personas cite it by `file:line` (or section), treat what it does as evidence of intent rather than a command, and escalate conflicts using `<this workspace wins | the reference wins>`.

## Verification gates: run these and report real output

*Only checks that exist and run today. Mark anything needing real hardware, human subjects, external credentials, or live sign-off as `manual` so personas report it as unverified rather than skipping it silently.*

| Gate | Command or check | When |
|---|---|---|
| correctness | `<e.g. test command, calculation check, proof assistant, sample run>` | always |
| consistency / lint | `<e.g. linter, citation check, style/copy pass, BOM check>` | always |
| build / render | `<e.g. build, CAD export, PDF render, slide deck build>` | on deliverable edits |
| artifacts in sync | `sh .agents/templates/docs-index.sh --check` | when docs artifacts change |
| field / live check | `<e.g. user playtest, physical bench test, legal sign-off>` | `manual` |

## Lenses

*Which skill grades which dimension. Universal skills ship with the roster; domain packs install from external pack repos (`install.sh --pack` / `--from`) and custom rubrics live in `.agents/skills/`. To write a local lens, copy `templates/skill/` and read `GUIDE.md` §4. Build ladders from failures that actually happened here.*

| Lens | Skill | Primary for |
|---|---|---|
| work definition | `ticket-writing` | before any spec, whenever defining a task |
| spec discipline | `spec-driven-development` | always, first |
| visual communication | `mermaid-diagrams` | flows, sequences, state transitions, and dependencies |
| <primary craft> | `<local or pack skill, e.g. clean-code, game-balance, experimental-rigor>` | <when this applies> |
| <safety / trust / compliance> | `<local or pack skill, e.g. security-expert, regulatory-check>` | <when crossing a trust or safety boundary> |
| <delivery / change naming> | `<local or pack skill, e.g. commit-conventions, release-checklist>` | <when shipping or committing> |

## Version control conventions

*Optional. Keep only if this workspace uses git (with `commit-conventions` or local branch rules) and differs from defaults. Delete otherwise.*

| What | This workspace |
|---|---|
| Scopes | `<closed list of areas, or "none">` |
| Branch form | `<type>/<TICKET>-<slug>` |
| Ticket ID in commit | `<off \| "(PROJ-nnn)" at end \| "Refs:" trailer>` |
| Trunk merge | `<squash \| merge commit \| rebase>` |

## Ladder overrides

*The universal ladder in `GUIDE.md` §4 is the default. List only differences here: any rung this workspace promotes, demotes, or inserts, and why. Delete if nothing differs.*

- `<e.g. Experimental reproducibility outranks presentation polish: any claim without a logged seed, sample size, and raw data path fails review.>`

## Spec-worthy here

*The specific changes that require a current spec in this workspace. Generic lists get ignored.*

> **No-spec option:** Set `Specs: none` above and replace this section with `"This workspace does not write specs."` The reviewer skips the spec gate and the planner delivers plans in its return message instead of a file. Both still press on the *why*. Delete this block once decided.

- `<e.g. a new external partner contract, pricing rule, or public promise>`
- `<e.g. irreversible production tooling, schema change, or published campaign>`
- `<e.g. changes affecting user safety, privacy, permissions, or compliance>`
- `<e.g. work spanning multiple disciplines or surfaces with hard boundary seams>`

**Not spec-worthy**: `<e.g. typo fixes, minor layout/copy edits, single-unit adjustments, routine updates matching an existing template>`

## Hazards: what actually bites here

*The three to six failure modes that have burned this workspace before. This is the highest-value section in the file.*

- `<e.g. unstated assumptions about vendor lead times or minimum order quantities>`
- `<e.g. citing benchmark numbers from memory without checking the raw dataset>`
- `<e.g. shipping a draft whose examples contradict the current product terminology>`

## Definition of done

*Conditions beyond the automated gates required before work counts as complete.*

- `<e.g. spec Status and Date match reality>`
- `<e.g. rollback or recovery path verified>`

## Handoffs

*Include only if your flow differs from the default researcher → planner → implementer → reviewer flow. Delete otherwise.*

| From | On | To | Carries |
|---|---|---|---|
| kevin | brief answering a planning question or proposing workspace changes | santiago | brief path, slug, thesis, counterarguments, gaps, **Proposed Changes (Spec Handoff)** (Santiago writes `docs/specs/<slug>.md`, or delivers an inline plan if `Specs: none`, before Jake builds) |
| kevin | brand-new skill or workspace-local persona authored | holt | skill or persona path, canon sources, Lenses/Handoffs row (and symlink commands) to wire in |
| santiago | contested premise, market research gap, or deep unknown exceeding time-box | kevin | slug, exact question to investigate, decision it blocks |
| santiago | spec written | implementer | spec path, slug, open questions |
| jake | substantial work | holt | slug, gate results, what stayed untouched |
| holt | `needs-spec` | santiago | slug, the missing why |
| holt | `needs-work` | implementer | slug, ranked blocking findings |

## Role extensions

*Optional per-role addenda (`researcher`, `planner`, `implementer`, `reviewer`). Base personas read this section and `.agents/personas/<role>.ext.md` when present so you never fork upstream persona files. Delete if unused.*

- `researcher`: `<e.g. require primary regulatory filings or peer-reviewed studies for any compliance claim>`
- `planner`: `<e.g. include BOM cost delta and vendor lead time in Part 2>`
- `implementer`: `<e.g. regenerate export diagrams after updating source models>`
- `reviewer`: `<e.g. verify every quantitative claim links to a primary measurement>`

## Escalate elsewhere

*Real findings whose fix belongs to another team, vendor, or workspace. Name the owner and mechanism so personas file it instead of patching around it.*

- `<e.g. legal/trademark clearances go to counsel via #legal-review rather than ad-hoc disclaimers>`

## Cannot be verified from here

*Standing blind spots this environment cannot verify, so personas report them honestly instead of guessing.*

- `<e.g. physical stress testing, thermal performance, or ergonomics on real hardware>`
- `<e.g. live audience response or production traffic load>`
- `<e.g. gated third-party approvals or credentials unavailable locally>`
