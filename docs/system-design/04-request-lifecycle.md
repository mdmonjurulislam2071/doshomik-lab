# 04 · Request lifecycle

## Anatomy of an API route

Every write endpoint has the same five steps. Keep the handler thin; the
interesting code lives in the service and in `src/lib`.

```mermaid
flowchart LR
  Req[Request] --> RL{Rate limit}
  RL -->|over| R429[429 + Retry-After]
  RL --> Auth{Session?}
  Auth -->|no| R401[401]
  Auth --> Parse{Zod parse body}
  Parse -->|invalid| R400[400 + message]
  Parse --> Svc[Service call<br/>with userId from session]
  Svc -->|not found / not yours| R404[404]
  Svc -->|ok| R2xx[200 / 201 JSON]
  Svc -->|unexpected error| R500[500, generic message,<br/>details only in server logs]
```

### Response contract

Pick one shape and use it everywhere. The real study APIs use:

| Case | Status | Body |
|---|---|---|
| Created | `201` | `{ "success": true, "data": { … } }` |
| Read / updated | `200` | `{ "success": true, "data": { … } }` |
| Bad input | `400` | `{ "success": false, "error": "setId is required" }` |
| No session | `401` | `{ "success": false, "error": "Unauthorized" }` |
| Not found or not yours | `404` | `{ "success": false, "error": "Not found" }` |
| Too many requests | `429` | `{ "success": false, "error": "Too many requests" }` + `Retry-After` header |
| Server error | `500` | `{ "success": false, "error": "Something went wrong" }` |

Never return stack traces, Prisma error messages or raw Zod issue objects.

## Endpoints in the lab

| Method and path | Body / query | Does | Returns |
|---|---|---|---|
| `POST /api/study/sessions` | `{ setId, mode }` | Reuses the learner's active session for that set and mode, or starts one | `201` session |
| `PATCH /api/study/sessions` | `{ sessionId, status, score? }` | Completes or abandons it; sets `durationSeconds`; updates the streak on complete | `200` session |
| `POST /api/study/events` | `{ sessionId, wordId?, eventType, responseTimeMs? }` | Inserts the event; for `correct`/`incorrect`, updates `WordProgress` | `201` event |
| `GET /api/progress/words?setId=` | query | The learner's progress rows for a set | `200` list |

Reusing an active session on `POST` is what makes a page refresh safe
(Task 7: "refreshing does not create a second active session").

## The journey of one flashcard rating

From the learner pressing → to a `WordProgress` row. You will write your own
version of this diagram in Task 10.

```mermaid
sequenceDiagram
  autonumber
  actor L as Learner
  participant UI as Flashcard page<br/>(Client Component)
  participant H as useFlashcardStudy
  participant API as POST /api/study/events
  participant RL as Rate limiter
  participant S as Study service
  participant WP as nextState()<br/>src/lib/word-progress.ts
  participant DB as PostgreSQL

  L->>UI: Presses → (know it)
  UI->>H: rate("correct")
  H->>H: Record result, move to next card (optimistic)
  H-)API: fetch POST { sessionId, wordId, eventType: "correct", responseTimeMs }
  API->>RL: check(userId)
  RL-->>API: ok
  API->>API: getSession() → userId; Zod parse body
  API->>S: recordEvent(userId, input)
  S->>DB: Find session where id = sessionId AND userId = userId
  DB-->>S: session (or null → 404)
  S->>DB: Find WordProgress (userId, wordId)
  S->>WP: nextState("learning", "correct")
  WP-->>S: "review"
  S->>DB: $transaction: create StudyEvent + upsert WordProgress<br/>(state, counts, lastStudiedAt, nextReviewAt)
  DB-->>S: ok
  S-->>API: event
  API-->>H: 201
```

Things to notice:

- **Optimistic UI:** the card moves on before the server answers (step 3). The learner never waits for the network. If the request fails, the hook can retry or quietly log it; the next correct answer will still be recorded.
- **Ownership:** the session is looked up with both `id` and `userId`. Someone else's id returns "not found".
- **One rule, one place:** the state change comes from a pure function, so the API, a future practice mode and tests all agree.
- **Atomic write:** event and progress are written in one transaction, so you never have an event without its progress update or the reverse.

## Server Components, route handlers and server actions

| Use | When | Example |
|---|---|---|
| Server Component calling a service | Reading data to render a page | `/vocabulary/[setId]` |
| Route handler (`route.ts`) | A client component needs JSON, or an external client calls it | Study events from the flashcard hook |
| Server action | A form or button mutates data and the page re-renders | Settings form, dev program review |

All three must authenticate and validate. A server action is a public
endpoint with a hidden URL, not a private function.

## Rate limiting

```mermaid
flowchart LR
  subgraph Fixed window
    F1["12:00:00–12:00:59<br/>count 0 → 60"] --> F2["12:01:00<br/>reset to 0"]
  end
  subgraph Sliding window
    S1["keep timestamps of the last 60 s<br/>drop older ones on each request"]
  end
```

| Approach | Pros | Cons |
|---|---|---|
| Fixed window (lab) | Tiny: one counter and a reset time per key | A burst at the edge of two windows can allow 2× the limit |
| Sliding window log (real system, `src/lib/rate-limit.ts`) | Smooth, accurate | Stores one timestamp per request |
| Token bucket | Allows short bursts, smooth average | Slightly more maths |

Both lab and production keep counters **in process memory**. That is correct
for one long-running server (the production VPS) and wrong for many
instances: on Vercel each serverless instance has its own memory, so the real
limit is "N × instances". The fix at scale is a shared store such as Redis
(chapter [10](10-exercises.md)).

## Errors and logging

- Log unexpected errors on the server with enough context to reproduce (route, userId, input shape), never secrets or full tokens.
- Show the learner a calm message and a next step ("Your progress is saved. Try again.").
- Expected outcomes (bad input, not found) are not errors; do not log them as errors.
