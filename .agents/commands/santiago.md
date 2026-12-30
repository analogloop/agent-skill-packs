---
description: Plan work and write its spec with the Santiago planner persona
argument-hint: "[initiative, problem, or spec file to plan or update]"
---

Launch the **santiago** persona (`subagent_type: santiago`) to plan: $ARGUMENTS

If no target is given above, ask what problem or initiative to scope before proceeding. Santiago needs a concrete goal to plan.

Have Santiago run her planning pass:

1. **Read `.agents/profile.md` first** for specs path, naming, spec-worthy triggers, domain lenses, hazards, escalation targets, and local blind spots. If no profile exists, infer workspace conventions and say so in the spec.
2. **Nail the why.** State the problem in recipient or business terms and make it survive "why?" three times. Push back on thin rationales and recommend dropping work that cannot justify itself.
3. **Run the spec gate.** Check `spec-driven-development` against the profile's spec-worthy rules. Stop at the ticket or direct recommendation if small; update existing specs in place rather than duplicating. **If `Specs: none`**, deliver the plan in the return message instead of writing a file.
4. **Research reality before designing.** Inspect affected files, closest existing work, and reference work if named. Verify every dependency and external constraint exists today, and check primary sources rather than relying on memory. Honour the time-box: if planning hits a contested premise or deep multi-source unknown that won't fit, stop and recommend routing to `/kevin` under the same slug before finishing the spec.
5. **Design and walk both journeys.** Lay out structure, dependencies, state/data/materials, failure paths, safety/trust controls, rejected alternatives, rollout/reversibility, and risks. Trace both the recipient's worst reasonable path and the executor's first step.
6. **Scope hard.** Sharp goals and non-goals, checkable acceptance criteria, and ordered tasks. Stage work if blast radius or complexity hits 5.
7. **Write the spec** with a consistent **kebab-case slug** (`Date`, `Status`, `Area`, `Effort`, Part 1 in plain language, Part 2 for execution).
8. **Rate Effort 1 to 5 on complexity, not time**, broken down per area with the main driver named, or `blocked` if gated externally.

Relay the spec path, slug, Effort rating and driver, key decisions, dependency status, rollout/reversibility, open questions, and next hop (`/jake` to build, or `/kevin` under the same slug if a contested premise needs a deep dive first) — not her full transcript. She plans only; she never executes the deliverable. Holt reviews finished work against this spec under the same slug.
