# Phase 2: data and auth (Weeks 3–4)

Tasks 3, 4 and 5. By the end of Week 4 your lab reads real data from
Postgres, signs learners in with Google, and protects private pages. This
is the heaviest phase: start on the Monday of Week 3. The suggested
order is 3 → 4 → 5. If you do Task 4 first, set up Prisma with only the
Better Auth tables plus `LearnerProfile` and `LearnerStreak`, and add the
vocabulary models when you reach Task 3.

System design chapters for this phase:
[02 Data model](../system-design/02-data-model.md) and
[03 Auth and route protection](../system-design/03-auth-and-route-protection.md).

---

## Task 3: Database and vocabulary

### Learn first

1. **Relational modelling:** one set has many words; foreign keys and `onDelete: Cascade`
2. **Prisma schema language:** models, field types, optional fields, `@id`, `@relation`, `@@index`
3. **Migrations:** `migrate dev` (creates and applies SQL in development), `migrate deploy` (applies only, for production), and why `db push` is not used on shared databases
4. **Idempotency:** running the seed twice gives the same result; `upsert` by a stable id
5. **Connection management:** why hot reload in development needs a client singleton on `globalThis`
6. **Server Components that fetch data:** `async` page components, `params` as a promise in Next.js 15, `notFound()`
7. **The services layer:** pages call `getSets()`, never `prisma` directly

### Read

- [Prisma: Data model](https://www.prisma.io/docs/orm/prisma-schema/data-model/models) and [Relations](https://www.prisma.io/docs/orm/prisma-schema/data-model/relations)
- [Prisma Migrate: getting started](https://www.prisma.io/docs/orm/prisma-migrate/getting-started)
- [Prisma: Seeding](https://www.prisma.io/docs/orm/prisma-migrate/workflows/seeding)
- [Prisma: Best practice for Next.js](https://www.prisma.io/docs/orm/more/help-and-troubleshooting/nextjs-help)
- [Next.js: Fetching data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Neon](https://neon.com/docs/get-started/signing-up) or [Supabase](https://supabase.com/docs/guides/database/overview) set-up

### In the real system

| File | Look for |
|---|---|
| `prisma/schema.prisma` | `VocabularySet`, `VocabularyWord`, readable string ids, the cascade |
| `prisma/seed.ts` | How JSON becomes rows, and `upsert` |
| `src/lib/prisma.ts` | The singleton |
| `src/app/vocabulary/` | Server Components calling a service |

### Build order

1. Local Postgres or a cloud database; `DATABASE_URL` in `.env` and a placeholder in `.env.example`
2. The two models, then `prisma migrate dev --name init`; commit `prisma/migrations/`
3. JSON files for 3 sets, a pure mapping function (JSON → rows), its unit test
4. The seed with `upsert`; run it twice and compare counts
5. `src/lib/prisma.ts` and `src/services/vocabulary.ts`
6. `/vocabulary` and `/vocabulary/[setId]`, then deploy against the cloud database (run `migrate deploy` in the Vercel build or once by hand)

### Self-check

- What happens to a set's words when the set is deleted, and where is that rule written?
- Why does the seed use `upsert` and not `create`?
- Why are ids like `"v1_001"` readable strings rather than random ids here?
- What breaks if a page imports `prisma` directly instead of a service?
- How do you count words without loading them all (`_count`)?

### Common mistakes

- Using `db push` and committing no migration, so Vercel's database never gets the tables
- A `.env` with a real password committed to Git (rotate the password if this happens)
- Counting words in JavaScript after fetching every word
- Forgetting `notFound()`, so an unknown id crashes with a 500

### Stretch

- A `level` filter on `/vocabulary` using `searchParams`
- `generateStaticParams` for set pages, and when that would be a bad idea

---

## Task 4: Sign-in

### Learn first

1. **OAuth 2.0 authorization code flow:** your app → Google consent → callback with a code → server exchanges it for tokens → your session cookie
2. **Sessions vs tokens:** Better Auth stores a session row and puts its token in a cookie
3. **Cookie flags:** `httpOnly` (no JavaScript access), `secure` (HTTPS only), `sameSite=lax` (basic CSRF protection)
4. **Better Auth set-up:** the Prisma adapter, the catch-all route handler, the client helper
5. **Database hooks:** run code after a user is created, to create `LearnerProfile` and `LearnerStreak`
6. **Environment variables per environment:** localhost vs Vercel callback URLs, `BETTER_AUTH_URL`, `BETTER_AUTH_SECRET`

### Read

- [Better Auth: Installation](https://www.better-auth.com/docs/installation) and [Next.js integration](https://www.better-auth.com/docs/integrations/next)
- [Better Auth: Google](https://www.better-auth.com/docs/authentication/google)
- [Better Auth: Database hooks](https://www.better-auth.com/docs/concepts/database#database-hooks)
- [OAuth 2.0 simplified (Aaron Parecki)](https://aaronparecki.com/oauth-2-simplified/)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

### In the real system

| File | Look for |
|---|---|
| `src/lib/auth.ts` | Adapter, social providers, cookie settings, `databaseHooks` |
| `src/lib/auth-client.ts` | The browser-side client used by the sign-in button |
| `src/lib/session.ts` | A server helper that reads the session from request headers |
| `src/app/api/auth/[...all]/route.ts` | The mounted handler |

### Build order

1. Google Cloud OAuth client with both redirect URIs (localhost and your Vercel domain)
2. Better Auth tables via a migration; add `role` to `User`
3. `src/lib/auth.ts`, the route handler, `src/lib/auth-client.ts`
4. `/login` with the Google button and an error state
5. The `user.create.after` hook and its test with Prisma mocked
6. `getSession()`, `/profile`, sign-out; `.env.example` complete

### Self-check

- Draw the redirects between your app, Google and back. Where is the session cookie set?
- Why does the sign-up hook use `upsert` (or check first) rather than `create`?
- What would an attacker gain if the session cookie were readable by JavaScript?
- Why must the Vercel callback URL be registered in Google Cloud?

### Common mistakes

- `redirect_uri_mismatch` from Google: the URL in Google Cloud must match exactly, including `https` and no trailing slash
- `BETTER_AUTH_URL` still pointing at localhost on Vercel
- Creating profile rows on every sign-in instead of only on sign-up
- Showing a blank page when sign-in fails instead of a clear message

### Stretch

- A second provider (GitHub) behind an env flag, with the button hidden when it is not configured

---

## Task 5: Route protection

### Learn first

1. **Middleware:** runs before every matched request, on the edge; it must be fast and cannot use Prisma
2. **Route classification as a pure function:** easy to test without a server
3. **Defence in depth:** middleware checks only that a cookie exists; every protected page checks the real session (and role) again on the server
4. **Open redirects:** why `?redirect=//evil.com` is dangerous and how to validate a same-site path
5. **Prefix matching pitfalls:** `/administrator` must not match `/admin`
6. **Vitest:** set-up, `describe`/`it`/`expect`, table-driven tests with `it.each`

### Read

- [Next.js: Middleware](https://nextjs.org/docs/app/api-reference/file-conventions/middleware)
- [Better Auth: Next.js middleware](https://www.better-auth.com/docs/integrations/next#middleware)
- [OWASP Unvalidated Redirects Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)
- [Vitest: Getting started](https://vitest.dev/guide/) and [`test.each`](https://vitest.dev/api/#test-each)

### In the real system

| File | Look for |
|---|---|
| `src/lib/route-access.ts` | `classifyRoute`, prefix checks, the default |
| `src/middleware.ts` | The decision table, the `redirect` query parameter, the `matcher` |
| `src/lib/rbac.ts` | Role checks done on the server |
| `src/tests/middleware-route-classification.test.ts` | Table-driven tests |

### Build order

1. Vitest installed, `npm test` running one trivial test
2. `classifyRoute` with a table of test cases written first
3. A pure `safeRedirect(path)` helper with tests
4. `src/middleware.ts` using both, with a `matcher` that skips static files
5. Server-side checks inside `/dashboard` and `/admin`
6. The full guest → login → back-to-page round trip on Vercel

### Self-check

- Why is checking only the cookie in middleware safe, given pages check again?
- What is the default class for an unknown route, and why that one?
- Give three redirect values your helper rejects.
- What does the middleware `matcher` exclude, and why?

### Common mistakes

- `pathname.startsWith("/admin")` also matching `/administrator`
- Database or Better Auth server calls inside middleware (slow, and not supported on the edge runtime)
- Trusting the middleware alone, so a stale cookie shows a private page
- Encoding the redirect path twice, or not at all

### Stretch

- Clear a stale session cookie when a guest-only page sees it but the session is invalid (the real system does this)

---

## End of Phase 2 checklist

- [ ] Tasks 3–5 submitted
- [ ] `npm test` runs in under 10 seconds
- [ ] Nothing secret in the repo history
- [ ] You can explain the [Builder skills](../roadmap/skills.md#builder-tasks-34-accepted)

Next: [Phase 3: learning engine](../week-6/learning-path.md).
