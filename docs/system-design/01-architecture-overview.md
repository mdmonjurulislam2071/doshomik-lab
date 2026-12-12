# 01 · Architecture overview

## A modular monolith

Doshomik IELTS is **one Next.js application** with **one PostgreSQL
database**. It is not split into microservices. Inside the one app, code is
grouped by layer (pages, services, helpers) and by domain (vocabulary,
study, progress, listening, speaking, community…).

Why a monolith:

- A small team ships faster with one repo, one deploy and one database
- No network calls between services, so no partial failures between them
- Refactoring across domains is a normal code change, not a contract negotiation
- It can still be split later, because domains are already separated in folders

The cost: everything deploys together, and one slow query can affect every
page. Chapter [09](09-design-decisions.md) lists when this would change.

## Layers

```mermaid
flowchart TD
  A[src/app<br/>pages, layouts, route handlers] --> S[src/services<br/>business logic + database access]
  AC[src/actions<br/>server actions] --> S
  C[src/components<br/>UI only] -.props.-> A
  H[src/hooks<br/>client state] --> C
  H -->|fetch| A
  S --> L[src/lib<br/>pure helpers: rules, maths, parsing]
  S --> P[(Prisma → PostgreSQL)]
  H --> L
```

| Layer | Job | May import | Must not |
|---|---|---|---|
| `src/app` (pages) | Read the session, call services, render | services, components, lib | Run Prisma queries directly |
| `src/app/api`, `src/actions` | Authenticate, validate input (Zod), call a service, map to a response | services, lib | Hold business rules |
| `src/services` | Business logic, permissions, queries, transactions | lib, Prisma | Import React or read request objects |
| `src/lib` | Pure functions: state machines, scoring, parsing, formatting | other lib | Do I/O (database, network, `Date.now()` hidden inside) |
| `src/components` | Render UI from props | lib (formatting), other components | Query the database |
| `src/hooks` | Client-side screen state, calling APIs | lib | Contain rules that also run on the server |

**The test of a good layer split:** can you unit test the rule without a
database or a browser? If the rule lives in `src/lib`, yes.

## Folder map: real system vs your lab

| Concern | Real system | Your lab |
|---|---|---|
| Tokens and global styles | `src/app/globals.css` | Same file |
| Root layout, fonts, theme script | `src/app/layout.tsx` | Same |
| Navigation data | `src/lib/mobile-nav.ts`, `src/lib/bottom-nav.ts` | `src/lib/nav.ts` (one array) |
| Prisma client | `src/lib/prisma.ts` | Same |
| Auth config / client / session | `src/lib/auth.ts`, `auth-client.ts`, `session.ts` | Same three files |
| Route classes | `src/lib/route-access.ts` + `src/middleware.ts` | Same |
| Vocabulary | `src/services/vocabulary.ts`, `src/app/vocabulary/` | Same |
| Study APIs | `src/app/api/study/*`, `src/services/study-session.ts` | Same, smaller |
| Word progress rules | `src/app/api/study/events/route.ts`, `src/lib/vocab-practice.ts` | `src/lib/word-progress.ts` (one place) |
| Flashcards | `src/hooks/use-flashcard-study.ts`, `use-swipe-card.ts`, `src/lib/swipe.ts` | Same names |
| Quiz | `src/hooks/use-vocab-quiz.ts`, `src/lib/fuzzy-match.ts` | Same names |
| Dashboard | `src/lib/xp.ts`, `src/services/progress.ts`, `src/services/dashboard.ts` | Same |
| Lessons and player | `src/components/lesson/`, `src/components/practice/`, `src/lib/practice/` | `content/lessons/`, `src/app/lessons/` |
| Tests | `src/tests/` (Vitest) | Same |

## Domains in the real system

You only rebuild the first four in the Lab (Tasks 1–10). The rest are good reading.

| Domain | Main folders | Feature doc |
|---|---|---|
| Vocabulary and flashcards | `src/services/vocabulary.ts`, `src/app/vocabulary`, `src/app/study` | `docs/features/vocab-practice.md` |
| Study tracking | `src/services/study-session.ts`, `study-time.ts` | `docs/features/study-time.md` |
| Progress and dashboard | `src/services/progress.ts`, `dashboard.ts`, `readiness.ts` | `docs/features/readiness-score.md` |
| Auth and access | `src/lib/auth.ts`, `route-access.ts`, `rbac.ts` | `docs/auth-security.md` |
| Grammar and Skill Academy | `src/app/fundamentals`, `src/app/skill-academy`, `content/` | `docs/grammar-element-system.md`, `docs/skill-academy-route-model.md` |
| Mock tests | `src/services/listening`, `src/services/reading`, `src/components/practice` | `docs/features/mock-test-overview.md` |
| Speaking and voice | `src/services/speaking`, `src/services/voice`, `src/lib/openrouter.ts` | `docs/speaking-tests.md`, `docs/features/voice-service.md` |
| Social | `src/services/posts.ts`, `social.ts`, `notifications.ts`, `public-profile.ts` | `docs/features/community.md`, `notifications.md` |
| Programs | `src/services/dev-program.ts`, `hiring.ts` | `docs/features/dev-program.md`, `hiring.md` |

## Quality attributes and how the design serves them

| Attribute | Design choice |
|---|---|
| Fast on low-end phones | Server Components by default, small client bundles, no UI kit, CSS transforms for motion |
| Correct progress | Rules in pure functions with tests; unique constraints in the database; derived XP |
| Secure | Sessions in `httpOnly` cookies, re-checked on the server; Zod on every input; ownership in every query |
| Maintainable | Layers, one place per rule, feature docs in `docs/features/` |
| Accessible | Semantic HTML, keyboard support, `aria-live`, AA contrast in both themes |
| Cheap to run | One VPS, one database, in-memory rate limits until scale requires Redis |
