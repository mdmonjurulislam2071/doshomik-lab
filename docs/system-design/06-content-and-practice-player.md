# 06 · Content and practice player

## Content lives in the repo

Lessons, grammar blogs, Skill Academy material and vocabulary source files
are **files in Git** (`content/`, `public/`), not rows edited through an
admin panel.

| Benefit | Cost |
|---|---|
| Reviewed in PRs like code, with history and rollback | Editors need Git (or a helper who has it) |
| Builds can validate content (a broken lesson fails CI) | A content change needs a deploy |
| No CMS to run or secure | No live editing |

Vocabulary is the exception that proves the rule: the source is files, but a
seed copies it into Postgres, because learner progress needs foreign keys to
words.

## Markdown pipeline

```mermaid
flowchart LR
  F[lesson.md<br/>front matter + Markdown] --> FM[Front matter parser<br/>title, level, summary]
  F --> RP[remark-parse<br/>Markdown → mdast]
  RP --> GFM[remark-gfm<br/>tables, lists]
  GFM --> DIR["remark-directive<br/>tip and example blocks"]
  DIR --> R2H[remark-rehype<br/>mdast → hast]
  R2H --> SAN[rehype-sanitize<br/>allow-list of tags and attributes]
  SAN --> RC[React components<br/>Tip, Example, headings, tables]
```

Order matters: sanitise **after** everything that can produce HTML and
**before** rendering. Your custom directives must survive the sanitiser, so
either map them to components before sanitising with a schema that allows
them, or extend the schema explicitly.

### Why sanitise content you wrote yourself?

Because content is input. Tomorrow a contributor pastes HTML from a website,
or a future feature lets learners write notes. A lesson containing
`<script>alert(1)</script>` or `<img src=x onerror=…>` must render as harmless
text. Never feed raw Markdown HTML to `dangerouslySetInnerHTML`.

### Custom blocks

The real grammar system renders lesson elements (rule cards, example cards,
comparison tables, quizzes) as React components; see
`docs/grammar-element-system.md` and `src/components/lesson/`. The lab's
`:::tip` and `:::example` are the same idea in miniature:

```text
:::tip
Use the present perfect for experiences without a specific time.
:::
```

becomes `<Tip>…</Tip>`, styled with your tokens.

## The exam-style player

### Screen model

```mermaid
stateDiagram-v2
  [*] --> Answering
  Answering --> Answering: answer / flag / go to question
  Answering --> Confirm: Submit with unanswered questions
  Confirm --> Answering: Go back
  Confirm --> Grading: Submit anyway
  Answering --> Grading: Submit (all answered) / timer ends
  Grading --> Results
  Results --> [*]
```

State held by the player (a reducer works well):

| Field | Type |
|---|---|
| `current` | question index |
| `answers` | map of question id → answer |
| `flagged` | set of question ids |
| `endsAt` | timestamp; remaining time is `endsAt − now`, so it never drifts |
| `phase` | `answering` / `confirm` / `grading` / `results` |

Navigator buttons show three states (answered, unanswered, flagged) with
text or icons as well as colour.

### Grading on the server

```mermaid
sequenceDiagram
  participant P as Player (client)
  participant S as Server action / API
  participant K as Answer key<br/>(server-only module)

  Note over P: Has prompts and options only
  P->>S: submit({ lessonSlug, answers })
  S->>S: Session check, Zod parse
  S->>K: load key for lessonSlug
  S->>S: score(answers, key) — pure function
  S-->>P: { score, perQuestion: [{ yourAnswer, correctAnswer, explanation }] }
```

Split each question file into a **public** part (prompts, options) and a
**key** (correct answers, explanations). Import the key only from server
code, ideally in a module marked with `import "server-only"`, so a mistaken
client import fails the build.

Check your work: before submitting, search the page source, the JS bundles
and every network response for one correct answer. It must not appear.

### In the real system

Compare two approaches in the production code:

- Listening mock tests submit to `/api/listening/submit`, which loads the
  test and scores it on the server (`src/services/listening/grading`), then
  stores a `ListeningAttempt`.
- The Skill Academy practice player (`src/components/practice/`,
  `src/lib/practice/`, `docs/practice-player.md`) keeps answers in a
  reducer mirrored to `sessionStorage` so a refresh does not lose them.

Exercise: find where the Skill Academy player checks answers. Is the key in
the browser? For low-stakes practice, is that acceptable? For a mock test
that produces a score on the learner's profile, is it?

### No fake band scores

The product rule: show raw scores and per-question review. Never present an
estimate as an official IELTS band. AI writing and speaking feedback is
feedback, not an examiner's grade.

## Accessibility of the player

| Need | How |
|---|---|
| Keyboard only | All controls are buttons or inputs; arrow keys or Tab move between questions |
| Timer | `aria-live="polite"` region that speaks at milestones (10, 5, 1 minute), not every second |
| Question change | Move focus to the question heading |
| Results | Correct/incorrect shown with text and icons, not colour alone |
