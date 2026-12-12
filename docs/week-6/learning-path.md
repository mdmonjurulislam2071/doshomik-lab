# Phase 3: learning engine (Weeks 5–6)

Tasks 6, 7 and 8. By the end of Week 6 a learner can study a set with
flashcards and a quiz, and every answer updates their word progress in the
database. This is the heart of the product. The suggested order is
6 → 7 → 8. If you do Task 8 first, save quiz results with a server
action straight through Prisma, then switch to the study-event API when
you build Task 6.

System design chapters for this phase:
[04 Request lifecycle](../system-design/04-request-lifecycle.md) and
[05 Learning engine](../system-design/05-learning-engine.md).

---

## Task 6: API and services

### Learn first

1. **Route handlers:** `route.ts` with `GET`/`POST`/`PATCH` exports, `Request` in, `Response` out
2. **The thin-handler pattern:** session → parse with Zod → call a service → map the result to JSON and a status code
3. **Validation with Zod:** `safeParse`, enums, optional fields, readable error messages
4. **Status codes:** `201` on create, `400` bad input, `401` no session, `404` not found or not yours, `429` too many requests
5. **Ownership checks:** every query includes `userId`, so one learner can never touch another's data
6. **State machines:** states, events, a transition table, and a pure `nextState` function
7. **Rate limiting:** fixed window vs sliding window, per-user keys, the `Retry-After` header, why memory-based limits do not work across many servers
8. **Testing APIs:** call the handler with a `Request`, mock the session and Prisma (`vi.mock`)

### Read

- [Next.js: Route handlers](https://nextjs.org/docs/app/getting-started/route-handlers-and-middleware)
- [Zod: Basic usage](https://zod.dev/basics)
- [MDN: HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [Prisma: CRUD](https://www.prisma.io/docs/orm/prisma-client/queries/crud) and [Transactions](https://www.prisma.io/docs/orm/prisma-client/queries/transactions)
- [Vitest: Mocking](https://vitest.dev/guide/mocking)
- [Cloudflare: What is rate limiting?](https://www.cloudflare.com/learning/bots/what-is-rate-limiting/)

### In the real system

| File | Look for |
|---|---|
| `src/app/api/study/sessions/route.ts` | Start and complete a session |
| `src/app/api/study/events/route.ts` | How a `correct`/`incorrect` event updates `WordProgress` with an `upsert` |
| `src/services/study-session.ts`, `src/services/vocab-progress.ts` | Business logic outside the route |
| `src/lib/rate-limit.ts` | A sliding-window limiter with a `Map` and periodic clean-up |

> **Exercise:** the real system has the word state machine in two places:
> inline in `src/app/api/study/events/route.ts`, and as `nextWordState` in
> `src/lib/vocab-practice.ts`. Compare them for a `weak` word answered
> correctly. They disagree. Which behaviour is right for a learner, and how
> does putting the rule in one pure function (as Task 6 asks) prevent this?
> Write your answer in your PR.

### Build order

1. The three models and a migration
2. `nextState(current, result)` in `src/lib/word-progress.ts` with a full transition-table test (write the table first)
3. Zod schemas for each request body
4. Services: `startSession`, `completeSession`, `recordEvent` (event + progress in one transaction)
5. Route handlers, each under 30 lines
6. The rate limiter and its test; integration tests for two endpoints

### Self-check

- Draw your state machine. What happens to a `mastered` word answered wrong?
- Why is the event insert and the progress update in one transaction?
- Why `404` and not `403` for another learner's session?
- Your limiter is in memory. What happens on Vercel when two serverless instances run at once?
- Where would a bug be easier to find: in a 30-line handler or a 150-line one?

### Common mistakes

- Trusting `userId` from the request body instead of the session
- Returning Zod's raw error object or a stack trace to the client
- Business rules inside the route file, so they cannot be unit tested
- `findUnique` then `create`, which races when two events arrive together; use `upsert` on the unique `(userId, wordId)`

### Stretch

- Make the limiter a sliding window and compare the behaviour in a test

---

## Task 7: Flashcard study

### Learn first

1. **Custom hooks for screen state:** current index, flipped, results, finished; the component only renders
2. **Pointer events:** `pointerdown`/`move`/`up`, `setPointerCapture`, `touch-action`
3. **CSS 3D transforms:** `perspective`, `transform-style: preserve-3d`, `backface-visibility`
4. **Keyboard handling:** a `keydown` listener, ignoring keys while typing in inputs, cleaning up on unmount
5. **Accessible state changes:** `aria-live` to announce the side of the card
6. **Progressive enhancement:** `navigator.vibrate` only where it exists, never with reduced motion
7. **Idempotent page loads:** refreshing must not start a second active session

### Read

- [react.dev: Reusing logic with custom hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [MDN: Pointer events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events)
- [MDN: `backface-visibility`](https://developer.mozilla.org/en-US/docs/Web/CSS/backface-visibility)
- [MDN: ARIA live regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions)
- [MDN: Vibration API](https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API)

### In the real system

| File | Look for |
|---|---|
| `src/hooks/use-flashcard-study.ts` | The study state and actions |
| `src/hooks/use-swipe-card.ts` | Drag tracking and snapping back |
| `src/lib/swipe.ts` | The pure threshold maths |
| `src/lib/haptics.ts` | Feature detection and reduced motion |
| `src/tests/swipe-haptics.test.ts` | How the pure parts are tested |

### Build order

1. A static card that flips on click, with a reduced-motion cross-fade
2. `useFlashcardStudy` with tests, driving next/rate/finish
3. Keyboard shortcuts
4. Session start on load (reuse an active one) and events on each rating
5. Swipe: a pure `swipeDecision(dx, width)` helper with tests, then the pointer handlers
6. End screen and "study the ones I missed"; haptics last

### Self-check

- Which parts of this screen are pure functions, and which need React?
- How do you stop Space from scrolling the page when it flips the card?
- What does a screen reader user hear when the card flips?
- How does your page avoid creating a second session on refresh?

### Common mistakes

- Storing the whole card list in several pieces of state that drift apart
- Swipe that fights vertical scrolling (missing `touch-action: pan-y`)
- Key listeners added on every render and never removed
- Waiting for the API before showing the next card (feels slow); send the event, move on, handle failure quietly

### Stretch

- Shuffle and "star" a card, persisted per learner

---

## Task 8: Vocabulary quiz

### Learn first

1. **Generating questions:** pick a word, pick a question type, build options
2. **Distractors:** sample from the same set, prefer the same part of speech, no duplicates, never the answer
3. **Fisher–Yates shuffle** and why `sort(() => Math.random() - 0.5)` is biased
4. **Injectable randomness:** pass a `random` function so tests are deterministic
5. **String normalisation:** trim, lower-case, collapse spaces, strip punctuation (and Unicode normalisation)
6. **Levenshtein distance:** the dynamic programming table, insert/delete/substitute, O(n·m)
7. **Feedback that is not colour alone:** icon plus text plus colour, announced with `aria-live`

### Read

- [Wikipedia: Fisher–Yates shuffle](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle)
- [Wikipedia: Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance)
- [MDN: `String.prototype.normalize`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/normalize)
- [WCAG: Use of colour](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html)

### In the real system

| File | Look for |
|---|---|
| `src/lib/fuzzy-match.ts` | Normalising, distance and the tolerance rule |
| `src/hooks/use-vocab-quiz.ts` | Quiz state |
| `src/lib/quiz-loader.ts` | Loading quiz data |

### Build order

1. `normalize`, `levenshteinDistance`, `fuzzyMatch` with the tests from the issue
2. `pickDistractors(words, answer, random)` with tests, including a 4-word set
3. `buildQuiz(words, random)` producing a mixed list of questions
4. The quiz hook, then the screen; feedback and keyboard support
5. Record the session and events through your Task 6 APIs
6. Results screen with words to review

### Self-check

- Why is `"recieve"` two edits away from `"receive"`? (Hint: plain Levenshtein has no "swap" operation)
- Should a 3-letter answer accept one typo? Argue both sides.
- What does your distractor picker do when the set has fewer than 4 words?
- How do your tests get the same "random" quiz every run?

### Common mistakes

- Biased shuffle with `sort`
- Distractors that include the answer when two words share a definition
- Comparing raw strings, so `"Accommodation. "` is marked wrong
- Feedback shown only by turning a button red or green

### Stretch

- Damerau–Levenshtein (counts a swap as one edit) and a note on when it helps learners

---

## End of Phase 3 checklist

- [ ] Tasks 6–8 submitted
- [ ] Every transition of your state machine has a test
- [ ] A learner can study, quiz, and see progress saved after reload
- [ ] You can explain the [Engineer skills](../roadmap/skills.md#engineer-tasks-57-accepted)

Next: [Phase 4: progress and content](../week-7/learning-path.md).
