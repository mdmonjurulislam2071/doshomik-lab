# Skills by level

A self-check for each level. Tick a box only when you could do the thing
without copying, and explain it to another student. Reviewers use the same
list when they ask you questions about your PR.

## Recruit (before Task 1)

- [ ] Use Git from the terminal: clone, branch, commit, push, pull, resolve a simple merge conflict
- [ ] Write semantic HTML (`header`, `nav`, `main`, `button` vs `a`, `label` + `input`)
- [ ] Lay out a page with Flexbox and Grid that works at 360px wide
- [ ] Write modern JavaScript: `const`/`let`, arrow functions, destructuring, `map`/`filter`/`reduce`, `async`/`await`, modules
- [ ] Read and write basic TypeScript: types, interfaces, unions, generics in function signatures
- [ ] Build a small React component with props, state and an effect
- [ ] Explain what happens when you type a URL into a browser (DNS, TCP/TLS, HTTP request, response, render)
- [ ] Write a SQL `SELECT` with `WHERE`, `JOIN`, `GROUP BY`

## Apprentice (Tasks 1–2 accepted)

- [ ] Explain the difference between the App Router's Server Components and Client Components, and when you need `"use client"`
- [ ] Define design tokens as CSS custom properties and switch them for a dark theme
- [ ] Explain why a theme can "flash" on reload and how a blocking inline script prevents it
- [ ] Load fonts with `next/font` and explain why it avoids layout shift
- [ ] Use `prefers-reduced-motion` and `prefers-color-scheme`
- [ ] Make a component keyboard accessible with a visible focus state and correct ARIA (`aria-current`, `aria-label`)
- [ ] Run Lighthouse and fix what it reports
- [ ] Deploy a Next.js app on Vercel and read its build logs

## Builder (Tasks 3–4 accepted)

- [ ] Design a Prisma model with relations, a unique constraint and a cascade delete
- [ ] Explain the difference between `prisma migrate dev`, `migrate deploy` and `db push`, and why production uses migrations
- [ ] Write an idempotent seed with `upsert`
- [ ] Explain why a Prisma client singleton is needed in development
- [ ] Explain the OAuth 2.0 authorization code flow in your own words (who redirects where, and what the callback receives)
- [ ] Explain what an `httpOnly`, `secure`, `sameSite=lax` cookie protects against
- [ ] Keep secrets out of Git and configure environment variables on Vercel

## Engineer (Tasks 5–7 accepted)

- [ ] Write a pure function and test it with Vitest, including edge cases
- [ ] Explain why middleware only checks a cookie and pages re-check the session ("defence in depth")
- [ ] Spot and prevent an open redirect
- [ ] Design a REST endpoint: method, path, body validated with Zod, status codes (`200`, `201`, `400`, `401`, `404`, `429`)
- [ ] Explain why returning `404` instead of `403` for someone else's resource leaks less
- [ ] Model behaviour as a state machine and write its transition table
- [ ] Implement a fixed-window rate limiter and explain why an in-memory one breaks with more than one server
- [ ] Move interactive state into a custom hook and keep maths in pure helpers
- [ ] Handle touch, keyboard and screen readers for one interactive widget

## Contributor (all 10 tasks accepted)

- [ ] Write algorithms you can test deterministically by injecting randomness and time (`random`, `now`)
- [ ] Implement Levenshtein distance and explain its cost
- [ ] Derive values (XP) from stored facts instead of storing a counter that can drift
- [ ] Handle time zones correctly for "today" and streaks
- [ ] Explain spaced repetition and choose review intervals
- [ ] Render untrusted Markdown safely (sanitise, never `dangerouslySetInnerHTML` on raw input)
- [ ] Keep secrets server-side: grade answers on the server so the key never reaches the browser
- [ ] Draw the system's layers and trace one user action from the click to the database row
- [ ] Explain three trade-offs in your design and what you would change at 100× the users

## Beyond the Lab (Week 9+)

What the core team expects over time:

- [ ] Read an unfamiliar part of the production codebase and summarise it in a PR comment
- [ ] Write a feature design doc that a lead approves before you code
- [ ] Ship a database migration safely (additive first, backfill, then tighten)
- [ ] Debug a production issue from logs and a reproduction, then add a test that would have caught it
- [ ] Review another developer's PR with specific, kind, actionable comments
- [ ] Measure performance on a low-end Android phone and improve it
