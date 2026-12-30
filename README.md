# SkillLoop

[![CI](https://github.com/alitaboubi/skillloop/actions/workflows/ci.yml/badge.svg)](https://github.com/alitaboubi/skillloop/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A marketplace for local and remote services in Tunisia, in French, English and Tunisian Arabic (right-to-left).
Clients search for a service, send a written request and agree on the details with the provider by message.

**Live: [skillloop.tn](https://skillloop.tn)**

![SkillLoop home page](docs/images/home.png)

<details>
<summary>How it works, client side</summary>

![The four client steps: search, compare, send a request, agree](docs/images/how-it-works.png)

</details>

## What it does

- **Find:** keyword search with filters by category, city or remote.
- **Offer:** a four-step form to publish a service, and a public page for each provider with a portfolio.
- **Request and talk:** a written request, then a conversation tied to that request.
- **Three languages:** every interface text exists in all three, and a test checks that none is missing.

Newer features (reviews, payments, the writing assistant and others) sit behind settings that are off by default.
See `.env.example` for what each one needs.

## How it is built

| Part | Choice |
|---|---|
| App | TanStack Start, React 19, TypeScript, Tailwind CSS 4 |
| Data, sign-in, files | Supabase (PostgreSQL) |
| Hosting | Cloudflare Workers |
| Tests | Vitest for the app, SQL tests for the database access rules |

Who may read or change what is decided in the database, not in the browser. Those rules have their own tests in
`supabase/tests/database/`. GitHub Actions runs the type check, the app tests and the build on every pull request.

| Folder | Content |
|---|---|
| `src/routes/` | Pages and server routes |
| `src/lib/` | Rules and data access, with tests in `src/test/` |
| `src/components/` | Shared interface parts |
| `supabase/` | Database migrations, checks and tests |
| `docs/` | Product, design and operation notes |

## Run locally

Needs [bun](https://bun.sh) (the lockfile is `bun.lock`).

```sh
bun install
cp .env.example .env   # fill in your Supabase project's URL, publishable key and project ID
bun run dev            # http://localhost:8080
```

Checks: `bun run test`, `bun run typecheck`, `bun run lint`, `bun run build`.

## Database

- Schema: `supabase/migrations/` (source of truth; apply in order).
- Access-rule tests: `node scripts/db-test.mjs` — asks for the Session pooler connection string (hidden, never saved)
  and runs `supabase/tests/database/*.test.sql` in a rolled-back transaction.
- Setup and migration notes: `docs/supabase-migration-runbook.md`. Old Lovable-era migrations are archived in `docs/legacy/`.

## Secrets

Only public values go in `.env` (`VITE_*` publishable key, Turnstile site key). The database password,
service-role key, Google client secret and Turnstile secret live only in the Supabase / Google / Cloudflare dashboards.

## Project board (Trello)

`scripts/trello-board.mjs` creates the course Trello board (project, Business Model Canvas, plan). An offline copy
that opens in any browser (no Trello account needed) is in `docs/trello/skillloop-trello.html`; regenerate it with
`node scripts/trello-board.mjs --export docs/trello/skillloop-trello.html`.

## License

Open source under the [MIT License](LICENSE).
