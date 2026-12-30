# Review: `security-expert-upgrade`

**Date**: 2026-12-29
**Slug**: `security-expert-upgrade`
**Reviewer**: Holt (`reviewer`)
**Spec**: `docs/specs/security-expert-upgrade.md`
**Research Brief**: `docs/research/2026-12-29-security-expert-upgrade.md`
**Verdict**: `ship-with-fixes`

---

## Scope

This submission enables specs in `.agents/profile.md` (`docs/specs/`) and upgrades `packs/software/skills/security-expert/` (`SKILL.md`, `references/canon.md`, new `references/databases-and-tools.md`, `references/vulnerability-playbooks.md`, and `packs/software/README.md`) to add a 7-rung ranked failure ladder, multi-source public database and deterministic CLI scanner triage, an adversarial self-challenge gate, five new attack playbooks, evidence-anchored threat modeling, and explicit offline and prompt-injection guardrails.

---

## Gate Results

| Gate (`.agents/profile.md`) | Outcome | Real Output / Notes |
|---|---|---|
| Pack layout & frontmatter | **PASS** | `OK: all packs valid` (exit `0`). All skills under `packs/*/skills/*/` have `SKILL.md` with valid `name:` and `description:` frontmatter. |
| Primary-source URL check | **PASS** | All pinned URLs in `references/canon.md` (38 unique URLs) and `references/databases-and-tools.md` (25 unique URLs, including API endpoints/docs) were verified live via HTTP (`200`), with three broken candidates caught and replaced prior to authoring and zero generic domain-root homepages remaining. |
| `SKILL.md` line budget | **PASS (with spec drift noted below)** | `147` lines (`wc -l packs/software/skills/security-expert/SKILL.md`), within `.agents/profile.md`'s ~150–250 line ceiling; total across skill + 3 reference files is `482` lines (`canon.md` 60, `databases-and-tools.md` 85, `vulnerability-playbooks.md` 190). |
| Local `install.sh` smoke test | **NOT TRIGGERED (`manual` offline)** | Applies when adding or renaming packs or skills; this change upgrades `security-expert` in place. |
| Downstream `install.sh --pack software` fetch & real-diff effectiveness | **UNVERIFIED (standing local blind spot)** | Cannot be tested until pushed to `main` and exercised on real diffs in a consuming workspace (per `.agents/profile.md`). |

---

## Spec Gate & Hazard Audit

- **Spec gate (`spec-driven-development`):** Spec exists (`docs/specs/security-expert-upgrade.md`), carries current `Date: 2026-12-29`, resolves all three open questions explicitly, and aligns on 9 of 10 acceptance criteria. One minor drift exists on AC2's lower line-count bound (Finding 1 below).
- **Hazards check (`.agents/profile.md`):**
  - *Bare homepage URLs / stale standards:* Cleared. Replaced bare NVD/OSV/GHSA/OWASP roots with pinned OWASP 2025, ASVS 5.0, Agentic 2026, NIST 800-218/218A/63B-4, SLSA v1.2, CISA KEV/SSVC, FIRST EPSS, and 18 specific OWASP Cheat Sheet URLs.
  - *Uncheckable ladders:* Cleared. Rungs 1–6 in `SKILL.md` each name symptom, consequence, and location; Rung 7 explicitly marks cosmetic/unexploitable hardening non-blocking.
  - *Bloated `SKILL.md`:* Cleared at 147 lines; heavy lookup tables and playbooks sit cleanly in `references/`.
  - *Private assumptions / license hygiene:* Cleared. 100% original MIT prose; zero copied text from `CC-BY-SA-4.0` (`trailofbits/skills`) or cloud-vendor-specific skills.
  - *Catalog sync:* Cleared. `packs/software/README.md` updated; root `README.md` unaffected (no added/renamed pack or skill).

---

## Findings

### 1. Spec lower line-count bound drifts from delivered `SKILL.md` — **Non-blocking**
- **Location:** `docs/specs/security-expert-upgrade.md` lines 48, 59, 64, 74, 138 (and `Status` line 4).
- **Lens:** `spec-driven-development`, `mermaid-diagrams` (Rung 2 invariant drift).
- **Failure:** Acceptance Criterion #2 and the Part 2 Mermaid diagram state `SKILL.md` is `180–220` / `180–250` lines, whereas the delivered `SKILL.md` is **147 lines**. `Status` also remains `In progress`.
- **Why it matters:** A 147-line `SKILL.md` is a craft win, not a defect—padding it to 180 lines would introduce bloat. Leaving the spec out of sync with what ships breaks the spec contract.
- **Exact fix:** Update `docs/specs/security-expert-upgrade.md` to record the actual lean budget (`≤ 250 lines`, delivered at `147 lines`), update node `skill` in the Mermaid diagram accordingly, and set `Status: Shipped` once these fixes land.

### 2. `semgrep --config auto` command omits offline/telemetry caveat, and `trufflehog` row lacks invocation — **Non-blocking**
- **Location:** `packs/software/skills/security-expert/references/databases-and-tools.md` lines 55–56.
- **Lens:** `security-expert` / failure modes (universal ladder Rung 4).
- **Failure:** Line 55 lists `semgrep scan --config auto --quiet` without noting that `--config auto` fetches rules from the Semgrep Registry over HTTPS (failing offline and emitting metrics unless `--metrics=off`), while Section 4 (line 77) refers to "local `semgrep` rules." Line 56 lists `gitleaks` / `trufflehog` in the Tool column but provides only the `gitleaks` invocation.
- **Why it matters:** An agent following Section 3 verbatim in an offline sandbox hits an unexpected network error, and a workspace with only `trufflehog` installed has no documented read-only command.
- **Exact fix:** Update line 55 to `semgrep scan --config auto --metrics=off --quiet` (adding a short note: use `--config <local-rules>` offline) and add `trufflehog filesystem .` alongside `gitleaks detect --no-banner` on line 56.

### 3. Raw URLs immediately precede `<br>` with no separating space — **Non-blocking**
- **Location:** `packs/software/skills/security-expert/references/canon.md` lines 23, 36; `packs/software/skills/security-expert/references/databases-and-tools.md` lines 14, 16, 56.
- **Lens:** Primary-source citation integrity (universal ladder Rung 7).
- **Failure:** Bare URLs sit directly against `<br>` (`https://mas.owasp.org/MASVS/<br>`, `https://cwe.mitre.org/top25/<br>`, `https://github.com/CVEProject/cvelistV5<br>`, etc.). Strict Markdown autolinkers and CLI URL extractors can include `<br` in the parsed URL token.
- **Why it matters:** Automated link checkers and agents copying URLs out of table cells can fetch a malformed URL ending in `<br`.
- **Exact fix:** Add a space before `<br>` (or wrap each URL in explicit `[Label](https://...)` markdown link syntax) on those five lines.

---

## Notes

- **Why the new complexity is justified:** The added `references/databases-and-tools.md` file and 5 new playbooks (CI/CD, NHI/OAuth/JWT, race conditions, AI/MCP, crypto/fail-open) directly address documented 2025–2026 failure modes while keeping `SKILL.md` concise at 147 lines via progressive disclosure.
- **Post-ship validation (downstream):** Exercise the upgraded `security-expert` against three real or seeded diffs in a consuming workspace (a BOLA bug, a `pull_request_target` injection, and an unreachable transitive CVE) to validate false-positive suppression in practice.
- **Nothing edited by Holt:** All fixes route to Jake under `ship-with-fixes` with no re-review required.
