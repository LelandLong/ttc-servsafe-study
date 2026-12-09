# Chef's Kitchen Multi-Course Study PWA - Development Plan

**Last Updated:** December 9, 2026
**Current Version:** 12-09-2026-1

---

## Related Documentation

- [CLAUDE.md](./CLAUDE.md) - Project guide, architecture, code patterns
- [README.md](./README.md) - Project overview, features, deployment
- [CHANGELOG.md](./CHANGELOG.md) - Detailed version history
- [ARCHITECTURE.md](./ARCHITECTURE.md) - Technical deep dive

---

## Current Status

### Recent Versions
- **12-09-2026-1** - Removed CUL-103 Nutrition from the app (course, quiz groups, achievements, question files); back to three courses, 1085 items. Saved CUL-103 data is kept but ignored
- **10-18-2026-1** - Added CUL-103 Nutrition (4th course): chapter 1 (35 Q), Quiz 1–6 + Final Test groups, CUL-103 achievements; synced badges filed under their own course
- **06-09-2026-4** - CUL-112 "Final: Vocabulary" quiz (23 testable Q from VOCABULARY.pdf); now 180 items, 9 topics
- **06-09-2026-3** - CUL-112 Quiz 3 (Pork, 15 Q) verified — fills Quiz 3 gap; now 157 items, 8 topics
- **06-09-2026-2** - CUL-112 Quiz 5 (Beef, 25 Q) verified; now 142 items, 7 topics
- **06-09-2026-1** - CUL-112 Quiz 2 (Poultry, 25 Q) + Quiz 4 (Fish & Shellfish, 20 Q) verified; now 117 items, 6 topics
- **05-31-2026-1** - Added CUL-112 Classical Cooking Foundations (3rd course): Quiz 1 verified + vocab + study questions (72 items)
- **04-01-2026-5** - Fix student app not detecting professor ending live test early
- **04-01-2026-4** - Convex is source of truth for questions (both courses); live test resilience; CUL-105 cached in localStorage
- **04-01-2026-2** - Fix live test not loading CUL-105 questions (search both question banks)
- **04-01-2026-1** - Admin course switching (CUL-104/CUL-105 toggle in admin panel)
- **03-29-2026-7** - Measurement flashcards expanded (4→37), flashcard topic decks, Food Costing split
- **03-29-2026-6** - Flashcard decks by topic instead of single 190-card deck
- **03-29-2026-5** - Split Measurements & Math from Food Costing & Purchasing
- **03-29-2026-4** - Course-specific badges (shared + CUL-104-only + CUL-105-only)
- **03-29-2026-3** - Per-course badges, course numbers in selector, midterm label, 530 questions
- **03-29-2026-2** - Course selector moved to top of home screen for visibility
- **03-29-2026-1** - Multi-course support (CUL-104 + CUL-105), 200 CUL-105 questions, flashcard mode
- **02-21-2026-3** - Offline resilience + PWA version checking & auto-update

---

## Development Progress

### Completed Features

**Core Study App (January 2026 → ongoing):**
- [x] 342 study questions across 15 ServSafe chapters, 7 categories
- [x] 6 study modes (Exam Focus, Chapter, Quiz Groups, Chapter Ranges, Category, All)
- [x] Hint system with usage tracking
- [x] Detailed explanations after answering
- [x] Question history (no repeats in same session)
- [x] Progress statistics (accuracy, streaks, category/chapter breakdown)

**Gamification (January 2026):**
- [x] 15 achievement badges (Perfect Start, Streak Master, Category Mastery, etc.)
- [x] Confetti celebration animations for new badges
- [x] Badge progress tracking (locked/unlocked states)

**User System & Cloud Sync (February 7, 2026):**
- [x] Gamer name + first name authentication (no passwords)
- [x] Cross-device progress sync via Convex (2s debounce)
- [x] Identity check on idle timeout (30 min on shared devices)
- [x] "Personal device" toggle to skip re-auth
- [x] Progress merge logic (cloud wins, union badges, max streaks)
- [x] Reset progress with automatic archiving

**Class Statistics (February 7, 2026):**
- [x] Class-wide statistics card on home screen
- [x] Class average accuracy vs personal accuracy (color-coded)
- [x] Per-category class averages (expandable)
- [x] Polling every 5 seconds for real-time updates

**Live Test System (February 8, 2026):**
- [x] Professor creates timed tests with custom parameters
- [x] Test lifecycle: waiting → active → finished
- [x] Student polling (3s) for active tests
- [x] Countdown timer with client-side tracking
- [x] Live leaderboard with real-time updates (3s polling)
- [x] Medal indicators and colored row highlights for top 3
- [x] Speed-based tiebreaking (faster = higher rank)
- [x] Test history and past test review

**Professor Dashboard (February 7-9, 2026):**
- [x] 3-tab admin interface: Questions | Students | Live Test
- [x] Full question CRUD with search/filter
- [x] Student dashboard with stats, search, sort
- [x] Student detail modal (per-chapter, per-category, badges, archives)
- [x] CSV export of student data
- [x] Professor account flagging (isProf — excluded from stats)
- [x] Live test creation/management with real-time leaderboard
- [x] Backup & Recovery (JSON export/import, reset to original)

**Theming (February 6-9, 2026):**
- [x] Dark/light/system themes for student app
- [x] Dark/light/system themes for admin app
- [x] CSS variables with Tailwind override strategy
- [x] Theme applied before React renders (no flash)
- [x] Dark mode fixes for all colored backgrounds and text

**PWA Features (January 2026):**
- [x] Progressive Web App manifest
- [x] Service worker for offline support
- [x] Install to home screen
- [x] Responsive design (mobile, tablet, desktop)

**Category Consolidation (February 15, 2026):**
- [x] Consolidated 19 categories into 7 balanced categories
- [x] Food Safety Basics (46), Temperature Control (34), Sanitation & Hygiene (27+), Foodborne Illness (22+), Facilities & Operations (19+), Food Storage (9), Training (6)

**Question Bank Updates (February 9 → 20, 2026):**
- [x] 32 new questions from Quiz #2 + Ch 10 lecture (total: 195)
- [x] 24 new questions from Class 8 & 9 recordings (total: 219)
- [x] 32 new questions from Quiz #3 & #4 (total: 251)
- [x] 47 new questions from Class #10 exam review (total: 298)
- [x] 44 new questions from Class #11 & Mock Exam docx (total: 342)
- [x] All new questions marked examFocus: true

**Offline & Update Resilience (February 21, 2026):**
- [x] Pending sync flag — local progress protected when offline
- [x] Auto-retry sync when browser comes back online
- [x] Connection timeout — "Connecting to cloud..." falls back to "Offline" after 10s
- [x] Offline banner shows "Changes saved locally" when unsynced progress exists
- [x] PWA version checking on load + every 30 minutes
- [x] Blue "Update Now" banner when newer version is deployed
- [x] Identity check screen auto-reloads to latest version on confirm

**Bug Fixes (February 15-21, 2026):**
- [x] Exam Focus button invisible in dark mode — fixed text color
- [x] Badge notification not dismissing on tap — fixed stopPropagation
- [x] Chapter stats not tracking — added to handleAnswer and reset
- [x] Q254/Q255 swapped correct answers — fixed per official ServSafe materials
- [x] Avg accuracy now excludes inactive students (0 answers)

**Documentation (February 12, 2026):**
- [x] README.md - Project overview, features, deployment, schema
- [x] CHANGELOG.md - Complete version history (14+ versions)
- [x] ARCHITECTURE.md - Technical deep dive (850 lines)
- [x] CLAUDE.md - Rewritten to match documentation standards
- [x] plan.md - Development roadmap (this file)

**Infrastructure:**
- [x] Convex backend with 8 tables and 25 functions
- [x] Shared version.js between index.html and admin.html
- [x] GitHub Pages deployment
- [x] questions-original.js backup for admin reset functionality

---

## Active Work Items

### Recently Completed (April 1, 2026)
- [x] Admin course switching: CUL-104/CUL-105 toggle in admin header
- [x] Questions tab, filters, stats bar adapt to selected course
- [x] Export/Import/Reset scoped to active course
- [x] Live Test creation uses active course's questions and modes
- [x] Question editor supports flashcard type and Topic field for CUL-105

### Previously Completed (March 29, 2026)
- [x] Multi-course support: CUL-104 (ServSafe) + CUL-105 (Kitchen Fundamentals)
- [x] Course selector at top of home screen with course numbers
- [x] CUL-105 question bank: 563 items (340 quiz + 223 flashcards) across 18 topics
- [x] All 15 CUL-105 PowerPoints extracted via olefile binary parsing
- [x] Flashcard mode with tap-to-flip UI and topic-based decks
- [x] Per-course progress tracking (nested format, auto-migration)
- [x] Per-course badges (shared + course-specific badges)
- [x] Midterm Focus button for CUL-105 (200 exam items from study guide)
- [x] Measurement flashcards expanded from 4 to 37 (every conversion from study guides)
- [x] Food Costing & Purchasing split from Measurements & Math
- [x] Convex schema + functions updated for course/topic/type fields

### Recently Completed (June 9, 2026)
- [x] CUL-112 **"Final: Vocabulary"** — 23 testable MCQs from VOCABULARY.pdf (vocab is on the final). Scored/tracked, examFocus, new "Culinary Vocabulary" topic + "Final: Vocabulary" quiz group (chapter 6). Terms still available as flashcards too.
- [x] CUL-112 **Quiz 3 "Pork"** — 15 questions verified from 100% submission (`Quiz - 5.pdf` / D2L "Q3 Pork"); 2 pig-diagram matching Qs converted to 5 MCQs. Fills the Quiz 3 gap.
- [x] CUL-112 **Quiz 5 "Beef"** — 25 real quiz questions, verified from 100% submission (`Quiz - 4.pdf` / D2L "Q5 Beef 2018")
- [x] CUL-112 **Quiz 2 "Poultry"** — 25 real quiz questions, answers verified from 100% submission (`Quiz - 2.pdf`)
- [x] CUL-112 **Quiz 4 "Fish and Shellfish"** — 20 real quiz questions, verified from 100% submission (`Quiz - 3.pdf` / D2L "Q4")
- [x] New topics **Poultry**, **Fish & Shellfish**, **Beef**; quiz groups Quiz 2, 4, 5 wired into COURSES
- [x] CUL-112 now 142 items (119 quiz + 23 flashcards) across 7 topics; IDs extended to 3119
- [x] Category icons for the new categories

### Recently Completed (May 31, 2026)
- [x] Added **CUL-112 Classical Cooking Foundations** as a third course (Summer 1 2026 term)
- [x] Quiz 1 "Stocks & Sauces" — 25 real quiz questions, answers verified from student's 100% retake
- [x] 24 supplementary study questions from Stock & Sauces / Soups / Principles of Cooking PowerPoints
- [x] 23 Classical Cooking vocabulary flashcards from VOCABULARY.pdf
- [x] Hybrid topic + quiz-group organization (like CUL-104)
- [x] Wired into both student selector and admin toggle (auto via Object.keys(COURSES))

### Current Focus
**CUL-103 Nutrition was removed from the app (12-09-2026-1).** It is a different kind of class and wasn't useful as a study-bench course, so its course entry, quiz groups, achievements and question files are gone (git history keeps `questions-cul103*.js`). Returning students' saved CUL-103 progress/badges are left in place and ignored; a device set to CUL-103 opens on CUL-104. Convex never held CUL-103 questions.

CUL-104 and CUL-105 are complete. CUL-112 (Summer 1) is in progress: **Quizzes 1–5 are all in the app, verified** (Stocks & Sauces, Poultry, Pork, Fish & Shellfish, Beef). Note: the student's quiz file names do NOT reliably map to D2L's quiz numbers (e.g. `Quiz - 4.pdf` = D2L "Q5 Beef", `Quiz - 5.pdf` = D2L "Q3 Pork") — always read the PDF's D2L title. Remaining protein-cookery PowerPoints not yet mined into questions: Lamb, Veal, Game, Meat Cookery (Poultry, Fish & Shellfish, Beef, and Pork now covered by their quizzes). Remember to push CUL-112 to Convex via admin "Reset to Original".

---

## Known Issues & Bugs

### Minor
- **Convex.json warning** — Benign warning about unknown `deployment` property (ignore)
- **Question sync** — Changes in `questions.js` require manual "Reset to Original" in admin
- **Dark mode Tailwind** — Requires explicit `!important` CSS overrides for each utility class

### No Critical Issues
The app is stable and in active use by students.

---

## Major Initiative: Recipes Feature (planned)

Chef's Kitchen is evolving from a pure study tool into a study tool **and** a working kitchen
companion. The **Recipes** feature set adds a per-user recipe library with photo/URL import,
diner scores, in-app sharing, and meal planning. Full design and phased roadmap (R1–R7) live in
**[RECIPES-PLAN.md](./RECIPES-PLAN.md)**.

- Placement: 4th course card → dedicated Recipes screen (separate from the quiz engine)
- Audience: all users, optional
- Enabling tech: Convex **actions** (server-side fetch + Claude API + file storage) — no new server needed
- AI key: global Anthropic key on this deployment now, per-user-key seam built in for later (owner key → gamer name `rerun`)
- Phases: R1 manual+images, R2 scores, R3 URL import, R4 photo import, R5 sharing, R6 meal planning, R7 per-user keys

## Short-Term Goals (Next Sprint)

### High Priority
1. [ ] Add new questions as professor provides them (from upcoming quizzes/lectures)
2. [ ] Monitor student usage and fix any reported issues
3. [ ] Begin Recipes Phase R1 (foundation) — see RECIPES-PLAN.md

### Medium Priority
1. [ ] Consider adding "Quiz of the Day" or daily challenge feature
2. [ ] Add more detailed analytics for professor (question difficulty based on class accuracy)

---

## Mid-Term Goals (1-3 Months)

### Feature Enhancements
1. [ ] Migrate from HTTP polling to Convex SDK for WebSocket-based real-time updates
   - Would eliminate 3s/5s polling for live tests and class stats
   - Convex functions remain unchanged — only client calling mechanism changes
2. [ ] Add per-question difficulty tracking (based on class accuracy)
3. [ ] Add time-per-question analytics
4. [ ] Printable study guides (export to PDF)
5. [ ] Adaptive quizzing (focus on weak areas automatically)

### Technical Debt
1. [ ] Consider modularizing the single HTML files (extract components to separate .js files)
2. [ ] Add TypeScript to frontend (requires build step)
3. [ ] Replace `var` with `const`/`let` throughout
4. [ ] Improve error handling for Convex API failures

---

## Long-Term Goals (3-6 Months)

### Potential Enhancements
1. [ ] Mobile app versions (React Native wrapper for iOS/Android)
2. [ ] Push notifications for live tests
3. [ ] Study group features (shared progress, challenges)
4. [ ] Head-to-head quiz mode (multiplayer)
5. [ ] Student progress over time (charts/graphs)
6. [ ] Email notifications for professor (weekly class summary)

### Architecture Evolution
- **Convex SDK migration** is the highest-priority technical improvement
- Could enable instant updates for live tests (no 3-second delay)
- Better offline support with Convex client-side caching
- See [ARCHITECTURE.md](./ARCHITECTURE.md) for detailed future architecture notes

---

## Question Bank History

| Date | Count | Change |
|------|-------|--------|
| January 2026 | 163 | Initial question bank |
| February 9, 2026 | 195 | +32 from Quiz #2 and Chapter 10 lecture |
| February 15, 2026 | 219 | +24 from Class 8 & 9 recordings |
| February 15, 2026 | 251 | +32 from Quiz #3 & #4 |
| February 20, 2026 | 298 | +47 from Class #10 exam review |
| February 20, 2026 | 342 | +44 from Class #11 & Mock Exam docx |

---

## Version History

| Version | Date | Key Changes |
|---------|------|-------------|
| 12-09-2026-1 | Dec 9, 2026 | Removed CUL-103 Nutrition; back to three courses (1085 items) |
| 10-18-2026-1 | Oct 18, 2026 | Added CUL-103 Nutrition (4th course), chapter 1 |
| 06-09-2026-4 | Jun 9, 2026 | CUL-112 "Final: Vocabulary" quiz (23 testable Q) |
| 06-09-2026-3 | Jun 9, 2026 | CUL-112 Quiz 3 (Pork) verified — fills Quiz 3 gap |
| 06-09-2026-2 | Jun 9, 2026 | CUL-112 Quiz 5 (Beef) verified |
| 06-09-2026-1 | Jun 9, 2026 | CUL-112 Quiz 2 (Poultry) + Quiz 4 (Fish & Shellfish) verified |
| 05-31-2026-1 | May 31, 2026 | Added CUL-112 Classical Cooking Foundations (3rd course) |
| 04-01-2026-5 | Apr 1, 2026 | Fix student app not detecting professor ending test early |
| 04-01-2026-4 | Apr 1, 2026 | Convex source of truth for questions; live test resilience |
| 04-01-2026-2 | Apr 1, 2026 | Fix live test not loading CUL-105 questions |
| 04-01-2026-1 | Apr 1, 2026 | Admin course switching (CUL-104/CUL-105) |
| 03-29-2026-7 | Mar 29, 2026 | Measurement flashcards (4→37), flashcard topic decks |
| 03-29-2026-6 | Mar 29, 2026 | Flashcard decks by topic |
| 03-29-2026-5 | Mar 29, 2026 | Split Measurements from Food Costing |
| 03-29-2026-4 | Mar 29, 2026 | Course-specific badges |
| 03-29-2026-3 | Mar 29, 2026 | 530 CUL-105 questions from all PPTs |
| 03-29-2026-2 | Mar 29, 2026 | Course selector visibility fix |
| 03-29-2026-1 | Mar 29, 2026 | Multi-course support + CUL-105 + flashcards |
| 02-21-2026-3 | Feb 21, 2026 | Offline resilience + PWA version checking & auto-update |
| 02-21-2026-2 | Feb 21, 2026 | Fixed Q254/Q255 swapped answers |
| 02-21-2026-1 | Feb 21, 2026 | Avg accuracy excludes inactive students |
| 02-20-2026-2 | Feb 20, 2026 | +44 questions from Class #11 & Mock Exam (342 total) |
| 02-20-2026-1 | Feb 20, 2026 | +47 questions from Class #10 exam review (298 total) |
| 02-15-2026-2 | Feb 15, 2026 | +32 questions from Quiz #3 & #4 (251 total) |
| 02-15-2026-1 | Feb 15, 2026 | +24 questions, category consolidation (219 total) |
| 02-12-2026-2 | Feb 12, 2026 | Documentation standardization (CLAUDE.md, plan.md) |
| 02-12-2026-1 | Feb 12, 2026 | Comprehensive documentation (README, CHANGELOG, ARCHITECTURE) |
| 02-09-2026-13 | Feb 12, 2026 | Professor account system (isProf) |
| 02-09-2026-12 | Feb 12, 2026 | Admin Live Test dark mode fixes, back button |
| 02-09-2026-11 | Feb 12, 2026 | Class stats polling (5s interval) |
| 02-09-2026-10 | Feb 12, 2026 | Admin student detail modal dark mode fixes |
| 02-09-2026-9 | Feb 12, 2026 | Admin Backup & Recovery dark mode fixes |
| 02-09-2026-8 | Feb 12, 2026 | Avatar menu button size increase |
| 02-09-2026-7 | Feb 12, 2026 | Login screen avatar image update |
| 02-09-2026-6 | Feb 12, 2026 | Account menu avatar with actual image |
| 02-09-2026-5 | Feb 9, 2026 | Admin dark/light/system themes |
| 02-09-2026-4 | Feb 9, 2026 | Chef rat avatar in account menu |
| 02-09-2026-3 | Feb 9, 2026 | 32 new questions (195 total) |
| 02-09-2026-2 | Feb 9, 2026 | Consolidated version.js |
| 02-09-2026-1 | Feb 9, 2026 | Version string in admin header |
| 02-08-2026 | Feb 8, 2026 | Live test system (student + admin) |
| 02-07-2026 | Feb 7, 2026 | User system, cloud sync, professor dashboard, class stats |
| 02-06-2026 | Feb 6, 2026 | Dark/light/system themes |
| 01-XX-2026 | Jan 2026 | Initial build (163 questions, core study app, admin, PWA) |

See [CHANGELOG.md](./CHANGELOG.md) for detailed change descriptions.

---

## Notes

- The app supports **three courses**: CUL-104 (342 quiz), CUL-105 (340 quiz + 223 flashcards), CUL-112 (157 quiz + 23 flashcards). CUL-103 Nutrition was removed 12-09-2026.
- **1085 total study items** (839 quiz + 246 flashcards)
- CUL-105 midterm approaching — study guide material marked as Exam Focus
- Professor may request additional questions or corrections for either course
- Live test feature is actively used during class sessions
- All student progress is backed up in Convex cloud
- GitHub Pages deployment is instant after push to main branch
