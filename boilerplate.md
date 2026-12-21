# Project Bootstrap Prompt — Agentic Engineering (default stack: Vite + React + TypeScript)

This is a comprehensive guide for setting up a new project following agentic engineering
practices, emphasizing spec-first development, explicit constraints, and a physically separated
governance layer.

> **Personal edition** — adapted from the original boilerplate with these additions:
> a **Ukrainian welcome/orientation step** (greet the user, explain what this is, list the
> steps, get a "go"), a real **Discovery stage** folded into the interview, a
> **verification harness** (executable Definition of Done, permissions and hooks in
> `.claude/settings.json`) borrowed from the PAPE guide (Professional Agentic Product
> Engineering, agenticengineering.guide, tiers T3 Verify and T4 Enforce), a **plugin toolkit**
> (Superpowers for the feature loop, PAPE for harness audit and coaching, Playwright for browser
> checks, and more — see Step 0.2), and a **stack chosen in Discovery** (Vite + React + TypeScript
> is the default, not a lock-in — see Step 1.2). Everything else follows the original 8-step flow.
>
> **Plugins are helpers, not requirements.** Every step works without them; where a plugin is
> missing, use the fallback written next to it.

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
• 🔌 Додаткові помічники для Claude (лише за твоєю згодою): я сам перевірятиму застосунок у
  браузері, писатиму код за свіжою документацією й працюватиму за перевіреним процесом.
• 🤖 Я (Claude) веду тебе за руку — тобі не треба знати все наперед.

**Які кроки нас чекають:**
0. ⚙️ **Підготовка** — перевірю, чи все потрібне встановлено, і запропоную помічників.
1. 🔎 **Discovery** — разом розберемось, що саме ти хочеш зробити (це найважливіше), і я підберу
   технології під твою задачу, пояснивши вибір простими словами.
2. 🏗️ **Каркас** — зберу проєкт (найчастіше це Vite + React + TypeScript).
3. 📚 **Документація** — зафіксуємо ідею, рішення й правила.
4. ✅ **Перша робоча фіча** — пройдемо повний цикл «задумали → тест → код → працює».
5. 🚀 **Запуск** — підніму застосунок, ти побачиш його в браузері.
6. 📝 **Підсумок** — запишемо, що зробили й що далі.

Готовий? Напиши **«поїхали»** — коротка підготовка, і одразу до Discovery. 🚀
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
  docs/                        ← Requirements, plans, decisions, retrospectives, constraints, status
  app/                         ← All application code (default: Vite + React + TypeScript)
  harness-audits/              ← PAPE audit reports (appears after the first /pape:harness-audit)
```

**Critical precondition:** `CLAUDE.md` must exist at the repo root, not inside `app/`.

## Bootstrap Flow

**Welcome (UA) → Preflight (tools + plugins) → Discovery + Interview (+ stack ADR) → Scaffold → Docs → Hello World → Harness → Working agreement → Dev Server + browser check → Retrospective → Hand-off → Stop** (the PAPE harness audit runs in the first session opened in the new project)

---

## Step 0: Preflight Checks

### 0.1 Tools

Verify required tools before proceeding. The bootstrap requires Node.js ≥22, npm, git, curl,
netcat, and sed. Run the provided checks from the parent directory to confirm all are installed.
If any required tool is missing, give install instructions for the user's OS (macOS Homebrew,
Debian/Ubuntu, Windows). On Windows, probe ports with PowerShell instead of netcat.

### 0.2 Claude Code plugins (recommended, with the user's consent)

Check what is installed: `claude plugin list`. Then show the user (in the chosen language, in
plain words) which recommended plugins are missing and what each one gives them. Installing
plugins changes the user's Claude Code setup, so **ask first** and install only what they agree
to. "Not now" is a valid answer — the bootstrap works without any of them.

| Plugin | Install id | What it gives (plain words) | Needs |
|---|---|---|---|
| **Superpowers** | `superpowers@claude-plugins-official` | Disciplined feature loop: brainstorm → plan → red/green TDD → review → proof before "done"; systematic debugging | — |
| **PAPE** | `pape@pape` (third-party marketplace — say so when asking) | `/pape:harness-audit` rates the project's setup; an ambient coach nudges at anti-patterns | `jq` on PATH (for the coach) |
| **Playwright** | `playwright@claude-plugins-official` | Claude opens the app in a real browser and checks it | Node (`npx`); Google Chrome (or `npx playwright install chrome`) |
| **Context7** | `context7@claude-plugins-official` | Up-to-date library docs, so code isn't written against stale APIs | may ask to authorize via `/mcp` |
| **TypeScript LSP** | `typescript-lsp@claude-plugins-official` | Go-to-definition, references, type errors for TS/JS code (useful only for TS/JS stacks) | `typescript-language-server` |
| **Hookify** | `hookify@claude-plugins-official` | Turns a repeated correction into a hook (working agreement #17) | Python 3 runnable as **`python3`** |

**Check dependencies before installing.** Hookify's hooks run `python3` on every prompt and tool
call; if `python3 --version` fails (on Windows `python3` is often only a Microsoft Store stub),
every action shows a hook error — skip Hookify on that machine until `python3` works. Same for
PAPE's coach: until `jq` is on PATH its hook can error on every prompt.

Install (user scope, from the user's terminal or via Bash after consent). If the `claude` command
isn't on PATH (e.g. Desktop app only), ask the user to install from the app's plugin UI or by
typing `/plugin install <id>` in the chat. If `claude-plugins-official` isn't configured yet, add
it first: `claude plugin marketplace add anthropics/claude-plugins-official`.
```bash
claude plugin marketplace update claude-plugins-official
claude plugin install superpowers@claude-plugins-official
claude plugin install playwright@claude-plugins-official
claude plugin install context7@claude-plugins-official
claude plugin install typescript-lsp@claude-plugins-official
claude plugin install hookify@claude-plugins-official
claude plugin marketplace add krivitsky/professional-agentic-product-engineering
claude plugin install pape@pape
```
Dependencies:
- `npm install -g typescript-language-server typescript` (all OSes)
- `jq`: Windows `winget install jqlang.jq` · macOS `brew install jq` · Debian/Ubuntu `sudo apt install jq`

Notes to tell the user:
- New plugins usually load from the next message (or after `/reload-plugins`). A tool installed
  just now (e.g. `jq`) may need an app restart to be on PATH — this does not block the bootstrap.
- PAPE and Hookify hooks read every prompt locally; disable any plugin with
  `claude plugin disable <id>`.
- **One process plugin per project.** If another workflow plugin is enabled (e.g. `feature-dev`,
  Compound Engineering, BMAD), ask whether to switch it off for this project only. After Step 2,
  inside the new project: `claude plugin disable <id> --scope local` (writes the personal,
  gitignored `.claude/settings.local.json`, so it doesn't clash with the shared
  `.claude/settings.json` from Step 4b). Two processes competing for the same request make the
  agent inconsistent.
- Plugins unrelated to building software (business, marketing, finance skill packs) only add
  noise to the context; the same `--scope local` disable keeps them out of this project.

**Bootstrap vs plugins.** During the bootstrap, *this file is the process*: Step 1 Discovery is
the brainstorming for the project, Step 4 is the first TDD loop. Don't run
`superpowers:brainstorming` (or any other workflow skill) on top of Discovery. After hand-off,
Superpowers runs the feature loop per working agreement #19.

**Where the session runs.** The bootstrap session runs in the folder that holds this kit; the
new project is the nested `<project-name>/`. That project's `.claude/settings.json` (hooks,
permissions, plugin settings) only loads when Claude Code is opened *in* `<project-name>/` — so
in this session, prove hooks by piping JSON into the scripts (Step 4b), point reviewers at
`<project-name>` explicitly, and leave the PAPE audit for the first session opened there (Step 8).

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
- Далі — підсумок 1.1 і вибір стеку 1.2, потім Крок 2.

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
5. **Stack** — запропонований за правилами 1.2, з поясненням простими словами

Лише після підтвердження — переходь до Кроку 2. Результат discovery — це **насичений
`overview.md`**, а не заглушка на 4 поля.

### 1.2 Вибір стеку (рішення агента, підтвердження користувача)

Ціль — якісний застосунок, а не конкретна технологія чи сервіс. **Не питай користувача
технічних питань**, на які він не може відповісти («React чи Vue?»). Виведи стек із відповідей
Discovery сам, поясни вибір простими словами (1–3 речення: чому саме так і що це дає) і отримай
«ок».

- **За замовчуванням — Vite + React + TypeScript** (веб-застосунок у браузері). Кроки 2, 4b і 6
  нижче написані саме для нього.
- **Інший стек — лише коли вимога з Discovery цього вимагає.** Приклади (не вичерпний список):
  потрібна індексація пошуковиками / рендер на сервері → фреймворк із SSR; мобільний застосунок →
  React Native (Expo); десктоп → Tauri/Electron; переважно API чи обробка даних → серверний
  фреймворк; аналітика/ML → Python. Перед вибором перевір актуальний стан технології (Context7
  або вебпошук), а не лише пам'ять.
- **Хостинг, база даних, авторизація та інші сервіси на старті не обираємо.** Рішення ухвалюємо
  тоді, коли конкретна вимога його змусить, і фіксуємо ADR. Без причини не прив'язуємось до
  вендора.
- **Інваріанти для будь-якого стеку:** governance у корені, код застосунку в `app/`, кореневі
  pass-through скрипти, `npm run verify` (або еквівалент) = тести + lint + перевірка типів +
  збірка, суворий режим типізації, spec-first, харнес із Кроку 4b. Для нестандартного стеку
  рівноцінно адаптуй **усі** стек-специфічні шляхи й команди в Кроках 2–8 (зокрема файли тестів
  і `App.tsx` у Кроці 4, пункти #1 і #8 робочої угоди, перевірки в Кроці 8) і запиши відхилення
  в ADR.
- Запиши рішення в **`docs/decisions/002-stack.md`** (Context / Decision / Alternatives /
  Consequences) у Кроці 3.

## Step 2: Scaffold `app/`, Root Pass-Through, Dotfiles, Commit

> Commands and paths in Steps 2–8 are for the **default stack** (Vite + React + TypeScript). If
> Step 1.2 chose another stack, use its equivalent scaffold, test runner, linter and type checker,
> keep the same script names (`test:run`, `lint`, `typecheck`, `check`, `verify`) and the same
> layout, and adapt every stack-specific path and check that follows (see Step 1.2).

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
- **`.gitignore`** (single root level; includes `node_modules/`, `dist/`, `.env`, `.dev-port`, `.preview-port`, `.claude/settings.local.json`)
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
- "Plugins" section (only if Step 0.2 installed any): which plugins this project expects and
  the routing from working agreement #19–20
- Sections that restate a working-agreement item (Definition of Done, Harness, Session memory,
  Plugins) cite it by number (e.g. "see #13") instead of repeating it — keeps the file short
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
- **`docs/decisions/002-stack.md`** — ADR for the stack chosen in Step 1.2 (why it fits this
  project, alternatives considered, what would make us revisit it)
- **`docs/plans/.gitkeep`** — implementation plans for features (see working agreement #19)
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

If Superpowers is installed, use its skills inside this step: `superpowers:test-driven-development`
for items 2–5, `superpowers:verification-before-completion` for item 7,
`superpowers:requesting-code-review` for item 8. The spec format, file paths and commit rhythm
below still win over the skills' defaults: all scenarios go into **one** red commit (item 4),
not one test at a time; `App.tsx` gets no unit test (Vitest runs in `node`) and is verified by
the browser check in Step 6.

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
   (e.g. "looks right in the browser") as unverified — for feature-001 the browser part of the
   DoD happens in Step 6, once the dev server exists.
8. **Fresh-eyes review** — a reviewer with a clean context checks the diff since the red commit
   (`git -C <project-name> diff <red-sha>`) against the scenarios and the Rules in `CLAUDE.md`.
   Use `superpowers:requesting-code-review` if installed, or Claude Code's built-in `/code-review`
   with `<project-name>` as the target plus `--include-nits --max-findings all` (so nothing is
   pre-filtered); otherwise dispatch a clean-context subagent yourself. Always hand the reviewer
   the project path — this session runs in the parent folder. Ask for **all** findings with a
   severity label and line reference, not a "conservative" review. Fix anything above *low*; note
   the rest in the retro.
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

**If Step 0.2 installed plugins**, declare them in the same file so anyone who opens the project
is offered the same toolkit (list only the plugins actually installed; add a marketplace to
`extraKnownMarketplaces` only if it isn't `claude-plugins-official`):
```json
{
  "enabledPlugins": {
    "superpowers@claude-plugins-official": true,
    "playwright@claude-plugins-official": true,
    "context7@claude-plugins-official": true,
    "typescript-lsp@claude-plugins-official": true,
    "hookify@claude-plugins-official": true,
    "pape@pape": true
  },
  "extraKnownMarketplaces": {
    "pape": { "source": { "source": "github", "repo": "krivitsky/professional-agentic-product-engineering" } }
  }
}
```
(Merge these keys into the `permissions` + `hooks` object above — one `settings.json`.)

**Create `.claude/hooks/guard-env.mjs`** — blocks any read/write of `.env*` except `.env.example`
(secrets never enter context or git; reference them as `import.meta.env.*` / `process.env.*`):
```js
let raw = '';
process.stdin.on('data', d => (raw += d)).on('end', () => {
  const i = JSON.parse(raw || '{}').tool_input ?? {};
  const target = `${i.file_path ?? ''} ${i.command ?? ''}`;
  // Matches a .env file name (.env, .env.local, path/.env.production) but not .env.example,
  // process.env.X or import.meta.env.X.
  if (/(^|[\s\\/"'=])\.env(?!\.example(?![\w.-]))(?:\.[\w-]+)*(?![\w.-])/.test(target)) {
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

**Prove the harness works** (show the output). The project's hooks don't load in this session
(it runs in the parent folder — see Step 0.2), so test the scripts directly from `<project-name>/`:
```bash
echo '{"tool_input":{"file_path":".env"}}' | node .claude/hooks/guard-env.mjs; echo "exit=$?"                    # expect 2 (blocked)
echo '{"tool_input":{"command":"echo process.env.PORT"}}' | node .claude/hooks/guard-env.mjs; echo "exit=$?"      # expect 0
echo '{"tool_input":{"file_path":".env.example"}}' | node .claude/hooks/guard-env.mjs; echo "exit=$?"            # expect 0
```
Then break `greeting.ts` on purpose, run `npm run check` → red, revert → green. Then commit:
```bash
git add -A
git commit -m "chore(harness): permissions + hooks (env guard, post-edit tests, stop check)"
```

## Step 5: Working Agreement (Embed Verbatim in `CLAUDE.md`)

Twenty practices defining how to work:

1. **No code without a spec.** Every feature starts as `docs/requirements/feature-*.md` (Story, Given/When/Then scenarios, Non-goals) and a failing `app/src/**/*.spec.ts(x)`, one test per scenario.
2. **No architecture without an ADR.** New choices require `docs/decisions/NNN-*.md`.
3. **Read constraints first.** Surface conflicts in `docs/constraints.md`, never silently comply.
4. **The loop:** spec → failing test → `test:` commit (red) → minimal code → green → `npm run verify` → fresh-eyes review → `feat:` commit (one concern per commit). With Superpowers (if installed): `brainstorming` → `writing-plans` → `test-driven-development` → `verification-before-completion` → `requesting-code-review` (see #19).
5. **Logic in pure modules, rendering in components.** Extract non-trivial computation; spec the logic.
6. **When in doubt, ask.** Ask the user rather than guessing.
7. **Keep "Current state" updated.** Refresh the section in `CLAUDE.md` after every change.
8. **Dev server port from `.dev-port`.** Defaults to 5173; probed for free port at bootstrap. Always read current port rather than hardcoding. `strictPort: true` prevents silent drifts.
9. **Retrospective after every feature.** Write `docs/retrospectives/NNN-<slug>.md` capturing what worked, friction, decisions, and workflow changes. Update `CLAUDE.md` constraints if needed. Commit as `chore(retro): NNN-<slug>`.
10. **Layout discipline.** Governance at root (never inside `app/`); app code inside `app/` (never at root).
11. **Conventional Commits.** Format: `<type>(<scope>): <subject>`. Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `build`, `ci`, `style`.
12. **`CLAUDE.md` ≤ ~200 lines.** Router, not encyclopedia. Move detail to linked docs if exceeding limit.
13. **Executable Definition of Done.** Done = `npm run verify` green (tests, lint, typecheck, build) **with the output shown**. For UI changes, also check the page in a real browser via Playwright if installed (snapshot/screenshot, no console errors). What no command or browser check covers is reported as unverified, never as done.
14. **Red before green, and never edit a test to pass it.** Failing tests are committed first; if a test is wrong, say so and change it in its own commit.
15. **Evidence, not claims.** "Done" comes with the exact command and its output. Reviews list **all** findings with severity, no pre-filtering.
16. **Fresh eyes before `feat:` commit.** A clean-context reviewer (`superpowers:requesting-code-review` if installed, built-in `/code-review --include-nits --max-findings all`, a subagent, or a different model) reviews the diff against the scenarios and Rules.
17. **Rules over reminders.** A correction repeated twice becomes a hook, a permission rule or a lint rule in the harness, not a line in a prompt (`/hookify` turns it into a hook, if installed). Secrets live in `.env` (gitignored), never in prompts or context.
18. **Session memory.** Read `docs/status.md` at session start, update it at session end (done / in progress / open decisions / next step).
19. **Plugins serve this process, not replace it** (if installed). One process plugin per project (Superpowers by default); `CLAUDE.md` and `docs/` win over any skill's defaults. Specs → `docs/requirements/feature-NNN-<slug>.md` in the fixed shape (Story / Given-When-Then / Non-goals), plans → `docs/plans/feature-NNN-<slug>.md`, never `docs/superpowers/`. Execute plans in this session (Superpowers "Native") unless the user asks for subagents; work on the current branch, no worktrees until an ADR adopts them; every task keeps its red `test:` commit before the green one.
20. **Current docs, not memory.** Before using a library or framework API, check its current docs (Context7 if installed, or the official site). Rerun `/pape:harness-audit` whenever the harness changes, and act on its findings via ADRs and the harness, not reminders.

## Step 6: Probe Ports, Start Dev Server, Verify, Open Browser

1. **Probe for free ports** — test `:5173` and `:4173`; if taken, pick the next free port. Save ports to `.dev-port` and `.preview-port`. On Windows, use PowerShell `Get-NetTCPConnection`.
2. **Create `.claude/launch.json`** with probed ports so Cowork preview attaches correctly.
3. **Create `app/vite.config.ts`** with probed ports, `strictPort: true`, the `@/` alias, and `host: '127.0.0.1'` (on Windows Vite otherwise binds IPv6 `::1` and `127.0.0.1` refuses connections).
4. **Start dev server** — background process. On Windows, launch detached via PowerShell `Start-Process` (not `nohup &`, which orphans a half-dead server); check liveness via the port listener, not a wrapper PID.
5. **Curl gate** — confirm HTTP 200 from dev server.
6. **Confirm React mount point** — grep for `<div id="root">` in served HTML.
7. **Browser check** — first confirm the Playwright tools are actually available in this session.
   Then open `http://127.0.0.1:<DEV_PORT>/`, take a snapshot and a screenshot, confirm the
   greeting that `App.tsx` renders is on the page (e.g. "Hello, friend!" when no name is passed,
   per the feature-001 scenarios) and the console has no errors; show the result. Without
   Playwright, report the rendered page as **unverified** (curl only proves the HTML shell, not
   what React renders).
8. **Open browser** to `http://127.0.0.1:<DEV_PORT>/` for the user. If bash can't reach the host browser, print the URL.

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

**Harness audit (if PAPE is installed) — first thing in the project's own session.** The audit
reads the repo Claude Code is opened in, and this session runs in the parent folder, so don't run
it here. Instead, add to `docs/status.md` → "Next step": *open Claude Code in `<project-name>/`
and run `/pape:harness-audit --quick`* (that session is also the first one where the project's
hooks and plugin settings load). The audit only reads, writes its report to `harness-audits/`,
and asks a couple of setup questions (depth, output format) — tell the user they can accept the
defaults. Its findings become candidate next steps, not fixes made on the spot.

**Verification checks (from repo root):**

- `test -f CLAUDE.md` — at root
- `test ! -f app/CLAUDE.md` — not inside `app/`
- `grep -q '"strict": true' app/tsconfig.app.json` — strict mode confirmed
- `grep -q "'@': path.resolve" app/vite.config.ts` — alias configured
- All docs files exist (overview, feature-001, 001-agent-structure, 002-stack, constraints, status, 001-hello-world retro)
- Browser check from Step 6 passed (or is reported as unverified)
- `grep -q "Given" docs/requirements/feature-001-hello-world.md` — scenarios in Given/When/Then
- `test -f .claude/settings.json` and the three hook scripts in `.claude/hooks/` exist
- `npm run verify` — green (tests, lint, typecheck, build), output shown
- `git log --oneline` — at least 6 commits (scaffold, docs, red, feat, harness, retro)
- Dev server returns HTTP 200 and its PID/listener is alive
- `wc -l CLAUDE.md` — ≤ ~200 lines

**Hand-off message (обраною мовою):** URL живого hello-world, підтвердження 200 + живий сервер,
результат перевірки в браузері, дерево файлів, підсумок розкладки, обраний стек і чому (ADR 002),
кількість комітів, де лежать порти, що саме перевіряє `npm run verify` і що блокують хуки, які
плагіни встановлені й що вони роблять, локація першої ретроспективи та `docs/status.md`. Поясни
простими словами, що далі працюємо **в новій сесії, відкритій у папці `<project-name>`** (саме там
вмикаються хуки проєкту), і якщо встановлено PAPE — що першою командою там варто запустити
`/pape:harness-audit --quick` (перевірка, чи все налаштовано правильно). Заверши дружнім рядком:
«Каркас готовий — коли захочеш, просто опиши наступну фічу своїми словами, і ми пройдемо той
самий цикл».

---

## Deferred Features (Add Later Via Working Agreement)

Not included to keep bootstrap lean: Husky + lint-staged + commitlint; GitHub Actions CI
(incl. headless `claude -p` PR review); `.claude/commands/` and skills (`/feature`, `/retro`,
`/dev`); diff-coverage gate and mutation testing (Stryker); an e2e suite (`@playwright/test`)
inside `npm run verify` — the bootstrap only does an agent-run browser check; git worktrees for
risky spikes (`superpowers:using-git-worktrees`); parallel subagents / orchestration (PAPE T5–T6,
`superpowers:subagent-driven-development`); CODEOWNERS / PR template / LICENSE / SECURITY.md;
`CLAUDE.local.md`; npm workspaces.

`/pape:harness-audit` (installed in Step 0.2, first run right after hand-off) rates the harness
across PAPE's tiers and names the next one to work on — rerun it whenever the harness changes.

**When the project grows** — alternatives to weigh (via ADR), not to stack on top of Superpowers:
[OpenSpec](https://github.com/Fission-AI/OpenSpec) (living specs that evolve with an existing
codebase; pairs with Superpowers if OpenSpec owns the *what* and Superpowers the *how*),
[GitHub Spec Kit](https://github.com/github/spec-kit) (constitution → specify → plan → tasks, for
teams), [Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin)
(plan → work → review → compound, for large projects). BMAD is usually too heavy for a solo
builder.

---

This prompt ensures every project bootstrap results in a governance-first, spec-driven,
self-improving repository — and now starts by **welcoming the user in plain language and running
a real Discovery** (which also picks the stack) before any code, and ends with a **harness that
verifies and enforces** instead of relying on the agent's memory, backed by a **plugin toolkit**
that runs the feature loop, checks the app in a real browser and audits the setup.
