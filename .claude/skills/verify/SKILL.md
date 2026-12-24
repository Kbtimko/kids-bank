---
name: verify
description: Use when verifying a change to kids-bank end to end, before claiming it works or opening a PR.
---
# Verify kids-bank

Next.js 14 App Router family savings tracker, custom JWT auth (`jose`), Postgres via `pg`. Holds children's financial data. **The only database that exists is production (Neon).** There is no test DB, no test suite, no seed target. Default to DB-less verification.

## Setup
- `npm ci`
- Env var names (values live in the main checkout's gitignored `.env.local`; never print or commit them): `POSTGRES_URL` (production Neon), `PARENT_JWT_SECRET` (falls back to a dev default in `lib/auth.ts`/`middleware.ts` when unset), `FRED_API_KEY` (optional).
- **Do not copy `.env.local` into a worktree.** Everything below works without it: `POSTGRES_URL` unset means DB calls fail fast with ECONNREFUSED to 127.0.0.1:5432 and nothing is written anywhere.
- Lint inside a nested worktree: `npm run lint` fails (parent `.eslintrc.json` conflict). Use `npx eslint --no-eslintrc -c .eslintrc.json --max-warnings=0 app lib components middleware.ts`.

## Start
`npx next dev -p 6601 > /tmp/kb-dev.log 2>&1 &` — record the PID, ready when the log shows `Ready in`. URL: http://localhost:6601. `npx` spawns a child node process: stop it with `pkill -P <pid>; kill <pid>`, then confirm `lsof -nP -iTCP:6601 -sTCP:LISTEN` is empty.

## Exercise
1. Static gates: `npx tsc --noEmit` (exit 0), the eslint command above (exit 0), `npm run build` (exit 0; route table lists every `/api/*` and page).
2. Auth gate (curl, no cookies): `/`, `/faq`, `/parent`, `/child/1` → 307 to `/login`. `/login`, `/register` → 200.
3. Protected API gate (curl, no cookies): `POST /api/children`, `POST /api/transactions`, `DELETE /api/transactions/1`, `POST /api/interest/apply`, `PUT /api/settings`, `POST /api/share` → 401 `{"error":"Unauthorized"}` (middleware.ts `PROTECTED_API_PATTERNS`; share/children/interest check again in-route). `GET /api/auth/status` → 200 `{"unlocked":false,...}`. `POST /api/families/login` with `{}` → 400 "Email and PIN are required".
4. Login/register UI (Playwright, your own tab; check `page.url()` first): open `/login` → snapshot shows Sign In heading, Email and PIN inputs, "Create account" link to `/register`; console has no errors. Do not submit either form against production.
5. Authed shells without a DB: mint JWTs locally with `jose` using the secret the server is using (unset → dev default). Family cookie claims `{familyId, email, familyName}` (`family_session`), parent cookie `{familyId, role:"parent"}` (`parent_session`); see `lib/auth.ts`. Use fake claims (e.g. `test@example.com`). Then `/faq` → 200 (pure static, no DB); `GET /api/auth/status` with both cookies → `unlocked:true` and your fake family name; `/`, `/parent` return 200 shells but data fetches fail with 500 (ECONNREFUSED in the dev log) — expected without a DB. Write the minting script outside the repo or delete it before committing.
6. Changes touching DB logic (queries, interest math, balances): `lib/interest.ts` is pure, so unit-check it with `npx tsx -e`. SQL changes cannot be run end to end without a database; say so in the PR rather than pointing at production.

## Data safety
- Production-only DB. Never run `scripts/migrate.ts`, `seed.ts`, `seed-demo.ts` (seed-demo does `DELETE FROM families` for its demo email), or anything that loads the main checkout's `.env.local` into a running server.
- Never log in, register, unlock parent mode, or submit any form against production data. `POST /api/families/login` and `/api/auth/unlock` only SELECT, but a successful login exposes real children's data to the browser, so don't.
- Write routes (INSERT/UPDATE/DELETE): `api/children` POST; `api/transactions` POST; `api/transactions/[id]` DELETE; `api/children/[id]/{goals,chores,recurring,withdrawal-requests}` POST; `api/goals/[id]` PATCH/DELETE; `api/chores/[id]` PATCH (also inserts a transaction)/DELETE; `api/recurring/[id]` PATCH/DELETE; `api/recurring/[id]/apply` POST; `api/withdrawal-requests/[id]` PATCH; `api/interest/apply` POST; `api/settings` PUT (incl. PIN hash); `api/families/register` POST; `api/share` POST.
- **GET routes that can write**: `api/fed-rate`, `api/children/[id]/summary`, `api/children/[id]/projections`, `api/share` GET all call `getFedRate()` (`lib/fred.ts`), which upserts `fed_rate_cache` into `settings` when the cache is stale and `FRED_API_KEY` is set. So even loading `/` or `/child/[id]` against production can write. Hence: no production `POSTGRES_URL` in a verify run.
- If you are ever given a disposable database (a Neon branch or local Postgres the user explicitly names), set `POSTGRES_URL` to it, run `npx tsx scripts/migrate.ts` twice (idempotent), register a throwaway family at `/register`, and exercise the write routes there only.

## Cloud
Everything in Exercise steps 1–5 needs no secrets, so it runs in cloud sessions and Projects. Anything needing real data cannot be verified there; state it as unverified.

## Done means
Report: command, exit code and raw output for tsc, eslint and build; the curl status table from steps 2–3 (actual codes); Playwright snapshot excerpt of `/login`; confirmation that no `POSTGRES_URL` was set and the server was stopped with the port free. List what needed a database and was not run.
