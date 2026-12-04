# skills

Workflows I use commonly, turned into skills.

| Skill | Use it when |
|---|---|
| [codebase-maintenance](codebase-maintenance/SKILL.md) | A repo needs a health check |
| [local-tests](local-tests/SKILL.md) | You want to know how to test a repo and run it locally |
| [bug-investigation](bug-investigation/SKILL.md) | Something is broken and you have a symptom |
| [repo-onboarding](repo-onboarding/SKILL.md) | You're new to a codebase |
| [observability-check](observability-check/SKILL.md) | You want to know if incidents will be debuggable |

## Install

Copy a skill folder into the skills directory of your tool:

| Tool | Global | Per project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |

```sh
git clone git@github.com:ajdinre/skills.git
cp -r skills/local-tests ~/.claude/skills/
```

OpenCode and Cursor also read `~/.claude/skills/`, so one copy there covers them too.
