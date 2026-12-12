---
name: Bug investigation
about: Reproduce a known issue, find its root cause, and propose a fix
title: "Bug investigation: <short description>"
labels: bug, research-required
assignees: ""
---

## Objective

Reproduce this bug reliably, find its root cause, and propose (not
necessarily implement) a fix.

## Why it matters

<!-- What breaks for a real user, and which component this touches. If a
     component learning doc exists for it, link it here. -->

## Reported behaviour

<!-- What was observed: steps, environment, expected vs. actual. -->

## Requirements

- [ ] A minimal, reliable reproduction (steps, or a failing test)
- [ ] The root cause, not just the symptom — trace it to the actual line(s)
- [ ] A proposed fix, with its trade-offs, and what you'd need to confirm it

## Research

<!-- Where to start reading: the relevant files, logs, or related past
     issues. Finding the actual cause is the point of the assignment — don't
     over-specify. -->

## Review questions

- Why does this happen, specifically — what is the sequence of events?
- Why does your proposed fix address the cause and not just the symptom?
- What would you test to make sure this doesn't regress?

## Submission

Post your findings as a comment on this issue first. If asked to implement
the fix, open a PR referencing this issue, with a test that would have
caught the bug.
