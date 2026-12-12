# Product Assessment Report

**Developer:** mdmonjurulislam2071

**Audit:** 1 (Phase 1, Week 1)

**Areas covered:** #14, #15, #16, #17, #18, #19, #20, #21, #22, #23, #24, #25, #26, #27, #28, #29, #30, #31, #32, #33

## 1. Product overview

Doshomik IELTS is a free IELTS preparation web platform designed for learners (especially in Bangladesh, with optional Bengali translations on vocabulary cards) to build foundational English skills and practice exam sections. It combines structured vocabulary sets, grammar lessons, spaced-repetition flashcards, interactive quizzes, streak/XP-tracked skill practice, and full 4-skill IELTS mock tests with unofficial band score estimates.

## 2. User journeys explored

- **Landing & discovery (`/`)**: Explored hero CTAs, stats ticker, section anchors (`#score-pred`), dark/light mode toggle, desktop navbar, mobile bottom bar, and mobile overflow menu.
- **Registration & login (`/register`, `/verify-email`, `/login`, `/forgot-password`, `/reset-password`)**: Checked route handling/redirects, Google and email magic-link authentication, empty/invalid form validation, and disabled social provider buttons.
- **Dashboard (`/dashboard`)**: Reviewed study streak, daily goal progress, `TODAY'S PLAN` actions, `DOSHOMIK CONNECT` Discord verification instructions, and mock test entry cards.
- **Vocabulary & Fundamentals (`/vocabulary`, `/fundamentals`, `/fundamentals/vocabulary/[setId]`, `/fundamentals/grammar/[topic]` + `/quiz`)**: Tested vocabulary redirects, module filtering/ordering, flashcard preview (signed out and signed in), grammar lessons, and grammar quizzes.
- **Flashcards & Study (`/flashcards`, `/flashcards/[id]`, `/study/flashcards`, `/study/flashcards/[setId]`)**: Tested module list, detail viewer, active deck study mode (`Start Studying`, `Show definition`, `I didn't know` / `I knew it`), and route handling.
- **Vocabulary Quiz (`/study/vocab-quiz`, `/study/vocab-quiz/[setId]`)**: Tested Multiple choice, Match, and Fill-in (`?mode=fill`) modes, XP/score updates, and answer feedback.
- **Practice (`/practice`, `/practice/[setId]`, `/practice/[setId]/[lesson]`)**: Explored 37 practice sets, tested a Spelling practice lesson (`/practice/s1/1`), checked answer validation (`Check` -> `Continue`), and observed live study-time heartbeat updates.
- **Mock Tests (`/mock-tests`, `/mock-tests/[mockId]/*`)**: Explored Mock Test 1 in both full-exam flow (`?flow=full`) and section views across Listening, Reading, Writing, and Speaking, including audio playback, `Options` (contrast & font size), `Notes` drawer, and question palette navigation.

## 3. Usability problems

- [Landing — Desktop] Top navbar lacks `Sign in` / `Register` and `Search` buttons, requiring unauthenticated visitors to scroll down the landing page to reach auth CTAs (whereas Mobile exposes both in the bottom bar and 3-dots menu).
- [Landing — Mobile] `Community` is completely absent from both the mobile bottom navigation bar and the top-right 3-dots menu (unlike Desktop's top navbar).
- [Landing — Desktop] Clicking `"See Your Estimate"` (`#score-pred`) jumps to the section while its scroll-reveal fade-in is still at low opacity, briefly making `"Know your band score."` look faded out.
- [Navigation — Desktop (Signed in)] Desktop top navbar still links `Home` to the marketing landing page `/` (which does not redirect to `/dashboard`), and provides **no `Dashboard` link** and **no user avatar/profile/sign-out menu**—unlike Mobile's bottom bar (`Home` -> `/dashboard`, `Me` -> `/profile`) and 3-dots menu (`Settings`, `Sign out`).
- [Fundamentals — Desktop & Mobile] On `/fundamentals/vocabulary/education_learning`, `Previous` points to `economy_business_finance` (Medium) and `Next` points to `employment_workplace` (Medium) in alphabetical slug order rather than matching the difficulty-ordered card grid on `/fundamentals`.
- [Dashboard — Desktop & Mobile] The `"Full Mock Test 1"` card description states `"3 sections: Listening 30 min, Reading 60 min, Writing 60 min"`, omitting Speaking even though `/mock-tests/1/speaking` is part of Mock Test 1.
- [Flashcards Study — Desktop & Mobile] Once a learner clicks **Start Studying** on `/study/flashcards/[setId]`, there is no visible Back/Exit button inside the study screen. Moreover, the `"Back to Vocabulary"` link in Preview mode goes to `/fundamentals` (via `/vocabulary` redirect) instead of back to the vocabulary set.
- [Practice — Desktop & Mobile] `/practice` lists all 37 sets sequentially with no category/skill filter (unlike `/fundamentals` and `/flashcards`). On Desktop (`1280x800`), the bottom option (`One c, double s`) in `/practice/s1/1` sits right against the sticky `Check` bar before scrolling.
- [Vocabulary Quiz — Mobile] In **Match** mode on `375x812`, 5 words and 5 meanings stack vertically, requiring vertical scrolling to pair top words with bottom meanings.
- [Mock Tests — Mobile] Player headers heavily truncate test titles on `375x812` (`Reading Practic...`, `Writing Practic...`, `Test 3: E...`).
- [Dev Board — Desktop (Extra observation)] On `/dev/board` in Dark mode (`1280x800`), the `"HEY 2!"` eyebrow text at the top of the `"Join the dev team"` card collides partially underneath the floating pill navbar.

## 4. Accessibility problems

- [Flashcards Study — Mobile & Desktop] The three icon-only deck controls (`<`, Shuffle, `>`) on `/study/flashcards/[setId]` have empty accessible names (`BUG-24-02`).
- [Grammar, Dashboard, Study, Practice, Mock Tests — Desktop & Mobile] Multiple pages render nested `<main>` landmarks (`<main>` inside `<main>`, and 3 nested `<main>` elements on Mock Test Listening/Reading/Writing players), confusing screen-reader landmark navigation (`BUG-29-01`).
- [All tested pages — Desktop & Mobile] DevTools consistently reports `[issue] A form field element should have an id or name attribute` (count: 1) across public and authenticated pages.
- [Study & Mock Tests — Desktop & Mobile] `/study/flashcards/[setId]`, `/study/vocab-quiz/[setId]`, and `/mock-tests/1/{listening,reading,writing}` keep the generic document `<title>` `"Doshomik IELTS | Your path to Band 7+"` instead of descriptive per-module titles (unlike `/mock-tests/1/speaking`).
- [Mock Tests — Mobile & Desktop] Positive highlight: the `Options` accessibility menu in the Listening/Reading/Writing player provides helpful **Contrast** (`Default`, `Black on white`, `White on black`, `Yellow on black`) and **Text Size** (`Regular`, `Large`, `Extra large`) controls.

## 5. Performance concerns

- [Public & Study pages — Desktop & Mobile] Unused preloaded CSS warnings (`_next/static/css/*.css` preloaded via `<link rel="preload">` but unused after window load) appear consistently in the console on `/`, `/register`, `/fundamentals/grammar/articles/quiz`, `/dev/board`, `/study/flashcards/[setId]`, and `/study/vocab-quiz/[setId]`.
- [Mock Tests — Desktop & Mobile] Audio (`/listening-tests/test-03/full.mp3`, `206` partial content) and Writing Task 1 images (`2.jpg`) loaded reliably with no failed media requests during testing.

## 6. Missing feedback or loading states

- [Register & Login — Desktop & Mobile] Clicking the disabled `Facebook` and `X` buttons produces zero visual feedback or `"Coming soon"` tooltip despite looking like active dark primary buttons (`BUG-17-01`).
- [Mobile Navigation — Mobile] Before client hydration completes on Mobile, the bottom navigation bar briefly displays signed-out links (`Home` -> `/`, `Me` / `Sign in` -> `/login`) before switching to `/dashboard` and `/profile`.
- [Flashcards — Desktop & Mobile] `/flashcards` shows a brief `"Loading flashcards…"` text state before rendering the 37 modules, rather than a skeleton layout matching the card grid.
- [Vocabulary Quiz — Desktop] Immediately after clicking Start on Q1 of `/study/vocab-quiz/education_learning`, Option B (`dependence`) briefly shows a blue focus/hover ring before user interaction.

## 7. Inconsistent experiences

- [Flashcards — Desktop & Mobile] Three separate routes implement three completely different Flashcard UIs and feature sets:
  1. `/fundamentals/vocabulary/[setId]` (Part of speech, Synonym, Antonym, Bangla reveal pills, Study mode modal, Word List)
  2. `/flashcards/[id]` (Simple flip + `Still Learning` / `Got it ✓`, no reveal pills, no Study mode picker, no Word List, and breadcrumb collides behind header)
  3. `/study/flashcards/[setId]` (Preview -> `Start Studying` -> `I didn't know` / `I knew it` + keyboard shortcuts, clipped definition text)
- [Fundamentals — Desktop & Mobile] On `/fundamentals`, Vocabulary & Spelling cards show a lock icon + `"Sign in to take the quiz"`, whereas on `/fundamentals/vocabulary/education_learning`, the `"Study this set"` pills (`Flashcards`, `Quiz`, `Review due`) have no lock indicator even though all three redirect signed-out users to `/login`.
- [Index Route Handling — Desktop & Mobile] `/vocabulary`, `/vocabulary/[setId]`, `/fundamentals/grammar`, `/fundamentals/vocabulary`, `/verify-email`, `/forgot-password`, and `/reset-password` cleanly redirect to parent/login pages, whereas `/study/flashcards`, `/study/vocab-quiz`, and `/practice/[setId]` return 404 Not Found (`BUG-24-04`, `BUG-26-01`, `BUG-32-02`).
- [Dashboard — Desktop & Mobile] In `TODAY'S PLAN`, `"Practise vocabulary"` renders as plain centered text without a border or arrow directly above `"See the full study plan"` pill button, looking inconsistent with surrounding action controls.

## 8. Feature ideas

- [Practice — Desktop & Mobile] Add category/skill filter tabs (Spelling, Grammar, Reading, Listening, etc.) and difficulty badges on `/practice`, matching `/fundamentals` and `/flashcards`.
- [Mock Tests — Desktop] Add a distraction-free `"Focus / Exam Mode"` shell (hiding the global marketing header and footer) across `/mock-tests/[mockId]/*` so desktop learners get full-height split panes like Mobile.
- [Navbar — Desktop] Add a direct `Dashboard` link and a user profile/sign-out menu in the Desktop header when signed in.

## 9. Cross-device notes

- **Landing layout order (`/`)**: On Desktop (`1280x800`), the scrolling stats ticker sits *below* the hero CTA buttons; on Mobile (`375x812`), it renders *above* the hero badge and headline right beneath the header.
- **Navigation parity**: Desktop header exposes `Community` and `Careers` but omits `Dashboard`, `Search`, and `Sign in / Profile`; Mobile exposes `Dashboard` (`Home`), `Profile` (`Me`), `Search`, `Settings`, and `Sign out`, but omits `Community`.
- **Mock Test player ergonomics**: Mobile (`375x812`) provides a clean tabbed layout (`Passage`/`Questions`, `Task`/`Your answer`) with no global header/footer stealing vertical space. By contrast, Desktop (`1280x800`) keeps the global footer visible, shrinking the Reading/Listening/Writing workspace to ~210px (`BUG-31-01`).
- **Horizontal overflow**: Verified zero unintended horizontal scrollbars across all tested routes on both `1280x800` and `375x812`.

## Linked bug reports

| Bug ID | Area / Issue | Title | Severity |
|---|---|---|---|
| [BUG-17-01](bugs/BUG-17-01.md) | #17 Register & email verification — Desktop | Disabled Facebook and X auth buttons appear visually active on `/register` and `/login` | Medium |
| [BUG-19-01](bugs/BUG-19-01.md) | #19 Login & password recovery — Desktop | Desktop `/login` card top border collides with the fixed top header hairline | Low |
| [BUG-21-01](bugs/BUG-21-01.md) | #21 Dashboard — Desktop | Ordered list step numbers missing in `"DOSHOMIK CONNECT"` Discord verification card on `/dashboard` | Low |
| [BUG-24-01](bugs/BUG-24-01.md) | #24 Flashcards & study — Mobile | Flashcard definition text vertically clipped at the top inside `/study/flashcards/[setId]` | Medium |
| [BUG-24-02](bugs/BUG-24-02.md) | #24 Flashcards & study — Mobile | Previous, Shuffle, and Next icon buttons have no accessible names on `/study/flashcards/[setId]` | Medium |
| [BUG-24-03](bugs/BUG-24-03.md) | #24 Flashcards & study — Mobile | Top breadcrumb (`← All Flashcards`) overlaps behind fixed header on `/flashcards/[id]` | Medium |
| [BUG-24-04](bugs/BUG-24-04.md) | #24 Flashcards & study — Mobile | `/study/flashcards` index route returns 404 Page Not Found | Medium |
| [BUG-26-01](bugs/BUG-26-01.md) | #26 Vocabulary quiz — Mobile | `/study/vocab-quiz` index route returns 404 Page Not Found | Medium |
| [BUG-28-01](bugs/BUG-28-01.md) | #28 Fundamentals — Mobile | Clicking `Got it ✓` while signed out logs 19 `Uncaught (in promise) Object` console errors on `/fundamentals/vocabulary/[setId]` | Medium |
| [BUG-28-02](bugs/BUG-28-02.md) | #28 Fundamentals — Mobile | Mobile `"Sign in to continue"` bottom-sheet leaves a 4–5px gap exposing sliced bottom nav labels | Low |
| [BUG-29-01](bugs/BUG-29-01.md) | #29 Fundamentals — Desktop | Nested `<main>` landmarks rendered inside `<main>` on Grammar, Dashboard, Study, Practice, and Mock Test pages | Low |
| [BUG-30-01](bugs/BUG-30-01.md) | #30 Mock tests — Mobile | Missing question stems and item labels on Mock Test 1 Listening Q9, Q10, and Part 2 Q11 | High |
| [BUG-30-02](bugs/BUG-30-02.md) | #30 Mock tests — Mobile | Raw Markdown asterisks (`*Mola mola*`) rendered verbatim in Mock Test 1 Reading passage | Low |
| [BUG-30-03](bugs/BUG-30-03.md) | #30 Mock tests — Mobile | Full Mock Test mode displays `"PRACTICE · LISTENING"`, `"Finish practice"`, `"Writing Practice Test 02"`, and `+ Show help` | Medium |
| [BUG-31-01](bugs/BUG-31-01.md) | #31 Mock tests — Desktop | Desktop Mock Test player panes compressed to ~210px height because global header and footer consume viewport space | Medium |
| [BUG-31-02](bugs/BUG-31-02.md) | #31 Mock tests — Desktop | Desktop Mock Test `Notes` drawer clips footer text and hides `Audio is playing` / `Options` / `Notes` header controls | Medium |
| [BUG-32-01](bugs/BUG-32-01.md) | #32 Practice — Mobile | Spelling practice lesson (`/practice/s1/1`) asks `"WHAT DOES THIS WORD MEAN?"` for spelling-rule choices | Medium |
| [BUG-32-02](bugs/BUG-32-02.md) | #32 Practice — Mobile | `/practice/[setId]` (e.g. `/practice/s1`) returns 404 Page Not Found | Medium |
