# 05 · Learning engine

The rules that turn a learner's answers into progress, and progress into a
reason to come back. All of them are **pure functions**: data in, data out,
no database, no clock hidden inside. That is what makes them testable.

## Word state machine

Each `(learner, word)` pair has one state.

```mermaid
stateDiagram-v2
  [*] --> new
  new --> learning: correct
  learning --> review: correct
  review --> mastered: correct
  mastered --> mastered: correct
  weak --> learning: correct

  new --> weak: incorrect
  learning --> weak: incorrect
  review --> weak: incorrect
  weak --> weak: incorrect
  mastered --> review: incorrect
```

| Current | `correct` | `incorrect` |
|---|---|---|
| `new` | `learning` | `weak` |
| `learning` | `review` | `weak` |
| `review` | `mastered` | `weak` |
| `mastered` | `mastered` | `review` (one slip does not erase mastery) |
| `weak` | `learning` | `weak` |

This is the table `nextWordState` uses in `src/lib/vocab-practice.ts`. The
older inline version in `src/app/api/study/events/route.ts` leaves a `weak`
word as `weak` when it is answered correctly, so a learner can get stuck.
Two copies of one rule drifted apart: this is exactly why Task 6 asks for one
pure `nextState` function used everywhere.

Design questions to answer in your PR:

- Should three correct answers in a row in one session reach `mastered`, or should mastery need answers spread over days?
- Should `weak` need two correct answers to recover?

## Spaced repetition

Memory fades along a "forgetting curve". Reviewing a word just before you
would forget it strengthens it most, and each successful review lets the
next one wait longer. The lab uses a fixed interval per state (a simple
Leitner-style system):

| State after the answer | Next review | Why |
|---|---|---|
| `weak` | +10 minutes | Fix the mistake while it is fresh |
| `learning` | +1 day | First consolidation |
| `review` | +3 days | Getting stronger |
| `mastered` | +7 days | Keep it from fading |
| `new` | not scheduled | Never studied |

Keep the table in one constant in `src/lib/` and compute
`nextReviewAt = now + interval(state)` with `now` passed in.

"Due for review" is then a simple query: `nextReviewAt <= now`. Add an index
on `(userId, nextReviewAt)` once that query matters.

Beyond the lab: algorithms like SM-2 (used by Anki) or FSRS adapt the
interval per word from the learner's history. They need more data per word
(ease factor, last interval) and are a good "own a feature" project once you are in the production codebase.

## XP: derived, never stored

```text
XP = flips × 1 + correct answers × 2 + finished quizzes × 10
```

The real `src/lib/xp.ts` keeps the weights in one `XP` constant and
`totalXp(activity)` sums them. The counts come from rows the app already
stores (`StudyEvent`, quiz attempts…), so XP **cannot drift** from what the
learner did. Changing a weight retroactively re-scores everyone, which is a
feature (fair) and a risk (announce it).

Leagues (Bronze → Diamond) are thresholds over lifetime XP, again a pure
lookup.

## Streaks and time zones

A streak counts consecutive **local days** with at least one completed study
session.

```mermaid
flowchart TD
  S[Session completed at instant t] --> D[today = local date of t<br/>in the learner's time zone]
  D --> Q{lastStudyDate?}
  Q -->|none| A[current = 1]
  Q -->|= today| B[unchanged · already counted]
  Q -->|= today − 1 day| C[current + 1]
  Q -->|older| E[current = 1]
  A & C & E --> M[longest = max of longest and current<br/>lastStudyDate = today]
```

The time zone trap: Dhaka is UTC+6. A session at 00:30 on 10 March in Dhaka
is 18:30 on 9 March in UTC. If you compute "today" in UTC, a learner who
studies late at night and early the next morning sees no streak growth.
Use `Intl.DateTimeFormat` with `timeZone` to get the local `YYYY-MM-DD`.

Tests must freeze time: pass `now` and `timeZone` into the function. Cover
same day twice, consecutive days, a gap, and a case where the local date and
the UTC date differ.

## Mastery and recommendations

| Value | Rule |
|---|---|
| Mastery % of a set | Mastered words ÷ words in the set (the real system also gives partial credit: review 75, learning 50, weak 25) |
| Recommended next set | Among sets the learner has not fully mastered, the one with the lowest mastery; sets never started count as 0% |
| Words due | `WordProgress` where `nextReviewAt <= now`, across all sets |

See `computeStreak`, `getRecommendedNextSet` and `summarizeProgress` in
`src/services/progress.ts`.

## Quiz rules

### Distractors

```mermaid
flowchart LR
  W[All words in the set] --> X[Remove the answer<br/>and words with the same term]
  X --> P{Enough with the same<br/>part of speech?}
  P -->|yes| SP[Sample from those]
  P -->|no| ALL[Fill from the rest]
  SP & ALL --> U[Unique, up to 3] --> SH[Add the answer, Fisher–Yates shuffle<br/>with an injected random]
```

### Fuzzy typed answers

1. Normalise both strings: Unicode `NFKC`, trim, lower-case, collapse spaces, strip punctuation
2. If equal → correct
3. Otherwise compute the Levenshtein distance `d`
4. Accept if `d <= max(1, floor(0.10 × answer length))`, and show "Almost! The spelling is …"

| Typed | Answer | Distance | Result |
|---|---|---|---|
| `"  Accommodation. "` | `accommodation` | 0 after normalising | correct |
| `accomodation` | `accommodation` (13) | 1 ≤ 1 | accepted with a spelling note |
| `acomodation` | `accommodation` | 2 > 1 | wrong |
| `recieve` | `receive` (7) | 2 (a swap is two edits) | wrong |
| `car` | `cat` (3) | 1 ≤ 1 | accepted: is that right for short words? |

Levenshtein is O(n × m) time. Answers are short, so this is cheap; you only
need two rows of the table at a time.

## Testing the engine

| Rule | Test style |
|---|---|
| State machine | One `it.each` row per transition in the table |
| Intervals and streaks | Fixed `now` and `timeZone`, no fake timers needed |
| XP | Activity counts in, number out; changing a weight changes one expectation |
| Distractors | Seeded `random`; property checks (no answer, no duplicates) over many seeds |
| Fuzzy match | The table above |
