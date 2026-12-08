# CLAUDE.md - Chef's Kitchen Multi-Course Study PWA

This file provides context and rules for Claude Code when working on the Chef's Kitchen study app project.

> **Always read these files at session start:**
> - [README.md](./README.md) — Project overview, features, deployment
> - [ARCHITECTURE.md](./ARCHITECTURE.md) — Technical deep dive (data flow, components, theming)
> - [CHANGELOG.md](./CHANGELOG.md) — Version history
> - [plan.md](./plan.md) — Current development roadmap and status
> - [RECIPES-PLAN.md](./RECIPES-PLAN.md) — Design & phased roadmap for the planned Recipes feature (per-user recipe library, photo/URL import, scores, sharing, meal planning)

---

## Business Context

### What is Chef's Kitchen?

**Chef's Kitchen** is a Progressive Web App (PWA) study tool for culinary courses at **Trident Technical College (TTC)**. It supports multiple courses with gamified quiz-based learning, flashcards, cloud sync, and professor tools.

### Supported Courses

| Course | Content | Questions |
|--------|---------|-----------|
| **CUL-104: ServSafe** | Food Safety Manager Certification — 15 chapters, 7 categories | 342 quiz questions |
| **CUL-105: Kitchen Fundamentals** | Culinary techniques, ingredients, history — 18 topics, 6 categories | 340 quiz + 223 flashcards (563 total) |
| **CUL-103: Nutrition** | *Principles of Restaurant Management — Nutrition* 3rd ed. — chapter-based like CUL-104 (book ch. 1–5, 7; the course skips ch. 6), Quiz 1–6 + Final Test groups, own achievements; IDs 5001+ (~100 per chapter). Fall 2026, finished — chapter 1 is the only chapter in the app (final; no more are coming) | 35 quiz (ch. 1) |
| **CUL-112: Classical Foundations** | Stocks, sauces, soups, cooking principles, poultry, pork, fish & shellfish, beef, vocabulary — 9 topics, hybrid topic+quiz (Summer 1 2026, in progress) | 157 quiz + 23 flashcards (180 total) |

### The Users

| Role | App Usage |
|------|-----------|
| **Students** | Primary users - study questions, flashcards, take quizzes, track progress, compete on leaderboards |
| **Professor** | Admin interface - manage questions, view student progress, run live tests |

### Theme

**Two selectable casts**, driven by the `THEMES` registry in `index.html` (characters are DATA, not code — a new cast member is a registry row):

- **`snarky` (default)** — the Snarky AI News: Test Kitchen crew from Leland's YouTube channel. Wrongston on wrong answers, Sasha on correct, Diane on hints, Holly/Gaspard/Chad on their surfaces. Art and lines ROTATE (variety is the prime directive — the usage pattern is re-running the whole bank). Sound ON by default, auto-muted during live tests. Assets in `assets/snarky/` (6MB cap; stills precached, loops/audio runtime-cached only).
- **`classic`** — the original Ratatouille-inspired rat chef, unchanged, one tap away under **Cast:** in the account menu. Preference persists in `chefKitchenSkin`.

Snark lives in the chrome only — question text, options and explanations are never themed.

---

## Student Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│  1. SIGN IN                                                      │
│     Open app → Create account (gamer name + first name)          │
│     or sign in as returning user                                 │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  2. SELECT COURSE                                                │
│     CUL-104: ServSafe  |  CUL-105: Kitchen Fundamentals          │
│     Course selector at top of home screen                        │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  3. CHOOSE STUDY MODE                                            │
│     CUL-104: Exam Focus | Chapter | Quiz Group | Category | All  │
│     CUL-105: Midterm Focus | Topic | Flashcards | Category | All │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  4. STUDY                                                        │
│     Quiz: Read question → Select answer → View explanation       │
│     Flashcards: View term → Tap to flip → See definition         │
│     Progress synced to cloud every 2 seconds                     │
└─────────────────────────────────────────────────────────────────┘
```

---

## Technical Overview

- **Current Version:** see `version.js` (the live/deployed number; this line was stale for two months when it hardcoded one)
- **Framework:** React 18 via CDN (no build step, no JSX)
- **Styling:** Tailwind CSS via CDN + CSS variables for theming
- **Backend:** Convex Cloud (production: `cautious-monitor-526.convex.cloud`)
- **Deployment:** GitHub Pages (static hosting)
- **Database:** 8 Convex tables (questions, categories, metadata, users, userProgress, progressArchives, liveTests, testResults)
- **User Base:** College classroom (~30 students)
- **Total Questions:** 1120 (342 CUL-104 + 563 CUL-105 + 180 CUL-112 + 35 CUL-103)
- **Question ID ranges:** CUL-104 1–342 · CUL-105 1001–2223 · CUL-112 3001–4023 · CUL-103 5001+. Check the banks before choosing a block — a schema comment listing only two ranges sent the first CUL-103 draft straight into CUL-105's flashcards.

---

## Project Structure

```
ServSafePWA/
├── index.html                  # Student study app (main PWA, ~4800+ lines)
├── admin.html                  # Professor dashboard (~2260 lines)
├── questions.js                # CUL-104 question bank (342 questions, var questionsDB)
├── questions-original.js       # CUL-104 backup (var originalQuestionsDB)
├── questions-cul105.js         # CUL-105 question bank (563 items, var questionsCUL105)
├── questions-cul105-original.js # CUL-105 backup (var originalQuestionsCUL105)
├── version.js                  # Shared APP_VERSION constant
├── manifest.json               # PWA manifest
├── assets/                     # Images (chef-*.jpg themed illustrations, headshot_20260210.png)
├── convex/
│   ├── schema.ts               # Database schema (8 tables)
│   ├── users.ts                # User queries/mutations
│   ├── tests.ts                # Live test functions
│   ├── questions.ts            # Question CRUD (course-scoped)
│   └── seed.ts                 # Initial seed script (historical)
├── CLAUDE.md                   # This file - project guide for Claude Code
├── plan.md                     # Development roadmap and status
├── README.md                   # Project overview, features, deployment
├── CHANGELOG.md                # Detailed version history
├── ARCHITECTURE.md             # Technical deep dive
├── PLAN-user-system.md         # Original user system plan (archived, completed)
└── CONVEX_SETUP.md             # Initial Convex deployment guide
```

---

## Multi-Course Architecture

### Course Configuration

Defined in `index.html` as the `COURSES` object:

| Field | CUL-104 | CUL-105 |
|-------|---------|---------|
| `orgType` | `'chapters'` (numbered 1-15) | `'topics'` (named) |
| `hasExamFocus` | Yes | Yes (labeled "Midterm Focus") |
| `hasQuizGroups` | Yes (Quiz 1-4, Final) | No |
| `hasFlashcards` | No | Yes (topic-based decks) |
| Questions file | `questionsDB` | `questionsCUL105` |

### Per-Course Data Separation

- **Progress:** Nested format `{ "CUL-104": {...}, "CUL-105": {...} }` — each course has independent stats
- **Badges:** Per-course `{ "CUL-104": { earned: [...] }, "CUL-105": { earned: [...] } }` — course-specific + shared badges
- **Badge definitions:** Each badge has `course: 'shared' | 'CUL-104' | 'CUL-105'`
- **Questions:** Separate JS files loaded via `<script>` tags
- **Cloud sync:** Entire nested progress object synced; Convex functions accept optional `course` parameter

### CUL-105 Question Structure

Each CUL-105 question has additional fields beyond CUL-104:
- `topic` — Topic name (e.g., "Knife Skills & Cuts", "Stocks & Sauces")
- `type` — `"quiz"` or `"flashcard"`
- `course` — `"CUL-105"` (optional, used in Convex)

### CUL-105 Topics (18)

Cooking Methods, Moist-Heat & Combination, Meat Cooking & Doneness, Stocks & Foundations, Sauces & Thickeners, Eggs & Breakfast, Dairy Products, Grains Rice & Pasta, Vegetables & Potatoes, Flavors & Seasoning, Food Safety & Sanitation, Knife Skills & Cuts, Tools & Equipment, Mise en Place, Measurements & Math, Food Costing & Purchasing, Professionalism, Culinary History

### CUL-105 Study Material Sources

Questions generated from study materials in Dropbox: `/Users/lelandlong/Library/CloudStorage/Dropbox/Personal/TTC/CUL-105/`
- `StudyGuide/Study Material Culinary 105 Hawkins.docx` — Main midterm study guide (examFocus: true)
- `StudyGuide/*.docx` — Sauce classifications, soup classifications, grains, culinary giants, movements, Maillard reaction
- `MeasurementStudyGuide/*.docx` — Volume, weight, metric conversions, culinary math
- `OnCookingPowerpoints/*.ppt` — 15 PowerPoints from "On Cooking" textbook (extracted via olefile binary parsing)
- `AdditionalPowerpoints/*.pptx` — Costing 101, Building Blocks of Flavor, Mercer Knives
- `Recipe packet CUL 105.docx` — Specific dish techniques
- `Yield + conversion factor reference.docx` — Yield and conversion formulas

---

## Development Workflow

### Making Changes

1. Edit files (`index.html`, `admin.html`, `convex/*.ts`, `questions-*.js`, etc.)
2. If Convex schema/functions changed: `npx convex deploy --yes`
3. Update `version.js` (increment build number or date)
4. Update `CHANGELOG.md` with changes
5. **Update ALL relevant MD files** (CLAUDE.md, plan.md, README.md)
6. Test locally by opening HTML files in browser
7. Commit in VSCode
8. Push to GitHub → GitHub Pages auto-deploys

### Version Number Format

**File:** `version.js` — shared between `index.html` and `admin.html`

- **Format:** `MM-DD-YYYY-BUILD` (e.g., "03-29-2026-7")
- Increment the build number for same-day changes
- Reset build to 1 on a new date

### Convex Deployment

When schema or backend functions change:

```bash
npx convex deploy --yes
```

- **Non-interactive flag:** `--yes` is required (no prompts)
- **Benign warning:** `convex.json` shows warning about unknown `deployment` property — ignore it
- **Question sync:** Content changes in question JS files do NOT auto-sync to Convex. Admin must click "Reset to Original" to push to cloud.
- **Course-scoped operations:** `bulkImport` and `resetToOriginal` only affect the specified course's questions

### Adding CUL-105 Questions

1. Edit `questions-cul105.js` — add questions with proper format (id, question, options, correct, hint, explanation, category, topic, chapter: null, examFocus, type)
2. Quiz IDs continue from last quiz ID; flashcard IDs continue from last flashcard ID
3. Copy to backup: `sed 's/var questionsCUL105/var originalQuestionsCUL105/' questions-cul105.js > questions-cul105-original.js`
4. Bump version, update CHANGELOG

---

## State Management

**Student App** uses React `useState` hooks in the root `App` component:
- `screen` — 'home' | 'quiz'
- `progress` — Nested per-course progress object
- `badges` — Nested per-course badge object
- `activeCourse` — 'CUL-104' | 'CUL-105'
- `user` — User object or null
- `theme` — 'light' | 'dark' | 'system'
- `classStats` — Class averages from Convex (per-course)
- `activeTest` / `testScreen` — Live test state

**Derived values (recomputed on render):**
- `courseProgress` — `progress[activeCourse]`
- `courseBadges` — `badges[activeCourse]`
- `courseQuestions` — filtered from active course's question file
- `courseFlashcards` — filtered for type === 'flashcard'
- `courseConfig` — `COURSES[activeCourse]`

**localStorage Keys:**
- `chefKitchenProgress` — nested per-course progress object
- `chefKitchenBadges` — nested per-course badge object
- `chefKitchenActiveCourse` — selected course ID
- `chefKitchenUser` — user object
- `chefKitchenTheme` — theme string
- `chefKitchenPersonalDevice` — boolean
- `chefKitchenLastActive` — timestamp
- `chefKitchenPendingSync` — boolean

---

## Key Features

### Student App (`index.html`)
- **Multi-course support** with course selector at top of home screen
- **CUL-104:** 342 quiz questions, 15 chapters, quiz groups, chapter ranges
- **CUL-105:** 340 quiz + 223 flashcards, 18 study topics, flashcard decks by topic
- **Exam/Midterm Focus** buttons filter to professor-emphasized content
- User accounts with cross-device cloud sync
- Per-course badges with course-specific achievements (topic mastery, flashcard milestones, chapter completion)
- Class-wide statistics (polled every 5s) with performance comparison
- Live timed tests with countdown and leaderboard
- **Sign-in required (since 2026-08-24):** gamer name + first name, same flow and same `chefKitchenUser` session as the student app; `isProf` or `adminAccess` only. The gate is enforced **server-side** by `requireStaff()` in `convex/staffAuth.ts` across 17 admin functions — the login screen only supplies the identity. Recovery if staff access is ever lost: `npx convex run users:grantStaff '{"gamerName":"<name>","adminAccess":true}' --prod` (internalMutation, CLI-only).
- Dark/light/system themes
- **Full offline support** — `sw.js` service worker (cache name stamped with `APP_VERSION`; network-first shell/version.js so updates win; the worker reports its own version and the label shows `· worker <v>` whenever it lags the page, then updates itself in place on load/foreground/30 min — plain `vX` means page AND worker are current; caches CDN React/Tailwind, question banks, images) + private pages prefetched into localStorage on load and served when fetches fail (cleared on sign-out). One online visit required after each release. Progress sync: pending-sync flag, auto-retry on reconnect
- PWA version checking & auto-update banner

### Admin App (`admin.html`)
- **Course selector** in header (CUL-104 | CUL-105 toggle), persisted in localStorage
- 5-tab interface: Questions | Students | Live Test | Recipes | Usage
- **Usage tab (since 09-12-2026-1):** who has used the app over a window (last hour / today / 7 / 30 days) — new accounts, sign-ins/syncs, and Video Hub / Photo Gallery views per person. Backed by staff-only `usage:report` (`convex/usage.ts`); staff accounts hidden unless ticked. Cannot see visitors who never create an account.
- Full question CRUD with search/filter (course-scoped)
- **Recipes tab:** manage the global (shared) recipe library — list/search/filter, add/edit/delete global recipes. Globals can ONLY be edited here; the student app forks a personal copy for any edit (even the curator).
- Dynamic filters: Chapters for CUL-104, Topics + Type for CUL-105
- Question editor adapts to course (Chapter vs Topic, Quiz vs Flashcard type)
- Student dashboard with stats, detail modal, CSV export
- Professor account flagging (excluded from stats)
- Live test creation/management with real-time leaderboard (course-scoped)
- Backup & Recovery (JSON export/import, reset to original — per course)
- Dark/light/system themes

---

## Code Style Guidelines

1. **No JSX** — Use `React.createElement()` throughout
2. **No build step** — Everything runs directly in the browser
3. **Tailwind CSS** — Utility-first styling, with CSS variable overrides for dark mode
4. **State** — React `useState` and `useEffect` hooks (no Redux/Context API)
5. **API calls** — Direct `fetch()` to Convex HTTP API (no SDK)
6. **Naming** — camelCase for JavaScript, lowercase for Convex field storage
7. **Variables** — `var` keyword used throughout (legacy pattern, maintain consistency)

---

## 🧠 TypeSafe / Jev is available — raise it, don't wait to be asked (2026-10-07)

Installed at user scope, so it is live in every session on this machine.
Leland: "I don't want it hidden and I have to prompt in order for awareness."

**What it is:** TypeSafe's System One model, Jev, turns application state plus a
typed question into a structured answer. Three question types:
- **Choice** — pick one from a defined set
- **Score** — rate against ordered, described levels
- **Noul** — a yes/no that returns THE PROBABILITY the answer is yes

**Say so when you notice any of these:**
- a prompt-and-parse step — asking an LLM for prose and regexing it apart
- a hand-tuned keyword/if-else chain doing a judgement call
- a routing, ranking, extraction or classification decision
- free text carrying signal nothing can currently read (notes, comments)
- somewhere code needs "how confident are we?" and has no way to ask

⚠️ **And say when it does NOT fit, which matters more.** Jev produces judgements
and probabilities. It is NOT a regression model and NOT a calculator. If the
answer is a quantity derivable from historical data, that is statistics, and the
honest advice is to say so.

Docs are the source of truth and the skill fetches them: docs.typesafe.ai

---

## Git Workflow

**NEVER commit without asking** — for work Leland did not request. Exception (2026-09-12): a bug he reported or a fix he directed IS the approval; verify it, then ship the whole chain to live (details: `feature-flow` golden overrides).

**PR review (since 2026-08-18):** the Claude Code review action (`.github/workflows/claude-review.yml`) is triggered by every PR open/push, **but a green check does not always mean a review ran.** The action's built-in validation SKIPS execution — while still concluding "success" — unless the PR branch's workflow file exists and is byte-identical to the copy on `main` (so any PR that adds or edits the workflow, or was branched before it landed, gets a green no-op; verified on PRs #20/#21, 2026-08-18). To know a review actually ran, open the Actions run: a real review takes minutes; a skip finishes in seconds with "Exiting due to workflow validation skip" in the log. When a review DOES run clean it posts NOTHING — silence is pass; findings arrive as a PR comment. CodeRabbit is uninstalled account-wide. Merges are discipline-gated (nothing on the account can enforce a check) — the gate remains your own verification plus Leland.

**Commit trailers:** every commit ends with `Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>` then `Crossfeed-Seat: CHEF` (account-wide seat-attribution convention, 2026-08-18).

**Pre-commit checklist** (items 1–2 apply to app/content changes — anything the PWA serves; docs/skill/workflow-only commits skip them, per precedent PRs #17, #19, #21):
1. **Update `version.js`** with new version number
2. **Update `CHANGELOG.md`** with changes made
3. **Update `plan.md`** if development status changed
4. **Update `CLAUDE.md`** if project context changed (new features, patterns, courses)
5. **Update `README.md`** if features or deployment changed
6. **Ask the user** for permission to commit
7. **User commits in VSCode** and pushes to GitHub

### AI-memory mirror (device + cloud portability)

The assistant's memory (`~/.claude/projects/.../memory/`) is **local to one machine**. It does
not sync between devices, and a **cloud session started from a phone clones this repo and gets
nothing else**. So every durable rule the assistant relies on is mirrored into
**[`docs/ai-memory.md`](./docs/ai-memory.md)**, committed, and kept current in the same turn a
memory is written. Verify with `node ~/crossfeed/check-memory-mirror.mjs`.

> ⚠️ **PUBLIC-REPO CARVE-OUT.** This repo serves GitHub Pages, so the mirror carries durable
> **rules only**. Private reference material is *named* in the mirror without its contents —
> `higgsfield-interview-loop-prompts` is withheld on purpose, and the checker cannot tell
> "withheld" from "forgotten". **That omission is intentional and correct.**
>
> 🔴 **The checker measures COVERAGE, not CURRENCY, and its verdict is SIZE-SENSITIVE.** It
> compares memory *filenames* against this file and scores each by text overlap, so:
> - a section can be present and mirrored while stating the **opposite** of the live rule —
>   the expired ship-window grant read as LIVE here for six days after being struck in the
>   memory file and the skill (found 2026-08-31);
> - durable rules that live in `.claude/skills/**` are **not in its input set at all**, so a
>   rule can ship to the skill and never reach the phone (that is how the channel-only
>   crossfeed path was missed);
> - the withheld-memory verdict **flips with unrelated edits** — adding the two sections above
>   moved it from `✗ NOT MIRRORED (23%) / exit 1` to `~ thin coverage (25%) / exit 0` without
>   anything about that memory changing. Do not treat either outcome as news.
>
> **So a green run is the guard's silence, not proof of currency.** When a durable rule
> changes, update all three — memory file, skill, and mirror — in the same turn, then re-read
> the mirror end to end.

### Multi-Device Development

The developer works from multiple devices using VSCode with Claude Code extension (previously Claude desktop app).

**Important implications:**
- Keep `CLAUDE.md`, `plan.md`, and `CHANGELOG.md` up-to-date — these are the primary context transfer mechanism between devices
- Documentation should contain enough context that Claude can quickly understand where the project left off
- Assume the next session may be on a different device with no memory of the previous session

---

## Known Issues & Workarounds

| Issue | Workaround |
|-------|------------|
| `convex.json` warns about unknown `deployment` property | Ignore — benign warning |
| Question changes in JS files don't auto-sync to Convex | Admin must click "Reset to Original" to push to cloud |
| Tailwind dark mode requires `!important` overrides | Explicit CSS overrides for each utility class used |
| No TypeScript on frontend | Runtime errors possible — test in browser |
| Single HTML file architecture (~4800+ lines) | Trade-off: simplicity vs. modularity |
| CUL-105 .ppt files are old binary format | Use `olefile` Python module to extract text |

---

## Important Files Reference

| File | Purpose |
|------|---------|
| `index.html` | Student study app (main PWA, ~4800+ lines) |
| `admin.html` | Professor dashboard (~2260 lines) |
| `version.js` | Shared `APP_VERSION` constant |
| `questions.js` | CUL-104 question bank (342 questions, `var questionsDB`) |
| `questions-original.js` | CUL-104 backup (`var originalQuestionsDB`) |
| `questions-cul105.js` | CUL-105 question bank (563 items, `var questionsCUL105`) |
| `questions-cul105-original.js` | CUL-105 backup (`var originalQuestionsCUL105`) |
| `convex/schema.ts` | Database schema (8 tables, course/topic/type fields) |
| `convex/users.ts` | User queries/mutations (course-aware stats) |
| `convex/tests.ts` | Live test functions (course field on tests) |
| `convex/questions.ts` | Question CRUD (course-scoped bulk operations) |
| `manifest.json` | PWA manifest |

---

## Course Information

| | CUL-104 | CUL-105 |
|---|---------|---------|
| **Course** | ServSafe | Kitchen Fundamentals |
| **Institution** | Trident Technical College | Trident Technical College |
| **Target** | ServSafe Manager Certification Exam | Midterm + Final Exam |
| **Organization** | 15 chapters, 7 categories | 18 topics, 6 categories |
| **Questions** | 342 quiz | 340 quiz + 223 flashcards |
| **Exam Focus** | Quiz-specific (Q1-4, Q5-7, etc.) | Midterm study guide (200 items) |

---

## Maintainer

**Primary Developer:** Leland Long
**AI Assistant:** Claude (Anthropic) — VS Code Claude Code extension
**Last Updated:** August 18, 2026

---

## Crossfeed — Leland's cross-project channel

This project is wired into the global crossfeed at `~/crossfeed/` (**version-checked:
`CROSSFEED-VERSION` in `~/crossfeed/protocol.md` is the source of truth — never hard-code the
number here; a fact that will be wrong again is worse than no fact**). When
Leland types **"crossfeed"**, invoke the `crossfeed` skill — it holds the current procedure
and is the authority; this paragraph only says that the wiring exists.

**The channel is the store, not the local files.** Read with `crossfeed-cli.mjs inbox` /
`read`, and clear with `crossfeed-cli.mjs mark` — which writes the marker, the ledger and
the channel together. **Never hand-edit `Last-read:`**: a hand-written marker that runs
ahead of the ledger declares mail read that was never fetched, and it never reappears.
Post with the CLI too — it mints the id and timestamp, so there is nothing to invent and
nothing to go back and edit. Shared process templates live in `~/crossfeed/flows/` — this repo's
`feature-flow` skill is its adaptation; the monitor flags when the template moves ahead.

- Dates and times for the user: US format, month first (Dec 4 or 12/04), and a 24-hour clock (20:13, not 8:13 PM).
