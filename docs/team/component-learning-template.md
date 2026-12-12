# Component learning document (template)

Used from **Week 9 (Production Familiarisation)**, after the 8-week
program. Production systems are too large to understand all at once — a
developer should not receive an issue about a component they haven't been introduced to. Write one of these per
production component (vocabulary, auth, study sessions, the practice
player, …), then assign a developer that component before assigning them
an issue in it.

Copy this into `docs/components/<component>.md` in the relevant repo (not
this one — this template is for the real, production codebase) and fill it
in before handing it to a developer:

```markdown
# <Component name>

## What does this system do?

## What are its main components?

## What technologies does it use?

## How does data flow through it?

## Which components depend on it, and which does it depend on?

## How do you run it locally?

## How do you test it?

## What are its common failure points?
```

A developer reads this, then the linked code, before touching anything in
that area. It turns "here's a bug in a module you've never seen" into "here's
a bug in a module you were introduced to last week" — a small difference in
process that makes a large difference in how safe it is to hand someone a
real issue.
