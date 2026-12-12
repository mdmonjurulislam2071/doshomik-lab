# System design handbook

How Doshomik IELTS is built, written for student developers. Each chapter
explains one part of the real system, then shows the smaller version you
build in the lab.

The real code is public at [DoshomikIELTS/intro](https://github.com/DoshomikIELTS/intro).
File paths in these chapters refer to that repository unless they say "your lab".

## Chapters

| # | Chapter | Read it with |
|---|---|---|
| 01 | [Architecture overview](01-architecture-overview.md): the modular monolith, layers, folder map | Day one |
| 02 | [Data model](02-data-model.md): entities, relations, constraints, migrations | Task 3, 4, 6 |
| 03 | [Auth and route protection](03-auth-and-route-protection.md): OAuth, sessions, the four route classes | Task 4, 5 |
| 04 | [Request lifecycle](04-request-lifecycle.md): anatomy of an API call, the journey of one flashcard rating | Task 6, 7 |
| 05 | [Learning engine](05-learning-engine.md): word states, spaced repetition, XP, streaks, recommendations, quiz rules | Task 6–9 |
| 06 | [Content and practice player](06-content-and-practice-player.md): Markdown lessons, sanitising, exam player, grading | Task 10 |
| 07 | [Frontend architecture](07-frontend-architecture.md): tokens, themes, Server vs Client Components, hooks, mobile and accessibility | Task 1, 2, 7 |
| 08 | [Deployment and operations](08-deployment-and-operations.md): Vercel for the lab, the production server, CI, migrations, environment | Every task |
| 09 | [Design decisions](09-design-decisions.md): why things are the way they are, with trade-offs | Task 10 write-up |
| 10 | [System design exercises](10-exercises.md): questions to practise scaling and trade-off thinking | During Phases 2–4 and from Week 9 |

## The system in one picture

```mermaid
flowchart TB
  subgraph Client[Browser · mostly Android phones]
    UI[React pages and components]
    Hooks[Hooks: study, quiz, swipe]
  end

  subgraph Next[Next.js app · one process]
    MW[Middleware<br/>route class + cookie gate]
    Pages["Server Components<br/>src/app/**/page.tsx"]
    API[Route handlers and server actions<br/>src/app/api, src/actions]
    Services[Services<br/>src/services: business logic + queries]
    Lib[Pure helpers<br/>src/lib: rules, maths, parsing]
    Auth[Better Auth<br/>src/lib/auth.ts]
  end

  subgraph Data[Data]
    PG[(PostgreSQL)]
    Files[Content files<br/>content/, public/]
  end

  Google[Google OAuth]
  AI[OpenRouter<br/>voice + feedback]

  UI --> MW --> Pages
  Hooks --> API
  Pages --> Services
  API --> Services
  Services --> Lib
  Services --> PG
  Services --> Files
  Auth --> PG
  Auth <--> Google
  Services --> AI
```

## What the lab covers

| Real system area | In the lab? | Task |
|---|---|---|
| Design system, themes, app shell | Yes | 1, 2 |
| Vocabulary sets and words | Yes | 3 |
| Better Auth social sign-in, learner rows on sign-up | Yes | 4 |
| Route classes, middleware, server-side checks | Yes | 5 |
| Study sessions, events, word progress, rate limits | Yes | 6 |
| Flashcards (flip, rate, swipe, keyboard, haptics) | Yes | 7 |
| Vocabulary quiz (distractors, fuzzy answers) | Yes | 8 |
| Dashboard (XP, streaks, spaced repetition) | Yes | 9 |
| Lessons and exam-style player | Yes, simplified | 10 |
| Grammar library, Skill Academy, mock tests | Read only | Week 9+ |
| Speaking with Dot, voice APIs | Read only | Week 9+ |
| Community, notifications, profiles, achievements | Read only | Week 9+ |
| Admin, hiring, dev program | Read only | Week 9+ |
| Production server, CI deploy, backups | Read only | Week 9+ |
