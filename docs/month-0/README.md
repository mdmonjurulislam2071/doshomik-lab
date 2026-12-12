# Prerequisites (Month 0)

Do this before Week 1 if you can, and before Task 1 (Week 2) at the
latest. If you already know a topic, do its self-check and
move on. Budget: 1–2 weeks part-time if most of it is new.

## 1. Tools

Install and check each one:

```bash
node -v      # v20 or v22
npm -v
git --version
psql --version   # PostgreSQL 16, needed from Task 3 (or use Neon / Supabase)
```

- An editor with TypeScript support (VS Code works well) and the ESLint and Prettier extensions
- A GitHub account with an SSH key or the `gh` CLI signed in
- A Vercel account linked to GitHub
- Chrome or Firefox dev tools: Elements, Console, Network, Lighthouse, device toolbar

**Self-check:** you can create a repo, push a commit and see it on GitHub
from the terminal.

## 2. Git and GitHub

Learn: commits, branches, `switch`, `pull`, `push`, merge conflicts, pull
requests, reviews, `.gitignore`.

Read: [Pro Git chapters 1–3](https://git-scm.com/book/en/v2) and
[GitHub's pull request docs](https://docs.github.com/en/pull-requests).

**Self-check:**
- What is the difference between `git fetch` and `git pull`?
- Why do we use one branch and one PR per task?
- What goes in `.gitignore` and why does `.env` belong there?

## 3. HTML, CSS and accessibility

Learn: semantic elements, forms and labels, the box model, Flexbox, Grid,
media queries, CSS custom properties, focus styles, colour contrast.

Read: [MDN CSS layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout),
[web.dev Learn CSS](https://web.dev/learn/css), [web.dev Learn Accessibility](https://web.dev/learn/accessibility).

**Self-check:**
- When do you use `<button>` and when `<a>`?
- What does `var(--st-fg)` do, and how can one class change all the colours on a page?
- What is WCAG AA contrast for normal text?

## 4. JavaScript and TypeScript

Learn: modules, arrays and objects, closures, promises and `async`/`await`,
`fetch`, error handling; TypeScript types, unions, narrowing, generics,
`unknown` vs `any`, strict mode.

Read: [javascript.info parts 1 and 2](https://javascript.info/),
[TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html).

**Self-check:**
- Why is `any` banned in this program, and what do you use instead?
- Narrow a value of type `"easy" | "medium" | "hard" | undefined` safely.
- What does `await` do to the code after it?

## 5. React

Learn: components, props, state, effects, lists and keys, controlled inputs,
lifting state up, custom hooks.

Read: [react.dev Learn](https://react.dev/learn), especially
"Thinking in React" and "You Might Not Need an Effect".

**Self-check:**
- Why does a list need a `key`?
- When is `useEffect` the wrong tool?
- What makes a hook "custom", and why do we put study logic in one?

## 6. HTTP and the web

Learn: request and response, methods, status codes, headers, cookies, JSON,
same-origin policy, how HTTPS works at a high level.

Read: [MDN An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview),
[MDN HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies).

**Self-check:**
- What is the difference between `400`, `401`, `403`, `404` and `429`?
- Why can't JavaScript read an `httpOnly` cookie, and why is that good?

## 7. SQL basics

Learn: tables, primary and foreign keys, `SELECT`, `WHERE`, `JOIN`,
`GROUP BY`, indexes, unique constraints, transactions.

Read: [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html)
or [SQLBolt](https://sqlbolt.com/).

**Self-check:**
- Write a query that counts the words in each vocabulary set.
- What does a unique constraint on `(userId, wordId)` guarantee?

## 8. The product

Doshomik IELTS helps Bangladeshi and international learners prepare for the
IELTS exam. Spend 30 minutes using [doshomikielts.com](https://doshomikielts.com):
sign in, open a vocabulary set, study flashcards, take a quiz, open a grammar
lesson, look at the dashboard. Note three things you like and three you would
improve. You are going to rebuild these screens.

Product principles to keep in mind for every task:

1. **Learner first:** does this help a student learn IELTS?
2. **Mobile first:** most users are on low-end Android phones.
3. **Simple:** the smallest design that works.
4. **Fast:** performance is a feature.
5. **Accessible:** keyboard, screen reader, contrast.

## Ready?

When the [Recruit checklist](../roadmap/skills.md#recruit-before-task-1) is
ticked, start with [Audit 1](../week-1/README.md); Tasks 1–2 and
[their learning path](../week-4/learning-path.md) follow in Week 2.
