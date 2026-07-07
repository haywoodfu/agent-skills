# agent-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A personal collection of accumulated agent skills — battle-tested, project-agnostic workflows distilled from real day-to-day use. Packaged as a Claude Code plugin with a self-hosted marketplace and a Codex plugin, and usable by any agent that reads `SKILL.md` files.

Every skill is **discovery-based**: instead of hardcoding one project's commands and conventions, it learns each repository's own task runner, CI configuration, convention docs, and branch model, then follows them.

## Skills

| Skill | Invocation | What it does |
|-------|-----------|--------------|
| [ship](skills/ship/SKILL.md) | `/ship ENG-123` (Claude Code) · `$ship ENG-123` (Codex) | Implement a task end to end: read the ticket → discover project conventions → branch → TDD → CI-mirroring self-verification → local code review with severity gates → commit → PR against the project's integration branch. |

## Install

### Claude Code

```
/plugin marketplace add haywoodfu/agent-skills
/plugin install agent-skills@agent-skills
```

Then in any session: `/ship <ticket-or-task>` (fully qualified: `/agent-skills:ship`). A project-local skill with the same name takes precedence inside that project — that's by design, so teams can keep their own tuned variants.

### Codex

```
codex plugin marketplace add haywoodfu/agent-skills
```

Restart Codex, open `/plugins`, install **Agent Skills**, then invoke with `$ship`.

### Any other agent (plain clone)

```bash
git clone https://github.com/haywoodfu/agent-skills
ln -s "$(pwd)/agent-skills/skills/ship" ~/.claude/skills/ship   # or your agent's skills dir
```

Each skill is a self-contained directory — symlink or copy `skills/<name>/` anywhere `SKILL.md` files are read.

## Updating

```
/plugin marketplace update agent-skills   # Claude Code
```

## Adding a new skill (maintainer notes)

1. Create `skills/<name>/SKILL.md` — frontmatter `name` must match the directory name; write the `description` for auto-triggering (include the vocabulary users actually say).
2. Keep the skill self-contained: no references to `../other-skill/` or repo-root files, or the plain-clone/symlink install path breaks.
3. Add a row to the Skills table above and an entry to `CHANGELOG.md`.
4. Bump `version` in **both** `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` in the same commit (MINOR for a new skill, PATCH for fixes to an existing one). Content changes without a version bump may not propagate through cached marketplaces.

## License

[MIT](LICENSE)
