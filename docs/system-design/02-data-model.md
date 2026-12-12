# 02 · Data model

The real schema (`prisma/schema.prisma`) has about 36 models. The lab needs
the core ten. Learn these well: every other feature hangs off them.

## Entity relationship diagram

```mermaid
erDiagram
  User ||--o{ Session : "signs in with"
  User ||--o{ Account : "links"
  User ||--|| LearnerProfile : "has"
  User ||--|| LearnerStreak : "has"
  User ||--o{ StudySession : "starts"
  User ||--o{ StudyEvent : "produces"
  User ||--o{ WordProgress : "tracks"
  VocabularySet ||--o{ VocabularyWord : "contains"
  VocabularySet ||--o{ StudySession : "studied in"
  VocabularySet ||--o{ WordProgress : "groups"
  VocabularyWord ||--o{ WordProgress : "progress for"
  VocabularyWord |o--o{ StudyEvent : "about"
  StudySession ||--o{ StudyEvent : "contains"

  User {
    string id PK
    string email
    string name
    string role "learner | admin"
  }
  VocabularySet {
    string id PK "v1, s2, g15"
    string title
    string category
    string level "Easy | Medium | Hard"
  }
  VocabularyWord {
    string id PK "v1_001"
    string setId FK
    string term
    string definition
    string example
    string banglaMeaning
  }
  StudySession {
    string id PK
    string userId FK
    string setId FK
    string mode "flashcards | quiz"
    string status "active | completed | abandoned"
    datetime startedAt
    int score
  }
  StudyEvent {
    string id PK
    string userId FK
    string sessionId FK
    string wordId FK "nullable"
    string eventType "shown | flipped | correct | incorrect | skipped"
    int responseTimeMs
    datetime createdAt
  }
  WordProgress {
    string id PK
    string userId FK
    string wordId FK
    string setId FK
    string state "new | learning | review | mastered | weak"
    int correctCount
    int wrongCount
    datetime nextReviewAt
  }
  LearnerProfile {
    string userId UK
    int dailyStudyMinutes
  }
  LearnerStreak {
    string userId UK
    int currentStreak
    int longestStreak
    datetime lastStudyDate
  }
```

`Session`, `Account` and `Verification` are Better Auth's own tables. You add
them through a migration but do not write to them yourself.

## Two kinds of data

| Kind | Models | Written by | Changes |
|---|---|---|---|
| **Content** | `VocabularySet`, `VocabularyWord` | The seed script, from files in `content/` | When editors change content; safe to re-run |
| **Learner data** | `StudySession`, `StudyEvent`, `WordProgress`, `LearnerProfile`, `LearnerStreak` | The app, on learner actions | Constantly; must never be lost or duplicated |

This split explains many decisions: content ids are readable and stable
(`v1_001`) so the seed can `upsert` them and learner rows keep pointing at the
same word; learner rows get random ids (`cuid()`).

## Facts, state and derived values

| Type | Example | Rule |
|---|---|---|
| **Fact** (append-only log) | `StudyEvent` | Never updated. It records what happened. |
| **State** (current snapshot) | `WordProgress`, `LearnerStreak` | Updated in place, from facts, by one rule in `src/lib` |
| **Derived** (computed on read) | XP, mastery %, words due | Never stored. Computed from facts and state. |

If a derived value were stored (an `xp` column), every code path that creates
a fact would have to remember to update it, and one forgotten path makes it
wrong forever. Computing it on read cannot drift. Store it only when reading
becomes too slow, and then rebuild it from facts.

## Constraints that protect correctness

| Constraint | Where | What it prevents |
|---|---|---|
| `@@unique([userId, wordId])` | `WordProgress` | Two progress rows for the same learner and word. Lets you `upsert` safely under concurrent requests. |
| `userId @unique` | `LearnerProfile`, `LearnerStreak` | A second profile if the sign-up hook runs twice |
| `onDelete: Cascade` | Words → set; learner rows → user | Orphan rows when a set or account is deleted |
| `onDelete: SetNull` | `StudyEvent.wordId` | Losing event history when a word is removed from content |
| `@@index([userId, setId])` | `WordProgress`, `StudySession` | Slow dashboard queries ("my progress in this set") |
| `@@index([sessionId])` | `StudyEvent` | Slow "events in this session" queries |

A rule enforced only in application code can be broken by a race or a bug. A
rule enforced by the database cannot. Use both for anything that matters.

## Strings vs enums

The real schema stores `state`, `mode`, `status` and `role` as `String` with a
comment listing the allowed values, and validates them in TypeScript and Zod.
Prisma `enum`s are stricter (the database rejects unknown values) but every
new value needs a migration. Either is acceptable in your lab; say which you
chose and why in your architecture write-up.

## Migrations

```mermaid
flowchart LR
  E[Edit schema.prisma] --> D[prisma migrate dev<br/>creates SQL + applies locally]
  D --> C[Commit prisma/migrations/*]
  C --> CI[CI: migrate deploy on an empty DB<br/>+ drift check]
  CI --> P[Production: migrate deploy<br/>after a pg_dump backup]
```

Rules from production that are worth adopting now:

- Never use `db push` on a shared or production database
- Migrations are additive first: add a nullable column, backfill, then make it required in a later migration
- Treat drops, renames, narrowed types and new unique constraints on existing data as dangerous: they need a plan and a backup
- CI applies all migrations to an empty database and checks the result matches `schema.prisma` (no drift)

## Queries worth knowing

| Question | Shape |
|---|---|
| Sets with word counts | `findMany` with `include: { _count: { select: { words: true } } }` |
| A learner's progress in a set | `wordProgress.findMany({ where: { userId, setId } })` |
| Words due for review | `wordProgress.findMany({ where: { userId, nextReviewAt: { lte: now } } })` |
| State counts per set | `wordProgress.groupBy({ by: ["setId", "state"], where: { userId }, _count: true })` |
| Record an answer | One `$transaction`: create `StudyEvent`, `upsert` `WordProgress` |

Avoid the **N+1 query**: fetching sets, then running one query per set in a
loop. Use `groupBy`, `include` or one `findMany` with `in`.
