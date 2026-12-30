# Workspace profile

**Domain / Craft**: Public starter skill packs (`analogloop/agent-skill-packs`) following the `agent-personas` Pack Repo Contract
**Authority**: `AGENTS.md` (`CLAUDE.md` symlink) wins on any conflict
**Default branch / root**: `main`

## Paths

| What | Where |
|---|---|
| Research briefs | `docs/research/` |
| Specs / plans | `docs/specs/` |
| Reviews | `docs/reviews/` |
| Custom workspace skills (Pack Repo Contract target) | `packs/<pack-name>/skills/` |
| Locked / generated artifacts (never hand-edited) | `docs/INDEX.md` (regenerate via `sh .agents/templates/docs-index.sh`) |
| House rules | `AGENTS.md` (`CLAUDE.md` symlink) |
| Tickets / backlog | none |
| Ticket prefix | none |

## Verification gates: run these and report real output

| Gate | Command or check | When |
|---|---|---|
| pack layout & frontmatter | `for s in packs/*/skills/*; do test -f "$s/SKILL.md" && grep -q '^name:' "$s/SKILL.md" && grep -q '^description:' "$s/SKILL.md" || exit 1; done && echo "OK: all packs valid"` | always |
| local `install.sh` smoke test | `curl -fsSL https://raw.githubusercontent.com/analogloop/agent-personas/main/install.sh \| sh -s -- --dest /tmp/test-public-packs/.agents --vendor none --from . --pack all && rm -rf /tmp/test-public-packs` | when adding or renaming packs or skills (`manual` when offline) |
| primary-source URL check | verify every newly added or updated URL in `references/canon.md` resolves to a specific page (no bare homepages) | on new or updated skills |
| docs index in sync | `sh .agents/templates/docs-index.sh --check` | when docs artifacts change |

## Lenses

| Lens | Skill | Primary for |
|---|---|---|
| spec discipline | `spec-driven-development` | always, first |
| visual communication | `mermaid-diagrams` | architecture, threat models, and process diagrams |

## Spec-worthy here

Write or update `docs/specs/<slug>.md` before implementation when a change involves any of:

- Adding a new pack under `packs/<pack-name>/` or changing the Pack Repo Contract.
- Substantial upgrades to an existing skill that alter its workflow, add external database or tool dependencies, expand its `references/` architecture, or change safety/trust guardrails (e.g. upgrading `security-expert`).
- Changes affecting licensing boundaries (MIT compatibility), verification gates, or public contracts relied on by downstream `install.sh --pack` consumers.

**Not spec-worthy:** typo fixes, single broken-link repairs, minor wording polish, or README formatting edits that do not change a skill's workflow or structure.

## Hazards: what actually bites here

- **Bare homepage URLs or stale standards in `references/canon.md`:** pin exact specification URLs, RFCs, OWASP pages, or CVE/CWE references—never domain roots or recalled version numbers.
- **Uncheckable skill ladders:** every rung must name symptom, consequence, and location, built from real failures and capped around seven rungs.
- **Bloated `SKILL.md` files:** keep `SKILL.md` lean (roughly 150–250 lines) and push playbooks, catalogs, and lookup tables into `references/`.
- **Leaking private or single-company assumptions into public packs:** every rule must apply cleanly across teams and stay MIT-compatible.
- **Forgetting pack catalog updates:** adding or renaming a skill under `packs/<pack>/skills/` without updating `packs/<pack>/README.md` and root `README.md`.

## Definition of done

- For spec-worthy work, `docs/specs/<slug>.md` exists, matches what shipped, and has current `Status` and `Date`.
- Every skill under `packs/*/skills/*/` passes the pack layout & frontmatter gate with real output.
- Every skill includes explicit **Guardrails** (when not to apply it, what overrides it, what over-engineering it forbids) and `references/canon.md` when grounded in external standards.
- Holt reviews every brand-new skill or substantial upgrade against its spec (when spec-worthy) and returns `ship` (or `ship-with-fixes` with all items applied).

## Handoffs

| From | On | To | Carries |
|---|---|---|---|
| kevin | research brief proposing edits to an existing skill or pack architecture | santiago | brief path, slug, thesis, counterarguments, gaps, **Proposed Changes (Spec Handoff)** |
| kevin | brand-new skill authored under `packs/<pack>/skills/<name>/` | holt | skill path, canon sources, README row to add |
| santiago | contested premise or multi-source unknown exceeding time-box | kevin | slug, exact question to investigate, decision it blocks |
| santiago | spec written (`docs/specs/<slug>.md`) | jake | spec path, slug, Effort rating, open questions |
| jake | existing skill updated | holt | slug, spec path, gate results, what stayed untouched |
| holt | `needs-spec` | santiago | slug, missing why or spec drift |
| holt | `needs-work` | jake | slug, ranked blocking findings |
| holt | `ship` | — | ready to push and import into downstream workspaces |

## Role extensions

- `researcher`: Write brand-new skills directly to `packs/<pack-name>/skills/<skill-name>/` matching the Pack Repo Contract (never `.agents/skills/`). For upgrades to existing skills (e.g. `security-expert`), write an audit brief in `docs/research/` with a **Proposed Changes (Spec Handoff)** section under the shared slug and hand off to Santiago. Pin specific primary URLs in `references/canon.md`.
- `planner`: When scoping skill upgrades or new packs, enforce the `SKILL.md` line budget (150–250 lines), verify MIT-compatibility rules, name every external database/CLI dependency with explicit offline fallbacks, and write checkable acceptance criteria Holt can grade.
- `implementer`: When updating an existing skill from Santiago's spec (and Kevin's brief), run the pack layout gate, verify live primary-source URLs, keep `SKILL.md` within 150–250 lines, and keep heavy playbooks and lookup tables in `references/`.
- `reviewer`: Check `docs/specs/<slug>.md` alignment and drift first on spec-worthy changes, verify every primary citation in `references/canon.md` points to a real specific page, confirm ladders remain failure-driven and checkable, and verify the Pack Repo Contract layout stays intact.

## Cannot be verified from here

- Downstream `install.sh --pack <name>` tarball fetch before pushing `main` to GitHub.
- Real-world effectiveness of a new or upgraded skill until exercised on real diffs in a target workspace.
