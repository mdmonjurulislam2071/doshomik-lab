# Evaluation framework

The goal is not "who wrote the most code" or "who finished first." It is
identifying who is becoming a reliable engineer — someone who can be handed
a real issue in the production codebase with a mentor from Week 9, and
then a real subsystem of their own.

## Audits 1–3

The three audits in Phase 1 (Weeks 1–2, see [the audit docs](../README.md))
use a different rubric from the build tasks — they aren't measuring code, so don't
force code-shaped criteria onto it.

| Evaluation area | Weight |
|---|---|
| Bug identification | 15% |
| Problem-solving | 20% |
| Technical research | 20% |
| System understanding | 20% |
| Documentation | 10% |
| Communication | 10% |
| Product thinking | 5% |
| **Total** | **100%** |

Don't judge developers by the number of bugs they find — some modules are
genuinely stable, and a report that correctly says so is a valid result.
Watch instead for:

- **Ownership:** do they investigate problems themselves, or wait to be
  pointed at one?
- **Judgment:** can they tell a real defect apart from expected behaviour?
- **Learning speed:** can they make sense of a component they've never
  touched, in a week?

Judge each report against what that developer was asked to cover (all
areas, or the subset their lead gave them) and the component they chose.

## Build tasks (Phases 1–4) and beyond

## Dimensions and weights

| Evaluation area | Weight |
|---|---|
| Problem-solving and research | 20% |
| Code quality and architecture | 20% |
| Functional implementation | 20% |
| Testing and reliability | 15% |
| Git, PR and deployment workflow | 10% |
| Communication and collaboration | 10% |
| Ability to explain decisions | 5% |
| **Total** | **100%** |

## Also watch for

- Can they work independently once they have the requirements, without
  needing every step specified?
- Do they know when to ask for help, versus when they're stuck too long
  before asking, or ask before trying anything themselves?
- Can they read and make sense of code they didn't write?
- Do they take code-review feedback and actually implement it, not just
  acknowledge it?
- Do they take responsibility for what they submit, including its bugs?

## Where this shows up

- **Issue and PR comments** — the "Research" and "Review questions"
  sections of each [issue](../../.github/ISSUE_TEMPLATE) and the PR
  template's "What I learned" are there specifically so you have evidence
  for problem-solving and the ability to explain decisions, not just a
  working demo.
- **Weekly reviews** (`#weekly-reviews` in [communication](communication.md))
  — a short, regular checkpoint rather than a surprise at the end of a
  phase.
- **Review rotation** — once developers start reviewing each other's PRs
  (see [developer assignment](developer-assignment.md)), the quality of the
  feedback they give is itself a signal, for both communication and the
  ability to read unfamiliar code.

A developer who completes six tasks with excellent engineering practice can
outscore one who rushes through all ten. Score the practice, not the count.
