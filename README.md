# Agent skills

Skills for coding agents: Claude Code, or any tool that reads `SKILL.md` skills. Each skill is a folder under `skills/` with a `SKILL.md` and, where needed, a `references/` folder.

## Skills

| Skill | What it does |
|---|---|
| [koin-navigation3](skills/koin-navigation3) | Wires Jetpack Navigation 3 into Koin, so each feature declares its own screens and saved-state keys in its own Koin module. Also explains why you might not use Koin's own `koin-compose-navigation3` yet. |

## Install a skill

Copy the skill's folder into your project's `.claude/skills/` directory:

```sh
git clone --depth 1 https://github.com/donald-okara/agent-skills.git /tmp/agent-skills
cp -R /tmp/agent-skills/skills/koin-navigation3 .claude/skills/
```

To make it available in every project, copy it into `~/.claude/skills/` instead.

## Conventions

- **One folder per skill**, named after the technology it covers, in kebab-case. The folder name matches the `name:` in the skill's frontmatter.
- **The description** says what the skill does and when to use it, since agents read it to decide when to load the skill.
- **Nothing project-specific.** Examples use made-up names.
- **Dated claims.** Anything that can go stale, like a library's version or status, says when it was checked.
