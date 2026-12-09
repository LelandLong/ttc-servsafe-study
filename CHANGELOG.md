# Changelog

All notable changes to the Chef's Kitchen Study Aid project (multi-course culinary PWA for Trident Technical College).

Format: `MM-DD-YYYY-BUILD`

---

## [12-09-2026-1] - December 9, 2026

### Removed
- **CUL-103: Nutrition is gone from the app.** It is a different kind of class and wasn't a good fit for a quiz-and-flashcard study bench, so it was dropped entirely: no course card, no Quiz 1–6 / Final Test groups, no CUL-103 achievements, no admin course toggle entry. `questions-cul103.js` and `questions-cul103-original.js` are deleted (git history keeps them) and left the service worker's precache list. The app is back to three courses and **1085 study items** (342 + 563 + 180).

### Changed (safety for returning students)
- **A device still set to CUL-103 opens on CUL-104.** `chefKitchenActiveCourse` (and the admin's saved course) are only honoured when the course still exists; the stored value itself is left alone.
- **Saved CUL-103 progress and badges are kept but ignored.** Progress stays under its `CUL-103` key and is never shown. Cloud badges with the old `n103…` IDs are parked under `CUL-103` instead of the CUL-104 fallback, so they can't inflate CUL-104's "x / y unlocked" count.
- **Cloud questions for a course the app doesn't offer are skipped**, rather than falling through to CUL-104 (the old catch-all would have filed them there).

### Verified
- Read-only check of Convex prod: 1085 questions (CUL-104 342 · CUL-105 563 · CUL-112 180), **none for CUL-103**, and no progress rows hold CUL-103 data or `n103` badges. No backend change and no Convex deploy.
- In real Chrome (Playwright, every database write intercepted): with `CUL-103` saved as the active course the home opens on CUL-104 with three course cards; a quiz in CUL-104, CUL-105 and CUL-112 each starts, takes an answer and shows the explanation; a CUL-105 flashcard deck flips; the admin course toggle shows CUL-104 / CUL-105 / CUL-112 only and a saved CUL-103 falls back to CUL-104. No console errors.

---

## [10-18-2026-1] - October 18, 2026

### Added
- **CUL-103: Nutrition — a fourth course.** Chapter 1 is in: **35 questions** ("A Market for Nutritious Food and Related Opportunities"), 19 marked Exam Focus, across four categories (Market for Nutritious Food · Careers and Opportunities · Nutrition Basics · Credible Sources). The first 10 are the textbook's own *Review Your Learning* questions, every answer checked against the tick the book shows. Drafted by the TTC coursework session from the (DRM'd) textbook and the instructor's PowerPoint; reviewed and shipped here.
  - **Study by quiz:** Quiz 1–6, one per week, each its own button — plus **Final Test (All Chapters)** for the full-course final (Dec 4). Quiz 6 covers **book chapter 7**: the course skips a chapter, per the topical outline. Quizzes 2–5 are taken to be chapters 2–5.
  - **Study by chapter** (1–5, 7), **Exam Focus**, **Full Coverage**, **Weak Areas** and **Study by Category**, the same as the other courses. Quizzes and chapters with no questions yet show greyed out until they arrive.
  - **Achievements:** Quiz 1–6 Ready (answer every question in that quiz) and Quiz 1–6 Master (90%+, min 10), **Quiz King** (master all six), **Final Ready** (answer every question in the course) and **Nutrition Master** (90%+ across the whole course, min 50). None can be earned for a chapter that is not in the app yet — the "answered every question" check would otherwise be true for an empty chapter on day one.
  - Works offline (both question files are in the service worker's precache) and in the admin page (course toggle, chapter filter and editor show chapters 1–5 and 7).
  - **IDs 5001+.** The draft used 2001–2035, which collide with CUL-105's flashcards (1001–2223); later chapters take 5101, 5201 and so on.

### Fixed
- **A course badge earned on one device was filed under CUL-104 on the next.** Badges sync to the cloud as one flat list, and every badge not already on the device was put under CUL-104. A CUL-105 (and now CUL-103) badge earned on a phone therefore never showed under its own course on the laptop, and re-awarded itself with a fresh "new badge!" popup. Synced badges now go to the course their definition names; shared badges stay under CUL-104 as before.
- **Questions synced from the cloud for an unknown course were filed as CUL-104** — a CUL-103 branch now keeps them in their own course.
- **Admin:** the chapter picker, chapter filter and "Chapters" stat were hard-wired to CUL-104's 1–15, and new questions in any other course got no chapter; the category list fell back to CUL-104's categories. All now follow the selected course.

### Verified
- In a real browser with every database write blocked: the CUL-103 home in light and dark mode; Quiz 1 answered end to end (35/35) earned Quiz 1 Ready and Quiz 1 Master, and did **not** earn Quiz 2 Ready, Final Ready or Nutrition Master; the Final Test opens with all 35; CUL-104's quiz groups unchanged. Cloud badge routing tested against the source, with a control proving the fallback. Offline gate re-run and passing.

---

## [09-24-2026-1] - September 24, 2026

### Fixed
- **A video thumbnail could be stuck on YouTube's grey placeholder forever.** Cooking Class #2 showed the blank grey icon on the Video Hub for hours after YouTube had produced a real still, and no amount of reloading cleared it.
  - **Cause: our own service worker.** YouTube stills are cross-origin *images* with no Range header, so they slipped past the media guard and landed in the cache-first branch. The still is requested as soon as an entry is published — and we publish entries while the video is **still processing**, when YouTube serves a generic grey placeholder. The worker cached that placeholder, and cache-first then served it forever. A reload could not dislodge it, and neither could a cache-busting `?nc=`, because the cache lookup uses `ignoreSearch: true`.
  - **Fix:** the worker now steps aside for `img.youtube.com` and `i.ytimg.com` entirely, so the browser fetches stills itself and always gets the current one. They were never useful offline — the video itself needs the network — and the hub already falls back to a gradient when a still does not load.
  - **Scoped deliberately:** Convex gallery photos are still cached for the offline gallery, the app's own images are still cached, and the existing stand-aside for cross-origin audio, video and byte-range requests is untouched. Verified by driving the real `sw.js` fetch handler through all six cases; the same test fails on the previous worker, which proves it detects the bug.
  - Offline gate re-run and passing: the shell boots with no network and Trip Essentials' emergency number and policy reference are still readable.
  - Because the cache name is stamped with the version, this release also starts a fresh cache, which clears any placeholder already stuck on a device.

---

## [09-12-2026-1] - September 12, 2026

### Added
- **Usage tab on the admin page — who has been using the app.** Students started passing the app around by QR code, and "who's on it?" needed a database query and a report written by hand. The new **📊 Usage** tab answers it directly, for the **last hour, today, 7 days or 30 days**:
  - **New accounts** (when, gamer name, first name) — the QR-code arrivals.
  - **Signed in or synced** — anyone who opened the app with an account and synced.
  - **Trip pages** — per person, Video Hub and Photo Gallery activity: page opens, photos viewed, videos/audio/transcripts played, with each play listed by time and title. By **device** time, so a view queued offline lands in the window it happened in.
  - Refreshes every minute; staff accounts hidden unless *Include staff accounts* is ticked, so your own testing does not inflate the numbers.
  - **Honest about its blind spot:** people who open the app without creating an account leave no trace (GitHub Pages keeps no visitor log we can read), and the tab says so.
  - **Staff only, server-side:** `usage:report` (`convex/usage.ts`) is behind `requireStaff` like the student roster — verified: a staff account gets the report, a student account and a call with no account are refused, and a student signing in to the admin page never reaches the tab.
- The admin tab bar now **scrolls sideways on a phone** instead of pushing the fifth tab off-screen.

### Fixed
- **Video Hub view records read "Sep 12 · undefined · …"** for a video with no place (the new Short). The label now skips missing parts; older rows are tidied when the Usage tab shows them.

---

## [09-11-2026-2] - September 11, 2026

### Fixed
- **The version number now tells the truth about what is running.** On a device showing **v09-11-2026-1**, audio still failed with the exact error that release had fixed. The label was right about the *page* and wrong about the *service worker* — the background piece that handles audio, caching and offline:
  - The page and `version.js` load network-first, so the label always showed the newest version. The service worker only changes when a new one **installs**, and install required every core file to download. **One dropped fetch on hotel wifi threw the new worker away**, and the previous one kept running under a label that said otherwise. So the advice became "refresh until it works" — guessing, which is what the version number exists to prevent.
  - **The worker now reports its own version**, and the label names it whenever it differs from the page: `v09-11-2026-2 · worker older` (or the worker's version). When they match it is the plain `v09-11-2026-2` — which now means everything is current.
  - **A worker that is behind the page updates itself, in place, with no reload.** The page asks for the new worker on load, when the app returns to the foreground (a home-screen app resumed from the background never navigates, so it could previously sit on an old version for days), and every 30 minutes. The new worker takes over the open page as it activates.
  - **A dropped download no longer discards the new worker.** A core file that fails to fetch is taken from the copy the previous version cached. `version.js` is the exception: it *is* the version.
  - **Verified in WebKit and Chromium** against a real device state, not a simulated one: two servers on the same origin, the first serving the previous worker, the second this release. Stale state confirmed before each run. Before: label reads `worker older`, audio fails with `MediaError 4`. After one foreground event and **zero reloads**: label plain, audio plays. **Negative controls:** today's live page code (no heal logic) stays stale with the audio error; today's live worker with the Tailwind CDN dropped mid-install never installs, while this release's does.
  - Two defects found by the tests and fixed before shipping: a worker slow to answer right after taking over read as "older" (now re-asked up to three times), and a late timeout from the *old* worker could overwrite the new worker's answer (answers from a worker no longer in charge are now ignored).

---

## [09-11-2026-1] - September 11, 2026

### Fixed
- **Audio recordings failed instantly on iPhone and in Safari.** Tapping any recording in the Video Hub showed an error and nothing played — on iOS and on a Mac in Safari. Chrome played them fine, which is why it went unnoticed.
  - **Cause: the app's service worker.** It handled *every* request cache-first, including audio streamed from Convex storage. The browser asks for audio in byte **ranges**; the worker answered with its own cross-origin fetch — an **opaque** response — and **WebKit refuses to stream media from an opaque response a service worker hands it** (`MediaError 4`, "source not supported"). Chrome tolerates it.
  - **Fix:** the worker now steps aside for **cross-origin audio, video and byte-range requests**, so the browser streams them from the network directly. Scoped deliberately: the app's own sounds and loops are untouched, and gallery **photos are still cached** for offline viewing.
  - **Offline gate:** `verify-offline.mjs` passes against the change (emergency number and policy reference readable with no signal), and its negative control — the site with the service worker removed — fails as it must. Recordings themselves are not available offline; they never were.
  - Reproduced before fixing: WebKit, local server, service worker controlling the page → `ERROR code 4`; the same test after the change → plays, 767s.

---

## [09-10-2026-2] - September 10, 2026

### Added
- **View tracking for the trip media, and it works offline.** YouTube reports its own watch time, but the photo gallery reported nothing, and neither could say *who* opened a page from inside the app. Every page open, photo viewed and video or audio played is now recorded against the signed-in account.
  - **Offline-first, because the app is.** A view is an event rather than a state, so there is nothing to merge: events queue in `localStorage` and replay when a network appears — on load, on reconnect, and once a minute while the app is open. A device with no signal records normally and syncs later.
  - **Both timestamps are kept.** Each row carries when the view happened *on the device* and when it reached the server. The gap between them is the offline period, which is worth knowing rather than flattening.
  - **Written in batches**, one call per flush rather than one per photo — a 226-thumbnail gallery must not become 226 writes on a deployment already tight on Database I/O. The queue is capped so a long offline stretch cannot grow without bound, and the server caps each call.
  - **Failure is silent and safe:** a page whose tracker is unavailable (an older cached app shell) simply does not report, and the queue is only cleared for events the server confirms.

---

## [09-10-2026-1] - September 10, 2026

### Added
- **Class Pages can now open each other in one tap.** The Italy trip has two media pages — Video Hub and Photo Gallery — and each carries a link to the other. Private pages render in a full-screen overlay, and a page had no way to open a sibling: the link could only close itself and ask the reader to go find the other card. The app now exposes an opener that a Class Page can call, so the link switches pages directly.
  - **Degrades rather than breaks.** A phone still running an older cached app shell has no opener to call, so those pages fall back to the previous close-and-point behaviour until the device reloads. Nothing errors in the meantime.

---

## [08-25-2026-2] - August 25, 2026

### Fixed
- **Cut Convex usage ~11×, which is what pushed the account over its Free-plan limits.** The dashboard showed **Database I/O at 3.2 GB against a 1 GB limit** — the only breached resource — and named the cause: `tests:getActiveTest` **399K calls** and `users:getClassStats` **240K**, together 84% of every function call on the team for August.
  - **`tests:getActiveTest` polled every 3 seconds, always** — asking "is there a live test?" and being told "no" almost every time. It is now **30s while idle and 3s the moment a test is in play**; the effect already re-ran on `testScreen`, so the switch is automatic and the in-test experience is unchanged. Cost: a newly started test can take up to 30s to appear instead of 3s.
  - **`users:getClassStats` polled every 5 seconds** for class averages across ~44 students, which move slowly. Now 60s.
  - **Measured, not estimated:** an idle signed-in student made **34 Convex calls per 65s before and 3 after** — roughly **1,883/hour down to 166/hour**. Projected against August's actuals that is ~762K function calls down to ~163K, and Database I/O back well inside 1 GB.
  - ⚠️ This was never a burst from development work: the usage scales with student study time, so it would have grown as term ramped up rather than settling.

---

## [08-25-2026-1] - August 25, 2026

### Added
- **Class Pages now have an explicit order.** They sorted alphabetically by slug, which put the new Florence page above the itinerary. `privatePages` gained an optional `order` field and a curator-only `setOrder` mutation, so pages can be repositioned **without re-pushing their content** — re-publishing purely to reorder would bump every page's "info last revised" stamp and tell students the content had changed when it had not. Order is now: Italy Itinerary · Route Map · Florence · Trip Essentials.
- **Florence page** (`hos190-florence`) — Ms. Buzzelli's D2L tips for the Sept 7 field trip, organised into sights / eat / shop / good-to-know, with her links and attribution intact, plus a prominent warning that the trip day is a **Monday**, when many Italian state museums traditionally close and the Accademia may be shut.

### Fixed
- **Private trip data removed from this public repo** (see the entry below for what, without repeating it). Two files carried specifics that belong only in Convex; both scrubbed, with the offline verifier's expectations moved to a gitignored file and made to fail closed. Git history still contains the originals.

---

## [08-24-2026-1] - August 24, 2026

### Added
- **The professor dashboard now requires a sign-in — the same one the study app uses.** `admin.html` was a public URL on GitHub Pages with no login of any kind, and every mutation behind it verified only that the row being changed existed, never who was calling. Anyone who opened the page — or skipped the page and called the HTTP API directly — could delete questions, wipe a course's entire bank via "Reset to Original", reset a student's progress, run live tests, or grant themselves professor rights.
  - **Sign in with gamer name + first name**, exactly as in the student app, sharing the same `chefKitchenUser` session — so a professor already signed in there walks straight through. Access requires `isProf` **or** `adminAccess` (the same test the student app uses to show the Admin link; the curator account is `adminAccess`, not `isProf`, so gating on "professor" alone would have locked the owner out).
  - **The real control is server-side**, not the login screen: `convex/staffAuth.ts` `requireStaff()` now guards 17 admin-only functions — 7 question mutations, 4 live-test mutations, the 3 access-flag mutations, and the 3 student-record queries. The client login only supplies the identity the server checks.
  - **This also closes a privilege-escalation path:** `setAdminAccess` / `setPrivateAccess` / `toggleProf` previously let any caller grant themselves any flag, which defeated every flag-based gate in the app. They now require an existing staff account.
  - **Student records are no longer world-readable.** `users:getAllStudents` returned every account's real first name, gamer name, id and stats to an unauthenticated request; it now requires staff.
  - **Lockout-proof:** `users:grantStaff` is an `internalMutation` (CLI-only, no client can call it), so staff access can always be restored from a terminal: `npx convex run users:grantStaff '{"gamerName":"rerun","adminAccess":true}' --prod`.
  - Verified in a real browser against the dev backend: signed-out shows only the sign-in card, a non-staff account is refused with a reason, a staff account reaches the dashboard, the gated roster query succeeds with the stored actor, and sign-out returns to the gate. Server-side matched pairs confirm a non-staff account is refused, a non-staff account cannot grant itself professor, the old no-actor call shape is rejected outright, and staff succeeds.

---

## [08-22-2026-1] - August 22, 2026

### Added
- **New accounts get Class Pages access automatically.** Registration now sets `privateAccess: true`, so HOS-190 students see the Italy itinerary, route map and trip essentials without the professor granting each account by hand. Existing accounts are unchanged and are still granted individually in admin. (`register` is the only place the code inserts a user, and the field was already optional in the schema, so there is no migration.)

### Fixed
- **Private pages are now read-many, write-curator-only — the access default had silently handed out edit rights.** These pages are reference material: nothing is filled in, `index.html` calls only `list`/`get`, `admin.html` does not touch them, and the sole writer in the codebase is the terminal script `scripts/push-private-page.mjs`. But a Convex mutation is a public HTTP endpoint whether or not a UI button exists for it, and `privatePages:set` was gated on the *same* flag as reading — so defaulting new accounts to `privateAccess` also let anyone who registered on the public site overwrite the itinerary and the emergency-contact page.
  - Write now requires the **curator account**, identified by the `CURATOR_USER_ID` Convex environment variable, and **fails closed** if that variable is unset.
  - ⚠️ **Deliberately not keyed on any users-table flag.** `users:setAdminAccess`, `users:setPrivateAccess` and `users:toggleProf` verify that the *target* account exists but never check who is calling — they back the admin dashboard's checkboxes and `admin.html` has no sign-in — and `users:getAllStudents` is open, so every userId is enumerable. A flag-based gate would have been self-grantable in one extra API call (`register` → `setAdminAccess(self)` → `set`). An environment variable is not reachable from any client.
  - Verified as a matched pair on the dev deployment: an account **holding `adminAccess`** is refused, the **curator** succeeds.

---

## [08-19-2026-1] - August 19, 2026

### Added
- **Every class page now says how fresh it is.** Offline, a cached page was pixel-identical to a live one — a student abroad with no signal had no way to tell whether they were reading current information or a copy saved weeks ago. That gap mattered the moment the itinerary was replaced (below): a device that last synced before Aug 19 still held the old hotel and the old phone number, and said nothing about it.
  - **Overlay banner, outside the iframe so it is identical on every page:** green *"✓ Up to date, just checked · info last revised &lt;date&gt;"* when the page came from the network; amber *"⚠️ OFFLINE COPY saved on this device &lt;date&gt; · info last revised &lt;date&gt; — reconnect and reopen to check for a newer version"* when served from cache.
  - **Two different dates, deliberately:** when the CONTENT was last revised (from Convex `updatedAt`) and when THIS DEVICE last pulled it. Only the pair answers "is what I'm looking at current?"
  - **"Info as of &lt;date&gt;" on the home-screen card**, so freshness is visible before opening anything — the thing students can be told to check.
  - `privatePages:list` now returns `updatedAt`. Additive on purpose: `get` still returns a bare HTML string, so app shells cached before this release keep working.

### Changed
- **HOS-190 Italy pages rebuilt from the replacement itinerary** (`2026 Study Abroad Italy CIC FINAL 8.18.26.docx`, which superseded the Aug 10 version). Two of the four hotel bases changed, along with their contact details, and four days were reshuffled; several venues gained named suppliers, and departure times, flight terminals and the Rome running order were updated. **The specifics are deliberately not repeated here — this repo is public.** The pages themselves are the record: `hos190-italy`, `hos190-map`, `hos190-trip-info` in Convex `privatePages`, sourced from the docx named above.
- **Each page footer now names the exact source file(s) its data came from**, plus the update date — so "which revision is this from?" is answered by the page itself rather than by memory.

---

## [08-13-2026-6] - August 13, 2026

### Added
- **The page moves now.** Measured the reference first (melyssagriffin.com's entire "alive" quality is one silent `autoplay muted loop playsinline` video and *zero* CSS animations), then applied the recipe:
  - **🔴 LIVE newsroom wall** on the home screen — five remote-interview monitors ("The desk is on. The desk is always on."), one per cast member, each a silent looping video with a lower-third name plate (WRONGSTON · Senior Correspondent, Corrections …). Built from the existing character loops; the planned Higgsfield interview batch replaces the files, not the code. Videos are `preload="none"` + poster and **play only while on screen** (IntersectionObserver) — zero cost until scrolled to, paused when scrolled away, posters-only under `prefers-reduced-motion`, horizontal scroll strip on phones.
  - **Cast idle-sway** — hero cutouts and the welcome-card popper gently bob on staggered cycles. Animates the independent `translate` property so the inline tilt/mirror transforms are untouched.
  - Newsroom-wall posters added to the SW precache so monitors show a frame offline; the loops themselves stay runtime-cached (offline gate: PASS before ship).

---

## [08-13-2026-5] - August 13, 2026

### Changed
- **The header cast no longer disappears on phones.** It used to be hidden outright below 768px, leaving a bare title bar. Now **one character per side stays visible at every width**, scaling down smoothly (`clamp(76px, 15.5vw, 176px)`) rather than switching off — the inner pair joins once there's room for four at 860px. Verified from 320px to 1180px.
- Horizontal placement moved from percentage offsets into `calc()` driven by the **measured** transparent gutter (`--lf`/`--ar` per character), so the figure hugs the screen edge at any size instead of the empty margin doing it. Mirroring a character moves its gutter to the opposite edge, so the same measurement serves both sides.

---

## [08-13-2026-4] - August 13, 2026

### Fixed
- **The welcome card's character was sitting on top of the heading.** Three separate causes, each found by measuring rather than eyeballing:
  1. **Layout was against the image box, not the character.** A canvas alpha scan of the cutouts shows the figure occupies only **35–47% of the image width** in three of four assets (Alex is the exception at 97%), centred with large transparent margins. So a 200px-tall element is ~359px wide while the visible body is ~126–170px — the reserved text gutter was measuring the wrong thing and the "overlap" was mostly empty pixels. Measured bounds are now recorded in `CUTOUT_BOX` with a `cutoutMetrics()` helper, and every placement (card, spacer width, vertical anchor) is computed from the **visible body**. Re-measure if art is replaced; the procedure is in the code comment.
  2. **Tailwind's `p-6` was silently overriding the card's `padding-top`.** The CDN injects its utilities after the inline `<style>` block, so the shorthand won and collapsed the character's clearance. The `pop-frame` variant no longer carries `p-6`; all padding is declared in the rule, with a comment saying why.
  3. **The vertical anchor added the top transparent margin**, pushing the body exactly that far below the padding edge and into the heading — a consistent 12px overlap. The visible bottom is simply the element height; the offset is now `padding − elementHeight`.
- **Channel strip broke at phone width** — the enlarged desktop layout forced the title to wrap one character per line. Below 520px the thumbnail drops to 108px, the third line is hidden, and the CTA tightens; the row is 101px on phone versus 118px on desktop.

---

## [08-13-2026-3] - August 13, 2026

### Added
- **`scripts/verify-offline.mjs` — the Italy trip's offline guarantee, as a runnable check.** Drives a real browser against production: one online visit, then airplane mode, then reopen, and asserts the IMG emergency number **and** the insurance policy reference are actually readable. Exits non-zero on failure, so it can gate a pre-departure check. Run before fall term and again before Sept 1.
- **The check is proven capable of failing.** Per the cross-project proposal that a check never shown to fail is not evidence, it was run as a matched pair: against a copy of the site with the service-worker registration deleted it returns **RESULT: FAIL** (`net::ERR_INTERNET_DISCONNECTED`, shell never boots); against the real build it returns **RESULT: PASS**. The negative-control procedure is documented in the file header so the next session can repeat it rather than trust it.
  - Worth recording: the earlier ad-hoc offline script **hung** instead of reporting failure when offline support was absent — an uncaught navigation error. A check that hangs on failure is nearly as bad as one that passes; the committed version catches it and reports FAIL cleanly.

---

## [08-13-2026-2] - August 13, 2026

### Fixed
- **Divider characters were peering through a mail slot.** The divider was a 54px box with `overflow: hidden` holding an 86px cutout, so every character got letterboxed into a horizontal slit — Leland's read was "looking through slitted portals," which was exactly right. Characters are now shown **whole at full height**, standing on the rule, which passes behind them and breaks around the silhouette. Nothing is clipped.

### Changed
- **Characters now break out of the frame** (the 4Rivers menu-card pattern Leland referenced): the welcome card is a thin accent-bordered `pop-frame` whose cast member rises up and out over the **top border** rather than sitting boxed inside it. Classic-rat theme keeps its original in-card layout.
- **Channel strip sized up ~70%** — thumbnail 96×54 → 168×94, three lines of text, and a real orange WATCH pill; the row went from 70px to 118px tall. Big enough to read as a proper link, still nowhere near the original billboard.

---

## [08-13-2026-1] - August 13, 2026

### Changed
- **Design refresh — the shell now looks 2026, not 2003.** Verdict was "plain, dry, 90s-2000s vibe." Rather than guess, I drove Playwright to the five reference sites (4rsmokehouse, melyssagriffin, airbnb, FreshBooks, Mint), screenshotted them, and **read their computed CSS off the live DOM** — which corrected two assumptions worth recording:
  - Modern is **not** bigger corners. Measured radii cluster at **4–16px** (Airbnb 4/8/12, FreshBooks 8/4/16), so the radius scale went to 10/14/18px rather than the 24px that was proposed.
  - Modern **is** much bigger type. Measured display headings run **48–60px** (FreshBooks h2 48, Mint h1 60) against our 20px section headings — that gap was the single biggest dated signal.
  - Elevation is soft and layered: adopted Airbnb's exact two-layer recipe (`0 1px 2px rgba(0,0,0,.08), 0 4px 12px rgba(0,0,0,.05)`).
- **Full-bleed layered hero** replaces the flat title bar: multi-stop mesh gradient (the melyssagriffin pattern), light blooms, a curved bottom edge, display type at up to 52px, and the cast standing on the curve at full size.
- **Sections separate by colour field, not hairlines** — four alternating bands (white / cream / lavender), each full-bleed with the content column inside, plus doubled vertical rhythm. Bands are defined for light AND dark mode.
- **Display-scale section titles with real subheads** ("Pick your kitchen", "Class pages", "How do you want to study?"). Body and question text are untouched — study readability was never the problem.
- The greeter cutout no longer sits in a glowing white rectangle: transparent art now uses a `drop-shadow` silhouette glow over a soft organic field (a `box-shadow` on a cutout lights up the empty box around it).
- Design tokens (`--r-*`, `--e-*`, `--band-*`, `--ease`) are now a real system rather than per-component values.

### Fixed
- Re-ingested the cast cutouts after STK rebuilt them: the previous PNGs carried an un-keyed green screen under an opaque alpha channel. Now premultiplied and correctly keyed.

---

## [08-12-2026-2] - August 12, 2026

### Fixed
- **Sasha was unreachable; Holly answered every correct question.** A correct answer set the chef state to `celebrate`, which mapped to the Snarky cast's celebration slot — so Holly (engagement) fronted routine scoring and Sasha (scoring) never appeared. Correct answers are now **Sasha**, shown at her native mark size rather than blown up to fill the character panel; **Holly is reserved for celebration EVENTS** (every 5th correct in a row), which is what "engagement is her engine" actually means. The override clears on the next question.

### Added
- **The rest of the cast is wired.** Holly fronts Class Overview and presents badges; Gaspard flanks the Recipes header; Chad works the live-test timer bar (visual only — live tests stay silent).
- **Badge snark pass.** Badge headlines rotate through Holly's presentation voice ("This just in.", "Breaking: you did a thing.", "Trending. Internally.") while badge names and descriptions stay straight — the achievement still reads as an achievement.
- **The header is a crowded news desk.** Four cast cutouts flank the title, two per side, at odd angles and different sizes (hidden on narrow phones where there's no room).
- **Random section dividers.** Cutouts peek in at section breaks — tilted, deliberately off-centre, alternating sides, and **shuffled once per app load** so the page never looks the same twice while staying stable as you scroll.
- Transparent cutout assets (`avatar-{wrongston,holly,gaspard,alex}`), precached by the service worker.

### Changed
- **The bouncing greeter is a character, not a building.** The home hero used the studio plate, which looked like an earthquake when it bounced; it now uses a cast cutout, picked fresh each load.
- **The channel front door is a strip, not a billboard** — 70px tall inline row (thumbnail + episode title + WATCH) instead of the full-width 380px panel, which read as an advertisement.

---

## [08-12-2026-1] - August 12, 2026

### Added
- **Snarky Test Kitchen cast — the app has two casts now.** A `THEMES` registry (`classic` = the original rat, unchanged; `snarky` = the Snarky AI News: Test Kitchen crew) drives per-state art, names, lines and audio. **Characters are data, not code** — adding a cast member is a row in the registry, not a component. Default is Snarky; the classic rat is one tap away under **Cast:** in the account menu (persisted to `chefKitchenSkin`).
  - **Q&A is the main stage.** Wrong answers bring **Wrongston** (5 stills + a motion loop, rotating) with his own rotating lines ("I have written about this extensively."); correct answers bring **Sasha**; hints bring **Diane**; idle rotates the desk. **Variety is enforced by design** — art and lines rotate via a counter so consecutive events never repeat, because the real usage pattern is re-running the whole question bank.
  - **Snark stays in the chrome — question text, options and explanations are untouched.** This preps a real credential.
  - **Sound: ON by default**, toggle in the account menu (`chefKitchenSound`), rotating stingers on correct answers and celebrations, and Wrongston stings on ~1 in 3 wrong answers (every miss would nag during a long study run). **Audio auto-mutes for the whole duration of a professor-run live test.** iOS unlocks audio on the first tap, which answering a question provides.
  - **Identity:** login hero, account avatar, favicon and PWA icons follow the cast.
  - Assets (56 files, 2.2MB of the 6MB cap) delivered by the STK session and reviewed here: dimensions, codecs, durations and file sizes all verified against the caps, plus visual review. Stills and identity are precached by the service worker; **loops and audio are deliberately runtime-cached only**, so first load stays lean and offline emergency info keeps priority.

### Fixed
- **PWA manifest icon was broken** — it pointed at `chef-idle.jpg` at the repo root, where no such file exists (the images live in `assets/`). Installed-app icons now use the real 192px and 512px PNGs.

---

## [08-11-2026-2] - August 11, 2026

### Fixed
- **Badge flood.** Crossing several badge thresholds at once (streak + count + category + time-of-day can legitimately stack, and cloud merges can re-cross many) fired 5–10 back-to-back full-screen confetti popups, each demanding a tap. Now **at most 2 badge presentations per answered question**; the rest stay in the persisted queue and drain 2 per subsequent answer (flashcard flips drain too). Verified with a seeded 6-badge queue: 2 show → suppressed → next answer releases exactly 2 more.

### Added
- **Channel front door.** The Snarky AI News: Test Kitchen premiere thumbnail (`assets/snarky/channel-thumbnail-premiere.jpg`, supplied by STK) is now a tap target on the home screen, directly below the welcome card — links to the episode on YouTube in a new tab, with a "▶ WATCH THE PREMIERE" caption bar. Refresh per episode = swap the image + href. Thumbnail added to the SW image precache so the panel renders offline.

---

## [08-11-2026-1] - August 11, 2026

### Added
- **Full offline support** (built for the Sept 1 Italy trip — Trip Essentials is the emergency-contacts page, and "no signal" and "needs the emergency number" are the same moment):
  - **`sw.js` service worker.** Precaches the app shell, `version.js`, all question banks, CDN React/Tailwind (opaque no-cors caching), and UI images (best-effort). Cache name is stamped with `APP_VERSION` — every release starts a fresh cache and deletes old ones, so a stale SW can never pin users to an old version. Navigations and `version.js` stay **network-first** (the update banner keeps winning online); everything else is cache-first with runtime fill. Convex POSTs pass through untouched.
  - **Private pages prefetched to the device.** After a successful `privatePages:list`, every page body is fetched and stored in localStorage (`chefKitchenPrivatePages`, ~33KB for the current three) — no tap required. When offline, the card list and page bodies serve from that cache; an authoritative empty list (access revoked) clears it, and **sign-out clears it** (private content doesn't outlive the session).
  - **Requirement:** one online visit after each release to (re)fill the caches — trip guidance stays "open the app on wifi before you wander."
  - Verified end-to-end headless: online visit → airplane-mode reload → shell boots, Class Pages render, Trip Essentials opens with the IMG emergency number and policy reference visible, itinerary opens too; back online, no regression; sign-out clears the page cache. Previously offline was a total failure both paths (no SW, CDN-dependent shell, uncached bodies).

---

## [08-08-2026-4] - August 8, 2026

### Changed
- **Class Pages moved up the home screen.** The 🔓 Class Pages section (Italy Itinerary, Trip Essentials) now sits directly below the course selector and above the mascot/overall-score card, instead of down past the study-mode grid — trip material is front-and-center on launch.

---

## [08-08-2026-3] - August 8, 2026

### Added
- **Tap the header to share the app — QR code + copy link.** The orange launch-screen banner is now a tap target: tapping anywhere on it (except the Admin pill and account avatar, which keep their own taps) opens a **QR-code popup** ("Scan with any camera to open the app", close via ✕ or tapping outside) and simultaneously copies the public app URL to the clipboard with a temporary "📋 App link copied" toast. A subtle "tap to share" hint sits under the course name. The shared link is the canonical GitHub Pages address (hardcoded, not `window.location`), so it works from an installed home-screen PWA where there's no URL bar — scan in person, or paste into a text. QR generated fully offline via an inlined `qrcode-generator` v1.4.4 (MIT, ~20KB); clipboard uses the async API with a `textarea`/`execCommand` fallback for older WebViews. Verified headless: the rendered QR machine-decodes to exactly the public URL.
- **`feature-flow` skill** (`.claude/skills/feature-flow/`) — the end-to-end branch → verify → commit → PR → merge → Convex/Pages deploy workflow, adapted from the FlooringXP/Scheduler skills.

---

## [08-08-2026-2] - August 8, 2026

### Added
- **Class Pages on the home screen.** The floating HOS-190 pill is gone; private pages now render as native mode-cards in a "🔓 Class Pages" section (icon, title, blurb per page), fed by a new `privatePages:list` query that returns metadata only for authorized users (`isProf` or `privateAccess`) and `[]` for everyone else. Tapping a card fetches the page and opens the full-screen viewer.
- **Second private page: 🧳 Trip Essentials** (`hos190-trip-info`) — emergency/insurance numbers (iNext via CIEE), hotels with tap-to-dial, airport/baggage rules, instructor contacts, key dates and grading. Content lives only in Convex, like the itinerary.
- **Admin checkboxes for access control.** The student detail modal now has "🇮🇹 Class Pages access" (`users:setPrivateAccess`) and "🛠️ Admin link" (`users:setAdminAccess`) checkboxes, with "Pages"/"Admin" badges in the student list. Neither grants professor status nor affects class stats.
- **Gated Admin button.** A "🛠️ Admin" pill in the top-left of the launch screen links to `admin.html`, shown only when the new `users:getAccess` query reports `isProf` or `adminAccess`.
- `privatePages` rows now carry `title`/`icon`/`blurb` for the home-screen buttons; `push-private-page.mjs` accepts them as extra args.
- Verified end-to-end headless (Playwright): buttons render for an authorized account, overlay opens, in-page nav works, regular students get nothing.

---

## [08-08-2026-1] - August 8, 2026

### Added
- **Private pages: `privateAccess` user flag.** The HOS-190 private-page gate (`privatePages:get`/`set`) now accepts `isProf` **or** the new `privateAccess` boolean on the user record — so a regular student account can view/publish private pages without gaining professor/admin rights or being excluded from class stats. Granted via a new **internal** mutation `users:grantPrivateAccess` (Convex CLI only — not callable from the public HTTP API, unlike `toggleProf`). See `PRIVATE-PAGES.md`.

---

## [06-23-2026-3] - June 23, 2026

### Added
- **Recipes — cooked menus now keep an editable meal history, guard against duplicate logging, and take multiple ratings per dish.** Building on the meal-log form:
  - **Cooked-meal events.** Each "I cooked this" press now groups its dishes into one **meal event** (a shared `cookEventId` + `menuId` on the cook-log rows and ratings). New schema fields (additive, no migration) + `by_menu` index; new backend `getMenuMeals` / `getMealEvent` / `updateCookLog` / `updateScore` / `deleteMealEvent`.
  - **Re-cook guard.** If a menu was already cooked, the button reads "🍴 I cooked this again" and tapping it first shows a confirm with the most recent meal (date · people · # dishes) before starting a new log — no accidental duplicates.
  - **Cooked-meal dates list.** The menu shows "Cooked N times" with each meal (date · people · dishes · notes) as a tappable row.
  - **Editable meal view.** Tap a meal to open it: edit the date, people, and notes (applied across all its dishes), and per dish **view/add/edit/delete ratings** — then "Delete this cooked-meal record" removes the whole event (entries + its ratings).
  - **Multiple ratings per dish.** The cook form's per-dish rating is now a list with "+ add another rating" (score + who), so each diner gets their own score instead of cramming several names into one. Same multi-rating editing in the meal view.
  - Verified end-to-end in-app (2 ratings on one dish, re-cook confirm, editable meal view) and via backend (create → edit → delete round-trip); test data cleaned up; zero console errors.

---

## [06-23-2026-2] - June 23, 2026

### Changed
- **Recipes — "I cooked this" now opens a meal-log form instead of a dead-end one-tap log.** Tapping it on a menu used to silently log each dish (with the menu headcount) and just show a confirmation — no way to set the date/people or record how it went. It now opens a **Log this meal** form: date (default today), people (default the menu's headcount), notes, and an optional **per-dish rating** (1–10 + who rated it, with diner-name type-ahead). Saving writes a cook-log entry for every dish *and* a diner rating for any dish you scored, in one step. The confirmation points you to tap any dish to view or edit its full history (ratings + meals-cooked already live on each recipe's detail screen, reachable from the now-tappable menu rows). Verified end-to-end in-app (log + rating persisted), zero console errors.

---

## [06-23-2026-1] - June 23, 2026

### Fixed
- **Recipes — "+ New menu" no longer fails with "Could not create menu: Server Error".** The button creates a menu with no recipe yet, so the client sent `recipeId: null` — but Convex's `v.optional(v.id("recipes"))` validator rejects `null` (it accepts the id or *absent*, not null), which surfaced as a server error. (Creating a menu via "Add to a menu" from a recipe worked because it sends a real id.) Fixed both ends: the client now **omits** `recipeId` when there isn't one, and `createMenu` accepts `null` defensively (`v.union(v.id("recipes"), v.null())`) so no caller can trip it again. Verified the "+ New menu" flow creates and opens a menu with zero console errors.

---

## [06-17-2026-10] - June 17, 2026

### Fixed
- **Recipes — ingredient quantities can no longer be stored as ugly raw decimals.** An imported recipe (Korean Street Toast) had its 2nd ingredient as `0.33333334326744 cup julienned carrot` — a single-precision float of ⅓ that leaked in (the AI import emitted a decimal for the fraction). Now the **single server-side normalizer** (`normalizeIngredient`, which every create/update/import passes through) tidies each quantity: integers and simple/mixed fractions (`1/3`, `1 1/2`) are kept, and any ugly decimal is snapped to a clean cooking fraction (`0.33333334326744 → 1/3`, `0.6667 → 2/3`) or, failing that, rounded to 2 decimals. Mirrored in the client so the review-before-save editor shows the same tidy value. A one-time `repairIngredients` pass cleaned existing data — **41 recipes fixed**, and a full scan confirms zero raw-float quantities remain. Verified the carrot now reads `1/3 cup`; page loads clean.

---

## [06-17-2026-9] - June 17, 2026

### Added
- **Recipes — paste-text import can now grab the recipe photo(s) too.** When you copy a whole web page, the clipboard's HTML flavor still contains the `<img>` URLs even though the textarea only shows text. Pasting into "Paste recipe text" now reads that HTML, extracts the page's candidate images (filtering out logos, icons, sprites, tracking pixels, and tiny images; picking the largest from `srcset`), and shows them as **tap-to-select thumbnails** under the box. The ones you pick are fetched + stored server-side as the recipe's cover (reuses the URL-import image fetcher with its Googlebot retry, so it usually works even when the page itself is bot-blocked). New `recipes:storeImagesFromUrls` action; best-effort — if an image can't be fetched the recipe still imports. Verified: image-URL extraction filters correctly, the picker appears on paste, and the flow reaches the review editor; zero console errors.

---

## [06-17-2026-8] - June 17, 2026

### Added
- **Recipes — "Paste recipe text" import (the no-photos escape hatch for bot-blocked sites).** For sites that can't be fetched server-side (allrecipes and other Cloudflare-protected pages), you no longer have to take several careful screenshots. The import panel now has a **Paste recipe text** box: open the recipe in your own browser (which already loaded past the bot check), **Select All (⌘/Ctrl+A) → Copy → Paste** the whole page — ads and all — and the AI extracts just the recipe, skipping ads/nav/life-story. Wires the existing server-side `recipes:importRecipeFromText` action (which also classifies non-recipes) into the UI; result opens in the same review-before-save editor as URL/photo import, preserving the source URL if you also pasted the link. Verified end-to-end: 9 KB of messy full-page text → clean recipe (title, servings, 10 ingredients, 10 steps); UI smoke-tested, zero console errors.

---

## [06-17-2026-7] - June 17, 2026

### Fixed
- **Recipes — URL import now explains bot-blocked sites instead of throwing a cryptic code.** Sites behind a Cloudflare JS challenge (allrecipes.com, seriouseats, simplyrecipes, …) can't be read by any server-side fetch — they return codes like 403/406/460, or even a 200 whose body is a "Just a moment…" challenge page. Before, a 406 fell straight through to a raw "Could not fetch the page (HTTP 406)" (it wasn't even in the Googlebot-retry list). Now URL import: (1) retries as Googlebot on a broader set of block codes (401/403/406/412/429/451/460/503); (2) **detects challenge/interstitial pages** so it never feeds one to the AI and invents a bogus recipe; and (3) returns a **clear, actionable message** — e.g. *"allrecipes.com blocks automated import (bot protection)… Use 'Scan a recipe photo' below — screenshot the recipe — or copy the recipe text and paste it."* The photo-import and paste options are right there in the same panel. Verified: allrecipes returns the friendly message; a JSON-LD site (budgetbytes) still imports normally.

---

## [06-17-2026-6] - June 17, 2026

### Fixed
- **Recipes — a shopping trip now inherits the "have" marks from its menus.** A trip kept its own grocery state (`"trip:<id>"`), separate from each menu's (`"menu:<id>"`), so items you'd already marked "have" on a menu reappeared on the trip's list — e.g. a one-menu trip for a menu with 6 items marked "have" showed all 8 to buy. Now when a trip loads, "have" is **OR'd in from every member menu** (check-off and notes stay the trip's own, since they're per shopping run). A one-menu trip mirrors that menu exactly; a multi-menu trip treats an item as "have" if you marked it on any included menu. Re-inherits when you add/remove a menu from the trip. Verified: a trip with just Mon dinner now reads "2 to buy • 6 already have," zero console errors.

---

## [06-17-2026-5] - June 17, 2026

### Added
- **Recipes — Shopping trips: combine several menus into one grocery run (Meal-Planning Phase 3).** When you're shopping for a few specific meals — not your whole multi-week plan — a **trip** combines a **chosen subset of menus** into a single grocery list. New "🧺 Shopping trips" entry on the Menus screen; a **New-trip builder asks which menus to include** (checkboxes — never assumes all; "Create trip" is disabled until you pick at least one). The combined list **sums each ingredient across the chosen menus, with each menu contributing its OWN headcount-scaled amount** (the same recipe on two menus = two batches, summed), and every line shows where it came from (`from: Mon dinner, Tue lunch`). Carries over the dual-unit display (pounds beside grams), grocery sections, have/need toggle, in-store check-off (persisted separately per trip), per-item notes, and share/export. You can add/remove menus from a trip and rename/delete it.
  - Backend: `shoppingTrips` table (already in schema) wired up — `createShoppingTrip` / `getMyShoppingTrips` / `getShoppingTrip` / `updateShoppingTrip` / `deleteShoppingTrip`; grocery state reuses the existing `groceryItems` table keyed `"trip:<id>"`. The grocery combiner was refactored into shared `accumulateGroceries` + `finalizeGroceries` so per-menu and multi-menu lists use identical math/parsing.
  - Verified in-app: a trip across two menus (each "for 5", recipes serving 1/3/etc.) summed correctly with per-menu provenance and dual units, zero console errors.

---

## [06-17-2026-4] - June 17, 2026

### Fixed
- **Recipes — Back from a recipe returns to where you opened it.** Opening a recipe from inside a menu and hitting Back always dropped you on the recipe list, losing your place. The detail screen now **remembers its origin** (`detailFrom`): open a recipe from the list → Back goes to the list ("Back to recipes"); open it from a menu → Back goes to that menu ("Back to menu"). The label updates to match. Verified both paths in-app, zero console errors.

---

## [06-17-2026-3] - June 17, 2026

### Fixed
- **Recipes — tapping a recipe inside a menu now opens it.** On the menu detail screen, the recipe rows looked tappable but only opened the recipe if it happened to be in the already-loaded library list — otherwise the tap silently did nothing, forcing you to back out to "My Recipes" and find it by hand. The **whole row (cover + name) is now a button**, and a new `openRecipeById` helper opens the loaded copy when available, otherwise **fetches the full recipe from the server** — so it always works, including recipes not yet loaded. Verified in-app, zero console errors.

---

## [06-17-2026-2] - June 17, 2026

### Added
- **Recipes — metric weights now show a US (pounds/ounces) reading right beside them, everywhere.** Most imported recipes carry weights in grams (the "On Cooking" metric column), so a scaled grocery total read like "1.25 kg to buy" — not friendly for a US cook. Every **weight in grams/kg now appends a US equivalent** in parentheses: `750 g (≈1.7 lb)`, `1.25 kg (≈2.8 lb)`, `190 g (≈6.7 oz)` (oz under a pound, decimal lb above). Done at the single weight renderer (`renderMetricWt`) plus the recipe-detail ingredient path, so it flows through the **recipe detail (scaled and unscaled), the grocery list (both the "to buy" total and the per-recipe reference), and the "already have" list**. US-native weights (lb/oz) are left alone — no grams added — and **volume is untouched** (fluid ounces / ml / cups stay as written, by request). Verified in-app, zero console errors: Mon dinner (purée serves 3 → menu 5) shows `1.25 kg (≈2.8 lb) to buy · per recipe: 750 g (≈1.7 lb)`, and the recipe detail lists `750 g (≈1.7 lb)`, `225 g (≈7.9 oz)`, etc.

---

## [06-17-2026-1] - June 17, 2026

### Changed
- **Recipes — serving size is now fully separated from menus, and the grocery list distinguishes a recipe's *portion count* from a *volume yield*.** Investigating the confusing menu-scaling behavior surfaced the real root cause: a recipe's free-text yield mixes two incompatible meanings, and the scaler treated them the same. Of 282 imported recipes, **163 state a portion count** (`"4 servings"`, `"6 crêpes"`, `"2 each"`), **103 state a volume/weight yield** (`"1 quart"`, `"14 lb."`, `"24 fl oz"` — the stocks/sauces/soups), and **16 are blank**. The old code grabbed the first number from *any* of these, so a sauce that "makes 1 quart" was read as "serves 1" and scaled 5× for 5 people.
  - **New `parseHeadcountBase`** powers all menu math: it returns a serving count **only** for portion-count yields and **null** for volume/weight yields and blanks. So portion-count recipes scale by the menu's headcount, while volume yields and no-serving recipes are shown at **single batch (not scaled)** — never silently mis-multiplied. (The recipe-detail batch scaler is unchanged — doubling a "1 quart" sauce on its own screen is still fine.)
  - **A menu never edits a recipe's serving size.** The inline "serves [ ]" editors on the menu detail and inside the grocery warning (added 06-16) are **removed** — a recipe's serving size lives only on its recipe screen. The menu now shows it **read-only** (`serves 4 → scales to 6`, or `⚠️ makes 2 quarts • single batch (not scaled)`, or `no serving size`).
  - **Every grocery line shows both numbers, never one alone:** the scaled **"to buy"** total and the **"(per recipe: …)"** reference (e.g. `Shallots 25 g to buy · (per recipe: 5 g)`); unscalable lines read `… · single batch (not scaled)`. The header reads "scaled for N" only when something actually scaled, else "for N (single batch)".
  - Verified in-app (localhost, zero console errors): Mon lunch (zucchini serves 1 → menu 5) scales every line ×5 with both amounts shown including ranges (`30–40 oz to buy · (per recipe: 6-8 oz)`); a volume-yield menu (Barbecue Sauce "2 quarts", target 8) shows the read-only single-batch banner and unscaled lines.

---

## [06-16-2026-13] - June 16, 2026

### Fixed
- **Recipes — menu scaling no longer dead-ends on recipes that lack a serving size.** Most imported recipes don't state how many they serve, so "Cooking for N" had no base to scale them from and just showed a warning you couldn't act on without leaving the screen — making the headcount feature look broken. The grocery list's warning is now an **inline fixer**: it lists each recipe missing a serving size with a **"serves [ ]"** box right there — type how many it makes as written and it **rescales on the spot** (and remembers it on the recipe). Verified: a menu scaled to 5 with a no-serving-size recipe → set "serves 4" in the banner → warning clears and the list rescales, zero console errors. (Owned recipes only; a global recipe still says "Customize to set.")

---

## [06-16-2026-12] - June 16, 2026

### Fixed
- **Recipes — ingredient quantities are now always structured (so scaling works everywhere), and existing data was repaired.** The importer/parser only pulled out a quantity when a *known unit* followed it, so count-style lines like `"3 zucchini"` (number, no unit) dumped the amount into the item text with an empty qty — meaning that ingredient never scaled, in the per-recipe scaler or the grocery list. Now **every quantity is parsed into the structured field** with a consistent unit on every line:
  - A leading amount is pulled out of the item text even with no unit (`"3 zucchini"` → qty `3`). **Unicode fractions** (`½`, `1 ½`) and **ranges** (`6-8 oz`, `2-3`) are handled.
  - **Counted items with no measure unit get `EA`** (`3 EA zucchini`); **no-quantity seasonings get `TT`** (to taste) — e.g. `"salt and pepper to taste"` and bare `"kosher salt"`. The unit dropdown now offers **EA**/**TT**.
  - Fixed in the single server-side normalizer that **every** create/update/import passes through, and mirrored in the front-end editor parser so the review screen shows the same.
- **Repaired all existing recipes.** A one-time migration (`recipes:repairIngredients`, idempotent) re-normalized every recipe — **282 recipes fixed** — so the hundreds already imported now scale correctly. Verified: the Keller zucchini recipe now reads `3 EA zucchini`, `6-8 oz canola oil`, `kosher salt → TT`, and scales properly.

---

## [06-16-2026-11] - June 16, 2026

### Fixed
- **Recipes — grocery list now scales ingredients whose amount is in the item text, and recipes with no serving size can be scaled.** Two issues made a recipe show "3 zucchini" even after scaling a menu up:
  1. Some imported ingredients carry the amount inside the item text (`"3 zucchini, green and/or goldbar"`) with no structured qty — so there was no number to scale or combine. The grocery aggregator now **extracts a leading quantity (and unit) from the item text** when no structured qty exists, so "3 zucchini" scales and combines like a real amount (and "3 zucchini" + "2 zucchini" merge).
  2. A recipe with **no serving size** has no base for the scaler, so the menu headcount couldn't apply. The menu screen now shows an **editable "serves N"** on each recipe (owned recipes save in place; globals are read-only) — set it and the menu scales that recipe. The grocery list also shows a **⚠️ "not scaled (no serving size set)"** note listing any such recipes.
  - Verified: a recipe with no servings + `"3 zucchini"` in the item text, set to serves 1 in a menu scaled to 5 → garlic 2 clove → 10 clove, zucchini → 15, with the original amounts shown beside them.

---

## [06-16-2026-10] - June 16, 2026

### Added
- **Recipes — grocery list shows scaled + original quantities.** When a menu is scaled to a headcount, each grocery line now shows the scaled amount **and** the original recipe total beside it (e.g. `1 qt · recipe: 2 cup`, `2 lb · recipe: 1 lb`), so you can weigh the mathematical conversion against real-world judgment and adjust. Only shows the "recipe:" part when a scale is applied and the two differ.

---

## [06-16-2026-9] - June 16, 2026

### Fixed
- **Recipes — stale "Added to {menu}" message on other recipes.** The add-to-menu confirmation reused a shared state that wasn't cleared when opening a different recipe, so an untouched recipe could show "Added to X" left over from the previous one. Opening a recipe now resets that message (and closes the add-to-menu picker / clears the new-menu field). Verified: confirmation shows on the recipe you added, and a freshly opened recipe shows nothing.

---

## [06-16-2026-8] - June 16, 2026

### Added
- **Recipes — Meal planning, Phase 1: menus + smart grocery list.** A new **🍽️ Menus & grocery lists** section in Recipes lets you plan a meal end-to-end:
  - **Build a menu** — open any recipe → **🍽️ Add to a menu** (create a new one or add to an existing). Menus list shows recipe count, cover, headcount, and date.
  - **Menu detail** — rename inline, **scale the whole menu to a headcount** (👥 "Cooking for N" rescales every recipe via the conversion-factor scaler), see/remove recipes, and **🍴 I cooked this** logs every dish to the cook log in one tap (date + diners).
  - **Smart grocery list** — combines every recipe's ingredients into one list, **summing like quantities** (with the kitchen-unit conversions/compound measures from the serving scaler) and **grouping by store section** (Produce, Meat, Seafood, Dairy, Dry Goods, Spices, Canned & Condiments, Beverages, Frozen). Each line has **"Have it"** (pantry check — moves it to an "already have" group), an **in-store check-off**, and a **personal note** ("1 jar", brand, size). **⬆️ Share** exports the list (native share / clipboard), and "uncheck all" starts a fresh shopping run.
  - Backend: new `menus` + `groceryItems` tables and `convex/menus.ts` (menu CRUD + per-item grocery state). Grocery state is keyed by list so it persists per menu. Verified end-to-end in-browser (build menu → 2 recipes → scale → grocery list with sections, have-it, notes), zero console errors. Deployed to prod + dev.
  - Coming next: mise en place prep flow (Phase 2) and combined multi-menu shopping trips (Phase 3).

---

## [06-16-2026-7] - June 16, 2026

### Fixed
- **Recipes — "Save failed: server error" when editing a recipe that has tips/notes.** The editor's save always sends a `notes` field, but `updateRecipe`'s argument validator didn't list it, and Convex strictly rejects unknown args — so editing any recipe with notes (e.g. one imported with tips, or after adding a photo to it) failed with a server error. Added `notes` to `updateRecipe`. Backend-only fix (deployed to prod) — no app update needed to save again. Verified: update-with-notes now succeeds.

### Added
- **Recipes — paste an image to scan a recipe (not just to set a cover).** The import panel's photo scanner now has a **📋 Paste** option (and **⌘/Ctrl+V** while the panel is open): paste a copied recipe image — a screenshot, a card, a cookbook page — and it stages as a page, then **Parse recipe** turns it into a recipe (combines with any other staged pages). Complements the editor's cover-image paste (06-16-2026-5). Verified in-browser: a pasted image staged as a page and the Parse button appeared, zero console errors.

---

## [06-16-2026-6] - June 16, 2026

### Added
- **Recipes — URL imports now capture the cover photo automatically.** URL import used to discard the page's image, leaving recipes photo-less. Now the import grabs the recipe image (`schema.org` JSON-LD `image`, falling back to `og:image`/`twitter:image`), **downloads and stores it server-side** (CORS-free, with the same Googlebot retry for blocked image CDNs), and pre-fills it as the cover in the review editor. Best-effort: if the page exposes no usable image (e.g. masterclass.com SSRs a broken `og:image` stub for non-JS clients) or the fetch is blocked, the recipe still imports without a cover and you can **📋 Paste** or "+ Photo" one in. Verified: budgetbytes (JSON-LD) now imports with its cover stored to Convex; masterclass degrades cleanly to no-cover. Deployed to prod + dev.

---

## [06-16-2026-5] - June 16, 2026

### Added
- **Recipes — paste an image into the editor.** You can now add a recipe photo by **pasting a copied image** — handy when an import didn't grab a photo and you found one yourself. In the editor's Photos row there's a **📋 Paste** tile (uses the clipboard), and **⌘/Ctrl+V anywhere in the editor** pastes a copied image too. Pasted images go through the same ≤1080px downscale + upload as the "+ Photo" picker. Also: the editor's "+ Photo" no longer forces the camera, so you can pick a saved image from your library on mobile. Verified in-browser: both the Paste button and ⌘/Ctrl+V added the copied image with zero console errors. (Front-end only — no backend change.)

---

## [06-16-2026-4] - June 16, 2026

### Added
- **Recipes — tips now captured on JSON-LD URL imports too.** URL imports that read a site's `schema.org/Recipe` markup get the core recipe for free, but tips/variations/storage live in the article body, not the structured data. Those imports now also run a **quick tips-only AI pass** over the page text and fill the recipe's **Tips & Notes** — so every import path (JSON-LD URL, AI-fallback URL, photo, Notes) captures tips. Best-effort and resilient: if the key is missing or the pass errors, the free JSON-LD recipe still imports (just without notes). Verified on a budgetbytes recipe (`method: json-ld`): core recipe imported free **and** its brining tip + "Budget-Saving Tips" section were captured into notes. Deployed to prod + dev.

---

## [06-16-2026-3] - June 16, 2026

### Added
- **Recipes — tips & notes are now captured and stored.** Recipe pages often have a "3 Tips for…", Variations, Storage/Make-Ahead, or chef's-notes section that the importer used to throw away. Recipes now have a **recipe-level `notes` field** (shared with everyone, distinct from your private "My Notes"). AI imports — **URL** (AI fallback), **photo**, and **Notes** — now extract all that supplementary info into it; the prompt was changed to *keep* tips/variations/storage/serving suggestions instead of discarding them. Shows as a **Tips & Notes** box in the editor (review-before-save / editable) and a **💡 Tips & Notes** section on the recipe detail screen.
  - Schema: added `notes` to the `recipes` table + `recipeFields` (optional, backward-compatible — existing recipes simply have none). Verified on the masterclass Keller zucchini article: the full "3 Tips for Perfectly Roasted Zucchini" plus the Vierge-sauce make-ahead tip and chef's note were captured, populated the editor, and rendered on the detail screen with zero console errors. Deployed to prod + dev.
  - Note: at this version, **JSON-LD** URL imports (the free path) still only carried structured-data fields — resolved in **06-16-2026-4** below, where they also run a tips pass.

---

## [06-16-2026-2] - June 16, 2026

### Fixed
- **Recipes — URL import now works on sites that block scrapers (e.g. masterclass.com).** Many publishers return **HTTP 403/429** to a generic fetch but still serve the full page to **Googlebot** for SEO. URL import now retries blocked fetches with a Googlebot user-agent before giving up, so those pages import normally instead of erroring. Future-proofs the whole class of "blocks scrapers" sites — refactored the fetch into a reusable `fetchPageHtml()` helper (browser UA → Googlebot retry on 403/429/451/503). Verified live on the previously-failing masterclass Thomas Keller zucchini article: now imports the title, 10 ingredients (incl. the Vierge sauce), and 9 steps. Deployed to prod + dev.

---

## [06-16-2026-1] - June 16, 2026

### Added
- **Recipes — multi-page photo import.** A recipe that spans several cookbook pages can now be scanned as **one recipe**. The import panel's photo section now **stages pages**: **📸 Take photo** (one page at a time — snap, then "Add page") and **🖼 Choose photo(s)** (multi-select from the library). Staged pages show as numbered thumbnails (p1, p2…) you can remove. **Parse recipe (N pages)** sends them to Claude vision **in one request**, with instructions that they're consecutive pages of a single recipe — so an ingredient list or step sequence cut off at the bottom of one page is stitched to the top of the next, and repeated headers/footers/page numbers are dropped. Review-before-save as before.
  - Backend: `importRecipeFromPhoto` now accepts `imagesBase64: string[]` (still backward-compatible with the single `imageBase64`); multi-page calls use a higher token budget (4000) for longer recipes. New `MULTIPAGE_PROMPT` appended only when 2+ pages are sent. Single-photo scanning is unchanged.
  - Verified: a synthetic 2-page recipe (title + partial ingredients on p1, remaining ingredients + steps on p2) merged into one recipe — title from p1, all 7 ingredients combined across both pages, steps from p2, "continued" headers dropped; full in-app stage → parse → editor flow with zero console errors. Deployed to prod + dev.

---

## [06-15-2026-15] - June 15, 2026

### Changed
- **Recipes — smarter search + a found-set count.** The recipe search is now **multi-word and prefix-based** instead of a single exact-substring match. The query is split into words and a recipe matches only if **every** word is the start of some word in its searchable text — so `poultry chick` finds a chicken recipe tagged *poultry* (order and adjacency no longer matter), and `cul-112 stock` works even though the tag is hyphenated. Search now also looks at **ingredients and description**, not just title + tags. (Previously, typing a tag plus a word from the title returned nothing.)
- **Recipes — found / total count.** A live count sits under the search box: it reads `554 recipes` normally and `Showing 32 of 554 recipes` once a search or filter is applied — so you always know how much the current criteria matched.
- **Recipes — Clear now clears everything.** The **Clear** link next to the filter chips now resets the **search box too** (not just the filter chips), and it appears whenever a search *or* a filter is active. Verified end-to-end in-browser: `poultry chick` → 32, `cul-112` → 261, `class-material` → 282, no-match shows the empty state, and Clear empties the search field — zero console errors.

### Added
- **Recipes — large library from imports.** The shared `rerun` library now holds **554 recipes**: 147 imported from Safari "Cooking" bookmarks (`from-bookmarks`, most with optimized cover images) and 122 from macOS Notes (`from-notes`). Bookmark recipes came in via deterministic `schema.org/Recipe` JSON-LD where available and hand-structured extraction otherwise (no paid API used).
- **Recipes — CUL-112 reference photos.** The CUL-112 (*On Cooking*) reference recipes now show the **dish photos from the textbook**. Images were extracted from the source PDFs, each candidate visually QA'd to pick a finished/plated shot (rejecting process/"hands-in-a-bowl" steps), then attached to the existing global rows. **125 of 261** CUL-112 recipes got a cover; the rest are sauces, marinades, stocks, and component sub-recipes the textbook doesn't photograph. New backend mutation `recipes:setRecipeImages` (sets a recipe's `imageIds` only — allowed on globals, unlike `updateRecipe`).

---

## [06-15-2026-14] - June 15, 2026

### Fixed
- **Home screen — version no longer hidden behind the account avatar.** Same fix as the recipes screen (06-15-2026-5): added right padding so the version number on the main Chef's Kitchen page sits beside the fixed account avatar instead of under it. (Verified: version right edge 310px vs avatar left 322px — no overlap.)

---

## [06-15-2026-13] - June 15, 2026

### Changed
- **Recipes — image optimization.** Manual photo uploads previously stored the **full-resolution original** (e.g. a multi-MB phone photo) but only ever displayed it at 60–180px. Uploads now **downscale to ≤1080px JPEG** before storing (~150–250KB) — that's the largest size we ever display (the lightbox), so one optimized image serves the thumbnail, detail, and enlarged views. List thumbnails also `loading="lazy"` so a long library doesn't fetch every image at once.

### Added
- **Recipes — tap-to-enlarge.** Tap a recipe photo on the detail screen to view it full-screen; tap anywhere (or ×) to close.

---

## [06-15-2026-12] - June 15, 2026

### Changed
- **Recipes — AI import now uses Claude Haiku 4.5 (cheaper).** URL-import AI fallback and photo import switched from Opus 4.8 to **Haiku 4.5** (`claude-haiku-4-5`) — roughly **80% cheaper per import** (~9¢ → ~1–2¢) with no meaningful quality loss for this structured extraction. (URL import is still free whenever the site publishes `schema.org/Recipe` JSON-LD; the AI model only matters for the JSON-LD-less fallback and for photo import.) Single `IMPORT_MODEL` constant in `convex/recipes.ts` — bump to `claude-sonnet-4-6` for a middle ground if needed. Verified the AI fallback still extracts correctly on Haiku. Deployed to prod + dev.

---

## [06-15-2026-11] - June 15, 2026

### Fixed
- **Recipes — serving scaler: elegant conversions when scaling *down*.** Scaling by an awkward factor (e.g. 6 servings → 5 = ×⅚) used to produce useless amounts like `3 1/3 Tbsp`, `5/8 cup`, and `6 2/3 Tbsp`. The scaler now renders awkward results as **compound measures the way recipes are actually written**: `2 fl oz × ⅚ → 3 Tbsp + 1 tsp`, `5/8 cup → 1/2 cup + 2 Tbsp`, `6 2/3 Tbsp → 6 Tbsp + 2 tsp`. It only uses standard measuring fractions (¼/⅓/½/⅔/¾ cup, whole Tbsp, ¼-tsp increments; lb in ¼ increments or `X lb + Y oz`) — never thirds-of-a-tablespoon or eighths-of-a-cup. Scaling *up* still rolls up cleanly (3 tsp → 1 Tbsp, 4 Tbsp → ¼ cup, 16 oz → 1 lb). Verified with 24 conversion unit tests + in-app down-scaling on a real recipe; zero console errors. (Conversions match the CUL-112 measurements reference.)

---

## [06-15-2026-10] - June 15, 2026

### Added
- **Recipes — Phase R4: import from a photo (Claude vision).** The import panel now has a **📷 Scan a recipe photo** option (camera or photo roll). Snap a recipe card or cookbook page — handwritten or printed — and Claude vision reads it into the editor (title, ingredients, steps, servings, times, tags) for **review before saving** (`sourceType: "photo"`).
  - Client downscales the photo to ≤1568px JPEG before upload (keeps the request small and vision cost low), then calls the new Convex action `importRecipeFromPhoto` (base64 image → Claude vision → structured fields). Shared `callClaude` / `recipeFromAiText` helpers back both URL and photo import. Key stays server-side only.
  - Verified end-to-end: a synthetic recipe card extracted title, all 6 ingredients, 4 steps, and servings exactly; full in-app scan → review → save flow passed with zero console errors. Deployed to prod + dev.

---

## [06-15-2026-9] - June 15, 2026

### Added
- **Recipes — Phase R3: import from a URL (AI-assisted).** A **🔗 Import** button on the recipe list opens a URL box; paste a recipe link and the app pulls the title, ingredients, steps, servings, prep/cook times, and tags into the editor for **review before saving** (saved as a normal personal recipe with `sourceType: "url"` + `sourceUrl`).
  - Server-side **Convex action** `importRecipeFromUrl` fetches the page (bypassing browser CORS). **Primary path:** parse the embedded `schema.org/Recipe` **JSON-LD** (handles `@graph` and arrays; ISO-8601 durations → minutes; HowToStep/HowToSection instructions) — no AI needed, covers most major recipe sites. **Fallback:** if no JSON-LD, send the page text to the Claude API for structured extraction. `resolveApiKey()` seam reads the key from the deployment env (global now; per-user-ready for R7).
  - The Anthropic key lives only as a Convex **env var**, read server-side in the action — it never appears in committed code or anything served to the browser. Verified with two live sites: budgetbytes (JSON-LD) and loveandlemons (AI fallback), plus the full in-app import → review → save flow. Deployed to prod + dev.

---

## [06-15-2026-8] - June 15, 2026

### Changed
- **Recipes — serving scaler now rolls up to sensible units.** When you scale a recipe, quantities convert using standard kitchen formulas instead of staying in the original unit: `3 tsp → 1 Tbsp`, `4 Tbsp → ¼ cup`, `2 cups → 1 pint`, `4 cups → 1 quart`, `16 oz → 1 lb` (and metric `1000 g → 1 kg`, `1000 ml → 1 l`). The largest unit that lands on a clean kitchen fraction wins; values that don't convert cleanly stay in the smaller unit (so 5 Tbsp shows as `5 Tbsp`, never a distorted `1/3 cup`). Count units (clove, each, pinch, slice…) and "to taste"/"as needed" are scaled but not unit-converted. Ranges scale both ends. Verified: 14/14 conversion unit cases + browser check on a real recipe.

### Fixed
- **Recipes header — version no longer hidden behind the account avatar.** On the recipes screen the version number sat directly under the fixed 52px account avatar in the top-right. Added right padding to the header row so the version and avatar sit **side-by-side** (verified: version right edge 310px vs avatar left 322px at iPhone width — no overlap).

---

## [06-15-2026-7] - June 15, 2026

### Added
- **Recipes — Phase R10: cook log.** A **🍴 Meals Cooked** section on each recipe lets you log every time you actually make the dish: **date cooked**, **diner count**, and **notes** — separate from the 1–10 diner ratings. Entries list newest-first with a running count in the header, and each can be deleted. Per-user (each person logs their own meals; works on shared/global recipes too). This is the data foundation for the planned R11 meal-planning history/analytics.
  - Backend: new `recipeCookLog` table (`by_recipe`, `by_owner`) + `addCookLog` / `getCookLog` / `deleteCookLog` (owner-scoped, visible-recipe check). Deleting a recipe (or an admin global delete) cleans up its cook-log entries. Deployed to prod + dev.
  - Verified with Playwright: logging a meal on a global recipe shows the entry (date • diners • notes) with count, and delete returns to empty; zero console errors.

---

## [06-15-2026-6] - June 15, 2026

### Added
- **Recipes — Phase R8: serving-size scaling.** The recipe detail screen now has a **−/+ stepper** next to the servings line. Stepping the target serving count instantly rescales every structured ingredient quantity via the conversion-factor method (`CF = target ÷ base`) — the in-class lesson, live. View-only (never changes the stored recipe); a **reset** link restores the base.
  - Handles fractions (`1/2`), decimals (`1.5`), mixed numbers (`2 1/2`), and ranges (`2-3`); results render as friendly fractions (`0.75 → ¾`, `1.5 → 1 ½`). "To taste"/"as needed" and unparseable compound quantities (e.g. `2 lb. 8`) pass through unchanged. The Ingredients header shows the active factor (e.g. "scaled ×2").
  - Base serving count is parsed from the recipe's `servings` text (`2 portions` → 2, `Makes 12 … servings` → 12); recipes with no number in servings simply show the text with no stepper. Frontend-only (no Convex change).
  - Verified: 16/16 scaling unit cases; Playwright (Saffron Risotto, 2 portions → ×2) rescaled all quantities correctly and reset restored the originals; zero console errors.

---

## [06-15-2026-5] - June 15, 2026

### Added
- **Admin — Global Recipes tab.** `admin.html` gains a 4th tab (**🍳 Recipes**) to manage the shared recipe library: searchable/course-filterable list of all global recipes, **Add Global Recipe**, **Edit**, and **Delete** (with a "removes it for ALL users" confirm). Backed by new admin-only Convex functions `adminListGlobalRecipes`, `adminSaveGlobalRecipe` (create/update; new globals are owned by the `rerun` curator), and `adminDeleteGlobalRecipe` (cleans up images/scores/notes).

### Changed
- **Globals are edited ONLY from the admin screen.** Editing a shared recipe in the student app now **always forks a personal copy** — for *every* account, including the curator (`rerun`). The student-app **updateRecipe**/**deleteRecipe** mutations now hard-reject any global ("Global recipes can only be edited/deleted from the admin screen."), so no account can alter a shared recipe from the student app. The "(you curate this)" hint and curator in-place editing were removed from the recipe detail screen.
- **getMyRecipes** hides a forked global even when the viewer owns the global (the curator's own globals), so a forked copy never shows alongside its original.

### Verified
- Playwright (prod): as `rerun`, a global shows "🌐 Shared recipe", **Customize (save my copy)**, no Delete; editing forks (⭐ Mine appears). Admin Recipes tab: 282 → add → 283 → delete → 282. Backend rejects `updateRecipe`/`deleteRecipe` on a global. Zero console errors; test data cleaned up.

---

## [06-15-2026-4] - June 15, 2026

### Changed
- **Recipes — no Delete on shared recipes.** The **Delete** button is now hidden on every global/shared recipe, for **all** users including the curator (`rerun`) — deleting a global would remove it for the whole class, so it shouldn't be a one-tap action on the recipe screen. Delete remains on personal recipes and forked copies. Global cleanup is now a deliberate admin action (e.g. `npx convex run recipes:deleteRecipe … --prod`). Verified: curator and student both see Edit/Customize but no Delete on a global; zero console errors.

---

## [06-15-2026-3] - June 15, 2026

### Added
- **Recipes — Phase R9: global recipes + per-user layer.** The 282 imported class recipes are now **shared with every user** (the app is already class-wide), while each user keeps their own private library — merged into one list. Editing a shared recipe never changes it for anyone else.
  - **R9a — Global recipes.** New recipe `scope` (`global` | `user`) + `by_scope` index. `getMyRecipes` returns the user's own recipes **plus all global recipes**, merged (newest first), de-duplicated for the curator. The 282 class-material recipes were migrated from `rerun` to global scope (`globalizeClassMaterial` one-shot mutation). Only the curator can edit a global in place. A **🌐 Shared recipe** badge marks them in detail.
  - **R9b — Per-user custom notes.** New `recipeNotes` table (`by_user_recipe`, `by_recipe`) + `setRecipeNote` upsert. A **📝 My Notes** section on every recipe lets a user attach private notes (e.g. "doubled the garlic") that are theirs alone and never touch the shared recipe. Diner ratings are likewise now **per-viewer** on shared recipes (each user sees only their own).
  - **R9c — Copy-on-write edits.** Editing a global recipe you don't own forks a **personal deep copy** (`forkedFrom`) — the button reads **"Customize (save my copy)"**, and the original stays intact for everyone. The forked copy replaces the global in your own list; **Delete** is hidden on shared recipes you don't own.
  - Backend deployed to prod + dev. Verified with Playwright (iPhone viewport): a student sees all 282 globals, adds a private note, and forks a recipe — while `rerun` is unaffected (no leaked note, no fork, still curator-editable). Zero console errors; test data cleaned up.

---

## [06-15-2026-2] - June 15, 2026

### Added
- **Recipes — class filters.** Filter chips above the search bar on the My Recipes list, generated from the data:
  - One chip **per class** (`CUL-105`, `CUL-112`) showing only the **in-class lab recipes** (the recipe booklet/packet) — e.g. tapping `CUL-112` shows the ~33 booklet dishes, **not** the 228 *On Cooking* reference recipes. This makes it quick to pull up just the dishes covered in a given class.
  - A **📚 Reference** chip for the *On Cooking* textbook recipes (tagged `on-cooking`), and a **⭐ Mine** chip for your own non-class recipes (each appears only when such recipes exist).
  - Multiple chips combine as a union (OR); each chip shows its live count; "Clear" resets. Filters compose with the search box. No re-tagging was needed — in-class recipes carry a course tag without `on-cooking`, reference recipes carry `on-cooking`.
  - Frontend-only (no Convex change). Verified with Playwright at iPhone viewport: chips `CUL-105 (21)`, `CUL-112 (33)`, `Reference (228)`; CUL-112 → 33 booklet dishes, CUL-105 → 21, no filter → 282, zero console errors.

---

## [06-15-2026-1] - June 15, 2026

### Added
- **Recipes — class-material import.** Seeded **282 recipes** from the CUL-105 and CUL-112 course materials into the Recipes library, owned by gamer name **`rerun`**. Every imported recipe is tagged with its course (`CUL-105` / `CUL-112`), a category (Sauces, Soups, Beef, Poultry, Fish & Shellfish, etc.), and a shared **`class-material`** tag so they're distinguishable from hand-entered recipes; the 228 *On Cooking* textbook recipes carry an additional `on-cooking` tag.
  - **CUL-105 (21):** the *Recipe packet CUL 105.docx* lab recipes (stocks, mother sauces, emulsions, starches, vegetables) — scaled duplicates collapsed, lecture/measurement material excluded.
  - **CUL-112 (261):** the *CUL 112 recipe booklet* lab dishes (33) plus the full *On Cooking* textbook recipe appendix — Beef (20), Veal (12), Pork (16), Poultry (38), Lamb (14), Game (9), Fish & Shellfish (48), Soups (30), Stocks & Sauces (41).
  - Sources parsed into structured `{qty, unit, item}` ingredients + ordered steps + servings; US measurements kept (textbook metric dropped). Ingredients normalized and fed into the global ingredient catalog on import.
  - Backend: new owner-scoped **`bulkCreateRecipes`** mutation in `convex/recipes.ts` (same normalization + catalog sync as `createRecipe`). Deployed to prod + dev.

---

## [06-11-2026-4] - June 11, 2026

### Added
- **Recipes — structured ingredients.** Ingredients are now three fields per row — quantity, unit, and ingredient name — instead of free-text lines.
  - **Unit autocomplete** from a canonical list with normalization for consistency (e.g. POUNDS→`lb`, tbsp→`Tbsp`, teaspoon→`tsp`, cloves→`clove`). Case is meaningful where it disambiguates: `tsp` vs `Tbsp`.
  - **Ingredient-name autocomplete** from a **global** catalog (everyone shares onion/garlic/etc.), so repeated ingredients stay consistent over time. Ingredient names are forced lowercase.
  - Legacy free-text ingredients from earlier recipes still display and are best-effort parsed into the three fields when editing (backward compatible).
- **Diner name type-ahead.** When rating a dish, the "who rated it" field suggests diners you've entered before (per-user) via a filtering dropdown — type "mer" → "Mermaid" narrows in; type a new name and the dropdown gets out of the way.
  - Backend: `ingredientCatalog` table + `getIngredientCatalog` (global) and `getMyDinerNames` (per-user); create/update normalize ingredients and feed the catalog. Deployed to prod + dev.
- Verified with Playwright at iPhone viewport: 3-field rows, unit/ingredient/diner autocomplete, normalization on save, edit pre-fill, 16px inputs (no iOS zoom), no horizontal overflow.

---

## [06-11-2026-3] - June 11, 2026

### Added
- **Recipes — Phase R2 (diner scores).** Rate finished dishes 1–10 and track what actually goes over well.
  - "+ Rate this dish" on the recipe detail: 1–10 slider, optional diner name and notes.
  - Average score + rating count shown as a color-coded badge (green ≥8, amber ≥5, red <5) on both the recipe list cards and the detail header; individual ratings listed with delete.
  - Backend: new `recipeScores` Convex table + `addScore` / `getScores` / `deleteScore` (owner-scoped, 1–10 validation); `getMyRecipes`/`getRecipe` now include `avgScore` + `scoreCount`. Deleting a recipe also cleans up its ratings. Deployed to prod + dev.
  - Verified end-to-end with Playwright at iPhone viewport (PASS 6/6): average computes and live-updates as ratings are added, badge appears on list + detail, no horizontal overflow, zero console errors.

---

## [06-11-2026-2] - June 11, 2026

### Added
- **Recipes — Phase R1 (foundation).** Chef's Kitchen now includes a per-user recipe library, the first step toward the kitchen-companion vision in RECIPES-PLAN.md.
  - New **"My Recipes"** card in the course selector (all users, optional) → routes to a dedicated Recipes screen (separate from the quiz engine).
  - Create / edit / delete recipes with title, description, ingredients (one per line), steps, servings, prep/cook time, tags, and 1+ photos (camera or photo roll via Convex file storage).
  - Recipe **list** (with search by title/tag), **detail** view, and **add/edit** form.
  - Backend: `recipes` Convex table + owner-scoped CRUD (`convex/recipes.ts`), deployed to prod + dev.
  - Verified end-to-end in a real browser (Playwright): full create→list→detail→edit→delete flow, zero console errors.
- **Mobile/iOS friendliness** (Recipes will be used mostly on phones, in class/kitchens):
  - `viewport-fit=cover` for iPhone safe areas; 16px form inputs to stop iOS focus-zoom; 44px+ tap targets on touch devices; momentum scrolling; word-wrap + image max-width to prevent horizontal overflow.
  - Verified at iPhone 13 viewport (390px): no horizontal overflow on any Recipes screen.

### Dev
- Added **Playwright** as a dev dependency for browser-based UI verification and screenshots.

---

## [06-11-2026-1] - June 11, 2026

### Changed
- **App renamed to "Chef's Kitchen Study Aid."** The app started as a CUL-104 ServSafe study tool ("ServSafe PWA") and has grown to three courses, so the visible app name and internal project metadata are now course-neutral. Updated the PWA name/description (`manifest.json`), login subtitle ("Culinary Study Aid"), `package.json`/`package-lock.json` (`chefs-kitchen-pwa`), and doc headers (CHANGELOG, ARCHITECTURE).
- **Unchanged on purpose:** the GitHub repo name, the GitHub Pages URL, and the local folder path all keep their original `servsafe` names — they're addresses/identifiers, not user-facing branding, and changing them would break links. "ServSafe" is also intentionally retained everywhere it refers to the CUL-104 course itself, its content, and the ServSafe certification exam.

---

## [06-09-2026-5] - June 9, 2026

### Fixed
- **"Study by Quiz" showed no questions for CUL-112 (and any non-CUL-104 course).** The quiz-group quiz starter used a hardcoded chapter map containing only CUL-104's group ids (`1-4`, `5-7`, …). CUL-112's group ids (`quiz1`, `quiz3`, `finalvocab`, …) weren't in that map, so the filter returned an empty list and every CUL-112 quiz reported "no questions available." The starter now reads the chapter list (and label) from the active course's `quizGroups` config, falling back to the legacy map for CUL-104. All quiz groups for both courses now resolve correctly, and CUL-112 quizzes display their proper labels (e.g. "Quiz 3: Pork", "Final: Vocabulary").

---

## [06-09-2026-4] - June 9, 2026

### Added
- **CUL-112 "Final: Vocabulary" quiz** — 23 testable multiple-choice questions covering all 23 terms in `VOCABULARY.pdf` (clarified butter, fond, au sec, deglaze, depouillage, remouillage, caramelize, roux, glace, compound butter, roasting, sauté, braising, pan-frying, shallow poaching, searing, flambé, grilling, standard breading procedure, cartouche, supreme/airline breast, paupiette, scaloppini). Vocabulary is part of the final exam, so these are now **scored and tracked** (not just flashcards). Grouped under "Final: Vocabulary" (chapter 6) and added as the **Culinary Vocabulary** study topic; marked examFocus.
  - The same terms remain available as the existing tap-to-flip flashcard deck.
- CUL-112 now has **180 study items** (157 quiz + 23 flashcards); question IDs extended to 3135-3157.

---

## [06-09-2026-3] - June 9, 2026

### Added
- **CUL-112 Quiz 3 "Pork"** — all 15 questions, correct answers verified against the student's 100% submission (`Quiz - 5.pdf`, which D2L titles "Q3 Pork"). New **Pork** topic (🐷), grouped under "Quiz 3: Pork" (chapter 3). **This fills the previously-outstanding Quiz 3 gap.**
  - The original quiz's two image-based pig-diagram *matching* questions (Q11, Q12) were converted into 5 standard multiple-choice questions (the app supports MCQ/flashcards only), preserving the primal-cut knowledge (belly→bacon, Boston Butt→pulled BBQ, loin→tenderloin/baby back ribs, fresh ham→prosciutto, picnic ham→shoulder).
- CUL-112 now has **157 study items** (134 quiz + 23 flashcards) across 8 topics; question IDs extended to 3120-3134.

### Notes
- Quizzes 1–5 are now all present and verified. Student file names do NOT reliably map to D2L quiz numbers (e.g. `Quiz - 4.pdf` = D2L "Q5 Beef", `Quiz - 5.pdf` = D2L "Q3 Pork") — always read the PDF's D2L title.
- To push the new questions to Convex cloud: open `admin.html`, select CUL-112, click "Reset to Original".

---

## [06-09-2026-2] - June 9, 2026

### Added
- **CUL-112 Quiz 5 "Beef"** — all 25 real quiz questions, correct answers verified against the student's 100% submission (`Quiz - 4.pdf`, which D2L titles "Q5 Beef 2018"). New **Beef** topic (🥩), grouped under "Quiz 5: Beef" (chapter 5).
- CUL-112 now has **142 study items** (119 quiz + 23 flashcards) across 7 topics; question IDs extended to 3095-3119.

### Notes
- File names lag D2L quiz numbers by one (`Quiz - 4.pdf` = D2L "Q5"). Quiz numbering in the app follows D2L's labels (Quiz 1, 2, 4, 5); Quiz 3 remains the only gap, reserved at chapter 3.
- To push the new questions to Convex cloud: open `admin.html`, select CUL-112, click "Reset to Original".

---

## [06-09-2026-1] - June 9, 2026

### Added
- **CUL-112 Quiz 2 "Poultry"** — all 25 real quiz questions, correct answers verified against the student's 100% submission (`Quiz - 2.pdf`). New **Poultry** topic, grouped under "Quiz 2: Poultry" (chapter 2).
- **CUL-112 Quiz 4 "Fish and Shellfish"** — all 20 real quiz questions, verified against the 100% submission (`Quiz - 3.pdf`, which D2L titles "Q4"). New **Fish & Shellfish** topic, grouped under "Quiz 4: Fish & Shellfish" (chapter 4).
- CUL-112 now has **117 study items** (94 quiz + 23 flashcards) across 6 topics; question IDs extended to 3050-3094.
- Category icons for Poultry (🐔), Fish & Shellfish (🐟), Stocks & Sauces, Soups, Cooking Methods & Principles, Culinary Terms.

### Notes
- Quiz 3 is intentionally absent — that quiz hasn't been taken/provided yet. The quiz numbering follows D2L's labels (Quiz 1, 2, 4), so a future Quiz 3 slots in cleanly at chapter 3.
- To push the new questions to Convex cloud: open `admin.html`, select CUL-112, click "Reset to Original".

---

## [05-31-2026-1] - May 31, 2026

### Added
- **CUL-112: Classical Cooking Foundations** — third course added to the app (Summer 1 2026 term)
  - 72 study items: 49 quiz questions + 23 flashcards
  - **Quiz 1 "Stocks & Sauces"** — all 25 real quiz questions, with correct answers verified against the student's 100% retake (`Quiz - 1b.pdf`). Marked `examFocus: true` and grouped under the "Quiz 1: Stocks & Sauces" quiz group.
  - **24 supplementary study questions** generated from the Stock & Sauces, Soups, and Principles of Cooking PowerPoints (mirepoix ratios, stock types, mother sauces, thickening agents, roux types, soup categories, clarification, heat transfer, etc.)
  - **23 Classical Cooking vocabulary flashcards** from `VOCABULARY.pdf` (clarified butter, fond, deglaze, remouillage, braising, sauté, cartouche, scaloppini, and more)
  - Topics: Stocks, Sauces, Soups, Cooking Principles, Culinary Vocabulary
  - **Hybrid organization** (like CUL-104): browse by topic AND by quiz group; "Quiz Focus" button drills the real quiz questions; flashcard deck for vocabulary
  - Question IDs: quiz 3001-3049, flashcards 4001-4023
  - New files: `questions-cul112.js` (`var questionsCUL112`), `questions-cul112-original.js` (`var originalQuestionsCUL112`)
  - Appears automatically in both the student course selector and admin course toggle (both iterate `Object.keys(COURSES)`)
  - Convex-safe: the runtime question loader guards against empty results, so CUL-112's static questions display correctly until pushed to Convex via admin "Reset to Original"

### Notes
- Scope is Phase 1: Quiz 1 + vocabulary + the three quiz-relevant decks. The 8 protein-cookery PowerPoints (Beef, Pork, Lamb, Veal, Poultry, Game, Fish & Shellfish, Meat Cookery) are held until those quizzes approach.
- To push CUL-112 questions to Convex cloud: open `admin.html`, select CUL-112, click "Reset to Original".

---

## [04-01-2026-5] - April 1, 2026

### Fixed
- **Student app not detecting professor ending test early** — Poll now continues during an active test to check whether the professor ended it. When that's detected, the student transitions to the finished screen with the leaderboard instead of staying stuck mid-test.

---

## [04-01-2026-4] - April 1, 2026

### Fixed
- **Convex is now source of truth for questions** — Student app loads questions from Convex cloud for both CUL-104 and CUL-105, not just static JS files. Admin edits now appear for students immediately on reload.
- **CUL-105 questions synced to Convex** — All 563 CUL-105 items (340 quiz + 223 flashcards) now live in Convex alongside CUL-104's 342 questions.
- **COURSES references preserved on Convex sync** — Arrays mutated in place instead of reassigned, so COURSES object always reflects latest Convex data.
- **Live test resilient to connection issues** — Poll failures no longer reset test state (students stay on their current test screen). Answer submissions retry once on failure.
- **CUL-105 localStorage caching** — Student app caches CUL-105 questions in localStorage for fast offline reload.

---

## [04-01-2026-2] - April 1, 2026

### Fixed
- **Live test questions not loading for CUL-105** — Student app only searched `questionsDB` (CUL-104) when looking up test question IDs. CUL-105 question IDs (1001+) were not found, resulting in empty test and student falling back to home screen. Now searches both `questionsDB` and `questionsCUL105`.

---

## [04-01-2026-1] - April 1, 2026

### Added
- **Admin course switching** — Professor can now switch between CUL-104 and CUL-105 in the admin panel
  - Course selector toggle in admin header (CUL-104 | CUL-105 buttons)
  - Questions tab filters to show only selected course's questions
  - Stats bar adapts: shows Chapters for CUL-104, Topics for CUL-105
  - Filter bar adapts: Chapter dropdown for CUL-104, Topic dropdown for CUL-105
  - Type filter for CUL-105 (Quiz vs Flashcard)
  - Question editor shows Topic field for CUL-105, Chapter for CUL-104
  - Question editor supports flashcard type (term/definition) for CUL-105
  - Question rows show topic and type indicators for CUL-105
  - Export/Import scoped to active course (separate backup files, correct variable names)
  - Reset to Original scoped to active course (won't affect other course's data)
  - Live Test creation uses active course's questions and modes (Topic mode for CUL-105)
  - Course selection persisted in localStorage (`chefKitchenAdminCourse`)
  - Separate localStorage keys per course for questions and categories

---

## [03-29-2026-1] - March 29, 2026

### Added
- **Multi-course support** — App now handles CUL-104 (ServSafe) and CUL-105 (Kitchen Fundamentals) side by side
  - Course selector cards on the home screen to switch between courses
  - Per-course progress tracking (nested under course keys, fully independent)
  - Automatic migration of existing CUL-104 progress to new nested format
  - Dynamic study modes: chapters/quiz groups for CUL-104, topics for CUL-105
  - Course-aware class stats polling
- **CUL-105 Kitchen Fundamentals question bank** — 530 items total
  - 340 multiple-choice quiz questions covering comprehensive course material
  - 190 flashcards for key terms, definitions, techniques, and concepts
  - 200 items marked Exam Focus (midterm study guide material — accessible via Exam Focus button)
  - 330 additional items extracted from all 15 course PowerPoints (binary .ppt files parsed via olefile)
  - Full coverage: food safety, eggs & dairy, vegetables, salads, flavors & spices, menus, brigade system, heat transfer, meat cooking/USDA grades, stocks (remouillage, glace, demi-glace, court bouillon), tools & equipment, mise en place, cooking principles, costing, and specific dish techniques
  - Topics: Knife Skills, Cooking Methods, Stocks & Sauces, Soups, Grains/Rice/Pasta, Vegetables/Potatoes, Measurements, Culinary History, and more
  - Categories: Techniques & Methods, Sauces & Soups, Ingredients & Products, Measurements & Math, Culinary History, Kitchen Fundamentals
- **Flashcard mode** — New study mode for CUL-105
  - Tap to flip between term and definition
  - Track cards reviewed in progress
  - Navigate through full deck with Next/Finish buttons
- **Convex schema updates** — Added `course`, `topic`, and `type` fields to questions table; `course` field to liveTests table; `by_course` index
- **Backend function updates** — All queries/mutations now support optional `course` parameter for per-course filtering
  - `bulkImport` and `resetToOriginal` scoped per course (won't wipe other courses)
  - `getClassStats` and `getAllStudents` extract per-course progress from nested format

### Changed
- Title changed from "CUL 104 Study Aid" to "Chef's Kitchen Study Aid"
- Header dynamically shows active course name
- Progress stored in nested format: `{ "CUL-104": {...}, "CUL-105": {...} }`
- Study mode filtering uses course-scoped questions instead of global questionsDB

### Files Added
- `questions-cul105.js` — CUL-105 question bank (200 items, `var questionsCUL105`)
- `questions-cul105-original.js` — CUL-105 backup (`var originalQuestionsCUL105`)

---

## [02-21-2026-3] - February 21, 2026

### Added
- **Offline resilience** — Progress earned while offline is now protected
  - Pending sync flag tracks when cloud sync fails; local data won't be overwritten by stale cloud data on reconnect
  - Auto-retry: when browser comes back online, pending progress is flushed to cloud automatically
  - Connection timeout: "Connecting to cloud..." falls back to "Offline" after 10 seconds instead of hanging indefinitely
  - Offline banner now shows "Changes saved locally" when there's unsynced progress
- **Version checking & auto-update for PWA**
  - Checks for new version on app load and every 30 minutes
  - Blue "Update Now" banner appears when a newer version is deployed
  - Identity check screen (idle timeout) auto-reloads to latest version when user confirms identity
  - Ensures installed PWAs on iOS/Android don't run stale versions indefinitely

---

## [02-21-2026-2] - February 21, 2026

### Fixed
- **Q254 & Q255: Swapped correct answers** — bacterial vs viral prevention answers were reversed
  - Q254 (bacterial): Changed correct answer to "Controlling time and temperature" (was "Practicing good personal hygiene")
  - Q255 (viral): Changed correct answer to "Practicing good personal hygiene" (was "Controlling time and temperature")
  - Updated hints and explanations for both questions
  - Q254 category corrected from "Sanitation & Hygiene" to "Foodborne Illness", chapter 3 → 2
  - Verified against official ServSafe materials
  - Fixed in both `questions.js` and `questions-original.js`

---

## [02-21-2026-1] - February 21, 2026

### Fixed
- **Admin Students tab: Avg Accuracy now excludes inactive students** — students who haven't answered any questions are no longer counted in the average, so it reflects actual usage instead of being dragged down by 0% entries

---

## [02-20-2026-2] - February 20, 2026

### Added
- **44 new questions from Class #11 (Practice Exam #2) and ServSafe Mock Exam docx**
  - Sourced from both the Class #11 transcript (82+ question walkthrough) and the professor's Mock Exam document
  - Topics: time-temperature abuse during slicing, norovirus reporting, allergen response protocol, hepatitis outbreak procedures, chemical/physical contamination types, ALERT food defense system, honest menu presentation, restriction vs exclusion, Staphylococcus locations, thermocouple use for thin items, thermometer accuracy standards, cutting board materials, unmarked food disposal, sliced tomato transport temps, time marking requirements, norovirus symptoms, 7-day date marking, 3-compartment sink heat sanitizing (171°F), power outage food disposal, master cleaning schedule involvement, inverted pot storage, abrasive powders prohibition, self-service monitoring, USDA grading, Listeria/deli meats, vacuum breakers, wastewater response, outdoor garbage lids, oyster sourcing, restricted-use pesticides, pasteurized eggs for children, sesame allergen, cleaning vs sanitizing, off-site catering time limits, CCP corrective action, pork sausage temps
  - All 44 questions marked `examFocus: true`
- **Total questions now: 342** (up from 298)

---

## [02-20-2026-1] - February 20, 2026

### Added
- **47 new questions from Class #10 (Week 6 exam review session)**
  - Covers comprehensive exam review topics: coving, foodborne illness prevention (bacterial vs viral vs parasites), allergen transfer, ready-to-eat foods, personal hygiene details, TCS food handling, receiving/suppliers, storage organization, cooking/reheating temperatures, cooling procedures, thawing methods, cleaning/sanitizing procedures, Active Managerial Control steps, regulatory agencies, variance requirements, facilities/equipment, and more
  - Questions span chapters 1-12 with heavy exam focus
  - All 47 questions marked `examFocus: true`
- **Total questions now: 298** (up from 251)

---

## [02-15-2026-2] - February 15, 2026

### Added
- **32 new questions from Quiz #3 (Ch 8-10) and Quiz #4 (Ch 11-14)**
  - Chapter 8: 6 questions (sneeze guards, ice handling, protein salad TCS limits, additives, reconditioning, hot-hold timing)
  - Chapter 9: 3 questions (pork roast temp, partial cooking time, raw/undercooked menu advisory)
  - Chapter 10: 4 questions (outbreak response, imminent health hazards, HACCP monitoring, pest control as food safety program)
  - Chapter 12: 7 questions (post-pesticide cleanup, pest reporting, PCO selection, pesticide storage, roach signs, recyclables, three pest rules)
  - Chapter 13: 1 question (FDA issues Food Code)
  - Chapter 14: 11 questions (core items, inspection intervals, training approach/frequency/timing, staff knowledge, priority items, violation deadlines, inspection purpose)
- **Total questions now: 251** (up from 219)

---

## [02-15-2026-1] - February 15, 2026

### Added
- **24 new questions from Week 5 class recordings** (Class 8 & Class 9)
  - Chapter 10: 3 questions (Bacillus cereus, HACCP hazard types, critical limits)
  - Chapter 11: 10 questions (cleaning order, D-Limer, PPM, hard water, sanitizer types, 3-compartment sink, chemical labeling, degreasers)
  - Chapter 12: 3 questions (PCO, damaged packages, air curtains)
  - Chapters 13-14: 8 questions (FDA/USDA/CDC roles, local enforcement, USDA stamps, SC Dept of Agriculture)
- **Total questions now: 219** (up from 195)

### Changed
- **Consolidated 19 categories into 7** balanced categories:
  - Food Safety Basics (46 Q), Temperature Control (34 Q), Sanitation & Hygiene (27 Q+), Foodborne Illness (22 Q+), Facilities & Operations (19 Q+), Food Storage (9 Q), Training (6 Q)
- Updated category icons for new consolidated names
- Fixed badge catalog to show Chapters and Quizzes badge categories (were missing from display)

### Fixed
- **Exam Focus button invisible in dark mode** — text color changed from theme-dependent to fixed dark color
- **Badge notification not dismissing on tap inside badge** — removed stopPropagation that blocked clicks
- **Chapter stats not tracking** — added chapterStats to handleAnswer and reset functions
- **Progress section showing mismatched data** — old 19 categories had many with 0-2 questions

---

## [02-12-2026-2] - February 12, 2026

### Changed
- **CLAUDE.md rewritten** to match FlooringXP documentation standards:
  - Added Business Context, Student Workflow diagram, Technical Overview
  - Added Architecture section (no build step, data flow, state management, auth, theming)
  - Added Convex Backend section (functions summary, database tables, question schema)
  - Added Code Style Guidelines, Git Workflow, Multi-Device Development
  - Added Known Issues & Workarounds table, Important Files Reference
  - Restructured from flat list format to comprehensive project guide

### Added
- **plan.md** - Development roadmap matching FlooringXP documentation standards:
  - Current status and recent versions
  - Complete development progress checklist (all features marked completed)
  - Active work items section
  - Short-term, mid-term, and long-term goals
  - Question bank history table
  - Full version history table
  - Cross-references to all documentation files

### Why
- Match documentation standards established in FlooringXP project
- Enable multi-device development with comprehensive context transfer
- Ensure Claude Code can quickly understand project state from any device

---

## [02-12-2026-1] - February 12, 2026

### Added
- **Comprehensive Documentation**
  - **README.md** - Project overview, features, architecture, deployment, database schema, key components
  - **CHANGELOG.md** - Complete version history from initial build to current (all 14+ versions documented)
  - **ARCHITECTURE.md** - Technical deep dive covering:
    - Technology stack and data flow
    - Frontend/backend architecture
    - State management and theming system
    - Authentication and synchronization
    - Live test system implementation
    - Performance optimizations
    - Known limitations and future enhancements
  - **Updated CLAUDE.md** - Added documentation section, updated features list, corrected question count to 195
  - **Updated CONVEX_SETUP.md** - Fixed outdated Convex URL and question count

### Changed
- Version format now uses actual date (02-12-2026-1) instead of previous date references
- All documentation files cross-reference each other for easy navigation

### Why
- Enable multiple AI tools and devices to understand full project context
- Document all changes, bug fixes, and design decisions for future reference
- Provide comprehensive technical documentation for maintenance and onboarding

---

## [02-09-2026-13] - February 12, 2026

### Added
- **Professor Account System**
  - `isProf` optional boolean field in `users` table schema
  - `users:toggleProf` Convex mutation to flag accounts
  - Professor accounts excluded from `users:getClassStats` query
  - Professor accounts excluded from `tests:getTestLeaderboard` query
  - Purple "Prof" badge displayed next to professor names in student list
  - Toggle button in student detail modal to mark/unmark professor accounts
  - Admin summary stats (Students, Avg Accuracy, Total Answers) exclude professor accounts
  - Deployed schema changes to Convex

### Changed
- `getAllStudents` query now returns `isProf` flag for each student
- Student dashboard summary calculations filter out professor accounts

---

## [02-09-2026-12] - February 12, 2026

### Added
- "Back to Tests" button on finished test view in admin Live Test tab
- Dark mode support for Live Test leaderboard row highlights
- CSS classes for leaderboard rows (`.leaderboard-row-0/1/2`) with dark variants

### Fixed
- **Admin Live Test dark mode issues:**
  - `text-blue-600`, `text-blue-800`, `text-red-500`, `text-red-700` now visible in dark mode
  - Leaderboard row backgrounds (gold/blue/orange) now use semi-transparent colors in dark mode
  - Modal overlay darkened in dark mode
- **Admin Live Test navigation:**
  - Added back button when viewing past finished tests (previously could only create "New Test" which cleared view)

---

## [02-09-2026-11] - February 12, 2026

### Changed
- **Class stats polling:** Changed from single fetch on login to polling every 5 seconds
- `useEffect` for `getClassStats` now sets up interval with cleanup

### Why
- Ensures class statistics stay fresh as students answer questions in real-time
- Matches live test polling pattern (3s) for consistent real-time experience

---

## [02-09-2026-10] - February 12, 2026

### Fixed
- **Admin dark mode - student detail modal:**
  - `bg-orange-50`, `bg-purple-50` stat card backgrounds now use semi-transparent colors
  - `bg-yellow-50` and `border-yellow-200` badge chips now visible
  - `bg-gray-200` progress bar track updated for dark mode
  - Modal overlay background darkened

### Added
- Dark mode CSS overrides for colored background utilities in student modal

---

## [02-09-2026-9] - February 12, 2026

### Fixed
- **Admin dark mode - Backup & Recovery section:**
  - Gradient header (`bg-gradient-to-r from-blue-50 to-green-50`) now adapts to dark theme
  - "Recommended" badge background and text color visible in dark mode
  - Button text colors (`text-green-800`, `text-red-600`, `border-red-300`) adjusted
  - Colored background utilities (`bg-blue-50`, `bg-green-50`, `bg-red-50`, `bg-green-100`) themed

### Added
- CSS overrides for gradient backgrounds in dark mode
- Dark mode support for colored text and borders used in admin buttons

---

## [02-09-2026-8] - February 12, 2026

### Changed
- Avatar menu button size increased from 40px to 52px for better visibility

---

## [02-09-2026-7] - February 12, 2026

### Changed
- Login screen avatar image changed from `assets/chef-greeting.jpg` to `assets/headshot_20260210.png`
- Consistent chef rat branding across login and account menu

---

## [02-09-2026-6] - February 12, 2026

### Changed
- Account menu avatar replaced inline SVG with actual image (`assets/headshot_20260210.png`)
- Avatar displays cute cartoon chef rat with toque and orange neckerchief
- Used `<img>` element with `object-fit: cover` and `borderRadius: '50%'`

---

## [02-09-2026-5] - February 9, 2026

### Added
- **Admin dark/light/system themes**
  - Theme toggle button in header (☀️/🌙/💻)
  - CSS variables for all color values
  - Separate localStorage key (`chefKitchenAdminTheme`)
  - Theme state in AdminApp component
  - CSS overrides for Tailwind utility classes in dark mode
  - `@media (prefers-color-scheme: dark)` fallback for system theme
  - Theme applied before React renders to prevent flash

### Changed
- Admin header now includes theme toggle between version and Preview button
- All colors use CSS variables for dynamic theming

---

## [02-09-2026-4] - February 9, 2026

### Added
- Chef rat avatar in account menu (replaced orange circle with initial)
- Inline SVG with ears, chef hat, face, eyes, nose, whiskers, smile
- 36x36px avatar in 40px circular button with gradient background

---

## [02-09-2026-3] - February 9, 2026

### Added
- **32 New Questions** (IDs 164-195):
  - **18 questions from Quiz #2** (Chapters 5-7):
    - Receiving and storage procedures
    - Temperature danger zones
    - Thermometer calibration
    - FIFO and food rotation
  - **14 questions from Chapter 10 lecture**:
    - HACCP system (7 principles)
    - Active Managerial Control (AMC)
    - Variance requirements
    - Crisis management and recalls

### Fixed
- `questions-original.js` variable name corrected to `var originalQuestionsDB` (was `var questionsDB`)
- Duplicate footer code removed from `questions-original.js`
- "Reset to Original" button now correctly pushes 195 questions instead of 0

### Changed
- Total question count: 163 → 195
- All new questions marked `examFocus: true`
- Question bank now covers all 15 chapters comprehensively

### Documentation
- Memory file updated with lesson: `questions-original.js` must use `var originalQuestionsDB`, not `var questionsDB`

---

## [02-09-2026-2] - February 9, 2026

### Added
- Consolidated version string into `version.js` shared between index.html and admin.html
- `var APP_VERSION = "02-09-2026-2";`

### Changed
- `index.html` now loads version from `version.js` via script tag
- `admin.html` now loads version from `version.js` via script tag
- Removed inline `APP_VERSION` constants from both HTML files

### Fixed
- Version strings now stay in sync automatically

---

## [02-09-2026-1] - February 9, 2026

### Added
- Version string display in admin header (replacing "Back to App" button)
- Format: `v MM-DD-YYYY-BUILD` (e.g., "v 02-09-2026-1")

### Removed
- "Back to App" button from admin header (redundant with "Preview Study App")

---

## [02-08-2026-X] - February 8, 2026

### Added
- **Live Test System** (admin and student side)
  - Professor can create timed tests with custom parameters
  - Test creation: name, mode (examFocus, chapter, quizGroup), timer (5-60 min)
  - Test lifecycle: waiting → active → finished
  - Student polling (3s) for active tests
  - Live leaderboard with real-time updates (3s polling)
  - Countdown timer with client-side tracking
  - Test history and past test review
  - Delete test functionality
  - Medal indicators (🥇🥈🥉) for top 3
  - Colored row highlights for top performers
  - Speed-based tiebreaking (faster = higher rank)

- **Convex Backend for Live Tests**
  - `liveTests` table with status indexing
  - `testResults` table with compound indexes
  - 8 mutations and queries in `convex/tests.ts`:
    - `createTest`, `startTest`, `endTest`, `submitAnswer`, `deleteTest`
    - `getActiveTest`, `getTestLeaderboard`, `getTestHistory`, `getTestDetail`

### Changed
- Admin interface now has 3 tabs: Questions, Students, Live Test
- Student app shows live test overlay when test is active
- Test answers submit immediately (no hint option during tests)

---

## [02-07-2026-X] - February 7, 2026

### Added
- **User System and Cloud Sync**
  - Gamer name + first name authentication (no passwords)
  - Cross-device progress synchronization via Convex
  - Identity check on idle timeout (30 min on shared devices)
  - "Personal device" toggle to skip re-auth
  - Progress merge logic (cloud wins, but preserve local bests)
  - Debounced sync (2s) after each answer
  - Reset progress with automatic archiving

- **Convex Backend**
  - 4 new tables: `users`, `userProgress`, `progressArchives`, `liveTests`
  - 10 queries and mutations in `convex/users.ts`:
    - `register`, `login`, `syncProgress`, `resetProgress`, `checkGamerName`
    - `getProgress`, `getAllStudents`, `getStudentDetail`, `getClassStats`, `getStudentArchives`

- **Professor Dashboard** (admin.html)
  - Students tab with full student list
  - Student detail modal:
    - Overall stats (accuracy, answered, streaks, badges)
    - Per-chapter performance (15 chapters)
    - Per-category performance with color-coded bars
    - Badge progress grid
    - Reset history archives with timestamps
  - CSV export of student data
  - Search and sort functionality

- **Class Stats Card** (student app)
  - Shows class-wide statistics
  - Class average accuracy vs personal accuracy
  - Color-coded comparison (green if above, orange if below)
  - Expandable per-category class averages
  - Graceful offline fallback

- **Account Menu** (student app)
  - Avatar icon in upper right (replaces footer-based theme toggle)
  - Dropdown menu:
    - Signed in as {displayName}
    - Theme selector (System/Light/Dark)
    - Personal device toggle
    - Reset progress button
    - Sign out button
  - Visible on both HomeScreen and QuizScreen

### Changed
- Student app now requires login before showing study modes
- Progress persists across devices when logged in
- localStorage used as cache, Convex as source of truth

---

## [02-06-2026-X] - February 6, 2026

### Added
- Dark mode support for student app
- Light mode support for student app
- System theme detection
- Theme toggle in footer
- CSS variables for all colors (`--bg-primary`, `--bg-card`, `--text-primary`, etc.)
- Smooth theme transitions
- Theme preference saved to localStorage (`chefKitchenTheme`)

### Changed
- All hardcoded colors replaced with CSS variables
- Badge cards, quiz screen, home screen, and modals now theme-aware

---

## [01-XX-2026] - January 2026

### Added (Initial Build)
- **Core Study App Features:**
  - 163 study questions across 15 ServSafe chapters
  - Multiple study modes:
    - Exam Focus
    - Single Chapter (1-15)
    - Quiz Groups (1-4, 5-7, 8-10, 11-14, 15)
    - Chapter Ranges
    - All Questions
    - Category-based
  - Hint system (tracks usage, impacts badges)
  - Detailed explanations after answering
  - Question history tracking (never repeat in same session)
  - Progress statistics (accuracy, streaks, category/chapter breakdown)

- **Gamification:**
  - 15 achievement badges:
    - Perfect Start, First Steps, Getting Started
    - Streak Master (5, 10, 20 correct in a row)
    - No Hint Warrior
    - Category Mastery (all categories 80%+)
    - Chapter Mastery (all chapters 80%+)
    - Speed Demon (50 questions in one session)
    - Early Bird, Night Owl, Weekend Warrior
    - Exam Ready (all exam focus 90%+)
  - Confetti celebration animations for new badges
  - Badge progress tracking (locked/unlocked states)

- **Admin Interface:**
  - Question management (add, edit, delete)
  - Search and filter by category, chapter, exam focus
  - Category manager (add/remove categories)
  - Bulk export/import (JSON)
  - Backup and restore functionality
  - "Reset to Original" button (loads from questions-original.js)
  - Network status indicator

- **Convex Integration:**
  - Cloud question database
  - Real-time sync (admin changes appear on student side)
  - Offline fallback to localStorage cache
  - Network status indicator (Live/Connecting/Offline)

- **PWA Features:**
  - Progressive Web App manifest
  - Service worker for offline support
  - Install to home screen
  - Responsive design (mobile, tablet, desktop)
  - Fast loading with localStorage caching

- **Question Bank:**
  - 163 questions covering:
    - Food safety fundamentals
    - Personal hygiene
    - Cross-contamination
    - Time and temperature control
    - Cleaning and sanitizing
    - Facility design
    - Pest management
    - HACCP principles
    - Regulatory compliance
  - All questions include:
    - Question text
    - 4 multiple choice options
    - Correct answer
    - Helpful hint (doesn't give away answer)
    - Detailed explanation
    - Category tag
    - Chapter number (1-15)
    - Exam focus flag

### Technical Stack
- React 18 (via CDN, no build step)
- Tailwind CSS (via CDN)
- Convex backend
- localStorage for caching
- GitHub Pages deployment
- No passwords or sensitive data

---

## Notes

### Version Format
- `MM-DD-YYYY-BUILD` where BUILD increments for same-day changes
- Example: `02-09-2026-1`, `02-09-2026-2`, etc.
- Reset build to 1 on new date

### Question Bank History
- **Initial:** 163 questions (Jan 2026)
- **02-09-2026-3:** 195 questions (added 32 from Quiz #2 and Ch 10 lecture)
- **02-15-2026-1:** 219 questions (added 24 from Class 8 & 9 recordings)
- **02-15-2026-2:** 251 questions (added 32 from Quiz #3 & #4)
- **02-20-2026-1:** 298 questions (added 47 from Class #10 exam review)
- **02-20-2026-2:** 342 questions (added 44 from Class #11 practice exam & Mock Exam docx)

### Known Issues
- Convex deployment shows benign warning about unknown `deployment` property in `convex.json` (ignore it)
- Question content changes require "Reset to Original" button in admin to sync to Convex (not automatic)

### Future Enhancements
- Migrate from HTTP polling to Convex SDK for WebSocket-based real-time updates
- Additional gamification features
- More detailed analytics for professor
- Printable study guides
- Mobile app versions (iOS/Android)
