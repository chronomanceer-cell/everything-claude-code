# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Everything Claude Code (ECC)**: a Claude Code plugin (npm package `ecc-universal`) of agents, skills, hooks, commands, rules and MCP configs. Mostly Markdown content plus cross-platform Node.js scripts. Also ships configs for other harnesses (`.codex/`, `.cursor/`, `.opencode/`, `.agents/`).

## Commands

Node >=18 (pinned 20.19.0 in `.tool-versions`). Run `npm ci` first. There is no build step.

```bash
npm test                         # CI validators (agents, commands, rules, skills, hooks, manifests, personal paths, catalog counts) + full test suite
node tests/run-all.js            # test suite only
node tests/lib/utils.test.js     # a single test file (plain node + assert, no framework)
npm run lint                     # eslint + markdownlint
npm run coverage                 # c8, 80% lines/functions/branches/statements required
```

Known baseline, not caused by you: as root (cloud containers), 2 permission tests fail (`session-aliases` saveAliases, `session-manager` read-only append) and 1 `observe.sh` test in `hooks/hooks.test.js` fails. Lint has 1 error (`tests/lib/skill-dashboard.test.js` unused var) and 2 `eqeqeq` warnings. Don't count these as regressions.

## Code Style

- JS: CommonJS (`require`/`module.exports`), ES2022, Node globals.
- Prettier: single quotes, semicolons, 2-space indent, no trailing commas, `printWidth` 200, `arrowParens: avoid`.
- ESLint: unused vars/args/caught errors must be prefixed `_`. Use `===`.
- Markdown: markdownlint (`.markdownlint.json`). Line length is not enforced.
- File names: lowercase-hyphenated (`python-reviewer.md`).
- New script logic gets a test in `tests/<area>/<name>.test.js` using the existing `test(name, fn)` + `assert` pattern, and it is picked up by `tests/run-all.js`.

## Content Formats (see CONTRIBUTING.md)

- **Agents** `agents/*.md`: YAML frontmatter `name`, `description`, `tools`, `model`.
- **Skills** `skills/<name>/SKILL.md`: sections When to Use, How It Works, Examples.
- **Commands** `commands/*.md`: `description` frontmatter.
- **Hooks** `hooks/hooks.json`: matcher + hooks array, with scripts in `scripts/hooks/`.
- Adding or removing an agent, skill or command changes the counts that `scripts/ci/catalog.js` checks in `README.md` and `AGENTS.md`. Update both or `npm test` fails.
- No absolute personal paths (`/home/...`, `/Users/...`). `validate-no-personal-paths.js` rejects them.

## Architecture

- `agents/`, `skills/`, `commands/`, `rules/`, `hooks/`, `mcp-configs/`: plugin content
- `scripts/`: Node CLIs (`ecc.js`, install/uninstall/repair/doctor, orchestration) plus `scripts/lib/` shared helpers and `scripts/ci/` validators
- `manifests/`, `schemas/`: install manifests and their JSON schemas
- `tests/`: `lib/`, `hooks/`, `scripts/`, `ci/`, `integration/`
- Package manager detection: npm/pnpm/yarn/bun, overridable via the `CLAUDE_PACKAGE_MANAGER` env var

## Git

- Conventional commits (commitlint): `feat|fix|docs|style|refactor|perf|test|chore|ci|build|revert: lowercase subject`, header ≤100 chars.
- Work on the assigned `claude/...` branch. Never push to `main`. Don't open a PR unless asked.

## Working Preferences

- Be efficient: write only the code needed for the outcome. No speculative abstractions.
- At the start of a session, recap prior work in 5 bullets. When a task is done, update memory with 5 bullets.

## Ponytail (always-on)

Ruleset from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT). Skills live in `.claude/skills/ponytail*`.

@.claude/ponytail.md
