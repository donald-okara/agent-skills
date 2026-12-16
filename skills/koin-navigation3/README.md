# koin-navigation3

A skill that teaches a coding agent how to wire Jetpack Navigation 3 into Koin. Each feature declares its own screens and saved-state keys in its own Koin module, and the app collects them with `getAll`.

It covers:

- about 80 lines of helpers: `navigation<K>`, `navKeys`, `NavKeyRegistration`, and the code that collects them
- layouts chosen by the key's type (list-detail, supporting pane, bottom sheet)
- a placeholder for an empty detail pane
- one saved-state configuration merged from every feature
- common mistakes and what each one breaks
- why you might not use Koin's own `koin-compose-navigation3` yet: every API in it is still `@KoinExperimentalAPI` (checked 2026-12-16)

## Files

| File | For | What it holds |
|---|---|---|
| `SKILL.md` | agents | The skill: from one screen up to the Koin wiring, with recipes and a mistakes table. |
| `references/build-from-scratch.md` | agents and people | The helper code step by step, and why each piece is shaped the way it is. |
| `references/koin-library.md` | agents and people | A dated comparison with Koin's `koin-compose-navigation3`, and how to switch later. |

## Install

As a Claude Code plugin:

```
/plugin marketplace add donald-okara/agent-skills
/plugin install koin-navigation3@donald-okara-skills
```

Or copy this folder into your project's `.claude/skills/` (or `~/.claude/skills/` to have it in every project).

Then ask your agent to set up Navigation 3 with Koin, or to add a screen.

## Versions

Written against Koin 4.2.2, `org.jetbrains.androidx.navigation3` 1.2.0 and Material 3 adaptive navigation3 1.3.0.
