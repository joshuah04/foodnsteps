# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

food'n'steps: a browser game where the player eats a meal one action at a time; each finished play is compared with every other play of the same meal. Frontend is TypeScript + Vite (no framework) in `frontend/`; API is FastAPI + SQLAlchemy in `backend/`. Setup, deploy steps and the file map are in `README.md`; scripts are in `frontend/package.json`.

## Running tests

- Backend, from `backend/`: `pytest`, or one test with `pytest tests/test_compare.py::test_name`. Uses a temp SQLite file unless `DATABASE_URL` is set.
- Frontend, from `frontend/`: `npm test`, or `npx vitest run tests/rules.test.ts -t "name"`. Also run `npm run typecheck`: vitest does not type check.
- CI runs the backend tests on PostgreSQL, so SQLite-only behaviour (loose typing, JSON quirks) passes locally and goes red in CI.

## Architecture

**Split of work.** The frontend runs the game and classifies the eating style (`STYLES` in `analysis.ts`), then POSTs every step plus a `styleId`. The backend holds no meal definitions: meal, action and style ids are opaque strings to it. It computes comparison stats in `compare.py` over the last `COMPARE_LIMIT` plays of that meal. Renaming an action or style id orphans every stored play that used the old id.

**Pure core, DOM shell.** Meals are data (`meals/<meal>.ts`, typed by `types.ts`). Game logic lives in the pure modules `rules.ts` and `analysis.ts`, which are what the tests cover, so new logic goes there rather than into `game.ts` (the DOM/SVG module). `main.ts` hardcodes `createGame(ramen)`.

**Wire format.** camelCase JSON. `backend/app/schemas.py` (via `CamelModel`) and `frontend/src/types.ts` describe the same shapes; change them together.

**No migrations.** Tables come from `create_all` at startup, which adds missing tables and never alters existing ones. A column change in `models.py` needs a hand-written migration on the deployed Neon database.

**Build-time API URL.** `VITE_API_URL` is baked into the Vercel build, so changing it means a redeploy. The API only answers origins in `CORS_ORIGINS` / `CORS_ORIGIN_REGEX`.

## PLAN.md

Read `PLAN.md` when planning new meals or the daily rotation (§11). It is the product plan, and its tech sections are stale (plain JavaScript, `ramen.json`, per-step endpoints); the code is the source of truth.

## Agent skills

### Issue tracker

Local markdown under `.scratch/<feature>/`, one file per ticket. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default roles, as a `Status:` line in each issue file. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `CONTEXT.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
