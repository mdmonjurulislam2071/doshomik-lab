# Audit 2: Product QA, second batch

This folder holds **Audit 2** (Phase 1, Week 2). Audit 3
([`week-3/`](../week-3/README.md)) and Tasks 1–2
([`week-4/`](../week-4/README.md)) run in the same week.

The same method as [Audit 1](../week-1/README.md), applied to the ten
areas Audit 1 didn't cover: community, personalisation, identity and
support surfaces. These get less traffic than the core learner journey,
which is exactly why they're more likely to have unnoticed problems.

## The 10 areas, on mobile and desktop

Ten areas, each tested separately on mobile and desktop — 20 sub-issues
under [the Audit 2 tracker](https://github.com/DoshomikIELTS/doshomik-lab/issues/12).
You test **both** mobile and desktop for each area. Audit 2 shares Week 2
with Audit 3 and Tasks 1–2, so plan your week: if several people are
auditing at the same time, your lead may give you a subset of the areas
(often five) — then cover both viewports of the areas you were given. The
checklist on [issue #12](https://github.com/DoshomikIELTS/doshomik-lab/issues/12)
lists the issue for each area and viewport.

| # | Area | Paths |
|---|---|---|
| 1 | Skill Academy | `/skill-academy`, `/skill-academy/[section]` |
| 2 | Community | `/community`, `/community/[id]` |
| 3 | Profile | `/profile` |
| 4 | Settings | `/settings` |
| 5 | Notifications | `/notifications`, `/notifications/[id]` |
| 6 | Achievements | `/achievements` |
| 7 | Study plan | `/study-plan`, `/path` |
| 8 | Public profile pages | `/u/[handle]` |
| 9 | About & team | `/about`, `/team` |
| 10 | Careers / hiring | `/hiring`, `/hiring/apply` |

## Assignments

Same as Audit 1 — product exploration, functional testing, UI/UX
assessment, bug investigation, research — for these ten areas. One
addition worth watching for: shared components (the navbar, auth state,
notification badges) can produce the same bug in more than one place. If
something here looks like an Audit 1 bug again, say so in your report — it's
a stronger signal of where the actual root cause lives.

## What to submit

Same two deliverables as Audit 1, now covering this audit's areas:

1. **Bug reports** — [the bug report template](templates/bug-report.md), one per genuine issue.
2. **Product assessment report** — [the template](templates/product-assessment-report.md), one for all your areas (both viewports), covering usability, accessibility, performance, missing feedback states, inconsistency, and feature ideas.

## Review questions

- Did you find a bug here that's actually the same root cause as an
  Audit 1 bug, just showing up in a different place? How did you tell?
- Which of your areas got the fewest obvious issues, and how did you
  decide there was nothing wrong rather than that you didn't look hard
  enough?

## Submission

Follow [the audits' submission guidance](../README.md#submitting):
reports live in your own repo, linked from your board. Audits open one
after another: [Audit 3: System research](../week-3/README.md) opens once
this one is submitted.
