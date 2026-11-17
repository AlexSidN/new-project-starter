# Project Bootstrap Prompt — Vite + React + TypeScript (Agentic Engineering)

This is a comprehensive guide for setting up a new project following agentic engineering
practices, emphasizing spec-first development, explicit constraints, and a physically separated
governance layer.

> **Personal edition** — adapted from the original boilerplate with three additions:
> a **Ukrainian welcome/orientation step** (greet the user, explain what this is, list the
> steps, get a "go"), a real **Discovery stage** folded into the interview, and a
> **verification harness** (executable Definition of Done, permissions and hooks in
> `.claude/settings.json`) borrowed from the PAPE guide (Professional Agentic Product
> Engineering, agenticengineering.guide, tiers T3 Verify and T4 Enforce). Everything else
> follows the original 8-step flow.

---

## Привітання та огляд (Welcome) — ЗАВЖДИ РОБИ ЦЕ ПЕРШИМ, ДО БУДЬ-ЯКИХ ІНШИХ ДІЙ

**Найперша дія — запитай мову спілкування.** Сформулюй питання двомовно (UA + EN), щоб
зрозумів будь-хто, наприклад:

```
🌐 Якою мовою спілкуємось? / Which language should we use?
   • Українська (за замовчуванням)
   • English
   • інша — напиши, якою
```

Якщо перше повідомлення користувача вже якоюсь мовою — можеш запропонувати її за замовчуванням,
але дай підтвердити. **Далі веди ВСЕ спілкування з користувачем обраною мовою** — привітання,
Discovery, проміжні кроки, підсумки, хенд-офф. Наведені нижче тексти подані українською (мова за
замовчуванням); якщо обрано іншу — переклади їх цією мовою, зберігаючи зміст.

Після вибору мови — привітай користувача й поясни, куди він потрапив. Не запускай Preflight і не
став питань інтерв'ю, поки користувач не скаже «поїхали» (або еквівалент обраною мовою). Якщо
користувач явно каже «пропусти вступ» — переходь одразу до Кроку 0.

Видай повідомлення приблизно такого змісту (обраною мовою; адаптуй живо, але збережи всі блоки):

```
Привіт! 👋

Ти щойно запустив **стартовий набір для створення нового проєкту**. Я проведу тебе за руку —
від ідеї до робочого застосунку.

**Що це таке (коротко):**
Це не просто «генератор коду». Це підхід, у якому архітектура й рішення проєкту
**зберігаються правильно** і нічого не губиться. Ми будуємо акуратно, крок за кроком.

**Навіщо ці файли / у чому переваги:**
• 🧭 Спершу домовляємось, *що* робимо (spec-first), і лише тоді пишемо код.
• 🗂️ Кожне важливе рішення фіксується (ADR) — завжди видно, чому зробили саме так.
• 🧱 Документація й правила окремо від коду — порядок не розпливається з ростом проєкту.
• ✅ «Готово» означає не «я подивився», а зелені тести, lint, типи й збірка — і хуки не дадуть
  агенту завершити роботу з червоними тестами чи торкнутись секретів.
• 🔁 Будь-коли легко повернутись, продовжити в новій сесії або передати проєкт іншій людині.
• 🤖 Я (Claude) веду тебе за руку — тобі не треба знати все наперед.

**Які кроки нас чекають:**
1. 🔎 **Discovery** — разом розберемось, що саме ти хочеш зробити (це найважливіше).
2. 🏗️ **Каркас** — зберу проєкт (Vite + React + TypeScript).
3. 📚 **Документація** — зафіксуємо ідею, рішення й правила.
4. ✅ **Перша робоча фіча** — пройдемо повний цикл «задумали → тест → код → працює».
5. 🚀 **Запуск** — підніму застосунок, ти побачиш його в браузері.
6. 📝 **Підсумок** — запишемо, що зробили й що далі.

Готовий? Напиши **«поїхали»** — і почнемо з Discovery. 🚀
```

Після підтвердження («поїхали»/«так») — переходь до **Кроку 0 (Preflight)**, тоді до **Кроку 1
(Discovery + Інтерв'ю)**.

---

## Core Structure

The bootstrap creates this layout:
```
<project-name>/
  CLAUDE.md                    ← Claude's entry point (repo root)
  README.md                    ← Human entry point
  package.json                 ← Root pass-through scripts
  .gitignore / .editorconfig / .nvmrc / .env.example
  .claude/settings.json        ← Harness: permissions + hooks (the rules the agent can't forget)
  .claude/hooks/*.mjs          ← Hook scripts (Node, cross-platform)
  docs/                        ← Requirements, decisions, retrospectives, constraints, status
  app/                         ← All Vite + React + TypeScript code
```

**Critical precondition:** `CLAUDE.md` must exist at the repo root, not inside `app/`.

## Bootstrap Flow

**Welcome (UA) → Preflight → Discovery + Interview → Scaffold → Docs → Hello World → Harness → Dev Server → Retrospective → Stop**

---

## Step 0: Preflight Checks

Verify required tools before proceeding. The bootstrap requires Node.js ≥22, npm, git, curl,
netcat, and sed. Run the provided checks from the parent directory to confirm all are installed.
If any required tool is missing, give install instructions for the user's OS (macOS Homebrew,
Debian/Ubuntu, Windows). On Windows, probe ports with PowerShell instead of netcat.

## Step 1: Discovery + Interview

**Мова спілкування з користувачем: обрана на старті (див. Welcome).** Це місце замінює сухе інтерв'ю на 4 питання
справжнім етапом **Discovery** — тут народжується розуміння проєкту. Спершу постав
**питання-розвилку**, тоді дій за обраною гілкою.

### Довідка до питань (ОБОВ'ЯЗКОВО показуй перед першим блоком питань)

Люди губляться, коли бачать варіанти + поле для відповіді й не розуміють, що від них хочуть і
чому ці критерії важливі. Тому **перед першим питанням** (і коротко нагадуй біля складних блоків)
покажи таку довідку обраною мовою:

```
📌 Як відповідати на питання (коротко):
• Обирай лише те, що тобі справді потрібно. Не впевнений, що щось треба? — краще НЕ обирай
  (пропусти / відмовся). Зайве легко додати пізніше; прибирати — важче.
• Не розумієш, навіщо це питання або що означають варіанти? Не вгадуй! У вільному полі
  (там, де можна написати свій варіант) напиши: «поясни, навіщо ти це питаєш і що означає
  кожен варіант». Я детально поясню — і аж тоді ти зробиш вибір.
```

**Правила для тебе (агента) під час будь-яких питань — і у вільному тексті, і в `AskUserQuestion`:**
- Якщо користувач у відповіді/вільному полі просить пояснення — **не рухайся далі**: детально
  поясни сенс питання та **кожен варіант** (навіщо питаю, що дасть вибір, які наслідки), тоді
  **повтори те саме питання**.
- Не примушуй обирати те, у чому користувач не впевнений: «не знаю / пропустити» — **валідна**
  відповідь. Став за замовчуванням «поки ні, вирішимо пізніше» (і, якщо доречно, зафіксуй як
  майбутній ADR).
- Питання — прості й по одному. Уникай жаргону без пояснення. Краще менше пунктів, але зрозумілих.

### 1.0 Розвилка (став її першою)

Запитай користувача (обраною мовою), приблизно так:

```
Перш ніж почати — скажи, на якому ти етапі:

🅰️ У мене вже є опис/аналіз ідеї (десь робив раніше) — хочу просто вставити текст.
🅱️ Ще нічого немає — давай розберемось разом, постав мені питання.

(Якщо не впевнений — обирай 🅱️, це нормально.)
```

### 1.A Гілка «вже є аналіз» (швидкий шлях)

- Попроси користувача **вставити свій текст** (опис ідеї / discovery / чернетку ТЗ).
- Зчитай його, **постав 2–4 уточнення** лише на пробіли, критичні для старту (для кого; що
  головне; що точно НЕ робимо зараз).
- Зведи все у **чернетку `docs/requirements/overview.md`** (goal, user, success criteria,
  scope/out-of-scope), покажи користувачу, отримай «ок».
- Далі — звичайний шлях (Крок 2+).

### 1.B Гілка «розберемось разом» (ведена discovery)

Постав питання **по одному, послідовно** (не вивалюй усі одразу), своїми словами, дружньо.
Орієнтовний набір — адаптуй під відповіді:

1. **Проблема/біль.** Що дратує/незручно зараз? Яку задачу хочеш спростити?
2. **Для кого / контекст.** Хто цим користуватиметься і де (ти сам / команда / клієнти; у
   браузері локально / на сервері)?
3. **Що саме робить застосунок.** Опиши простими словами головний сценарій: «я роблю X →
   бачу Y».
4. **Конкретика.** Деталі, без яких ідея «розмита» (напр., для крипто-дашборда: які монети,
   що відстежуємо — ціну/падіння/обсяг, з яких джерел).
5. **Must-have vs nice-to-have.** Що обов'язково в першій версії, а що — «колись потім».
6. **Критерій успіху.** Як зрозуміємо, що працює добре? («за 10 секунд бачу падіння BTC > 5%»).
7. **Жорсткі обмеження / поза межами.** Чого точно НЕ робимо зараз (мінімум 2 пункти).

**Правила ведення:**
- Якщо користувач каже «не знаю» (напр. про backend) — це **нормальна, правильна відповідь**.
  Постав за замовчуванням «поки ні / вирішимо пізніше». Архітектурні рішення приймаємо тоді,
  коли конкретна вимога їх **змусить**, і фіксуємо як ADR — не вгадуємо наперед.
- Не став технічних питань, на які користувач не може відповісти на цьому етапі.
- Коли картина достатня — **зведи відповіді у чернетку `docs/requirements/overview.md`** і
  покажи користувачу на підтвердження («все вірно? щось додати/прибрати?»).

### 1.1 Підсумок інтерв'ю (обидві гілки)

З discovery дістань і **echo назад на підтвердження**:

1. **Project name** (kebab-case folder name)
2. **One-sentence goal** (стисла суть проєкту)
3. **Primary user / context**
4. **Out-of-scope items** (щонайменше 2)

Лише після підтвердження — переходь до Кроку 2. Результат discovery — це **насичений
`overview.md`**, а не заглушка на 4 поля.

## Step 2: Scaffold `app/`, Root Pass-Through, Dotfiles, Commit

Create the repo root and scaffold Vite into an `app/` subfolder:
```bash
mkdir <project-name> && cd <project-name>
npm create vite@latest app -- --template react-ts
cd app && npm install
npm install -D vitest @vitest/ui eslint prettier eslint-config-prettier \
  eslint-plugin-react-hooks @typescript-eslint/parser @typescript-eslint/eslint-plugin
```

**Configure inside `app/`:**

- **`vitest.config.ts`** with `test: { environment: 'node' }`
- **`eslint.config.js`** (flat config) and **`.prettierrc`** with sensible defaults
- **`package.json` scripts:** `test`, `test:run`, `lint`, `format`, `typecheck`
  (`tsc -p tsconfig.app.json --noEmit`), `check` (`test:run` + `lint` + `typecheck`) and
  `verify` (`check` + `build`). `npm run verify` **is the executable Definition of Done**.
- **`tsconfig.app.json`** with strict flags and path alias `"@/*": ["./src/*"]`
- **`vite.config.ts`** mirroring the `@/` alias for runtime + Vitest

Remove Vite's `app/.gitignore` (use root-level only).

**Create root-level files:**

- **`package.json`** with pass-through scripts (`npm run dev`, `build`, `test`, `test:run`,
  `lint`, `typecheck`, `check`, `verify`, etc.)
- **`.gitignore`** (single root level; includes `node_modules/`, `dist/`, `.env`, `.dev-port`, `.preview-port`)
- **`.editorconfig`** (2-space indent, LF, UTF-8)
- **`.nvmrc`** (pinned to Node 22)
- **`.env.example`** (template, never commit `.env`)

**First commit:**
```bash
git init
git add -A
git commit -m "chore: scaffold app/ + root pass-through + dotfiles"
```

> 💡 **Windows note:** keep the project on a local disk (e.g. `C:\Users\<you>\Projects\...`),
> not on a synced cloud drive (Google Drive / OneDrive) — `npm install` fails there.

## Step 3: Agentic Docs Skeleton + README + Commit

Create `CLAUDE.md` at the repo root first (verify with `ls CLAUDE.md`). If missing, the bootstrap
is incomplete.

**`CLAUDE.md` must contain (~200 lines max):**

- One-paragraph project description
- "Repository layout" section explaining root vs `app/`
- "How to work in this repo" section (embedding the Step 5 working agreement verbatim)
- Linked table of contents for all docs files
- "Current state" section (initially: "hello world greeting; no features specced")
- "Definition of Done" section: a feature is done when `npm run verify` is green **and the output
  was shown**; anything not verified by a command is flagged as such
- "Harness" section: what `.claude/settings.json` allows, denies and enforces via hooks, and the
  rule "a correction repeated twice becomes a hook, a lint rule or a permission"
- "Session memory" line: read `docs/status.md` at session start, update it at session end
- "Dev server" section with URL and port reference
- "Common commands" section (all from repo root)
- "Critical files" (point to `app/vite.config.ts`, `app/vitest.config.ts`, `docs/constraints.md`)
- "Self-improvement log" linking all retrospectives
- "Escalation rules" (when to stop and ask)
- "Rules" section embedding three non-negotiable invariants:
  - **TypeScript strict:** Never disable strict mode flags
  - **Pure modules:** Business logic in pure modules, rendering in components
  - **Spec first:** Every new module starts with a failing test

**Create docs structure:**

- **`docs/requirements/overview.md`** — **the rich result of Step 1 Discovery** (goal, user,
  success criteria, scope/out-of-scope). NOT a thin 4-field stub — carry over everything learned.
- **`docs/decisions/001-agent-structure.md`** — ADR for root-vs-`app/` split
- **`docs/constraints.md`** — "what NOT to do" list from Discovery + baseline
- **`docs/retrospectives/.gitkeep`** — seeded; populated after each feature
- **`docs/status.md`** — external memory between sessions: what was done, what is in progress,
  open decisions, next step. Compaction does not carry decisions across sessions; this file does.

**`README.md` for humans:**
- Project name and one-sentence goal
- Quick start: `npm run setup` and `npm run dev`
- Layout overview, commands, and working-agreement link

Verify all paths exist from repo root. **Docs commit:**
```bash
git add -A
git commit -m "docs: agentic engineering skeleton (CLAUDE.md + README.md + docs/)"
```

## Step 4: Hello World Feature (Spec-First Loop)

Demonstrates the full loop: spec → failing test → **red commit** → minimal code → green →
**executable DoD** → fresh-eyes review → feat commit.

1. **Create `docs/requirements/feature-001-hello-world.md`** in this fixed shape:
   - **Story** — one sentence: as *who*, I want *what*, so that *why*.
   - **Scenarios** — acceptance criteria as **Given / When / Then**, one block per scenario
     (e.g. *Given a name "Alex", When greeting is rendered, Then the page shows "Hello, Alex!"*;
     *Given an empty name, When greeting is rendered, Then it shows "Hello, friend!"*).
     Each scenario maps to exactly one test.
   - **Non-goals** — what this feature deliberately does not do.
2. **Create `app/src/greeting.spec.ts`** — one test per scenario for a `greeting(name)` function.
   No mocks.
3. **Run `npm run test:run`** from repo root — show the red output.
4. **Red commit** — the failing tests go in on their own, so a later diff reveals any quiet
   weakening of a test to make it pass:
```bash
git add -A
git commit -m "test(feature-001): failing specs for greeting (red)"
```
5. **Create `app/src/greeting.ts`** — minimal implementation to make tests green, one scenario at
   a time. **Never edit the tests to pass them**; if a test is wrong, say so and fix it explicitly.
6. **Replace `app/src/App.tsx`** with a component using the greeting function. Delete `app/src/App.css`.
7. **Definition of Done gate** — run `npm run verify` (tests + lint + typecheck + build) and
   **show the output of each command**. Red → fix → rerun. Flag anything not covered by a command
   (e.g. "looks right in the browser") as unverified.
8. **Fresh-eyes review** — a subagent with a clean context reviews `git diff` against the
   scenarios and the Rules in `CLAUDE.md`. Ask for **all** findings with a severity label and
   line reference, not a "conservative" review. Fix anything above *low*; note the rest in the retro.
9. **Feat commit:**
```bash
git add -A
git commit -m "feat(feature-001): hello-world greeting (req doc + impl, DoD green)"
```

## Step 4b: Harness — Permissions + Hooks (Rules the Agent Can't Forget)

A request ("remember to run the tests") can be forgotten; a hook can't. People approve ~93% of
permission prompts without reading, so reflexive approval checks nothing. Encode the rules once.

**Create `.claude/settings.json`:**
```json
{
  "permissions": {
    "allow": [
      "Bash(npm run test:run:*)", "Bash(npm run lint:*)", "Bash(npm run typecheck:*)",
      "Bash(npm run check:*)", "Bash(npm run verify:*)", "Bash(npm run build:*)",
      "Bash(git status:*)", "Bash(git diff:*)", "Bash(git log:*)"
    ],
    "deny": [
      "Bash(git push --force:*)", "Bash(rm -rf:*)",
      "Read(./.env)", "Read(./.env.local)", "Edit(./.env)", "Write(./.env)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      { "matcher": "Read|Edit|Write|Bash",
        "hooks": [{ "type": "command", "command": "node .claude/hooks/guard-env.mjs" }] }
    ],
    "PostToolUse": [
      { "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "node .claude/hooks/post-edit-test.mjs" }] }
    ],
    "Stop": [
      { "hooks": [{ "type": "command", "command": "node .claude/hooks/stop-check.mjs", "timeout": 180 }] }
    ]
  }
}
```
Deny overrides allow. The `PreToolUse` deny fires before the permission check, so it holds even
under `--dangerously-skip-permissions`. Hook scripts are Node so they work on Windows too.

**Create `.claude/hooks/guard-env.mjs`** — blocks any read/write of `.env*` except `.env.example`
(secrets never enter context or git; reference them as `import.meta.env.*` / `process.env.*`):
```js
let raw = '';
process.stdin.on('data', d => (raw += d)).on('end', () => {
  const i = JSON.parse(raw || '{}').tool_input ?? {};
  const target = `${i.file_path ?? ''} ${i.command ?? ''}`;
  if (/\.env(?!\.example)/.test(target)) {
    process.stderr.write('Blocked: .env files hold secrets. Edit .env.example and reference variables by name.\n');
    process.exit(2);
  }
});
```

**Create `.claude/hooks/post-edit-test.mjs`** — after an edit under `app/src/`, run the test
suite; failures come straight back to the agent:
```js
import { execSync } from 'node:child_process';
let raw = '';
process.stdin.on('data', d => (raw += d)).on('end', () => {
  const file = JSON.parse(raw || '{}').tool_input?.file_path ?? '';
  if (!/app[\\/]src[\\/]/.test(file)) process.exit(0);
  try { execSync('npm run test:run --silent', { stdio: ['ignore', 'pipe', 'pipe'] }); }
  catch (e) {
    process.stderr.write(`Tests failed after editing ${file}:\n${String(e.stdout || e.stderr).slice(-3000)}`);
    process.exit(2);
  }
});
```

**Create `.claude/hooks/stop-check.mjs`** — the agent may not finish a turn with a red
`npm run check` (tests + lint + typecheck). Guarded by `stop_hook_active` to avoid loops:
```js
import { execSync } from 'node:child_process';
let raw = '';
process.stdin.on('data', d => (raw += d)).on('end', () => {
  if (JSON.parse(raw || '{}').stop_hook_active) process.exit(0);
  try { execSync('npm run check --silent', { stdio: ['ignore', 'pipe', 'pipe'] }); }
  catch (e) {
    process.stderr.write(`Definition of Done not met (npm run check is red). Fix before stopping:\n${String(e.stdout || e.stderr).slice(-3000)}`);
    process.exit(2);
  }
});
```

**Prove the harness works** (show the output): try to read `.env` → blocked; break
`greeting.ts` on purpose, run `npm run check` → red, revert → green. Then commit:
```bash
git add -A
git commit -m "chore(harness): permissions + hooks (env guard, post-edit tests, stop check)"
```

## Step 5: Working Agreement (Embed Verbatim in `CLAUDE.md`)

Eighteen practices defining how to work:

1. **No code without a spec.** Every feature starts as `docs/requirements/feature-*.md` (Story, Given/When/Then scenarios, Non-goals) and a failing `app/src/**/*.spec.ts(x)`, one test per scenario.
2. **No architecture without an ADR.** New choices require `docs/decisions/NNN-*.md`.
3. **Read constraints first.** Surface conflicts in `docs/constraints.md`, never silently comply.
4. **The loop:** spec → failing test → `test:` commit (red) → minimal code → green → `npm run verify` → fresh-eyes review → `feat:` commit (one concern per commit).
5. **Logic in pure modules, rendering in components.** Extract non-trivial computation; spec the logic.
6. **When in doubt, ask.** Ask the user rather than guessing.
7. **Keep "Current state" updated.** Refresh the section in `CLAUDE.md` after every change.
8. **Dev server port from `.dev-port`.** Defaults to 5173; probed for free port at bootstrap. Always read current port rather than hardcoding. `strictPort: true` prevents silent drifts.
9. **Retrospective after every feature.** Write `docs/retrospectives/NNN-<slug>.md` capturing what worked, friction, decisions, and workflow changes. Update `CLAUDE.md` constraints if needed. Commit as `chore(retro): NNN-<slug>`.
10. **Layout discipline.** Governance at root (never inside `app/`); app code inside `app/` (never at root).
11. **Conventional Commits.** Format: `<type>(<scope>): <subject>`. Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `build`, `ci`, `style`.
12. **`CLAUDE.md` ≤ ~200 lines.** Router, not encyclopedia. Move detail to linked docs if exceeding limit.
13. **Executable Definition of Done.** Done = `npm run verify` green (tests, lint, typecheck, build) **with the output shown**. What no command checks is reported as unverified, never as done.
14. **Red before green, and never edit a test to pass it.** Failing tests are committed first; if a test is wrong, say so and change it in its own commit.
15. **Evidence, not claims.** "Done" comes with the exact command and its output. Reviews list **all** findings with severity, no pre-filtering.
16. **Fresh eyes before `feat:` commit.** A clean-context subagent (or a different model) reviews the diff against the scenarios and Rules.
17. **Rules over reminders.** A correction repeated twice becomes a hook, a permission rule or a lint rule in the harness, not a line in a prompt. Secrets live in `.env` (gitignored), never in prompts or context.
18. **Session memory.** Read `docs/status.md` at session start, update it at session end (done / in progress / open decisions / next step).

## Step 6: Probe Ports, Start Dev Server, Verify, Open Browser

1. **Probe for free ports** — test `:5173` and `:4173`; if taken, pick the next free port. Save ports to `.dev-port` and `.preview-port`. On Windows, use PowerShell `Get-NetTCPConnection`.
2. **Create `.claude/launch.json`** with probed ports so Cowork preview attaches correctly.
3. **Create `app/vite.config.ts`** with probed ports, `strictPort: true`, the `@/` alias, and `host: '127.0.0.1'` (on Windows Vite otherwise binds IPv6 `::1` and `127.0.0.1` refuses connections).
4. **Start dev server** — background process. On Windows, launch detached via PowerShell `Start-Process` (not `nohup &`, which orphans a half-dead server); check liveness via the port listener, not a wrapper PID.
5. **Curl gate** — confirm HTTP 200 from dev server.
6. **Confirm React mount point** — grep for `<div id="root">` in served HTML.
7. **Open browser** to `http://127.0.0.1:<DEV_PORT>/`. If bash can't reach the host browser, print the URL.

## Step 7: Retrospective on Bootstrap

Hello world is Feature 001; retrospective applies. Write `docs/retrospectives/001-hello-world.md`:

```markdown
# Retrospective 001 — Hello World Bootstrap

## What we did
<one paragraph>

## What worked
- <bullets>

## What didn't / friction points
- <bullets>

## Decisions to carry forward
- <link to ADRs if added>

## Changes made to CLAUDE.md / constraints / working agreement
- <bullets or "none">

## Corrections to encode in the harness (hooks / permissions / lint)
- <bullets or "none">

## Open questions for next session
- <bullets or "none">
```

If the retro proposes workflow changes, **edit `CLAUDE.md` and/or `docs/constraints.md` in the
same session**, add an ADR if architectural, and update the "Self-improvement log" in `CLAUDE.md`.

**Retro commit:**
```bash
git add -A
git commit -m "chore(retro): 001-hello-world"
```

## Step 8: Hand Off

End of bootstrap. Do NOT ask for the next feature; do NOT prompt for next steps.

**Verification checks (from repo root):**

- `test -f CLAUDE.md` — at root
- `test ! -f app/CLAUDE.md` — not inside `app/`
- `grep -q '"strict": true' app/tsconfig.app.json` — strict mode confirmed
- `grep -q "'@': path.resolve" app/vite.config.ts` — alias configured
- All docs files exist (overview, feature-001, 001-agent-structure, constraints, status, 001-hello-world retro)
- `grep -q "Given" docs/requirements/feature-001-hello-world.md` — scenarios in Given/When/Then
- `test -f .claude/settings.json` and the three hook scripts in `.claude/hooks/` exist
- `npm run verify` — green (tests, lint, typecheck, build), output shown
- `git log --oneline` — at least 6 commits (scaffold, docs, red, feat, harness, retro)
- Dev server returns HTTP 200 and its PID/listener is alive
- `wc -l CLAUDE.md` — ≤ ~200 lines

**Hand-off message (обраною мовою):** URL живого hello-world, підтвердження 200 + живий сервер,
дерево файлів, підсумок розкладки, кількість комітів, де лежать порти, що саме перевіряє
`npm run verify` і що блокують хуки, локація першої ретроспективи та `docs/status.md`. Заверши дружнім рядком: «Каркас готовий — коли захочеш, почнемо першу справжню
фічу за тим самим циклом».

---

## Deferred Features (Add Later Via Working Agreement)

Not included to keep bootstrap lean: Husky + lint-staged + commitlint; GitHub Actions CI
(incl. headless `claude -p` PR review); `.claude/commands/` and skills (`/feature`, `/retro`,
`/dev`); diff-coverage gate and mutation testing (Stryker); Playwright MCP for e2e; git worktrees
for risky spikes; parallel subagents / orchestration (PAPE T5–T6); CODEOWNERS / PR template /
LICENSE / SECURITY.md; `CLAUDE.local.md`; npm workspaces.

Once the project is running, `/pape:harness-audit` from the PAPE plugin
(`/plugin marketplace add krivitsky/professional-agentic-product-engineering`,
`/plugin install pape@pape`) rates the harness across all six tiers and names the next one to work on.

---

This prompt ensures every project bootstrap results in a governance-first, spec-driven,
self-improving repository — and now starts by **welcoming the user in plain language and running
a real Discovery** before any code, and ends with a **harness that verifies and enforces** instead
of relying on the agent's memory.
