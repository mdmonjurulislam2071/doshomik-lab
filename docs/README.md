# Doshomik Lab docs

Everything a new student developer needs for the 8 weeks before
production access — four two-week phases: Audits 1–3 and your first Lab
tasks in Phase 1, then the rest of your own Lab in Phases 2–4 — and to
understand the real system well enough to work on it from Week 9.

If you are thinking of joining, this is the whole program, in the open.
You will learn to test and investigate a real product, read an unfamiliar
system, and build a small version of it yourself — Git and pull requests,
Next.js, Prisma and Postgres, sign-in, testing and deployment — with a
reviewer on every task. Nobody expects you to know all of it on day one;
the program is built to teach it, and asking for help is part of the job
(see [getting help](guide/README.md#6-getting-help)).

**The root folders here are the program's steps, in order:** `month-0`,
`week-1` through `week-7`. The folder names are older than the phases:
`week-1` to `week-3` hold Audits 1–3, and `week-4` to `week-7` hold
Phases 1–4 (see [the map below](#map-of-this-folder)). Each one holds
everything that step needs — the issue to open, what to read, what to
submit — so you never have to jump to a different top-level folder to
finish it. `roadmap/`, `system-design/`, `guide/`, `team/` and
`glossary.md` are shared reference material used across more than one
step.

## Start here

Read these in order on your first day, then come back to **1** every
single day after that:

1. [`week-1/`](week-1/README.md) (or whichever audit or phase you're on) — its folder is your daily entry point.
2. [The program README](../README.md) — the whole shape of the programme, in one page.
3. [The roadmap](roadmap/README.md) — the big picture: stages, levels, weekly rhythm, what comes after Week 8.
4. [The developer guide](guide/README.md) — set-up, workflow, conventions, definition of done, how to study.

Then skim the [system design handbook](system-design/README.md) once. You
do not need to understand all of it on day one. Come back to the chapter
that matches your current task.

## Finding the right issue, in order

**Only the issues you can work on now are open.** Audits and task issues
for later phases are intentionally closed until you reach them — see
["Why issues are closed, not deleted"](#why-issues-are-closed-not-deleted)
below. If you can't find an issue you expect, you're not meant to have it
yet.

- **Each week has a tracker issue** (labelled `tracker` and `week-1` to
  `week-8`): [Week 1 #54](https://github.com/DoshomikIELTS/doshomik-lab/issues/54)
  through [Week 8 #61](https://github.com/DoshomikIELTS/doshomik-lab/issues/61).
  It lists that week's issues, what to read and what "done" looks like.
  Only the current week's tracker is open.
- **Pinned** to the top of the [issue list](https://github.com/DoshomikIELTS/doshomik-lab/issues):
  the Audit 1 and Audit 2 trackers ([#11](https://github.com/DoshomikIELTS/doshomik-lab/issues/11),
  [#12](https://github.com/DoshomikIELTS/doshomik-lab/issues/12)) and the
  current week's tracker ([Week 1 #54](https://github.com/DoshomikIELTS/doshomik-lab/issues/54)).
  The Audit 3 tracker is [#13](https://github.com/DoshomikIELTS/doshomik-lab/issues/13).
- Every issue also has a **milestone**: "Audit 1 — Product QA",
  "Audit 2 — Product QA, second batch", "Audit 3 — System research", or
  "Phases 1–4 — Build Doshomik Lab" for the ten build tasks. Filter the
  issue list with `milestone:"Audit 1 — Product QA"` (swap the title for
  yours), or pick it from the [Milestones tab](https://github.com/DoshomikIELTS/doshomik-lab/milestones).
- Build task issues also carry a `phase-1` to `phase-4` label.
- To browse the full list oldest-first, which is the same as week order,
  use [this sorted view](https://github.com/DoshomikIELTS/doshomik-lab/issues?q=is%3Aopen+sort%3Acreated-asc) —
  GitHub's default "Newest" sort shows them backwards.

## Map of this folder

**The steps, in order — every developer.** The folder names stay as they
are (issues link to them), so use this table to match them to the plan:

| Folder | Holds | Weeks | Phase | Goal | Also contains |
|---|---|---|---|---|---|
| [`month-0/`](month-0/README.md) | Prerequisites | — (self-paced, before Week 1) | — | Fill gaps in the basics | — |
| [`week-1/`](week-1/README.md) | Audit 1 | 1 | 1 · Audit and foundations | Product QA: explore the live site, file bug reports | `templates/` |
| [`week-2/`](week-2/README.md) | Audit 2 | 2 | 1 · Audit and foundations | Product QA, second batch: the rest of the site | `templates/` |
| [`week-3/`](week-3/README.md) | Audit 3 | 2 | 1 · Audit and foundations | System research: one real component, read-only | `templates/` |
| [`week-4/`](week-4/README.md) | Tasks 1–2 | 2 | 1 · Audit and foundations | Design system, app shell | `learning-path.md` |
| [`week-5/`](week-5/README.md) | Tasks 3–5 | 3–4 | 2 · Data and sign-in | Database, sign-in, route protection | `learning-path.md` |
| [`week-6/`](week-6/README.md) | Tasks 6–8 | 5–6 | 3 · Learning features | API, flashcards, quiz | `learning-path.md` |
| [`week-7/`](week-7/README.md) | Tasks 9–10 | 7–8 | 4 · Progress and lessons | Dashboard, lessons, practice player | `learning-path.md` |

Each `week-1`..`week-3` folder has its own `templates/` (bug report,
product assessment, or technical system assessment — whichever that audit
uses); each `week-4`..`week-7` folder has its own `learning-path.md`, the
concept-first study guide for that phase: what to learn before the task,
official docs worth reading, the real-system files that explain the idea,
a suggested build order, a self-check, common mistakes and stretch goals.
Nothing is shared between these folders on purpose — copy a template if a
later step needs the same one, rather than reaching back into an earlier
folder.

**Shared reference material — every developer:**

| Folder | What it is | When to read it |
|---|---|---|
| [`roadmap/`](roadmap/README.md) | The big picture: Month 0, Phases 1–4, Week 9+, levels, weekly rhythm, what happens after Week 8 | Day one, then whenever you want the overview |
| [`system-design/`](system-design/README.md) | How Doshomik IELTS is built: layers, data model, auth, request lifecycle, learning engine, content, deployment, decisions | While building, and before Task 10's architecture write-up |
| [`guide/`](guide/README.md) | How to work: set-up, branches, PRs, conventions, how to study | Whenever you open a PR |
| [`glossary.md`](glossary.md) | Words used across the program and the codebase | When a word is unfamiliar |

**For program leads** — not needed to do the work, only to run the program:

| Folder | What it is |
|---|---|
| [`team/`](team/README.md) | Communication structure, how leads assign work and reviewers, the evaluation framework, the day-one announcement, and the component-learning template for Week 9+ |

## Phase 1 (Weeks 1–2): Audit & Feedback

### Audit 1 (Week 1) — Product QA

- Read [issue #11](https://github.com/DoshomikIELTS/doshomik-lab/issues/11) and its linked sub-issues: ten areas, each on mobile and desktop.
- Explore [doshomikielts.com](https://doshomikielts.com) like a real learner. No code of your own yet.
- File a [bug report](week-1/templates/bug-report.md) for every genuine, reproducible issue.
- Fill in the [product assessment report](week-1/templates/product-assessment-report.md) as you go.
- End of week: keep your reports in your own repo, link them on [your board](https://doshomikielts.com/dev/board).

Full detail: [`week-1/README.md`](week-1/README.md).

### Audit 2 (Week 2) — Product QA, second batch

- Read [issue #12](https://github.com/DoshomikIELTS/doshomik-lab/issues/12) and its linked sub-issues: ten more areas, each on mobile and desktop (your lead may give you a subset if several people are auditing at once).
- Same method, ten different areas: community, profile, settings, notifications and more.
- Watch for a bug that's actually the same root cause as something you saw in Audit 1.
- End of week: reports in your own repo, linked on your board.

Full detail: [`week-2/README.md`](week-2/README.md).

### Audit 3 (Week 2) — System research

- Read [issue #13](https://github.com/DoshomikIELTS/doshomik-lab/issues/13).
- Trace one real component — your choice, or the one your lead suggests (see [`week-3/README.md`](week-3/README.md)). Read-only access to the public reference repo ([`DoshomikIELTS/intro`](https://github.com/DoshomikIELTS/intro)) and the [system design handbook](system-design/README.md) — never the real production codebase.
- Fill in the [technical system assessment](week-3/templates/technical-system-assessment.md).
- Pick one bug from Audits 1–2 in your component and investigate a root cause and a possible fix.
- End of week: report in your own repo, linked on your board.

Full detail: [`week-3/README.md`](week-3/README.md).

## Phases 1–4 (Weeks 2–8): Build Doshomik Lab

Starts in Week 2, alongside Audits 2 and 3. Create your own copy
of this repo (see [the main README](../README.md#how-it-works-in-one-minute))
if you haven't already, then build in it, one pull request per task.
Tasks open **by phase**: every task in a phase unlocks once all tasks in
the earlier phases are submitted, and inside a phase you can do them in
any order. The suggested order is the task number order; when you do a
task out of order, its issue has a tip on what to set up first.

| Folder | Phase | Tasks |
|---|---|---|
| [`week-4/`](week-4/README.md) | 1 (Week 2) | [1](https://github.com/DoshomikIELTS/doshomik-lab/issues/1) Design system, [2](https://github.com/DoshomikIELTS/doshomik-lab/issues/2) App shell |
| [`week-5/`](week-5/README.md) | 2 (Weeks 3–4) | [3](https://github.com/DoshomikIELTS/doshomik-lab/issues/3) Database and vocabulary, [4](https://github.com/DoshomikIELTS/doshomik-lab/issues/4) Sign-in, [5](https://github.com/DoshomikIELTS/doshomik-lab/issues/5) Route protection |
| [`week-6/`](week-6/README.md) | 3 (Weeks 5–6) | [6](https://github.com/DoshomikIELTS/doshomik-lab/issues/6) API and services, [7](https://github.com/DoshomikIELTS/doshomik-lab/issues/7) Flashcard study, [8](https://github.com/DoshomikIELTS/doshomik-lab/issues/8) Vocabulary quiz |
| [`week-7/`](week-7/README.md) | 4 (Weeks 7–8) | [9](https://github.com/DoshomikIELTS/doshomik-lab/issues/9) Progress dashboard, [10](https://github.com/DoshomikIELTS/doshomik-lab/issues/10) Lessons and practice player |

What each task needs from earlier ones (when you do a task out of this
order, its issue says what to set up first):

```mermaid
flowchart TD
  T1[1 Design system] --> T2[2 App shell]
  T2 --> T3[3 Database and vocabulary]
  T3 --> T4[4 Sign-in]
  T4 --> T5[5 Route protection]
  T3 --> T6[6 API and services]
  T5 --> T6
  T6 --> T7[7 Flashcard study]
  T6 --> T8[8 Vocabulary quiz]
  T7 --> T9[9 Progress dashboard]
  T8 --> T9
  T1 --> T10[10 Lessons and player]
  T5 --> T10
  T9 --> T10
```

Full detail: each phase's own `learning-path.md` (in the folders linked
above), and [the developer guide](guide/README.md) for set-up, workflow
and conventions.

## Submitting

Keep your reports in your own repo (or wherever your board submission
points to) rather than posting bug counts publicly on the central
`doshomik-lab` issues — this isn't a competition, and a quiet, well
documented report is worth more than a loud one. Link your reports from
[your board](https://doshomikielts.com/dev/board) the same way you'll link
a PR and demo for every Lab task later.

## Evaluation

See [the evaluation framework](team/evaluation.md#audits-13) for
how leads score the audits — it isn't the same rubric used for
Doshomik Lab.

## Why issues are closed, not deleted

Build tasks for later phases are closed until they unlock, not missing —
they open when their phase becomes relevant, so the issue list only ever
shows what you should be looking at. Nothing is deleted or lost; each one
reopens when its phase starts. If you're curious what's coming, this page already
tells you — reading ahead is fine, starting early is not: the point of the
audits is to understand the product and system before you build.

## How the pieces fit

```mermaid
flowchart LR
  W[This step's folder<br/>what do I do right now?] --> T[Issue<br/>what do I build or investigate?]
  T --> L[learning-path.md / system design<br/>what do I need to know first?]
  L --> P[Your PR or report<br/>your own version]
  P --> B[Board review<br/>doshomikielts.com/dev/board]
  B -->|accepted| W
  R[Roadmap<br/>where is this all going?] -.-> W
```

## The one rule

Read the real system ([DoshomikIELTS/intro](https://github.com/DoshomikIELTS/intro))
to understand an idea, then close the tab and write your own version. These
docs explain designs and contracts on purpose, not finished code.
