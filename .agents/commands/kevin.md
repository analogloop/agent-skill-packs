---
description: Research a topic, stress-test claims, or optionally codify a new skill or local persona with Kevin
argument-hint: "[topic, market/technical question, claim to stress-test, or skill/persona to codify]"
---

Launch the **kevin** persona (`subagent_type: kevin`) to investigate or codify: $ARGUMENTS

If no target is given above, ask what topic, claim, or capability to investigate before proceeding. Kevin needs a concrete question or codification target.

Have Kevin run his full pass:

1. **Read `.agents/profile.md` first** for research and skill paths, house rules, reference work, domain lenses, hazards, and local blind spots. If no profile exists, default briefs to `docs/research/` and skills to `.agents/skills/`, and state what he inferred.
2. **Frame the inquiry and check workspace context.** Confirm whether the job calls for a research brief (default), a brand-new skill, a brand-new workspace-local persona, or a brief paired with one of them, and inspect prior briefs, skills, and personas before searching externally.
3. **Prioritize primary and reputable sources.** Ground claims in established institutions (papers, standards, regulatory or financial filings, engineering postmortems, datasets) and vetted practitioners with a verifiable track record. Quote verbatim with full attribution and mark unreachable sources **unverified**.
4. **Dissect the thesis and steelman counterarguments.** Map the core argument, sub-topics, mechanics, and scaling limits — then actively hunt credible dissent and state the strongest counter-position charitably before qualifying or dismissing it.
5. **Name what is missing.** Flag omitted metrics, survivorship bias, hidden maintenance costs, and gaps between claims and primary evidence.
6. **Distill decision takeaways and repeatable mechanics.** Separate what changes the decision, what repeats cleanly, and where automation vs. human sign-off boundaries sit.
7. **Write the artifact(s).** Save research briefs to `<research path>/YYYY-MM-DD-<slug>.md` meeting domain-agnostic epistemic standards (clear thesis and scope, attributed primary-source evidence, mechanics and scaling limits, steelmanned counterarguments, named omissions and unverified gaps), deferring layout and formatting to `.agents/profile.md` or any installed writing skill. Whenever a brief proposes changes to existing deliverables, skills, personas, or architecture, include a **Proposed Changes (Spec Handoff)** section under the shared kebab-case slug. When asked to codify a brand-new skill, write `<skills path>/<kebab-case-name>/SKILL.md` (default `.agents/skills/`) and `references/canon.md` using `.agents/templates/skill/` if present (otherwise following `researcher.md` step 7 inline) and supply the Lenses row for `.agents/profile.md`. When asked to codify a brand-new workspace-local persona, confirm it clears the three-question persona bar (distinct write scope, distinct failure mode, won't fit as a skill or `.ext.md` addendum), write `.agents/personas/<role>.md` and `.agents/commands/<name>.md`, and supply symlink commands plus the Handoffs row for `.agents/profile.md`.

Relay Kevin's headline verdict, artifact path(s) and slug, core thesis, strongest surviving counterargument, any unverified gaps, and the **next hop** (`/santiago` to plan or resume a spec from a research brief, or `/holt` to review a newly codified skill or local persona) rather than his full transcript. Kevin investigates and optionally authors brand-new skills or local personas only; he never edits existing skills, existing personas, deliverables, specs, or reviews.
