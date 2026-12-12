# Phase 3 — Application Logic (Doshomik Lab, Tasks 6–8)

This folder holds **Phase 3** (Weeks 5–6, "Learning features"): Tasks 6–8.
All three open once Tasks 1–5 are submitted, and you can do them in any
order. Until then they are closed, not missing. The suggested order is
6 → 7 → 8.

**Optional tip — Task 8 before Task 6?** Save quiz results with a server action straight
through Prisma, then switch to the study-event API when you build Task 6.

## Goal

Build functional features, manage state and implement business logic.

## Tasks

| # | Task | Builds |
|---|---|---|
| 6 | [API and services](https://github.com/DoshomikIELTS/doshomik-lab/issues/6) | Study session and event APIs, word progress state machine, rate limits |
| 7 | [Flashcard study](https://github.com/DoshomikIELTS/doshomik-lab/issues/7) | Flip, rate, keyboard shortcuts, swipe and haptics |
| 8 | [Vocabulary quiz](https://github.com/DoshomikIELTS/doshomik-lab/issues/8) | Multiple choice with smart distractors and fuzzy typed answers |

## Before you start

Read [the learning path for this phase](learning-path.md).
Task 6 is the backbone every later screen calls into — get its state
machine right before building on top of it.

## Submission

One PR per task, into your own `main`. Milestone at the end of Phase 3: a
learner can study a set with flashcards and a quiz, and progress is saved.
See [the developer guide](../guide/README.md#3-the-development-cycle).
