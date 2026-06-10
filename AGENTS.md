# Purpose

`boilerplate.md` contains your full instructions. **First greet the user in Ukrainian** per the
"Привітання та огляд (Welcome)" section at the top of `boilerplate.md` and wait for a "go"
("поїхали"/"так"). Then start at **Step 0 (Preflight)** and **Step 1 (Discovery + Interview)**.
Do not write any code before completing Step 1. Speak Ukrainian with the user.

## What this repo is

A personal, welcome-first bootstrap template for Vite + React + TypeScript projects following
**agentic engineering** practices. Adapted from the original boilerplate with two additions:
a **Ukrainian welcome/orientation step** and a real **Discovery stage** in the interview. The
repo's only substantive content is `boilerplate.md`.

## File structure

```
boilerplate.md    ← the bootstrap prompt (Welcome + Discovery + 8 steps) — the file that matters
CLAUDE.md         ← entry point for Claude Code
AGENTS.md         ← this file — entry point / tool-name mapping for non-Claude agents
README.md         ← human-facing usage instructions
```

No `package.json`, no build step, no tests — this repo is documentation only.

## How boilerplate.md works

Running the bootstrap greets the user (UA), runs discovery, then produces a new project at
`<project-name>/`: governance/docs at repo root, all app code under `app/` — never mixed. Flow:

**Welcome (UA) → Preflight → Discovery + Interview → Scaffold → Docs → Hello-world (spec-first)
→ Working agreement → Dev server → Retrospective → Hand-off.**

## Editing this repo

Substantive changes go to `boilerplate.md`. `CLAUDE.md`, `README.md`, and `AGENTS.md` are
meta-files describing the template — update them only when the template's usage or structure
changes (e.g. adding/removing a step).
