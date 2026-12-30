# Workspace profile

**Domain / Craft**: Public starter skill packs (`analogloop/agent-skill-packs`) following the `agent-personas` Pack Repo Contract
**Authority**: `AGENTS.md` (`CLAUDE.md` symlink) wins on any conflict
**Default branch / root**: `main`

## Paths

| What | Where |
|---|---|
| Research briefs | `docs/research/` |
| Specs / plans | `none` |
| Reviews | `docs/reviews/` |
| Custom workspace skills (Pack Repo Contract target) | `packs/<pack-name>/skills/` |
| Locked / generated artifacts (never hand-edited) | none |
| House rules | `AGENTS.md` (`CLAUDE.md` symlink) |
| Tickets / backlog | none |
| Ticket prefix | none |

## Verification gates: run these and report real output

| Gate | Command or check | When |
|---|---|---|
| pack layout & frontmatter | `for s in packs/*/skills/*; do test -f "$s/SKILL.md" && grep -q '^name:' "$s/SKILL.md" && grep -q '^description:' "$s/SKILL.md" || exit 1; done && echo "OK: all packs valid"` | always |
| local `install.sh` smoke test | `curl -fsSL https://raw.githubusercontent.com/analogloop/agent-personas/main/install.sh \| sh -s -- --dest /tmp/test-public-packs/.agents --vendor none --from . --pack all && rm -rf /tmp/test-public-packs` | when adding or renaming packs or skills (`manual` when offline) |
| primary-source URL check | verify every newly added or updated URL in `references/canon.md` resolves to a specific page (no bare homepages) | on new or updated skills |

## Lenses

| Lens | Skill | Primary for |
|---|---|---|
| visual communication | `mermaid-diagrams` | architecture, threat models, and process diagrams |

## Spec-worthy here

This workspace does not write specs (`Specs: none`). Kevin writes research briefs (`docs/research/`) and brand-new skills (`packs/<pack-name>/skills/<skill-name>/`), Jake applies updates to existing skills (such as upgrading `security-expert` from a Kevin audit brief), and Holt reviews every new or modified skill independently. All personas still press on the *why*.

## Hazards: what actually bites here

- **Bare homepage URLs or stale standards in `references/canon.md`:** pin exact specification URLs, RFCs, OWASP pages, or CVE/CWE references—never domain roots or recalled version numbers.
- **Uncheckable skill ladders:** every rung must name symptom, consequence, and location, built from real failures and capped around seven rungs.
- **Bloated `SKILL.md` files:** keep `SKILL.md` lean (roughly 150–250 lines) and push playbooks, catalogs, and lookup tables into `references/`.
- **Leaking private or single-company assumptions into public packs:** every rule must apply cleanly across teams and stay MIT-compatible.
- **Forgetting pack catalog updates:** adding or renaming a skill under `packs/<pack>/skills/` without updating `packs/<pack>/README.md` and root `README.md`.

## Definition of done

- Every skill under `packs/*/skills/*/` passes the pack layout & frontmatter gate with real output.
- Every skill includes explicit **Guardrails** (when not to apply it, what overrides it, what over-engineering it forbids) and `references/canon.md` when grounded in external standards.
- Holt reviews every brand-new skill or substantial upgrade and returns `ship` (or `ship-with-fixes` with all items applied).

## Handoffs

| From | On | To | Carries |
|---|---|---|---|
| kevin | research brief proposing edits to an existing skill | jake | brief path, slug, concrete edit list, verified canon URLs |
| kevin | brand-new skill authored under `packs/<pack>/skills/<name>/` | holt | skill path, canon sources, README row to add |
| jake | existing skill updated | holt | slug, gate results, what stayed untouched |
| holt | `needs-work` | jake | slug, ranked blocking findings |
| holt | `ship` | — | ready to push and import into downstream workspaces |

## Role extensions

- `researcher`: Write brand-new skills directly to `packs/<pack-name>/skills/<skill-name>/` matching the Pack Repo Contract (never `.agents/skills/`). For upgrades to existing skills (e.g. `security-expert`), write an audit brief in `docs/research/` with a concrete edit list and hand off to Jake. Pin specific primary URLs in `references/canon.md`.
- `implementer`: When updating an existing skill from Kevin's brief, run the pack layout gate, keep `SKILL.md` within 150–250 lines, and keep heavy playbooks in `references/`.
- `reviewer`: Verify every primary citation in `references/canon.md` points to a real specific page, confirm ladders remain failure-driven and checkable, and verify the Pack Repo Contract layout stays intact.

## Cannot be verified from here

- Downstream `install.sh --pack <name>` tarball fetch before pushing `main` to GitHub.
- Real-world effectiveness of a new or upgraded skill until exercised on real diffs in a target workspace.
