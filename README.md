# skills

Agent skills for Claude Code and other agents.

| Skill | What it does |
| --- | --- |
| [`commit`](skills/commit/SKILL.md) | Commit and push with Conventional Commits, matching your past commit style |
| [`erasure`](skills/erasure/SKILL.md) | Structural cleanup after a large change, re-deriving code from its purpose |
| [`write-for-reader`](skills/write-for-reader/SKILL.md) | Keep only what the reader needs in text others will read |

## Install

```sh
npx skills add andreastande/skills
```

Or a single skill:

```sh
npx skills add andreastande/skills --skill commit
```
