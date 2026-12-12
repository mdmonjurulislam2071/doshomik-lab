# Audit 3: System research

This folder holds **Audit 3** (Phase 1, Week 2). It runs in the same week
as Audit 2 and Tasks 1–2.

Audits 1–2 told you whether a developer can use and evaluate the product.
Audit 3 tells you whether they can think like a software engineer. You get
**read-only** access to [`DoshomikIELTS/intro`](https://github.com/DoshomikIELTS/intro)
and the [system design handbook](../system-design/README.md), and connect
what you observed on the live site to how it's actually built.

## Assignment A: component exploration

You trace one component: pick one, or take the one your lead suggests —
ideally one that connects back to areas you already tested in Audits 1–2:

| Component | Where it lives (roughly) | Connects to |
|---|---|---|
| Authentication & accounts | `src/app/api/auth`, `src/lib/auth.ts`, `src/services/profile.ts` | Login, register (Audit 1) |
| Vocabulary & learning | `src/services/vocabulary.ts`, `vocab-practice.ts`, `vocab-progress.ts` | Vocabulary, flashcards, quiz (Audit 1) |
| Mock tests & skill practice | `src/app/mock-tests`, `src/services/practice/`, `reading/`, `listening/`, `speaking/` | Mock tests, practice (Audit 1) |
| Dashboard & progress | `src/services/dashboard.ts`, `progress.ts`, `readiness.ts`, `study-plan.ts` | Dashboard (Audit 1), study plan (Audit 2) |
| Community & notifications | `src/services/posts.ts`, `social.ts`, `notifications.ts` | Community, notifications (Audit 2) |
| Profile & achievements | `src/services/profile.ts`, `public-profile.ts`, `achievements.ts`, `team-badges.ts` | Profile, public profiles, achievements (Audit 2) |

Some good end-to-end traces to start from:

- **Vocabulary and learning features:** vocabulary sets → flashcard study → study events and word progress
- **Authentication and the dashboard:** Google sign-in → session → dashboard data
- **The practice player:** a practice set → the exam-style player → grading and saved attempts

## Assignment B: architecture investigation

Document, for your component:

1. What does this component do?
2. Where does its frontend implementation live?
3. How does it communicate with the backend?
4. What data does it consume or modify?
5. What are its dependencies?
6. What happens when something goes wrong?
7. What tests currently cover it?
8. What could be improved?

## Assignment C: technical research

Take one or two genuine issues from your Audit 1–2 bug reports that touch this
component (or the closest component you can find one for) and investigate
possible solutions:

- A root-cause hypothesis
- The relevant source-code locations
- Possible solutions, with their advantages and disadvantages
- A recommended approach
- A testing strategy

You don't necessarily need to implement the fix yet — this assignment is
about diagnosis and judgment, Doshomik Lab (and later, production work) is
where you'll practise shipping the fix.

## Deliverable

[The technical system assessment template](templates/technical-system-assessment.md),
filled in for your component.

**One important distinction:** Audits 1–2 only test black-box product
QA. This audit is what actually tells a reviewer whether you understand a
real system — don't skip straight to "recommendations" without reading the
actual code.

## Review questions

- Walk a reviewer through your component's data flow for one concrete
  action, from the user's click to wherever the data ends up.
- What would break elsewhere if your component's main dependency changed
  its contract (its inputs, outputs or behaviour)?
- For your Assignment C issue: why do you believe your root-cause
  hypothesis is correct, and what would prove you wrong?

## Submission

Follow [the audits' submission guidance](../README.md#submitting):
reports live in your own repo, linked from your board.
