# 08 · Deployment and operations

## Two environments, same ideas

| | Your lab | Production (doshomikielts.com) |
|---|---|---|
| Host | Vercel (serverless functions + CDN) | One VPS (Hostinger KVM) running a long-lived Node.js process |
| Web server / TLS | Vercel | Caddy reverse proxy with automatic HTTPS |
| Process manager | Vercel | A user-level `systemd` service, restarted on crash, plus a health-check timer |
| Database | Neon or Supabase (managed Postgres) | PostgreSQL on the same server |
| Deploy trigger | Every push; previews per PR | CI on `development` → PR to `master` → CI → automated deploy |
| Migrations | `prisma migrate deploy` in the build or by hand | `prisma migrate deploy` during deploy, after a database backup |
| Rate limiter memory | Per serverless instance (approximate) | One process (accurate) |

```mermaid
flowchart LR
  subgraph Lab
    GH1[GitHub: your doshomik-lab] -->|push| V[Vercel build]
    V --> VF[Serverless functions]
    VF --> NE[(Neon / Supabase)]
  end
  subgraph Production
    GH2[GitHub: development] -->|CI green| PR[PR → master]
    PR -->|CI green| D[Deploy job over SSH]
    D --> S[VPS: git pull, npm ci,<br/>prisma generate, migrate deploy,<br/>next build, restart service]
    U[Learners] --> C[Caddy :443] --> N[Next.js process]
    N --> PG[(PostgreSQL)]
  end
```

## Branches and the production workflow

```text
feature/* or fix/*  →  development  →  (CI)  →  PR  →  master  →  (CI)  →  deploy
```

- `master` is production. Nobody pushes to it by hand.
- Every push to `development` adds an entry at the top of `development_log.md` describing what changed.
- Deploys are small and frequent; a bad deploy is rolled back first, investigated second.

In the lab you use a simpler version: one branch and one PR per task into
your own `main`, with Vercel previews.

## What CI checks

The production pipeline (`.github/workflows/ci.yml`) runs, in order:

1. `npm ci`
2. `prisma validate`
3. `prisma migrate deploy` against an empty Postgres service container
4. Drift check: `prisma migrate diff` from the migrated database to `schema.prisma` must be empty
5. A guard against links to retired `.html` pages
6. `npm test` (Vitest)
7. `npm run build`

Then, on `master`, a deploy job and a public `curl` check of the site.

Good habit for your lab: add a GitHub Actions workflow that runs `lint`,
`test` and `build` on every PR (a stretch goal, not required).

## Environment variables

| Variable | Lab | Notes |
|---|---|---|
| `DATABASE_URL` | yes | Pooled connection string for serverless databases |
| `BETTER_AUTH_URL` | yes | The deployed origin, e.g. `https://your-lab.vercel.app` |
| `BETTER_AUTH_SECRET` | yes | 32+ random characters (`openssl rand -base64 32`) |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | yes | From Google Cloud; register both callback URLs |
| `NEXT_PUBLIC_*` | as needed | Inlined into the browser bundle at **build** time: never put secrets here |

Rules: `.env` is git-ignored; `.env.example` lists every variable with a
placeholder and a comment; each environment (local, preview, production) has
its own values.

## Database operations

| Operation | Rule |
|---|---|
| Schema change | A committed migration; never `db push` on shared databases |
| Before migrating production | `pg_dump` backup and `prisma migrate status` |
| Dangerous migrations | Drops, renames, narrowed types, new unique constraints on existing data: plan, back up, and get a lead's review |
| Seeds | Idempotent; safe to re-run |
| Backfills | A script that can run twice, run after the additive migration |

## Keeping it running

| Mechanism | Purpose |
|---|---|
| `systemd` restart policy | Restarts the app if it crashes |
| Health-check timer | Probes the app every few minutes and restarts it if it stops answering |
| Lingering user service | The app keeps running after the deploy user logs out and after reboots |
| Maintenance flag | A file that tells the health check to leave the app down on purpose |
| Post-deploy checks | Service status, local and public `curl`, route smoke test |

Rule of thumb from production: **never leave the service stopped**. Use a
restart, not a stop followed by a start you might forget.

## Observability (now and next)

Today: server logs from the process, the health check, and CI results.
Planned: error tracking (Sentry) and product analytics (PostHog). If you
build something that fails silently, add a log line with enough context to
debug it.

## Scaling path

| Pressure | First step | Later |
|---|---|---|
| More traffic | Cache public pages; tune the Prisma connection pool | Several app instances behind the proxy |
| Several instances | Move rate limits and any in-memory state to Redis (already running on the server) | Background jobs with a queue (BullMQ) |
| Slow queries | Indexes from `EXPLAIN ANALYZE`; fewer round trips | Read replicas; precomputed summaries rebuilt from facts |
| Large media | Object storage (S3-compatible) + CDN | |
| Global users | CDN for static assets | Edge caching for public pages |
