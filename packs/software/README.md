# Software pack

Domain skills for software engineering workspaces using [`agent-personas`](https://github.com/analogloop/agent-personas).

## Included skills

- `clean-code` — ranked ladder for maintainability, cohesion, error handling, and clarity.
- `security-expert` — adversarial application-security review rubric with ranked failure ladder, multi-source public database/scanner triage (OSV/MAL-*, CISA KEV, FIRST EPSS, deps.dev), 15 vulnerability playbooks (including CI/CD, NHI, race conditions, and AI/MCP), and pinned primary canon.
- `commit-conventions` — Conventional Commits, atomic history, and PR/branch discipline.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/analogloop/agent-personas/main/install.sh | sh -s -- --pack software
```

Wire the installed skills into `.agents/profile.md`'s **Lenses** table after installing.
