# 03 · Auth and route protection

## Sign-in with Google (OAuth 2.0 authorization code flow)

```mermaid
sequenceDiagram
  autonumber
  actor L as Learner
  participant B as Browser
  participant A as Next.js app<br/>/api/auth/[...all]
  participant G as Google
  participant DB as PostgreSQL

  L->>B: Click "Continue with Google"
  B->>A: POST sign-in (provider: google)
  A-->>B: Redirect to Google with client_id, redirect_uri, state
  B->>G: Consent screen
  L->>G: Approve
  G-->>B: Redirect to /api/auth/callback/google?code&state
  B->>A: GET callback
  A->>G: Exchange code for tokens (server to server, uses client secret)
  G-->>A: ID token + profile
  A->>DB: Find or create User + Account
  Note over A,DB: First sign-up only:<br/>databaseHooks.user.create.after<br/>creates LearnerProfile + LearnerStreak
  A->>DB: Create Session row
  A-->>B: Set-Cookie session_token (httpOnly, secure, sameSite=lax)<br/>Redirect to the app
```

Key points:

- The **client secret** never leaves the server. The browser only ever sees the one-time `code`.
- The `state` parameter ties the callback to the request that started it (CSRF protection for the login itself). Better Auth handles it.
- The session is a **database row**; the cookie holds its token. Signing out deletes the row, so a stolen cookie stops working.
- The sign-up hook runs once per new user. Make it safe to run twice anyway (`upsert`), because retries happen.

### Cookie flags

| Flag | Protects against |
|---|---|
| `httpOnly` | JavaScript (and so XSS) reading the session token |
| `secure` | Sending the cookie over plain HTTP (on in production) |
| `sameSite=lax` | Most cross-site request forgery: the cookie is not sent on cross-site `POST`s |
| `__Secure-` prefix | The browser refuses the cookie unless it was set over HTTPS |

## The four route classes

`classifyRoute(pathname)` in `src/lib/route-access.ts` is a pure function.
Every request is one of:

| Class | Example routes | Guest | Learner | Admin |
|---|---|---|---|---|
| `public` | `/`, `/about`, `/contact`, anything unlisted | allowed | allowed | allowed |
| `guestOnly` | `/login` | allowed | → `/dashboard` | → `/dashboard` |
| `learner` | `/dashboard`, `/vocabulary/*`, `/study/*` | → `/login?redirect=…` | allowed | allowed |
| `admin` | `/admin`, `/admin/*` | → `/login?redirect=…` | → `/dashboard` | allowed |

The default is `public`. That is a choice: new marketing pages work without
changes, but a new private page **must** be added to the list (and its page
must check the session too, so forgetting the list does not leak data).

## Middleware decision flow

```mermaid
flowchart TD
  R[Request] --> C{classifyRoute}
  C -->|public| N[Next]
  C --> K{Session cookie<br/>present?}
  K -->|no, guestOnly| N
  K -->|no, learner/admin| L[Redirect /login?redirect=path]
  K -->|yes| V{guestOnly?}
  V -->|yes| D[Redirect /dashboard]
  V -->|no, learner| N2[Next → page re-checks session]
  V -->|no, admin| AD{role = admin?}
  AD -->|yes| N3[Next → page re-checks role]
  AD -->|no| D
```

The real middleware (`src/middleware.ts`) does a bit more: it tries to
validate the session, clears a cookie that is confirmed stale, and if
validation is not possible at the edge it trusts the cookie and leaves the
real check to the page. Your lab version only needs the cookie check.

## Defence in depth

Middleware is a **fast first filter**, not the security boundary.

| Layer | Checks | Why it exists |
|---|---|---|
| Middleware | A session cookie exists (and the route class) | Redirects guests before any rendering; cheap |
| Page / layout (server) | `getSession()` returns a real session; role for admin pages | The cookie could be stale, forged or expired |
| API handler / server action | Session again, plus ownership of the resource | APIs can be called directly, without any page |
| Service | Every query filters by `userId` | A bug in a handler still cannot read someone else's rows |

A useful habit: write services so they **take `userId` as an argument** and
never trust one from the request body.

## Safe redirects

After sign-in the app returns to `?redirect=`. Without a check, an attacker
could send a link like `/login?redirect=https://evil.example` and use your
domain's trust to phish learners (an **open redirect**).

Accept only same-site paths:

| Input | Accept? | Why |
|---|---|---|
| `/dashboard` | yes | Same-site path |
| `/vocabulary/v1?tab=words` | yes | Same-site path with a query |
| `//evil.example` | no | Protocol-relative URL, goes off-site |
| `https://evil.example` | no | Absolute URL |
| `/\evil.example` | no | Some browsers treat `\` like `/` |
| (missing or empty) | fall back to `/dashboard` | |

## Roles

`User.role` is `learner` (default) or `admin`. Program roles (student,
reviewer, lead in the dev program) live on a separate table, `DevMember`, so
a program role can never grant platform admin access. Keep authorisation
data next to what it authorises.

## Threats and mitigations (summary)

| Threat | Mitigation |
|---|---|
| Session theft through XSS | `httpOnly` cookies; sanitised content; no `dangerouslySetInnerHTML` on user input |
| CSRF | `sameSite=lax`; Better Auth's built-in checks; state-changing actions use `POST`/`PATCH` |
| Open redirect | Same-site path check |
| Reading another learner's data | Session check plus `userId` in every query; `404` for resources you do not own |
| Brute force or spam | Rate limits per user or IP on write endpoints |
| Leaked secrets | `.env` never committed; `.env.example` with placeholders; secrets only in the host's env settings |
