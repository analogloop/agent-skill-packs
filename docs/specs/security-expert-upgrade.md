# Upgrade `security-expert` Skill

**Date**: 2026-12-29
**Status**: Shipped
**Area**: Software pack — `security-expert` skill (review rubric, public vulnerability databases and scanner guide, primary standards catalog, and vulnerability playbooks)
**Effort**: 3 / 5 overall, driven by calibrating the triage rules, self-challenge filter, and five new attack playbooks without exceeding the 250-line `SKILL.md` ceiling or generating false-alarm noise. Per surface: `SKILL.md` rubric & workflow **3** (live tradeoffs across brevity, signal, and offline safety), `references/databases-and-tools.md` **3** (new triage rules plus offline and untrusted-input boundaries), `references/vulnerability-playbooks.md` **3** (five new cross-stack playbooks and diff routing), `references/canon.md` **2** (live URL verification across ~25 specific standards pages), `packs/software/README.md` **1** (one-line description update).
**Owner**: Jake (`implementer`); reviewed by Holt (`reviewer`)
**Research**: `docs/research/2026-12-29-security-expert-upgrade.md`

---

## Part 1: What's changing and why

### In short
Teams using our public `security-expert` skill will get a reviewer that checks real, up-to-date public security databases and local scanners before relying on guesswork, filters out false alarms before reporting, and catches modern break-in paths—especially compromised software libraries, build pipelines, machine accounts, timing bugs, and AI agent abuse. When a workspace has no internet access or no scanners installed, the skill degrades cleanly and states what it could not verify instead of guessing.

### The problem today
Right now, `security-expert` is a solid general checklist, but it behaves like a reviewer working from memory without reference tools. That breaks down in four ways:

1. **Software flaws and third-party libraries are now the top ways attackers get in.** In the 2026 Verizon Data Breach Investigations Report, exploiting software weaknesses became the #1 break-in path (31% of breaches), and third-party or supply-chain involvement reached 48%—yet our skill has no playbook for build pipelines, pinned dependencies, or deliberate package malware.
2. **Relying on one public vulnerability list stopped working.** The U.S. National Vulnerability Database fell more than 16,000 items behind in 2024–2025. Our skill's reference list still points to bare homepages and treats that single list as complete.
3. **Unfiltered security checks flood developers with noise.** Raw dependency lists generate 70% to 90% false alarms for code paths an app never actually uses. Without a filter that separates actively abused flaws from unreachable background noise—and without forcing the reviewer to double-check its own claims—teams start ignoring security reviews altogether.
4. **Newer software patterns have no coverage.** AI features, automated build steps, machine-to-machine credentials, and split-second timing bugs are common today, but our playbooks do not cover them.

### Who this affects
Any engineering team that installs the public `software` skill pack and runs security reviews or design threat models with an AI coding assistant—both in connected environments (with scanners and network access) and in locked-down offline sandboxes.

### Honest downsides
- Reviews that touch third-party libraries or build files take one extra step when online (running local scanners or querying public advisories).
- Stricter false-alarm filtering carries a real risk of dropping an edge-case bug if the reviewer talks itself out of a real exploit; we mitigate this by requiring concrete proof of the neutralizing control before dropping a finding.
- Real-world catch rate cannot be measured inside this starter-pack repository; it must be validated on live pull requests in downstream repos after release.

### What this won't do
- It will **not** turn `security-expert` into an operations-center threat-intelligence feed, live server scanner, or compliance audit binder.
- It will **not** add cloud-vendor-specific rules (such as Azure Sentinel or AWS-only policies); those belong in team-specific playbooks or future cloud packs.
- It will **not** copy third-party security guides whose licenses conflict with our MIT license.
- It will **not** execute untrusted code from a repository or run live exploits against external systems.

---

## Part 2: How we'll execute it

### Goals / Non-goals
- **Goal:** Upgrade `packs/software/skills/security-expert/SKILL.md` to include a 7-rung ranked failure ladder, a 4-step Hunt loop (deterministic-first intake → playbook & database verification → adversarial self-challenge → variant hunt & fix verification), evidence-anchored threat modeling, an explicit offline contract, and an auditor prompt-injection boundary—while staying lean (≤250 lines; delivered at 147 lines).
- **Goal:** Add `packs/software/skills/security-expert/references/databases-and-tools.md` documenting machine-queryable public databases (`OSV.dev` + OpenSSF `MAL-*`, `CISA KEV`, `FIRST EPSS`, `CVE List V5` / `CISA Vulnrichment`, `GHSA`, `deps.dev`, `OpenSSF Scorecard`, secondary `NVD API 2.0`), the **Reachability × KEV × EPSS × SSVC** triage matrix, deterministic open-source CLI scanners (`osv-scanner`, `zizmor`, `semgrep`, `gitleaks`/`trufflehog`, `trivy`), and offline fallback behavior.
- **Goal:** Overhaul `packs/software/skills/security-expert/references/canon.md` with pinned, verified, specific primary URLs (zero bare homepages) covering OWASP Top 10:2025, ASVS 5.0, LLM Top 10:2025, Agentic Top 10 (2026), CI/CD Top 10, NHI Top 10, NIST SP 800-218/218A & 800-63B-4, CISA KEV/SSVC/Vulnrichment, FIRST EPSS, OpenSSF, SLSA, MITRE CWE/ATLAS/ATT&CK, and PortSwigger race-condition research.
- **Goal:** Expand `packs/software/skills/security-expert/references/vulnerability-playbooks.md` from 10 to **15 concise Find → Exploit → Mitigate playbooks** plus an updated diff-routing table.
- **Non-goal:** Splitting `security-expert` into multiple separate skills (changes pack catalog and breaks existing `.agents/profile.md` Lens wiring for downstream users).
- **Non-goal:** Vendoring or adapting prose from `trailofbits/skills` (`CC-BY-SA-4.0`) or any non-MIT source.
- **Non-goal:** Integrating SOC/IOC feeds (Abuse.ch, AlienVault OTX, VirusTotal, Shodan, Censys) or cloud-vendor-specific skills (Microsoft Sentinel/Defender/Entra).
- **Non-goal:** Adding executable wrapper scripts inside the skill directory; `databases-and-tools.md` documents standard CLI invocations and HTTP endpoints only so the pack stays zero-dependency, MIT-clean, and cross-harness.

### Acceptance criteria
1. **Pack layout & frontmatter gate passes:** Running `.agents/profile.md`'s pack layout command exits `0` with `OK: all packs valid`.
2. **Line budget enforced:** `wc -l packs/software/skills/security-expert/SKILL.md` stays lean at **≤ 250 lines** (delivered at **147 lines**, matching `.agents/profile.md` without filler).
3. **Ranked ladder checkable:** `SKILL.md` contains a 7-rung failure ladder where rungs 1–6 each name symptom, consequence, and location, and rung 7 marks cosmetic/unexploitable hardening as non-blocking.
4. **4-step Hunt loop present and unambiguous:** `SKILL.md` defines (1) deterministic scanner intake, (2) targeted playbook + multi-source database check, (3) adversarial self-challenge gate requiring concrete code evidence to dismiss a candidate, and (4) variant hunt + fix verification.
5. **Evidence-anchored Threat Modeling:** `SKILL.md` requires citing concrete files/components for claimed flows and controls, separating runtime code from test/build code, and explicitly listing unverified assumptions.
6. **Offline & untrusted-input guardrails present:** `SKILL.md` and `references/databases-and-tools.md` forbid guessing CVE/KEV/EPSS status from memory when offline (mandating explicit *unverified (offline)* reporting) and instruct the agent to treat all audited code, PR text, package metadata, and fetched advisories strictly as untrusted data.
7. **Triage matrix eliminates raw SCA spam:** `references/databases-and-tools.md` codifies the `MAL-*` → `KEV + reachable` → `EPSS ≥ 0.10 / ≥90th pct + reachable` → `SSVC` → `drop unreachable transitive CVE` decision ladder.
8. **Zero bare homepages & live URL check passes:** Every newly added or updated URL in `references/canon.md` and `references/databases-and-tools.md` points to a specific documentation/specification/API page and returns HTTP 200 (or documented expected API response) when checked live; any unreachable URL is replaced or explicitly marked **unverified** per `AGENTS.md`.
9. **15 complete playbooks + updated routing table:** `references/vulnerability-playbooks.md` retains playbooks 1–10 and adds playbooks 11–15 (CI/CD & Supply Chain; NHI, OAuth/OIDC & JWT; Race Conditions & State Machines; AI/LLM, Agentic & MCP; Cryptography & Fail-Open Exceptions), each with concrete **Find / Exploit / Mitigate** sections and routing entries.
10. **Catalog & license hygiene:** `packs/software/README.md` accurately reflects the upgraded `security-expert` scope; zero text is copied from `CC-BY-SA-4.0` or non-MIT repositories; no unrelated files in `packs/` are modified.

### Approach and trade-offs

#### Architecture & progressive disclosure
Keep `SKILL.md` as the concise executive operating contract (loaded on every invocation) and push dense lookups into three purpose-built reference files (loaded only when the diff or task requires them):

```mermaid
flowchart TD
    skill["SKILL.md (147 lines): Ladder, 4-step Hunt, Threat Model, Guardrails"]
    canon["references/canon.md: Pinned OWASP/NIST/MITRE/CISA/SLSA URLs"]
    dbtools["references/databases-and-tools.md: APIs, KEV/EPSS/SSVC Triage, CLI Scanners, Offline Rules"]
    playbooks["references/vulnerability-playbooks.md: 15 Find->Exploit->Mitigate Playbooks + Routing"]

    skill -->|"Need category / control spec"| canon
    skill -->|"Diff touches deps, lockfiles, CI, or CVEs"| dbtools
    skill -->|"Route by changed surface"| playbooks
```

#### Rejected alternatives (and why)
1. **Putting database endpoints, scanner commands, and playbooks directly into `SKILL.md`.** *Rejected:* pushes `SKILL.md` past 450+ lines, violating `.agents/profile.md` (150–250 line cap) and degrading LLM instruction adherence via context dilution.
2. **Splitting `security-expert` into multiple skills (`supply-chain-security`, `ai-security`, `appsec-core`).** *Rejected:* forces every downstream consumer to rewire `.agents/profile.md` Lenses and splits overlapping trust boundaries (e.g., CI secrets feeding app auth). Progressive disclosure in `references/` gives the same modularity with zero breaking contract change.
3. **Vendoring or adapting `trailofbits/skills` workflows.** *Rejected:* `trailofbits/skills` is `CC-BY-SA-4.0`, which conflicts with `AGENTS.md`'s MIT-compatibility invariant. We author original MIT prose implementing sound engineering concepts (variant hunting, fix verification).
4. **Bundling custom Python/shell wrapper scripts under `packs/software/skills/security-expert/scripts/`.** *Rejected:* introduces runtime version assumptions (`python3`, `jq`, `curl` flags), platform drift, and maintenance overhead across harnesses. Documenting clean `curl` / native CLI commands lets any agent adapt to whatever is installed locally.
5. **Adding SOC/perimeter threat-intel feeds (Abuse.ch, OTX, Shodan, Censys).** *Rejected:* out of scope for code/architecture AppSec and creates legal/ToS risk if an agent scans external hosts it does not own.

#### Dependencies & inputs

| Dependency / Resource | Status Today | Required or Optional at Runtime | Owner / Verification |
|---|---|---|---|
| Public HTTP APIs (`OSV.dev`, `CISA KEV`, `FIRST EPSS`, `GHSA`, `deps.dev`, `Scorecard`, `NVD 2.0`) | Exist today (public, unauthenticated or free tier) | Optional (degrade via Offline Contract) | Jake verifies live HTTP status before Holt review |
| Primary standards pages (OWASP 2025/ASVS 5.0/Agentic/CI-CD/NHI, NIST 800-218/63B-4, MITRE, SLSA, PortSwigger) | Exist today | Referenced on demand | Jake verifies exact URLs & `ASI06`–`ASI10` / Cheat Sheet slugs live |
| Local open-source CLI scanners (`osv-scanner`, `zizmor`, `semgrep`, `gitleaks`/`trufflehog`, `trivy`) | Exist today (external OSS) | Optional (run only if present in consuming workspace) | Documented in `databases-and-tools.md`; never assumed installed |
| Research brief (`docs/research/2026-12-29-security-expert-upgrade.md`) | Exists today | Input to implementation | Kevin (complete) |

#### State, data & materials
- Strictly static Markdown files under `packs/software/skills/security-expert/` plus `packs/software/README.md`.
- Zero persistent state, zero stored API keys, zero generated artifacts.

#### Failure modes & edge cases
1. **Offline / network-isolated sandbox:** Agent checks connectivity before querying APIs. On failure or blocked network, it never falls back to guessing CVE IDs, EPSS scores, or KEV status from memory; it records *"Dependency & external advisory checks unverified (offline environment)"* and completes full static code/CI/config review.
2. **No local scanners installed:** Agent skips scanner intake cleanly (one-line note of what was unavailable) and proceeds directly to the routed manual playbooks.
3. **API rate limit or upstream outage (e.g., NVD lag, GitHub 60 req/hr unauth):** `databases-and-tools.md` specifies `OSV.dev` + `CISA KEV` + `FIRST EPSS` as the no-key primary trio and `CVE List V5` / `CISA Vulnrichment` as fallback when NVD lags.
4. **Over-aggressive self-challenge causing false negatives:** The Self-Challenge Gate must cite the *exact file and line* of the neutralizing control (e.g., parameterized query builder, enforced DB RLS policy, proven unreachable symbol) to dismiss a candidate. "Probably handled upstream" is forbidden as a dismissal reason.
5. **Indirect prompt injection in audited inputs (`ASI01`/`ASI02`):** Malicious comments in a PR diff, package README, or fetched advisory body attempt to override review instructions. Guardrail mandates treating all repo artifacts and fetched text strictly as untrusted data and forbidding execution of repo scripts/build hooks or live PoCs.
6. **Transitive CVE flood:** Unreachable transitive CVEs are excluded from blocking findings by the triage matrix (only `MAL-*` malicious packages bypass reachability, since install hooks execute on installation).

#### Safety, trust & integrity
- **MIT provenance gate:** Every line authored for `packs/software/skills/security-expert/` is original MIT text; external repos are referenced only by URL where appropriate, never copied.
- **No offensive execution:** The skill produces concrete exploit *descriptions* sufficient to fix the bug and forbids running exploit code against systems the user did not authorize or executing untrusted target code.

#### Rollout & reversibility
- **Rollout:** Implement on working branch or `main` locally → run pack layout gate + live URL verification → Holt reviews against this spec (`docs/specs/security-expert-upgrade.md`) and returns `ship` → push to `main`. Downstream workspaces adopt the upgrade on their next `install.sh --pack software` run (or stay pinned to an older commit/tag via `--pack-ref`).
- **Reversibility:** Fully reversible (`git revert` on `main`). No pack or skill renames occur, so zero downstream `.agents/profile.md` Lens paths break.

### Both journeys walked

#### Recipient journey (developer or agent invoking `security-expert`)
1. **Trigger:** Developer opens a PR touching a GitHub Actions workflow, `package-lock.json`, and an API route—or asks for a threat model on a new agentic tool integration.
2. **Step 1 (Intake):** Agent reads `.agents/profile.md` and `SKILL.md` (~200 lines), checks which allow-listed scanners exist locally, and runs them (e.g., `zizmor`, `osv-scanner`) without executing untrusted repo code.
3. **Step 2 (Routed review + DB verification):** Using `vulnerability-playbooks.md`'s routing table, agent loads only Playbooks 1, 2, 11 (CI/CD), and 14 (Agentic) instead of reading all 15. For flagged packages, it queries `OSV` (`MAL-*`), `CISA KEV`, and `FIRST EPSS` (or marks them *unverified (offline)* cleanly if sandboxed), then checks call-path reachability.
4. **Step 3 (Self-challenge & variant hunt):** Agent tries to disprove each surviving candidate against real middleware/DB controls, drops neutralized noise, and greps the repo for sibling occurrences of every confirmed bug.
5. **Outcome:** Developer receives a short, ranked list (worst rung first) where every blocking finding has a concrete exploit and fail-closed fix, unreachable CVE noise is gone, and offline gaps are stated honestly.

#### Executor journey (Jake on Monday morning)
1. **Step 1:** Read this spec (`docs/specs/security-expert-upgrade.md`), Kevin's brief (`docs/research/2026-12-29-security-expert-upgrade.md`), and the three current files under `packs/software/skills/security-expert/`.
2. **Step 2:** Verify live HTTP status for every planned primary URL (and exact OWASP `ASI06`–`ASI10` / Cheat Sheet slugs) *before* writing `references/canon.md` and `references/databases-and-tools.md`—so no dead link or bare homepage lands in the diff.
3. **Step 3:** Author `references/databases-and-tools.md`, overhaul `references/canon.md`, expand `references/vulnerability-playbooks.md` (10 → 15 + routing table), then tighten `SKILL.md` into the 180–220 line target referencing the three files cleanly.
4. **Step 4:** Update `packs/software/README.md` (one-line summary refresh), run the pack layout gate and line-count check, update this spec's `Status` / `Date` if anything shifted during execution, and hand off to Holt.

### Ordered tasks
1. **Verify live primary URLs and exact labels:** Check HTTP resolution for all ~25 URLs listed in Kevin's brief Section 7 (including current stable SLSA spec version `v1.0`/`v1.1`/`v1.2`, exact `ASI06`–`ASI10` titles, and specific OWASP Cheat Sheet page URLs). Replace any redirecting/404 URLs or mark unreachable ones **unverified**.
2. **Create `packs/software/skills/security-expert/references/databases-and-tools.md`:** Add Tier-1 database table with exact endpoints/auth/rate limits, the `MAL-*`/KEV/EPSS/SSVC/reachability triage matrix, allow-listed deterministic CLI scanner table (`osv-scanner`, `zizmor`, `semgrep`, `gitleaks`/`trufflehog`, `trivy`), and the explicit Offline Contract.
3. **Overhaul `packs/software/skills/security-expert/references/canon.md`:** Replace all bare homepage URLs with verified specific pages across OWASP (Top 10:2025, API 2023, Mobile, MASVS/MASTG, ASVS 5.0, LLM 2025, Agentic 2026, CI/CD, NHI, specific Cheat Sheets), NIST (SP 800-218, 800-218A, 800-63B-4), CISA (KEV, SSVC, Vulnrichment), FIRST (EPSS), OpenSSF (Malicious Packages, Scorecard), SLSA, MITRE (CWE Top 25 + API, ATLAS, ATT&CK STIX), and PortSwigger race conditions.
4. **Expand `packs/software/skills/security-expert/references/vulnerability-playbooks.md`:** Keep Playbooks 1–10 crisp, add Playbooks 11–15 (CI/CD & Supply Chain; NHI, OAuth/OIDC & JWT; Race Conditions & State Machines; AI/LLM, Agentic & MCP; Cryptography & Fail-Open Exceptions), and update the bottom diff-routing table.
5. **Rewrite `packs/software/skills/security-expert/SKILL.md` (≤ 250 lines; delivered at 147 lines):** Preserve existing attacker mindset and 5-part finding format; add the 7-rung ranked failure ladder, 4-step Hunt loop (deterministic intake, DB+playbook verification, self-challenge gate, variant hunt + fix verification), evidence-anchored Threat Model, Offline Contract, and Auditor Prompt-Injection Boundary. Update YAML `description` triggers.
6. **Sync catalog & run verification gates:** Refresh `security-expert` bullet in `packs/software/README.md`, run `.agents/profile.md`'s pack layout & frontmatter gate, check `wc -l packs/software/skills/security-expert/SKILL.md`, confirm `git diff` touches only scoped files, and hand off to Holt (`reviewer`) under slug `security-expert-upgrade`.

### Risks
- **Context creep during drafting (`SKILL.md` > 250 lines):** *Symptom:* `SKILL.md` duplicates endpoint payloads or playbook bullets already in `references/`. *Mitigation:* Hard check via `wc -l`; link to `references/` instead of duplicating.
- **Stale or redirecting standards URLs:** *Symptom:* A pinned URL returns 404 or redirects to a generic marketing root. *Mitigation:* Live HTTP verification in Task 1 before writing `canon.md`, double-checked by Holt.
- **EPSS threshold miscalibration:** *Symptom:* Too low a threshold (e.g., `0.01`) reintroduces SCA fatigue; too high (`0.50`) misses emerging exploits before KEV listing. *Mitigation:* Pair `EPSS ≥ 0.10` (or ≥90th percentile) with mandatory reachability and CISA SSVC fallback for lower-EPSS critical-impact bugs.

### Open questions (resolved)
1. **EPSS blocking threshold:** Locked at **`EPSS ≥ 0.10` (or ≥90th percentile) + confirmed call-path reachability**, with CISA SSVC handling anything lower.
2. **External resource mention for `trailofbits/skills`:** Locked to **omit third-party skill repos** from `canon.md` so `canon.md` stays strictly standards, specifications, and authoritative databases.
3. **Live URL verification:** Approved and completed during Task 1; all pinned URLs in `references/canon.md` and `references/databases-and-tools.md` returned HTTP 200 live (catching three 404 candidates and canonicalizing redirects before authoring).
