# Bahria Arena — SportsWeek Manager

> Campus tournament operations, live scoreboards, team registration, bracket generation, and read-only governance for **Bahria University SportsWeek**.

**Bahria Arena** combines a public live-scoreboard web app, a captain registration portal, an **operator desk** (`Scorer`) for end-to-end tournament execution, and a strictly **read-only admin console** (`Admin`) with masked PII and append-only audit logging.

---

## Tech Stack

| Layer | Technology | Notes |
|---|---|---|
| **Frontend** | React 18, TypeScript, Vite 5, React Router 6, TanStack Query 5 | 4 role-isolated shells, 5 home variants, PKCE Google OAuth via `@supabase/supabase-js` |
| **Backend API** | ASP.NET Core 8 (Minimal APIs), .NET 8 | Clean architecture (`Domain`, `Application`, `Contracts`, `Infrastructure`, `Api`) |
| **Data Access** | Dapper + Npgsql | Parameterized SQL only, `MatchNamesWithUnderscores`, optimistic `version` checks |
| **Database & Auth** | Supabase PostgreSQL + Supabase Auth (Google OAuth) | RLS on every table, safe public SQL views, least-privilege `sportsweek_api` role |
| **Testing & QA** | xUnit (108 backend tests), Vitest + Testing Library, Playwright (35 E2E flows), `check_contract.py` | DTO contract drift check, PostgreSQL 16 security harness, CI secret scan (`gitleaks`) |

---

## Roles & Access Control

Roles are **never** chosen by the browser and **never** trusted from JWT claims. On each request (cached 60 s), `RoleProvisioner` resolves the verified user's canonicalized email against server-side allowlists in precedence order (`Admin` → `Scorer` → `Stakeholder` → `Captain`):

| Role | Workspace | Capabilities |
|---|---|---|
| **Public** | `/` · `/sports` · `/tournaments` · `/fixtures` · `/leaderboards` · `/teams` | Watch live scores, fixtures, brackets, standings, and approved team names without signing in |
| **Captain** | `/captain/*` | Register/withdraw own teams (with `Idempotency-Key` and roster validation), view own fixtures and notifications |
| **Scorer** | `/ops/*` | **Full tournament operations**: manage sports catalog, create/manage tournaments, approve/reject teams, generate deterministic brackets, schedule matches with clash checks, record live clocks/scores, handle walkovers/withdrawals, and run continuation bracket regeneration |
| **Admin** | `/workspace/*` | **Strictly read-only**: overview dashboard, user directory, participant directory, teams, departments, append-only audit log, and audited CSV exports. Emails and enrollment numbers are masked by default; revealing an email or exporting sensitive data requires explicit action and is audited. **No write endpoints exist.** |
| **Stakeholder** | `/` | Reserved role in backend; lands on the public scoreboard |

---

## Architecture

```text
Browser (React 18 / Vite, Supabase Auth PKCE for Google sign-in)
   │  HTTPS JSON + Bearer <Supabase Access Token>
   ▼
ASP.NET Core 8 API
   │  CorrelationId → ExceptionShield → SecurityHeaders → CORS → JWT Auth → RateLimiter → Role AuthZ
   │  JWT validated via JWKS (ES256/RS256) or legacy HS256; Role resolved from DB + server allowlists
   ▼
Application Layer (Use cases, validation, masking, CSV safety, role provisioning)
   │
Domain Layer (Zero dependencies — deterministic brackets, seeding, byes, advancement, clash detection)
   │
Infrastructure Layer (Dapper + Npgsql, parameterized SQL, append-only AuditWriter, SMTP/Resend outbox)
   │
Supabase PostgreSQL (RLS on all tables, public views without PII, audit immutability triggers)
```

---

## Repository Structure

| Path | Contents |
|---|---|
| `frontend/` | React + TypeScript + Vite SPA: `src/lib/` (API client, auth, hooks, state helpers, DTO types), `src/components/` (design system UI kit, bracket/fixture views, layouts, `RequireRole`), `src/pages/` (`public`, `auth`, `captain`, `ops`, `admin`, `home-variants`), and `dev-mock/server.mjs` |
| `backend/` | `SportsWeek.sln` — `Domain`, `Application`, `Contracts`, `Infrastructure`, `Api` (endpoints, middleware, auth, `EmailOutboxWorker`), and `Tests` (108 xUnit tests incl. ~2,500 randomized tournament simulations) |
| `supabase/` | `migrations/` (`0001`–`0008`), `seed.sql` (optional dev demo data), `tests/security_tests.sql` & `sql-harness/`, and `runbooks/reset_demo_data.sql` |
| `e2e/` | 35 Playwright end-to-end browser flows |
| `tools/` | `check_contract.py` — compares 29 backend C# DTOs against frontend TypeScript types to prevent API drift |
| `docs/` | `ARCHITECTURE.md`, `API.md`, `SECURITY.md`, `INTEGRATIONS.md`, `DEPLOYMENT.md`, `LOGIC_AUDIT.md`, `PRODUCTION_PROMPT.md`, `ROADMAP.md`, `STITCH_FRONTEND_PROMPT.md`, and `screenshots/` |
| `.github/workflows/` | `ci.yml` (backend, frontend, contract check, PostgreSQL 16 migration/security tests, gitleaks secret scan) and `deploy-backend-azure.yml` |

---

## Frontend Routes & Home Page Variants

### Routes
- **Public:** `/` · `/preview/:n` · `/sports` · `/sports/:id` · `/tournaments` · `/tournaments/:id` · `/fixtures` · `/leaderboards` · `/teams`
- **Auth:** `/login` · `/register` · `/auth/callback` · `/verify-email` · `/forbidden`
- **Captain:** `/captain` · `/captain/teams` · `/captain/fixtures` · `/captain/notifications`
- **Operator Desk (`Scorer`):** `/ops` · `/ops/teams` · `/ops/sports` · `/ops/tournaments/:id`
- **Admin Console (`Admin`, read-only):** `/workspace/dashboard` · `/workspace/users` · `/workspace/participants` · `/workspace/teams` · `/workspace/tournaments` · `/workspace/departments` · `/workspace/audit` · `/workspace/exports`

### Five Home Page Designs
Compare live layouts at `/preview/1` through `/preview/5` (plus `/preview/classic`), or set `VITE_HOME_VARIANT=1|2|3|4|5|classic` (default `1`):
1. **Stadium board** *(default)* — Dark scoreboard hero, live ticker, today/results/standings tabs, sport status cards
2. **Editorial** — Magazine layout with featured match, order of play, and sidebar
3. **Order of play** — Day timeline with a sticky info column
4. **Sports hub** — Searchable per-sport cards
5. **Pocket feed** — Mobile-first single column with swipeable live cards

---

## API Overview

Base URL: `http://localhost:5000` (Swagger UI available at `/swagger` in `Development`). Errors return `{ code, message, fieldErrors, correlationId }` and every response includes `X-Correlation-Id`.

- **Health:** `GET /health` (liveness) · `GET /health/ready` (readiness, checks PostgreSQL)
- **Public (rate-limited 120 req/min/IP):** `/api/public/home`, `/api/public/sports`, `/api/public/tournaments`, `/api/public/tournaments/{id}/fixtures`, `/api/public/tournaments/{id}/standings`, `/api/public/fixtures`, `/api/public/teams`, `/api/public/leaderboards/overall`
- **Identity:** `GET /api/me`
- **Captain:** `/api/captain/teams`, `POST /api/captain/tournaments/{id}/teams` (requires `Idempotency-Key`), `POST /api/captain/teams/{id}/withdraw`, `/api/captain/fixtures`, `/api/captain/notifications`
- **Operator Desk (`Scorer`):** `/api/ops/sports`, `/api/ops/tournaments`, `/api/ops/tournaments/{id}/status`, `/api/ops/teams`, `/api/ops/teams/{id}/review`, `/api/ops/tournaments/{id}/fixtures/generate`, `/api/ops/fixtures/{id}/schedule|start|live|result`, `/api/ops/teams/{id}/withdraw`, `/api/ops/tournaments/{id}/regeneration/preview|confirm`
- **Admin Console (`Admin`, read-only):** `/api/admin/dashboard`, `/api/admin/users`, `/api/admin/users/{id}?reveal=true`, `/api/admin/participants`, `/api/admin/teams`, `/api/admin/departments`, `/api/admin/audit`, `POST /api/admin/exports/users|participants`

See [docs/API.md](docs/API.md) for full request/response details.

---

## Database Schema & Migrations

Apply the SQL migrations in `supabase/migrations/` in exact order:
1. `0001_schema.sql` — Core tables (`profiles`, `sports`, `tournaments`, `teams`, `team_players`, `fixtures`, `notifications`, `email_outbox`, `audit_events`)
2. `0002_audit_protection.sql` — Triggers blocking `UPDATE`/`DELETE`/`TRUNCATE` on `audit_events` and resolved fixtures
3. `0003_public_views.sql` — Safe public SQL views without private user/enrollment columns
4. `0004_rls.sql` — Row-Level Security policies across all tables
5. `0005_api_role.sql` — Least-privilege `sportsweek_api` role (**replace `CHANGE_ME_BEFORE_APPLYING` with a strong password before running**)
6. `0006_ops_and_feed.sql` — Bracket progression links, `public_fixture_feed`, and operator grants
7. `0007_catalog_admin.sql` — Sports catalog and draft tournament deletion grants
8. `0008_logic_fixes.sql` — Active-only uniqueness for team names/enrollments and one active team per captain per tournament

Optional scripts:
- `supabase/seed.sql` — Demo data for local development (skip in production)
- `supabase/runbooks/reset_demo_data.sql` — Removes `(DEMO)` tournaments while keeping users, sports, and audit history

---

## Security Highlights

- **Server-side authorization:** JWT signature/issuer/audience/expiry verified via Supabase JWKS (`ES256`/`RS256` or legacy `HS256`); unverified emails cannot elevate roles or register teams; Gmail dots and `+tag` aliases are canonicalized.
- **Least-privilege DB access:** The API connects as `sportsweek_api` (no DDL, no `auth` schema access, append-only `audit_events`).
- **PII & export safeguards:** Emails and enrollment numbers are masked by default; `reveal=true` and sensitive CSV exports require explicit audit logging (failing closed if audit write fails), CSV cells are sanitized against formula injection, and exports are rate-limited (`5 per 10 min`).
- **Concurrency & integrity:** Optimistic `version` checks prevent stale overwrites on team reviews, scheduling, and match scoring; scheduling checks venue double-booking, team overlap, and 30-minute recovery buffers.

See [docs/SECURITY.md](docs/SECURITY.md) for the full threat register and pre-production checklist.

---

## Running Locally

### Option A: Preview UI Without Supabase (Dev Mock Mode)

Terminal 1 (in-memory mock API on `:5000`):
```bash
cd frontend
npm install
npm run mock-api
```

Terminal 2 (Vite UI with role picker for `Captain` / `Scorer` / `Admin` on `:5173`):
```bash
cd frontend
# macOS / Linux:
npm run dev:mock
```
On Windows PowerShell:
```powershell
cd frontend
$env:VITE_AUTH_MODE="mock"
$env:VITE_API_BASE_URL="http://localhost:5000"
npm run dev
```

### Option B: Real Supabase + ASP.NET Core 8 Stack

1. **Supabase Setup:** Create a Supabase project, enable **Google** under *Authentication → Providers*, and add `http://localhost:5173/auth/callback` under *Authentication → URL Configuration → Redirect URLs*.
2. **Database Migrations:** Run `supabase/migrations/0001` through `0008` in order in the Supabase SQL Editor (update the `CHANGE_ME_BEFORE_APPLYING` password in `0005_api_role.sql` first).
3. **Backend Config:** Copy settings from `.env.example` into `backend/Api/appsettings.Development.json` (gitignored) or environment variables:
   - `Supabase__Url`
   - `ConnectionStrings__Supabase` (use the Supabase **Session pooler** connection string with user `sportsweek_api.<project-ref>`)
   - `Auth__Admins__0` / `Auth__Scorers__0` *(note: `Admins` takes precedence over `Scorers`, so use separate Gmail addresses if you want to test both roles)*
   ```bash
   cd backend
   dotnet restore
   dotnet test Tests
   dotnet run --project Api
   ```
   Verify `GET http://localhost:5000/health/ready`.
4. **Frontend Config:**
   ```bash
   cd frontend
   cp .env.example .env.local
   # Set VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY, VITE_API_BASE_URL=http://localhost:5000, VITE_AUTH_MODE=supabase
   npm install
   npm run dev
   ```
   Open `http://localhost:5173`.

---

## Testing & Verification

```bash
# Backend unit & simulation tests (108 tests)
cd backend && dotnet test Tests

# Frontend typecheck, unit tests, and production build
cd frontend && npm run typecheck && npm test && npm run build

# DTO contract check (C# Contracts <-> TypeScript types)
python3 tools/check_contract.py
```

---

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [API Reference (v1)](docs/API.md)
- [Security Model & Threat Register](docs/SECURITY.md)
- [Integrations Guide (Supabase, Google OAuth, Email)](docs/INTEGRATIONS.md)
- [Deployment Guide](docs/DEPLOYMENT.md)
- [Logic Audit](docs/LOGIC_AUDIT.md)
- [Roadmap & Verification Status](docs/ROADMAP.md)
