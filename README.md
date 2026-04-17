# map-codebase

> **This is a standalone extraction of GSD v1's `/gsd-map-codebase` command.**
>
> All credit for the parallel codebase mapping pattern goes to [TÂCHES](https://github.com/gsd-build) and the [Get Shit Done](https://github.com/gsd-build/get-shit-done) project. This repo shamelessly rips out that one feature and repackages it as a portable [Agent Skill](https://agentskills.io/) — no GSD pipeline, no npm dependencies, no opinions about your workflow.
>
> **If you want the full system — spec-driven development, research agents, planning, execution, verification — go use GSD. It's excellent. This repo exists solely for people who want the codebase mapper without the rest of the pipeline.**

## What it does

Spawns 4 parallel analysis agents (or runs them sequentially on agents without subagent support), each exploring your codebase from a different angle:

| Domain       | Documents                         |
| ------------ | --------------------------------- |
| Tech stack   | `STACK.md`, `INTEGRATIONS.md`     |
| Architecture | `ARCHITECTURE.md`, `STRUCTURE.md` |
| Conventions  | `CONVENTIONS.md`, `TESTING.md`    |
| Concerns     | `CONCERNS.md`                     |

All 7 documents are written to `docs/codebase/` in your project root.

### Why parallel agents?

This is GSD's insight — not mine. Fresh context per domain means no token contamination. Each agent writes directly to disk so nothing round-trips through the orchestrator. The orchestrator just spawns, waits, and summarizes.

## Install

### With Skilz (universal — 22+ agents)

```bash
pip install skilz

# Claude Code (default)
skilz install drmikecrowe/gsd-map-codebase/map-codebase

# Other agents
skilz install drmikecrowe/gsd-map-codebase/map-codebase --agent codex
skilz install drmikecrowe/gsd-map-codebase/map-codebase --agent gemini --project
skilz install drmikecrowe/gsd-map-codebase/map-codebase --agent copilot --project
skilz install drmikecrowe/gsd-map-codebase/map-codebase --agent cursor --project
skilz install drmikecrowe/gsd-map-codebase/map-codebase --agent universal
```

### Manual install — Claude Code

```bash
# Global (all projects)
mkdir -p ~/.claude/skills/map-codebase
cp map-codebase/SKILL.md ~/.claude/skills/map-codebase/
cp -r map-codebase/references ~/.claude/skills/map-codebase/

# Project-level
mkdir -p .claude/skills/map-codebase
cp map-codebase/SKILL.md .claude/skills/map-codebase/
cp -r map-codebase/references .claude/skills/map-codebase/
```

### Manual install — OpenAI Codex

```bash
mkdir -p .codex/skills/map-codebase
cp map-codebase/SKILL.md .codex/skills/map-codebase/
cp -r map-codebase/references .codex/skills/map-codebase/
```

### Manual install — GitHub Copilot / VS Code

```bash
mkdir -p .github/skills/map-codebase
cp map-codebase/SKILL.md .github/skills/map-codebase/
cp -r map-codebase/references .github/skills/map-codebase/
```

### Manual install — Cursor / Windsurf / others

Check your agent's skill directory convention and copy the `map-codebase/` directory there.

## Usage

Ask your agent to map or analyze your codebase:

```
map this codebase
analyze the existing code
document this project's structure
what does this codebase look like?
```

The skill triggers automatically based on the description keywords.

## A note on naming

This skill does **not** prefix its commands or skill name with `gsd-`. The feature is extracted from GSD, but it's packaged as an independent skill with no dependency on GSD's pipeline, state management, or tooling. If you're using GSD, you already have this feature — use `/gsd-map-codebase` instead.

## How it works

On **Claude Code**, all four focus areas run as parallel background agents via the Task tool — fast and context-efficient, exactly as GSD designed it. On **other agents**, they run sequentially — same output, just one at a time.

## Customization

**Change output directory:** Find-and-replace `docs/codebase/` in `SKILL.md` with your preferred path (e.g., `.planning/codebase/` to match GSD's convention).

**Modify templates:** Edit `references/templates.md` to match your team's documentation standards.

**Add focus areas:** Add a new focus section to `SKILL.md` (e.g., security, performance, accessibility).

## Upstream

This project extracts and repackages work from:

- **[Get Shit Done (GSD) v1](https://github.com/gsd-build/get-shit-done)** by [TÂCHES](https://github.com/gsd-build) — the original `/gsd-map-codebase` command, `gsd-codebase-mapper` agent, and document templates
- Restructured to follow the [agentskills.io](https://agentskills.io/) specification for cross-agent portability

GSD is MIT-licensed. This derivative is MIT-licensed. Go star [the original repo](https://github.com/gsd-build/get-shit-done).

## License

MIT — see [LICENSE](LICENSE)
