# Phase 4: progress and content (Weeks 7–8)

Tasks 9 and 10, in either order. By the end of Week 8 learners see why
they should come back tomorrow, can read lessons and take an exam-style
test, and you have written down how your whole system works.

System design chapters for this phase:
[05 Learning engine](../system-design/05-learning-engine.md),
[06 Content and practice player](../system-design/06-content-and-practice-player.md)
and [09 Design decisions](../system-design/09-design-decisions.md).

---

## Task 9: Progress dashboard

### Learn first

1. **Derived data vs stored counters:** compute XP from events you already store, so it can never drift
2. **Aggregation in the database:** `count`, `groupBy`, filtering by date; one round trip per widget
3. **Dates and time zones:** a "day" is the learner's local day; UTC midnight is not Dhaka midnight (UTC+6)
4. **Injecting `now`:** pure functions take the current time as an argument, so tests can freeze it
5. **Spaced repetition:** the forgetting curve, why intervals grow with mastery, and an interval table
6. **Recommendation rules:** "least-mastered set that is not finished" as a pure ranking function
7. **Empty states:** what a brand-new learner should see and do first

### Read

- [Prisma: Aggregation, grouping and summarising](https://www.prisma.io/docs/orm/prisma-client/queries/aggregation-grouping-summarizing)
- [MDN: `Intl.DateTimeFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat) (use `timeZone` to get the local date)
- [Wikipedia: Spaced repetition](https://en.wikipedia.org/wiki/Spaced_repetition) and [Leitner system](https://en.wikipedia.org/wiki/Leitner_system)
- [Vitest: Fake timers and `vi.setSystemTime`](https://vitest.dev/guide/mocking/timers) (prefer injecting `now`; use fake timers only at the edges)

### In the real system

| File | Look for |
|---|---|
| `src/lib/xp.ts` | XP weights as one constant table, `totalXp` as a pure function, leagues |
| `src/services/progress.ts` | `computeStreak`, `getRecommendedNextSet`, `summarizeProgress` |
| `src/services/dashboard.ts` | How widgets are assembled with few queries |
| `src/tests/xp.test.ts` | Testing derived values |

### Build order

1. Pure helpers with tests first: `totalXp`, `nextReviewAt(state, now)`, `updateStreak(streak, studiedAt, timeZone)`, `recommendNextSet(sets, progress)`
2. Set `nextReviewAt` when an answer is recorded (back in your Task 6 service)
3. Update `LearnerStreak` when a session completes
4. The dashboard service: one query per widget, run in parallel with `Promise.all`
5. The dashboard page with an empty state
6. "Review now": flashcards with only due words across sets

### Self-check

- Why is there no `xp` column anywhere?
- A learner in Dhaka studies at 00:30 local time. Which date counts for the streak?
- Why do your helpers take `now` as a parameter?
- What would make the dashboard slow, and how did you check it is under 1 second?

### Common mistakes

- `new Date().toISOString().slice(0, 10)` as "today" (that is the UTC date)
- An N+1 query: one query per set inside a loop
- Updating the streak on every event instead of once per completed session
- No empty state, so a new learner sees zeros and no next step

### Stretch

- A 7-day activity chart built from `StudyEvent` counts per local day

---

## Task 10: Lessons and practice player

### Learn first

1. **Content as files:** Markdown with front matter in the repo, versioned with the code
2. **The unified pipeline:** Markdown → mdast (remark plugins) → hast (rehype plugins) → React
3. **XSS and sanitisation:** why raw HTML in content is dangerous, and `rehype-sanitize` with a schema
4. **Directives:** `remark-directive` turns `:::tip` into a node you map to your own component
5. **Exam UI patterns:** one question per screen, navigator, flags, timer, confirm before submit
6. **Server-side grading:** the client sends answers, the server loads the key and scores them; the key is never in a client bundle or response before submit
7. **Polite announcements:** announce the timer at milestones (5 min, 1 min), not every second
8. **Architecture writing:** layers, a sequence of one user action, trade-offs

### Read

- [react-markdown README](https://github.com/remarkjs/react-markdown) (plugins and `components`)
- [rehype-sanitize README](https://github.com/rehypejs/rehype-sanitize)
- [remark-directive README](https://github.com/remarkjs/remark-directive)
- [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [Next.js: Server Actions and mutations](https://nextjs.org/docs/app/getting-started/updating-data) and [the `server-only` package](https://nextjs.org/docs/app/getting-started/server-and-client-components#preventing-environment-poisoning)
- [Mermaid: Flowcharts](https://mermaid.js.org/syntax/flowchart.html) and [Sequence diagrams](https://mermaid.js.org/syntax/sequenceDiagram.html)

### In the real system

| File | Look for |
|---|---|
| `src/components/lesson/` | Lesson elements rendered as components |
| `docs/grammar-element-system.md` | How custom lesson blocks are designed |
| `src/components/practice/` | The exam player UI |
| `docs/practice-player.md` | Player behaviour and grading |

### Build order

1. Two lessons in `content/lessons/`, a loader that reads front matter, and `/lessons`
2. `/lessons/[slug]` with `react-markdown`, `remark-gfm`, `rehype-sanitize`; test with a `<script>` lesson
3. `:::tip` and `:::example` with `remark-directive`
4. Question JSON split into a public part (prompts, options) and a server-only key
5. Player UI: navigator, flags, timer, unanswered confirm
6. Server action or API that grades; tests for scoring and the unanswered count
7. `docs/ARCHITECTURE.md`

### Self-check

- Open the page source and the Network tab before submitting. Where could the answer key leak?
- What happens if a lesson contains `<img src=x onerror=alert(1)>`?
- Why does the timer use a live region that only speaks at milestones?
- Which three decisions did you make differently from the real system, and what did each cost you?

### Common mistakes

- Importing the full question file (with answers) into a Client Component
- `rehype-raw` without `rehype-sanitize`
- A timer driven by `setInterval` counting ticks, which drifts; compute remaining time from a fixed end time
- An architecture doc that lists files instead of explaining how data flows

### Stretch

- Save attempts to the database and show the best score on `/lessons`

---

## End of Phase 4

- [ ] All 10 tasks accepted: you are a **Contributor**
- [ ] Your lab's `docs/ARCHITECTURE.md` explains your system to a stranger
- [ ] You can explain the [Contributor skills](../roadmap/skills.md#contributor-all-10-tasks-accepted)

Next: [Week 9+ in the roadmap](../roadmap/README.md#week-9-production-codebase-contribute).
