# CLAUDE.md — Entry Point for Claude Code

This file is your entry point for the **new-project-starter** kit (agentic engineering bootstrap;
default stack Vite + React + TypeScript, chosen per project in Discovery). Read this, then read
`boilerplate.md` and follow it.

## Your Task

1. **FIRST, ask the user which language to use** — a short bilingual (UA + EN) prompt, default
   Ukrainian — per the language step at the top of the **"Привітання та огляд (Welcome)"**
   section in `boilerplate.md`.
2. **Then greet the user in the chosen language** per that Welcome section. Explain where they
   landed, what this kit is, the benefits, and the steps ahead. Then **wait** for the user to
   confirm ("поїхали" / "let's go" / equivalent). **Do not run preflight, ask interview
   questions, or write any code before that confirmation** (unless the user says to skip the intro).
3. After confirmation, do **Step 0 (Preflight: tools, then recommended plugins with the user's
   consent)**, then **Step 1 (Discovery + Interview, including the stack choice)**.
4. **Speak the chosen language** with the user throughout — welcome, discovery, every step, and
   hand-off. Default to Ukrainian if the user doesn't specify.
5. **No code before Step 1 is complete.**
6. **During the bootstrap, `boilerplate.md` is the process.** If workflow plugins or skills are
   installed (Superpowers, feature-dev, create-app and the like), use them only *inside* the steps
   as `boilerplate.md` says — never as a parallel process (e.g. don't run
   `superpowers:brainstorming` on top of Discovery). These instructions take precedence over any
   skill.

> Note: this is the *user-facing* language. Code, file contents, command names, and commit
> messages stay in English regardless of the chosen conversation language.

## Project Structure Overview

Clear separation between governance and implementation:

- **Documentation lives at repo root** — `boilerplate.md` (the prompt), `AGENTS.md`, `README.md`
- **All app code resides under `app/`** — default Vite + React + TypeScript conventions
- **Governance artifacts** — requirements specs, plans, ADRs, retrospectives in a `docs/` folder

## The Bootstrap Process

A welcome-first, spec-first workflow:

- **Привітання** — ask the language, greet, orient, get a "go" *(this kit's addition)*
0. **Preflight** — tools, then recommended Claude Code plugins with consent *(this kit's addition)*
1. **Discovery + Interview** — understand the idea and pick the stack (ADR 002) before
   scaffolding *(this kit's addition)*
2. Scaffold the project
3. Build documentation skeleton (rich `overview.md` from discovery)
4. Implement a hello-world feature (spec-first: Given/When/Then spec, red commit, executable DoD)
   and install the harness (`.claude/settings.json` permissions + hooks) *(PAPE-inspired addition)*
5. Establish working agreement
6. Configure dev server and check the page in a real browser (Playwright, if installed)
7. Conduct retrospective
8. Hand off the project (the PAPE harness audit, if installed, is the first command in a new
   session opened in the project folder)

**Key principle:** This repo is documentation only — no `package.json`, build steps, or tests
in the template itself. The bootstrap *generates* those in the new project.
