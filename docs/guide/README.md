# Developer guide

Everything you need for the programme: set-up, the development cycle (used
in the audits too, not just the ten Doshomik Lab tasks),
conventions and definition of done. Read it once on day one and come back
when you get stuck.

For what to study before each Lab task, see that phase's own
`learning-path.md` in [its folder](../README.md).
For how the real system works, see the [system design handbook](../system-design/README.md).

## 1. Set up

You need:

- Node.js 20 or 22 and npm
- Git and a GitHub account
- PostgreSQL 16 for Tasks 3 to 10, either installed locally or a free cloud
  database (Neon or Supabase). Use a cloud database for your Vercel deploy.
- A Vercel account (free) linked to your GitHub

Create your copy:

1. On this repo, click **Use this template → Create a new repository**.
   Owner: your account. Name: `doshomik-lab`. Public.
2. Clone it and keep this guide open in another tab.
3. Task 1 creates the Next.js app inside your copy. From then on, every task
   is a branch and a pull request.

## 2. The stack

The same stack as the real platform, so what you learn carries over:

| Layer | Choice |
|---|---|
| Framework | Next.js 15 (App Router), React 19, TypeScript (strict) |
| Styling | Tailwind CSS v4 plus CSS custom properties (design tokens) |
| Database | PostgreSQL with Prisma 6 |
| Auth | Better Auth 1.x (social sign-in) |
| Validation | Zod |
| Tests | Vitest |
| Hosting | Vercel |

Do not add other libraries (state managers, UI kits, animation libraries)
unless a task says so. Ask a lead first if you think you need one.

## 3. The development cycle

Every task, research assignment, bug investigation or code reading issue
follows the same nine steps. Skipping straight to "Develop" is the most
common way to waste a day on the wrong approach.

1. **Understand** — read the issue, its requirements and the linked docs.
2. **Research** — investigate the concepts, libraries or code you don't
   already know. This is expected work, not a delay.
3. **Plan** — write down your approach and dependencies, as a comment on the
   issue or a few lines in a draft PR, before you write code.
4. **Develop** — branch, implement, commit in small steps:

   ```bash
   git switch main && git pull
   git switch -c task-03-database        # one branch per task
   # ...build...
   ```

5. **Test** — verify the acceptance criteria, check edge cases, run the suite:

   ```bash
   npm run lint && npm test && npm run build
   git push -u origin task-03-database
   ```

6. **Deploy** — get a working Vercel preview and check it on your phone.
7. **Submit** — open a pull request **into your own `main`**. The PR
   template asks for what you built, how you tested it, screenshots (mobile
   and desktop) and your answers to the issue's review questions. Then
   submit on [your board](https://doshomikielts.com/dev/board): repo link,
   PR link and the `https://<something>.vercel.app` demo link. A video
   walkthrough (2 minutes max) is optional but helps reviewers.
8. **Review & explain** — answer review comments with new commits on the
   same branch, then resubmit. Expect to be asked to explain a line you
   wrote; that's the review doing its job, not a sign something is wrong.
9. **Merge & learn** — merge once the task is accepted, or once a program
   reviewer approves the pull request on GitHub. If you have clicked
   **Connect GitHub** on your board, an approved and merged pull request
   clears the task automatically (the board checks GitHub when it loads, or
   click **Check GitHub now**). Use one pull request per task, opened from
   your own GitHub account into your own repo. Fill in "What I learned" in
   the PR template before you move on.

### Three habits

- **Blocked for more than an hour?** Ask for help, and say what you already
  tried. Nobody expects you to have the answer; they expect you to have made
  an attempt first.
- **Never submit code you cannot explain.** If you cannot walk a reviewer
  through a line, rewrite it until you can.
- **A task is not done because the UI looks right.** Check the acceptance
  criteria, the tests and the deployed demo, not just the screen.

### Daily progress update

Post a short update wherever your team tracks daily progress (see
[communication](../team/communication.md) if you are a lead setting this up):

```text
Yesterday: what did I complete?
Today: what am I working on?
Blockers: what am I stuck on, if anything?
GitHub: issue / PR link
Demo: Vercel preview link (if available)
```

This is a status update, not a stand-up meeting. A few lines is enough.

## 4. Conventions (same as production)

**Folders.** Keep layers apart:

```text
src/app/        pages and API routes (thin: parse input, call a service, return)
src/components/ UI only, no database calls
src/services/   business logic and database access
src/lib/        pure helpers (no I/O), easy to unit test
src/hooks/      client state for interactive screens
src/tests/      Vitest tests
```

**Commits.** `type: short description`, for example `feat: add flashcard swipe`,
`fix: keep dark mode on reload`, `test: cover route classification`.

**Code.**

- TypeScript strict. No `any`, `@ts-ignore` or `@ts-expect-error`.
- Validate every API input with Zod. Never trust the client.
- No inline styles. Use tokens and Tailwind classes.
- Mobile first: design at 360px wide, then scale up.
- Accessible: real buttons and links, labels on inputs, visible focus,
  keyboard support, contrast that passes WCAG AA in both themes.

**Definition of done** for every task:

- [ ] The acceptance criteria in the issue are met
- [ ] `npm run lint`, `npm test` and `npm run build` pass
- [ ] The Vercel demo works on a phone and in dark mode
- [ ] New logic has tests
- [ ] The PR description is filled in

## 5. Learn from the real system

The production code is public at
[DoshomikIELTS/intro](https://github.com/DoshomikIELTS/intro). Each task
lists the files to read. Read them to understand the idea, then close the tab
and write your own version. Your lab should be smaller and simpler, which is
fine. Reviewers check that you understand your code, not that it matches ours.

## 6. Getting help

- Stuck for an hour: ask in [the team's Discord `#development` channel](../team/communication.md#where-we-actually-talk) with what you tried.
- A task is unclear: comment on its issue in this repo.
- Review feedback you disagree with: reply on your PR and explain why.

## 7. How to study, for Doshomik Lab tasks

Each build phase's `learning-path.md` (in its folder, `docs/week-4/` to `docs/week-7/`)
lays out what to learn before the task, docs worth reading, the real-system
files that explain the idea, a build order, a self-check, common mistakes
and stretch goals. How to actually use it:

1. **Concept before code.** Spend the first hour of a task on "Learn first".
   Write down, in your own words, what each concept is for.
2. **Read the real system second.** Open the files listed in the issue. Find
   the one idea that matters (a token, a hook, a state machine). Close the tab.
3. **Build in thin slices.** Get the smallest version working end to end,
   deploy it, then add details. A working ugly version beats a beautiful
   half version.
4. **Test the logic, check the UI.** Pure functions get unit tests. Screens
   get checked by hand on a phone, with the keyboard and in dark mode.
5. **Explain it.** Fill in "What I learned" in the PR template. If you cannot
   explain a line, rewrite it until you can.

### Free resources used throughout

| Topic | Resource |
|---|---|
| Web basics | [MDN Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development) |
| JavaScript | [javascript.info](https://javascript.info/) |
| TypeScript | [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) |
| React | [react.dev Learn](https://react.dev/learn) |
| Next.js | [Next.js docs (App Router)](https://nextjs.org/docs/app) and the [Next.js Learn course](https://nextjs.org/learn) |
| Tailwind v4 | [tailwindcss.com/docs](https://tailwindcss.com/docs) |
| Prisma | [Prisma docs](https://www.prisma.io/docs) |
| PostgreSQL | [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) |
| Better Auth | [better-auth.com/docs](https://www.better-auth.com/docs) |
| Zod | [zod.dev](https://zod.dev/) |
| Vitest | [vitest.dev/guide](https://vitest.dev/guide/) |
| Accessibility | [web.dev Learn Accessibility](https://web.dev/learn/accessibility) and [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) |
| Security | [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) |
| Git | [Pro Git book](https://git-scm.com/book/en/v2) |
