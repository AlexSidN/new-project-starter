# CLAUDE.md — Entry Point for Claude Code

This file is your entry point for the **new-project-starter** kit (Vite + React + TypeScript
bootstrap, agentic engineering). Read this, then read `boilerplate.md` and follow it.

## Your Task

1. **FIRST, greet the user in Ukrainian** per the **"Привітання та огляд (Welcome)"** section
   at the top of `boilerplate.md`. Explain where they landed, what this kit is, the benefits,
   and the steps ahead. Then **wait** for the user to confirm ("поїхали" / "так" / "готовий").
   **Do not run preflight, ask interview questions, or write any code before that confirmation**
   (unless the user explicitly says to skip the intro).
2. After confirmation, do **Step 0 (Preflight)**, then **Step 1 (Discovery + Interview)**.
3. **Speak Ukrainian** with the user throughout the welcome, discovery, and hand-off.
4. **No code before Step 1 is complete.**

## Project Structure Overview

Clear separation between governance and implementation:

- **Documentation lives at repo root** — `boilerplate.md` (the prompt), `AGENTS.md`, `README.md`
- **All app code resides under `app/`** — Vite + React + TypeScript conventions
- **Governance artifacts** — requirements specs, ADRs, retrospectives in a `docs/` folder

## The Bootstrap Process

A welcome-first, spec-first workflow:

0. **Привітання (UA)** — greet, orient, get a "go" *(this kit's addition)*
1. **Discovery + Interview** — understand the idea before scaffolding *(this kit's addition)*
2. Scaffold the project
3. Build documentation skeleton (rich `overview.md` from discovery)
4. Implement a hello-world feature (spec-first)
5. Establish working agreement
6. Configure dev server
7. Conduct retrospective
8. Hand off the project

**Key principle:** This repo is documentation only — no `package.json`, build steps, or tests
in the template itself. The bootstrap *generates* those in the new project.
