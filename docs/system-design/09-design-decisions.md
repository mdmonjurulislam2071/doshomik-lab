# 09 · Design decisions

Short records of the important choices in Doshomik IELTS: the context, the
decision, and what it costs. Use the same format for the "three decisions you
made differently" in your Task 10 write-up.

Format:

> **Context** · **Decision** · **Consequences** (good and bad) · **Revisit when**

---

### D1. One Next.js monolith, not microservices

- **Context:** a small team, one product, most features share users, words and progress.
- **Decision:** one Next.js app (pages + API + server actions) and one Postgres database, organised into layers and domains.
- **Consequences:** one deploy, easy refactors, no network calls between services. Everything scales together and one bad query can slow everything.
- **Revisit when:** one domain (for example speaking/AI) needs very different scaling or release cadence.

### D2. Business logic in services and pure helpers, not in components or routes

- **Context:** the same rule (word progress, scoring) is needed by several screens and APIs.
- **Decision:** routes and pages are thin; rules live in `src/lib` (pure) and `src/services` (I/O).
- **Consequences:** fast unit tests, one place per rule. More files and some indirection.
- **Revisit when:** never fully; it is the backbone. The word-state duplication in the real code (chapter 05) shows the cost of breaking it.

### D3. Social sign-in only, sessions in the database

- **Context:** learners forget passwords; password reset email adds cost and support; account security matters.
- **Decision:** Better Auth with Google (and other providers when configured). Email/password is off by default behind a flag. Sessions are database rows referenced by an `httpOnly` cookie.
- **Consequences:** no password storage or resets to secure; sessions can be revoked. Learners without a Google account need another provider.
- **Revisit when:** a market needs phone-number sign-in.

### D4. Middleware as a filter, the server as the boundary

- **Context:** middleware runs on every request and must be fast; it may not be able to reach the database.
- **Decision:** middleware classifies the route and checks the cookie; pages, APIs and services re-check the session and ownership.
- **Consequences:** fast redirects and real security, at the cost of checks in several places.
- **Revisit when:** never remove the server-side checks.

### D5. Default route class is `public`

- **Context:** most new pages are marketing or content.
- **Decision:** unknown routes are public; private areas are listed explicitly.
- **Consequences:** new public pages just work. A new private page must be added to the list, and must check the session itself so a forgotten entry does not leak data.
- **Revisit when:** most new pages become private.

### D6. Derived XP, no counter column

- **Context:** XP comes from many activities added over time.
- **Decision:** compute XP from stored facts with one weights table.
- **Consequences:** can never drift; weight changes apply retroactively. Reads cost a few aggregate queries.
- **Revisit when:** dashboards get slow; then cache a summary that can be rebuilt from facts.

### D7. Content as files in Git

- **Context:** lessons are written and reviewed by a small team; no budget to run a CMS.
- **Decision:** Markdown/JSON in `content/`, rendered with a sanitising pipeline; vocabulary seeded into Postgres.
- **Consequences:** review, history and CI for content. Content changes need a deploy; non-developers need help.
- **Revisit when:** many non-technical editors join.

### D8. Strings with validation instead of Prisma enums

- **Context:** states and modes change as features grow.
- **Decision:** store as `String`, validate in TypeScript and Zod, document allowed values in the schema.
- **Consequences:** new values need no migration. The database will accept a typo if application validation is skipped.
- **Revisit when:** a bad value reaches the database; then add a check constraint or an enum.

### D9. In-memory rate limiting

- **Context:** production is one long-running process; Redis exists but is not yet needed.
- **Decision:** a sliding-window limiter in process memory.
- **Consequences:** zero infrastructure. Limits reset on restart and are per instance.
- **Revisit when:** a second app instance is added (move to Redis).

### D10. Self-hosted on one VPS

- **Context:** predictable cost, full control, learners mostly in one region.
- **Decision:** Caddy + systemd + Postgres on a single server, deployed by CI over SSH.
- **Consequences:** cheap and simple; the team owns backups, uptime and security patches. One server is a single point of failure.
- **Revisit when:** uptime needs exceed what one server can give, or traffic outgrows it.

### D11. Mobile first, no UI kit, no animation library

- **Context:** most learners use low-end Android phones on mobile data.
- **Decision:** Tailwind + tokens + hand-written components; CSS transforms for motion.
- **Consequences:** small bundles and a consistent look. More hand-written UI code.
- **Revisit when:** a component (date picker, rich editor) is too costly to build well by hand. Ask a lead first.

### D12. Feedback, never fake band scores

- **Context:** IELTS bands come from trained examiners; a wrong "Band 7" harms learners' decisions.
- **Decision:** show raw scores and feedback; AI never claims to be an examiner or gives official scores.
- **Consequences:** honest product; fewer "wow" numbers.
- **Revisit when:** never without a validated scoring model and clear labelling.

---

## Your turn

For Task 10, write at least three records like these for your lab, for
example:

- You used Prisma enums instead of strings
- You grade the player with a server action instead of an API route
- You made mastery require answers on two different days
- You used a fixed-window rate limiter and accept the burst at window edges
