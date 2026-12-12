# Doshomik Lab

The training environment for the **Doshomik Engineering Onboarding**
programme: four two-week phases, 8 weeks in all ([doshomikielts.com/dev](https://doshomikielts.com/dev)).

## Who this is for

Student developers who want real engineering experience on a product people
actually use. You don't need to know the whole stack yet: you need to be
curious, willing to read unfamiliar code, and happy to ask questions. Over
8 weeks you go from testing the live product to rebuilding its core
features in your own repo, with a reviewer giving feedback on every task.
Finish all ten tasks and you join the real codebase.

Interested? Start at [doshomikielts.com/dev](https://doshomikielts.com/dev)
and press **Join the team**. A lead approves you, and from then on a
reviewer gives you feedback on every audit and task you submit. You work
at your own desk, on your own repo, at your own pace within each phase.

## What this is, and what it is not

Doshomik Lab is where you build the engineering foundation you need before
touching production: Git and PR workflow, the stack, how to research an
unfamiliar technology, how to test and ship. You do this by rebuilding a
small version of Doshomik IELTS from scratch, in your own repo.

**This is not a request to rebuild the production platform in eight weeks,**
and it is not even where the program starts. What you are building toward — and
what the work actually looks like day to day — is reading unfamiliar code, investigating and reproducing
bugs, researching an approach before writing it, and eventually shipping
small, well-defined changes to a real codebase. So the program starts there
too: **four phases of two weeks each, 8 weeks before any production access.**

| Phase | Weeks | Focus | What you do |
|---|---|---|---|
| **1** | **1–2** | **Audit and foundations** | Audit 1–3: use, test and investigate the real **product and system** at [doshomikielts.com](https://doshomikielts.com) (no access to the real codebase). Then start your Lab with Tasks 1–2. |
| **2** | **3–4** | **Data and sign-in** | Tasks 3–5 |
| **3** | **5–6** | **Learning features** | Tasks 6–8 |
| **4** | **7–8** | **Progress and lessons** | Tasks 9–10 |
| — | **9+** | **Work in the real system** | Supervised, then owned, work in the real production codebase. |

Auditing and giving feedback before building means that by the time you
open Task 1, you've already used the real feature you're about to rebuild
and seen some of the engineering problems behind it — so the Lab tasks
read as "now build the thing you just investigated," not "follow these
instructions blindly."

- **Week by week, one folder each:** [`docs/`](docs/README.md) — everything that week needs, what to do right now
- **Issues, in order:** the current week's tracker and the Audit 1 and 2 trackers are [pinned to the top](../../issues); each build task carries a `phase-1` to `phase-4` label and a suggested week — see [finding the right issue](docs/README.md#finding-the-right-issue-in-order)
- **Phase 1, the audit:** [the assessment docs](docs/README.md) — two rounds of product QA, then system research
- **Phases 1–4, Build:** the ten [Lab issues](../../issues) (Task 1 to Task 10)
- **Where you are going:** [the roadmap](docs/roadmap/README.md) and [skills by level](docs/roadmap/skills.md)
- **What to learn for each Lab task:** that week's own `learning-path.md`, inside [its week folder](docs/README.md)
- **How the real system is built:** [the system design handbook](docs/system-design/README.md)
- **How to work:** [the developer guide](docs/guide/README.md)
- **For program leads:** [team docs](docs/team/README.md) — communication, assignment and evaluation
- **Everything in one place:** [docs index](docs/README.md) and [glossary](docs/glossary.md)
- **The real system, for reference:** [DoshomikIELTS/intro](https://github.com/DoshomikIELTS/intro)
- **Your board, submissions and reviews:** [doshomikielts.com/dev/board](https://doshomikielts.com/dev/board)

## Your 8 weeks

Each week has a tracker issue with that week's checklist, reading and
end-of-week goals. Start each week by opening its tracker.

| Week | Phase | Tracker | What you do |
|---|---|---|---|
| 1 | 1 | [#54](../../issues/54) | **Audit 1:** test the core learner journey on mobile and desktop, and report what you find |
| 2 | 1 | [#55](../../issues/55) | **Audit 2:** test the rest of the site · **Audit 3:** trace one real component end to end · **Task 1** Design system → **Task 2** App shell |
| 3 | 2 | [#56](../../issues/56) | **Task 3** Database and vocabulary · **Task 4** Sign-in |
| 4 | 2 | [#57](../../issues/57) | **Task 5** Route protection, and finish Phase 2 |
| 5 | 3 | [#58](../../issues/58) | **Task 6** API and services · **Task 7** Flashcard study |
| 6 | 3 | [#59](../../issues/59) | **Task 8** Vocabulary quiz, and finish Phase 3 |
| 7 | 4 | [#60](../../issues/60) | **Task 9** Progress dashboard |
| 8 | 4 | [#61](../../issues/61) | **Task 10** Lessons and practice player, and wrap up |
| 9+ | — | — | Work in the real codebase |

Inside a phase, take the tasks in number order unless you have a reason not
to; the board lets you do them in any order. A couple of tasks have tips
in their issue for when you do them out of order (for example Task 4
before Task 3). Stuck or behind? Say so early on Discord or to your lead:
the weeks are a guide, and a well-finished task beats a rushed one.

## Phase 1: Audit & Feedback (Weeks 1–2)

Before you write much code of your own, understand what you're rebuilding
and why it's built that way: two rounds of product QA, then system
research, alongside your first two Lab tasks.

| Audit | When | Assignment | Deliverable |
|---|---|---|---|
| 1 | Week 1 | [Product QA](docs/week-1/README.md) ([issue #11](../../issues/11), 20 sub-issues) — use the real site, find and document real bugs and usability issues | A product assessment report and your bug reports |
| 2 | Week 2 | [Product QA, second batch](docs/week-2/README.md) ([issue #12](../../issues/12), 20 sub-issues) — the rest of the site | A product assessment report and your bug reports |
| 3 | Week 2 | [System research](docs/week-3/README.md) ([issue #13](../../issues/13)) — read-only access to one real component, trace its architecture and data flow | A technical system assessment and an implementation proposal for a bug you found in Audits 1–2 |

See [the assessment docs](docs/README.md) for the full assignments,
templates and what reviewers look for. (The doc folders keep their
original `week-1` to `week-3` names: they hold Audits 1 to 3.)

## Phases 1–4: Build Doshomik Lab (Weeks 1–8)

Ten tasks over four two-week phases. The weeks are a guide, not a
deadline — some tasks (sign-in, the API layer, the practice player) are
considerably heavier than others, and finishing the acceptance criteria well
beats rushing to Task 10. See [the roadmap](docs/roadmap/README.md) for
what comes after.

| Phase | Weeks | Tasks | Goal |
|---|---|---|---|
| **1 · Audit and foundations** | 1–2 | [1](../../issues/1) Design system, [2](../../issues/2) App shell | Understand the product, frontend conventions, Git workflow, responsive design and deployment |
| **2 · Data and sign-in** | 3–4 | [3](../../issues/3) Database and vocabulary, [4](../../issues/4) Sign-in, [5](../../issues/5) Route protection | Understand data modelling, authentication, authorisation and testing |
| **3 · Learning features** | 5–6 | [6](../../issues/6) API and services, [7](../../issues/7) Flashcard study, [8](../../issues/8) Vocabulary quiz | Build functional features, manage state and implement business logic |
| **4 · Progress and lessons** | 7–8 | [9](../../issues/9) Progress dashboard, [10](../../issues/10) Lessons and practice player | Connect components into a coherent application, and explain the architecture |

Besides the ten build tasks, a lead may also open **research**, **bug
investigation** or **code reading** issues (see the
[issue templates](../../issues/new/choose)) at any point, including during
the audit. These exist on purpose: research and reading
unfamiliar code are part of the job, not a detour from it.

## How it works, in one minute

1. Click **Use this template**, then **Create a new repository** under your
   own GitHub account. Name it `doshomik-lab`. This copy is yours.
2. Import it into [Vercel](https://vercel.com/new) once, so every push gets a deploy.
3. Start with the audit (above): explore the real product and system and
   file your reports. Tasks 1–2 come in Week 2, alongside Audits 2 and 3.
4. For each Lab task: understand the issue, research what you don't know,
   plan your approach, build on a branch, test it, open **one pull request
   into your own `main`**, and get a Vercel preview. The full nine-step
   cycle is in [the developer guide](docs/guide/README.md#3-the-development-cycle).
5. Submit the task on your [board](https://doshomikielts.com/dev/board) with the
   repo link, the PR link and the `*.vercel.app` demo link.
6. A reviewer accepts it on the board, or reviews your pull request on GitHub.
   **Connect GitHub on your board** once: when a program reviewer approves your
   task's pull request on GitHub and you merge it, the task clears by itself.
   Merging without an approval does not count.

Audits open one after another. Build tasks open by phase: every task in a
phase unlocks once all tasks in the earlier phases are submitted, and inside a
phase you can do them in any order. Accepted tasks raise your level: Recruit → Apprentice (2) → Builder (4) → Engineer (7) → Contributor (10).
Contributor means all ten are done: from Week 9 you move to the real codebase.

## Rules

- Write the code yourself. Read the real system to learn how it works, but
  do not copy files from it. Reviewers will ask you to explain your code.
- Research and ask questions before you build. You can propose a different
  approach from the one the issue describes — discuss it on the issue first.
- One task per pull request. Keep each PR small enough to review.
- Never commit secrets. `.env` stays local; Vercel gets its own env vars.
- If you are blocked for more than an hour, ask for help and say what you
  have already tried.
- Never submit code you cannot explain. A reviewer will ask you to walk
  through it.
- A task is not done because the UI looks right. Functionality, tests and
  deployment all matter.

Questions about the program go to the leads on [the team page](https://doshomikielts.com/dev/team).
