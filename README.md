# Agent skills

Skills for coding agents: Claude Code, or any tool that reads `SKILL.md` skills. Each skill is a folder under `skills/`, and each one is also a Claude Code plugin in this repo's marketplace.

## Skills

| Skill | What it does |
|---|---|
| [koin-navigation3](skills/koin-navigation3) | Wires Jetpack Navigation 3 into Koin, so each feature declares its own screens and saved-state keys in its own Koin module. Also explains why you might not use Koin's own `koin-compose-navigation3` yet. |

## Install

### As Claude Code plugins

Add the marketplace once, then install the skills you want:

```
/plugin marketplace add donald-okara/agent-skills
/plugin install koin-navigation3@donald-okara-skills
```

The marketplace is named `donald-okara-skills`, not `agent-skills`, because Claude Code reserves `agent-skills` for an official marketplace.

### By copying

Copy a skill's folder into your project's `.claude/skills/`, or into `~/.claude/skills/` to have it in every project:

```sh
git clone --depth 1 https://github.com/donald-okara/agent-skills.git /tmp/agent-skills
cp -R /tmp/agent-skills/skills/koin-navigation3 .claude/skills/
```

This also works for agents that read `SKILL.md` files but don't support Claude Code plugins.

## Conventions

- **One folder per skill**, named after the technology it covers, in kebab-case. The folder name matches the `name:` in the skill's frontmatter and the plugin's `name`.
- **Every skill folder has a `README.md`** for people, next to the `SKILL.md` for agents. It says what the skill covers, lists its files, shows how to install it, and names the versions it was written against.
- **The `SKILL.md` description** says what the skill does and when to use it, because agents read it to decide when to load the skill.
- **Longer material goes in `references/`**, and `SKILL.md` says when to read each file.
- **Nothing project-specific.** Examples use made-up names.
- **Dated claims.** Anything that can go stale, like a library's version or status, says when it was checked.

## Adding a skill

1. Create `skills/<name>/` with `SKILL.md`, `README.md`, and `references/` if needed.
2. Add `skills/<name>/.claude-plugin/plugin.json` with the same `name`, a `description`, a `version` (start at `1.0.0`), `"license": "MIT"`, and `author`, `homepage` and `repository`.
3. Add an entry to `.claude-plugin/marketplace.json` with `name`, `"source": "./skills/<name>"`, `description`, `category` and `tags`. Keep `version` in `plugin.json` only.
4. Add a row to the table above.
5. Run `claude plugin validate .` and `claude plugin validate ./skills/<name>`.
6. To release a change, bump the version in `plugin.json`. Installed copies update when it changes.

## License

[MIT](LICENSE)
