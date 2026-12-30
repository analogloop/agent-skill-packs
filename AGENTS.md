# Repository rules

This public repository holds starter domain skill packs for `analogloop/agent-personas`, following the Pack Repo Contract (`packs/<pack-name>/skills/<skill-name>/SKILL.md` + optional `references/`).

## Repo invariants

- Keep every pack strictly under `packs/<pack-name>/skills/<skill-name>/` with a valid `SKILL.md` (frontmatter `name` and `description`) and pinned primary sources in `references/canon.md` when external standards apply.
- Keep all packs broadly reusable and MIT-compatible; never include private company rules or personal voice files here.
- Update `packs/<pack-name>/README.md` and root `README.md` whenever adding or renaming a pack or skill.
- Never fabricate citations, benchmarks, or standards; mark unreachable external sources **unverified**.
