# Phase 2 — Data & Security (Doshomik Lab, Tasks 3–5)

This folder holds **Phase 2** (Weeks 3–4, "Data and sign-in"): Tasks 3–5.
All three open once Tasks 1–2 are submitted, and you can do them in any
order. Until then they are closed, not missing. The suggested order is
3 → 4 → 5.

**Optional tip — Task 4 before Task 3?** Set up Prisma with only the Better Auth tables
plus `LearnerProfile` and `LearnerStreak`; Task 3 adds the vocabulary
models later.

## Goal

Understand data modelling, authentication, authorisation and testing.

## Tasks

| # | Task | Builds |
|---|---|---|
| 3 | [Database and vocabulary](https://github.com/DoshomikIELTS/doshomik-lab/issues/3) | Prisma schema, idempotent seed and the vocabulary pages |
| 4 | [Sign-in](https://github.com/DoshomikIELTS/doshomik-lab/issues/4) | Better Auth social sign-in with learner rows created on sign-up |
| 5 | [Route protection](https://github.com/DoshomikIELTS/doshomik-lab/issues/5) | Four-class route model, middleware and your first test suite |

## Before you start

Read [the learning path for this phase](learning-path.md).
This is the heaviest phase in the Lab — budget real time for it, and finish
the acceptance criteria before chasing stretch goals.

## Submission

One PR per task, into your own `main`. Milestone at the end of Phase 2:
real data from Postgres, Google sign-in, protected routes, your first test
suite. See [the developer guide](../guide/README.md#3-the-development-cycle).
