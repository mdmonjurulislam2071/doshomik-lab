# Roadmap

Where a student developer goes, from the first day to shipping in the
production codebase.

```mermaid
flowchart LR
  M0[Month 0<br/>Prerequisites] --> P1[Phase 1 · Weeks 1-2<br/>Audit and foundations<br/>Audits 1-3, Tasks 1-2]
  P1 --> P2[Phase 2 · Weeks 3-4<br/>Data and sign-in<br/>Tasks 3-5]
  P2 --> P3[Phase 3 · Weeks 5-6<br/>Learning features<br/>Tasks 6-8]
  P3 --> P4[Phase 4 · Weeks 7-8<br/>Progress and lessons<br/>Tasks 9-10]
  P4 --> W9[Week 9+<br/>Production codebase<br/>Contribute, then own a feature]
  W9 --> C[Core team]
```

The whole programme is one progression: **Audit → Build → Contribute.**
Onboarding is **8 weeks in four two-week phases**: Phase 1 opens with the
three audits and the first two Lab tasks, and Phases 2–4 finish the Lab.
Production work starts from **Week 9**, once all ten tasks are actually
done, not on a fixed calendar date. Month 0 is the self-paced preparation
before Week 1.

| Stage | Goal | You finish with | Level |
|---|---|---|---|
| Month 0 (self-paced) | Fill gaps in the basics | The [prerequisite checklist](../month-0/README.md) ticked | Recruit |
| Phase 1 (Weeks 1–2 — Audit and foundations) | Understand the real product and one real system component, then start your Lab | Audits 1–3: two product assessments with bug reports, and a technical system assessment — see [the audit docs](../README.md) — plus Tasks 1–2 | Recruit → Apprentice |
| Phase 2 (Weeks 3–4 — Data and sign-in) | Add the database, sign-in and route protection to your Lab | Tasks 3–5 accepted | Apprentice → Builder |
| Phase 3 (Weeks 5–6 — Learning features) | Build the API layer, flashcard study and the vocabulary quiz | Tasks 6–8 accepted | Builder → Engineer |
| Phase 4 (Weeks 7–8 — Progress and lessons) | Connect it all: progress dashboard, lessons and the practice player | Tasks 9–10 accepted, a live Vercel lab, your own `docs/ARCHITECTURE.md` | Engineer → Contributor |
| Week 9+ — Contribute (supervised) | Work in the real codebase with a mentor | 3–5 merged production PRs (fixes, tests, small features) | Contributor |
| Week 9+ — Own a feature | Own one feature from design to deploy | A feature doc in `docs/features/`, the feature live on doshomikielts.com | Contributor → core team |

## Weeks 1–8, day by day

This page is the big picture. For what to actually do each week — the
exact issue, what to read first, what to submit — see
[the docs index](../README.md): one folder per week directly under
`docs/` (`week-1`, `week-2` .. `week-7`), in order.
The folder names are older than the phases: `week-1` to `week-3` hold
Audits 1–3, and `week-4` to `week-7` hold Phases 1–4 (Tasks 1–2, 3–5,
6–8 and 9–10). [Developer assignment](../team/developer-assignment.md)
covers how leads assign reviewers, audit areas and the Audit 3 component.

## Weekly rhythm

How to pace each type of week — what the issue tells you to build is one
thing, when to do which part of it is another:

| Day | Audit weeks (Weeks 1–2) | Build weeks (Weeks 2–8) |
|---|---|---|
| Monday | Read the audit assignment. Audits 1–2: start testing your areas, mobile and desktop. Audit 3: read your component's entry point files. | Read the week's learning path and the task issue. Read the real system files it lists. Write a short plan in a draft PR. |
| Tue – Thu | Test, investigate and take notes daily — log bugs as you find them, not all at once at the end. Ask in the team channel after one hour stuck. | Build in small commits. Test as you go. Ask in the team channel after one hour stuck. |
| Friday | Finish the report, present findings in the weekly discussion, submit on the board. | Run `lint`, `test` and `build`, check the preview on a phone and in dark mode, fill in the PR template, submit on the board. |
| Weekend | Read one [system design chapter](../system-design/README.md) relevant to your assigned area. | Review one other student's PR if you're a reviewer; otherwise read one [system design chapter](../system-design/README.md). |

## Levels

Accepted tasks raise your level on the [board](https://doshomikielts.com/dev/board):

| Level | Accepted tasks | What it means |
|---|---|---|
| Recruit | 0 | You have joined and set up your lab |
| Apprentice | 2 | You can build a themed, accessible UI |
| Builder | 4 | You can connect a UI to a database and sign users in |
| Engineer | 7 | You can design APIs, business rules and interactive study screens |
| Contributor | 10 | You understand the whole system and get access to the production codebase |

Audits open one after another. Build tasks open **by phase**: every task in
a phase unlocks once all tasks in the earlier phases are submitted, and
inside a phase you can do them in any order. Because unlocking depends on
submission, not acceptance, you can start the next phase while a review is
pending. Fix review comments before you go further ahead.

## After Week 8

### Week 9+: production codebase (Contribute)

When you reach Contributor, a lead gives you access to the production
repository and a first issue. Expect:

- Issues labelled `good first issue`, then `help wanted`, picked with your mentor
- The production workflow: `development` branch → CI → PR to `master` → deploy (see the real `AGENTS.md`)
- A required `development_log.md` entry on every push
- Reviews from a lead on every PR; you also start reviewing lab PRs

Good first areas, in rising difficulty:

1. Tests for an untested pure helper in `src/lib/`
2. Accessibility fixes found with Lighthouse or a screen reader
3. A content import (a vocabulary set, a grammar lesson)
4. A small feature behind an existing page (a filter, an empty state)
5. A new API route plus service plus tests

### Then: own a feature

You pick (or are given) one feature from the product roadmap and own it:

1. Write a short design doc in `docs/features/<feature>.md` (purpose, architecture, database changes, API contract, risks)
2. Get it reviewed by a lead before writing code
3. Build it in small PRs, with tests and a migration if needed
4. Ship it to production and watch it for a week
5. Present it to the team in 10 minutes

### Where the product is going

The real platform is a modular monolith that grows module by module. Areas
where student developers will be needed from Week 9:

| Area | Examples |
|---|---|
| IELTS modules | Reading and listening question engines, writing submissions, speaking practice with Dot |
| Learning engine | Better spaced repetition, adaptive study plans, readiness score |
| Community | Posts, friends, public profiles, notifications |
| Platform | Performance on low-end Android phones, observability, Redis-backed rate limiting, background jobs |
| AI | Writing and speaking feedback (feedback only, never official band scores) |

## More

- [Skills by level](skills.md): the checklist of what you should be able to do at each level
- [Weeks](../README.md) — each build phase's own `learning-path.md` is in its folder (`week-4` to `week-7`)
- [System design handbook](../system-design/README.md)
