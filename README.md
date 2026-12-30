# agent-skill-packs

Public skill packs for [`analogloop/agent-personas`](https://github.com/analogloop/agent-personas), following the Pack Repo Contract.

## Available packs

| Pack | Skills | Use for |
|---|---|---|
| `software` | `clean-code`, `security-expert`, `commit-conventions` | Software engineering craft, adversarial security review, and git hygiene |

## Install

From your workspace root:

```bash
curl -fsSL https://raw.githubusercontent.com/analogloop/agent-personas/main/install.sh | sh -s -- --pack software
```

`install.sh` defaults `--from` to `analogloop/agent-skill-packs` whenever `--pack` is passed without `--from`. Pin a tag or branch with `--pack-ref`:

```bash
install.sh --pack software --pack-ref main
```

## Pack Repo Contract

Every pack lives under `packs/<pack-name>/skills/<skill-name>/SKILL.md` (with optional `references/`), following the cross-harness `agentskills.io` layout. Sibling `README.md` and Stage 2 reserved `personas/` or `commands/` directories stay cleanly separated from skill files.

## License

MIT.
