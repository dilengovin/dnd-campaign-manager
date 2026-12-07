# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

Angular rules for `frontend/` (personal file, outside the repo):

@~/.claude/angular.md

## Repo shape

Two independent npm projects, `frontend/` (Angular 21) and `backend/` (NestJS 11 + Prisma + Postgres). There is **no root `package.json` and no workspaces**: every command runs from inside one of them. Running `npm` at the root leaves a stray lockfile (gitignored).

Read `CONTEXT.md` (the domain glossary) before naming things. Use its terms verbatim: Campaign, User, Email, Session, **Sign in** (never "log in"), Dungeon Master, Player, Description, Notes. ADRs in `docs/adr/` record the settled decisions: Dungeon Masters and Players are names, not Users; a Session is an httpOnly cookie.

## Commands

Frontend (`cd frontend`):

```bash
npm start                  # dev server, http://localhost:4200
npm test                   # unit suite: Vitest + jsdom via `ng test`
npx ng test --include src/app/features/campaigns/services/campaign.spec.ts   # one spec file
npm run test:e2e           # Playwright (chromium only); starts or reuses the dev server on 4200
npx playwright test e2e/routing.spec.ts -g "<test name>"                     # one e2e test
npm run typecheck:e2e      # e2e specs aren't covered by `npm test`; typecheck them separately
npm run build
```

Backend (`cd backend`, needs Postgres up and a `backend/.env` from `.env.example`):

```bash
npm run start:dev          # http://localhost:3000, every route under /api
npm test                   # Jest + Supertest, --runInBand, against the real dndcm_test database
npx jest test/auth-login.e2e-spec.ts       # one file
npx jest -t "<test name>"                  # one test by name
npm run typecheck
npm run build
npx prisma migrate dev --name <what-changed>   # the only way to change the schema; commit the migration
npx prisma migrate deploy                      # bring dndcm up to the committed migrations
curl localhost:3000/api/health                 # 200 only once a query has actually reached Postgres
```

Postgres hosts two databases: `dndcm` (app) and `dndcm_test` (suite). Jest's global setup migrates `dndcm_test` but does not create it. See `.claude/skills/run-the-app/SKILL.md` for how Postgres is run, first-time setup, and **which suite answers which kind of question**. That table is the source of truth for where a new test belongs.

## Testing philosophy

- **Frontend unit (Vitest)** covers services ("Seam A") and component rendering via TestBed ("Seam B"). Keep it fast.
- **Frontend e2e (Playwright)** covers routing only: a route resolving, a redirect landing, an active link, a click arriving. Don't re-assert rendering or Campaign behaviour there.
- **Backend** tests boot the *real* app (`test/create-test-app.ts` uses the real `AppModule` plus `configureApp`) and go over HTTP. Nothing is mocked, Prisma least of all. Every table is truncated after each test (`test/setup-after-env.ts`). `test/setup-env.ts` points `DATABASE_URL` at the test database before Prisma loads.
- To verify UI on screen, drive a browser (Playwright). Don't use `curl`: the frontend is client-rendered and every route returns the same `index.html`. `curl` is fine for the backend JSON API.
- Startup refusing to run without `DATABASE_URL`/`SESSION_SECRET` can't be reached by Supertest. It is covered by unit tests on `validateEnvironment` (`src/config/environment.spec.ts`) plus a manual check described in the skill.

## Backend architecture

- `src/main.ts` calls `loadEnvironment()` **before** creating the Nest app, which is the real fail-fast. `ConfigModule`'s `validate` doesn't stop the process, because Nest swallows the rejection.
- `src/app.setup.ts` → `configureApp()` holds all global configuration: cookie-parser, the `/api` prefix, and `ValidationPipe({ whitelist: true })`, which drops properties no DTO declares. Tests call the same function, so anything global belongs there and not in `main.ts`.
- **Auth (ADR-0003):** a Session is a JWT (payload is only `sub` = User id) in an `httpOnly`, `SameSite=Strict`, `Secure` cookie, with options centralised in `auth/session.service.ts`. `SessionGuard` is **opt-in per route** and sets `request.userId`, which handlers read through the `@CurrentUserId()` decorator. Anything owner-scoped (e.g. campaigns) must be guarded. Passwords are hashed with argon2.
- **CSRF:** `CsrfModule` registers `CsrfGuard` as a **global** `APP_GUARD` (double-submit: the `XSRF-TOKEN` cookie must match the `X-XSRF-TOKEN` header on every non-GET/HEAD/OPTIONS request), and its middleware issues the token on every route. New state-changing endpoints are protected automatically. Tests must echo the token; see `test/api-client.ts`.
- Prisma models use snake_case table and column names via `@@map`/`@map` and uuid ids. Ownership belongs on a model from its first migration (ADR-0002), not added later.

## Frontend architecture

- Standalone components, signals and zoneless: there are no NgModules and no zone.js. Each component is a `name.ts`/`.html`/`.scss`/`.spec.ts` quartet under `src/app/features/<area>/` or `src/app/shared/`.
- Routing (`app.routes.ts`): `/login` and `/register` render bare. Authenticated routes are children of the `Layout` shell. `campaigns/new` must stay declared before `campaigns/:id`. Route params bind to component inputs (`withComponentInputBinding`). There is no auth guard yet (Phase 3 work).
- `CampaignService` still holds state in a private writable signal exposed read-only and persists to `localStorage` (Phase 2 mock). Phase 3 replaces this with the API. The frontend can't read the Session cookie, so it has to ask `GET /api/auth/me` whether it is signed in.

## Work tracking

Specs and tickets live in `.scratch/<feature>/` (gitignored, local-only). Comments in the code often reference ticket numbers and slices (e.g. "ticket 03", `campaigns-api`) from there.
