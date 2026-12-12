---
name: Code reading
about: Understand an existing component and explain it back
title: "Code reading: <component or file>"
labels: research-required, documentation
assignees: ""
---

## Objective

Understand `<component>` well enough to explain its data flow,
dependencies and likely failure points to someone who has never read it.

## Why it matters

<!-- Why this component, now — an upcoming task that depends on it, or
     preparation before a real issue gets assigned in it (see
     docs/team/component-learning-template.md for the production version
     of this). -->

## Requirements

- [ ] A plain-language summary of what the component does and why it exists
- [ ] A diagram or short trace of how data moves through it (a request in,
      a response out, or an event through the system)
- [ ] The components or modules it depends on, and the ones that depend on it
- [ ] At least one potential improvement or risk you noticed while reading

## Research

<!-- The entry point file(s) to start from. Reading outward from there,
     following imports and call sites, is the assignment. -->

## Review questions

- Walk through what happens for one concrete input, end to end.
- What would break if this component's main dependency changed its contract?
- What surprised you, or didn't match what you expected from the name?

## Submission

Post your write-up as a comment on this issue, or as a markdown file in a PR
if asked to keep it as a doc.
