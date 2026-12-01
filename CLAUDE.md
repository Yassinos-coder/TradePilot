# TradePilot

Production SaaS that copies trades from one MetaTrader account to the user's other MetaTrader accounts in real time, sizing each copy to per-account risk parameters. Live at tradepilot.sidedevelopments.com. npm workspaces + Turborepo, TypeScript.

Stack, quick start, environment variables and deployment are in [README.md](README.md); the open work is in `PLAN.md`. Read them when the task touches that area; do not copy them here.

## Layout

| Path | What it is |
| --- | --- |
| `apps/server` | NestJS + Supabase + Redis + raw WebSocket EA gateway (`/ws/ea`) |
| `apps/App` | React + Vite + Tailwind 4 + React Query + Zustand |
| `apps/Metatrader-eas` | MT5/MT4 Expert Advisors (MQL5/MQL4) |
| `apps/TradingView` | TradingView scripts |
| `packages/shared`, `config`, `trading` | Zod schemas and DTO contracts; env parsing; broker symbol resolution and EA command builders |

## Commands

- `npm run check` before any push: typecheck and build of every workspace. There is no test suite yet; add tests with new logic (`tdd-workflow` skill), especially in `packages/trading`.
- `npm install`, then `docker compose up --build -d` for the local stack. Re-run `supabase/schema.sql` after pulling schema changes.
- `.npmrc` sets `min-release-age=7` (seven-day cooldown for new dependency versions; the Docker build uses the lockfile and is unaffected). For a vetted urgent patch add `min-release-age-exclude[]=package`; do not lower the cooldown. This repo uses npm, not Bun.

## Deploy (important)

- Production runs on a VPS managed by Berth. **A push to the `production` branch rebuilds and redeploys the live service** (no CI gate), so run `npm run check` first and never push unless the user says so in that message.
- Environment values live in Berth's Variables, never in the repo. Never commit `.env`, `backend.env`, `frontend.env` or keys, and never print them.

## Invariants

- This software places trades on real accounts. Never change copy sizing, risk limits, symbol resolution or EA commands without a test or a reproduction, and keep failures safe (a failed or ambiguous command must not open a position).
- Shared contracts live in `packages/shared` (Zod); the server and the app import them instead of redefining shapes.
- Redis must never be a single point of failure; the global Redis rule applies.
- Every shipped change gets a `CHANGELOG.md` entry and a version bump (`Release X.Y.Z:` commits; `/changelog` skill).

Global rules apply from `~/.claude/CLAUDE.md` and `~/.claude/rules/`. Observability is Watchdog.
