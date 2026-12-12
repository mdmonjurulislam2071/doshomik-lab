# Assigning work to a developer

Each student developer goes through the program on their own: they do all
three audits and build all ten tasks in their own Lab, with a lead or
reviewer giving feedback along the way. A lead's job is not to split the
work up, but to make a few small decisions per developer, keep reviews
moving, and make sure nobody works in isolation.

## Who reviews

Give every developer a named reviewer before Week 1. The reviewer:

- Accepts audit reports and build tasks on the
  [board](https://doshomikielts.com/dev/board), or approves the task's pull
  request on GitHub.
- Answers questions on the developer's issues and PRs, and in the weekly
  check-in (see [communication](communication.md)).
- Asks the developer to walk through their code before accepting a task.

Once a developer is a few tasks in, they can start reviewing other
students' PRs too: reading code that isn't their own is a skill they will
need constantly in the production codebase, and the quality of the
feedback they give is itself a signal (see [evaluation](evaluation.md)).

## Audit 1 (Week 1): the core journey

Audit 1 covers ten core-journey areas, each on mobile and desktop (see
[Audit 1](../week-1/README.md) and [issue #11](https://github.com/DoshomikIELTS/doshomik-lab/issues/11)).
By default a developer covers every area on both viewports. If several
people are auditing at the same time, you can give each one a subset of
the areas instead, so the week stays manageable — tell them which.

## Audit 2 (Week 2): the rest of the site

Audit 2 covers the other ten areas, again on both mobile and desktop (see
[Audit 2](../week-2/README.md) and [issue #12](https://github.com/DoshomikIELTS/doshomik-lab/issues/12)).
Audit 2 shares Week 2 with Audit 3 and Tasks 1–2, so if several people
are auditing at the same time, consider giving each one a subset of the
areas (five is a reasonable load) rather than all ten. Their report covers
the areas they were given.

## Audit 3 (Week 2): one component

Each developer traces one real system component (see
[Audit 3](../week-3/README.md)). Let them pick one, or suggest the one
closest to what they tested in Audits 1–2, since they already have
context on it. Good choices:

| Component | Trace |
|---|---|
| Vocabulary and learning features | Vocabulary sets → flashcard study → study events and word progress |
| Authentication and the dashboard | Google sign-in → session → dashboard data |
| The practice player | Lesson content → exam-style player → grading and saved attempts |

## Build tasks (Phases 1–4)

Every developer builds all ten tasks themselves, in their own Lab. Tasks
open **by phase**: every task in a phase unlocks once all tasks in the
earlier phases are submitted, and inside a phase the developer can take
the tasks in any order (see [the roadmap](../roadmap/README.md)). The
suggested order is the task number order. Two optional tips for doing a
task out of order:

- **Task 4 before Task 3:** set up Prisma with only the Better Auth tables
  plus `LearnerProfile` and `LearnerStreak`; Task 3 adds the vocabulary
  models later.
- **Task 8 before Task 6:** save quiz results with a server action straight
  through Prisma, then switch to the study-event API when building Task 6.

The weeks are a guide, not a deadline: a developer who falls behind keeps
going at their own pace rather than skipping ahead. Developers can research
and discuss with other students, but each one implements and explains
their own PR.

## Don't turn this into a race

Do not let developers compete to finish first. Judge engineering quality,
independence, communication, learning speed and reliability — see
[the evaluation framework](evaluation.md). A developer who finishes six
tasks with careful, well-tested, well-explained work is doing better than
one who rushes through all ten.
