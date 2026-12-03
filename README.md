<div align="center">

# Bahria Arena

**Tournament operations for Bahria University Sports Week — live scoreboard, captain portal, operator desk, and a read-only admin console.**

[![CI](https://github.com/HAIDU911/bahria-arena/actions/workflows/ci.yml/badge.svg)](https://github.com/HAIDU911/bahria-arena/actions/workflows/ci.yml)
[![Backend tests](https://img.shields.io/badge/backend%20tests-108%20xUnit-512BD4)](apps/backend/Tests)
[![Frontend tests](https://img.shields.io/badge/frontend%20tests-47%20Vitest-6E9F18)](apps/frontend/src)
[![Stack](https://img.shields.io/badge/stack-React%2018%20%C2%B7%20ASP.NET%20Core%208%20%C2%B7%20Postgres-2F2F2F)](#tech-stack)
[![Auth](https://img.shields.io/badge/auth-Google%20OIDC%20via%20Supabase-3ECF8E)](docs/INTEGRATIONS.md)

[Quick start](#quick-start) · [Screenshots](#screenshots) · [Architecture](#architecture) · [API](#api-surface) · [Docs](docs) · [Roadmap](docs/ROADMAP.md)

</div>

![Bahria Arena home page](docs/screenshots/home.png)

---

## What it is

Bahria Arena runs a whole campus sports week from one place:

- **Public scoreboard** — live scores, fixtures, brackets and standings, no account needed.
- **Captain portal** — register a team and roster, withdraw, follow your fixtures and notifications.
- **Operator desk** (`Scorer`) — approve teams, generate deterministic brackets, schedule around venue and team clashes, run the clock and record results.
- **Admin console** (`Admin`) — strictly read-only: dashboards, directories, departments, append-only audit log and audited CSV exports. PII is masked by default.
- **Rules that hold** — immutable resolved results, one active team per captain per tournament, optimistic concurrency, and every mutation written to a hash-chained audit log.

## Screenshots

| Order of play | Bracket |
| --- | --- |
| ![Fixtures](docs/screenshots/fixtures.png) | ![Bracket](docs/screenshots/bracket.png) |

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18 · TypeScript · Vite 5 · React Router 7 · TanStack Query 5 |
| Backend | ASP.NET Core 8 minimal APIs · .NET 8 · clean architecture (`Domain` / `Application` / `Contracts` / `Infrastructure` / `Api`) |
| Data | Supabase PostgreSQL 16 · Dapper + Npgsql · parameterized SQL only · optimistic `version` checks |
| Identity | Supabase Auth (Google OIDC, PKCE) · server-side role allowlists · JWT via JWKS |
| Quality | xUnit (108) · Vitest + Testing Library (47) · Playwright (35 flows) · DTO contract check · PostgreSQL 16 security harness · gitleaks |

## Roles

Roles are **never** chosen by the browser and **never** trusted from token claims. On every request
`RoleProvisioner` resolves the verified, canonicalized email against server-side allowlists
(`Admin` → `Scorer` → `Stakeholder` → `Captain`) and caches the answer for 60 seconds.

| Role | Workspace | Can do |
| --- | --- | --- |
| Public | `/` `/sports` `/tournaments` `/fixtures` `/leaderboards` `/teams` | Watch live scores, fixtures, brackets, standings |
| Captain | `/captain/*` | Register/withdraw own teams (`Idempotency-Key`, roster validation) |
| Scorer | `/ops/*` | Full tournament operations: catalog, lifecycle, review, brackets, scheduling, live scoring |
| Admin | `/workspace/*` | Read-only dashboards, directories, audit log, audited exports — **no write endpoints exist** |
| Stakeholder | `/` | Reserved role; lands on the public scoreboard |

## Architecture

```mermaid
flowchart TD
    B["Browser · React 18 / Vite<br/>Supabase Auth (Google, PKCE)"] -->|"HTTPS JSON + Bearer token"| M
    subgraph API["ASP.NET Core 8 API"]
        M["CorrelationId → ExceptionShield → SecurityHeaders → CORS → JWT → RateLimiter → Role authZ"]
        A["Application · use cases, validation, masking, CSV safety, role provisioning"]
        D["Domain · brackets, seeding, byes, advancement, clash detection (zero dependencies)"]
        I["Infrastructure · Dapper + Npgsql, append-only audit, email outbox"]
        M --> A --> D --> I
    end
    I --> DB[("Supabase PostgreSQL<br/>RLS · public views without PII<br/>audit immutability triggers")]
```

### Repository layout

```text
apps/
  frontend/   React + TypeScript SPA (4 role shells, 5 home designs, dev mock API)
  backend/    SportsWeek.sln — Domain · Application · Contracts · Infrastructure · Api · Tests
supabase/     migrations 0001–0008, seed, security tests, SQL harness, runbooks
e2e/          Playwright browser flows
tools/        check_contract.py — C# DTOs vs TypeScript types
docs/         architecture, API, security, integrations, logic audit, roadmap
```

## Quick start

### 1. See the UI in 30 seconds (no Supabase, no .NET)

```bash
cd apps/frontend
npm install

npm run mock-api     # terminal 1 — in-memory API on :5000
npm run dev:mock     # terminal 2 — UI on :5173 with a role picker (Captain / Scorer / Admin)
```

Open <http://localhost:5173>. Mock mode shows a banner and never ships in a production build.

### 2. Run the real stack

```bash
cp .env.example .env                               # placeholders only; never commit .env
# apply supabase/migrations/0001 … 0008 in order (change the 0005 password first)

cd apps/backend && dotnet restore && dotnet run --project Api    # http://localhost:5000
cd apps/frontend && npm install && npm run dev                   # http://localhost:5173
```

Set `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_API_BASE_URL` and `VITE_AUTH_MODE=supabase`
in `apps/frontend/.env.local`; backend settings live in `apps/backend/Api/appsettings.Development.json`
(gitignored) or environment variables. Full walkthrough: [docs/INTEGRATIONS.md](docs/INTEGRATIONS.md).

## API surface

| Area | Endpoints |
| --- | --- |
| Public (rate-limited) | `/api/public/home`, `/sports`, `/tournaments`, `/tournaments/{id}/fixtures`, `/standings`, `/fixtures`, `/teams`, `/leaderboards/overall` |
| Identity | `GET /api/me` |
| Captain | `/api/captain/teams`, `/fixtures`, `/notifications`, `POST /api/captain/tournaments/{id}/teams`, `POST …/teams/{id}/withdraw` |
| Operator (`Scorer`) | `/api/ops/sports`, `/tournaments`, `/tournaments/{id}/status`, `/teams`, `/teams/{id}/review`, `/fixtures/generate`, `/fixtures/{id}/schedule|start|live|result`, `/regeneration/preview|confirm` |
| Admin (`Admin`, read-only) | `/api/admin/dashboard`, `/users`, `/users/{id}?reveal=true`, `/participants`, `/teams`, `/departments`, `/audit`, `POST /exports/users|participants` |
| Ops | `GET /health`, `GET /health/ready` |

Errors are `{ code, message, fieldErrors, correlationId }` and every response carries `X-Correlation-Id`.

## Testing

```bash
cd apps/backend  && dotnet test Tests                       # 108 xUnit tests + ~2,500 simulated tournaments
cd apps/frontend && npm run typecheck && npm test && npm run build
python3 tools/check_contract.py                             # C# DTOs ↔ TypeScript types
```

CI (`.github/workflows/ci.yml`) runs all of the above plus a PostgreSQL 16 migration/security harness
and a `gitleaks` secret scan on every push and pull request.

## Security highlights

- **Server-side authorization** — JWT verified through Supabase JWKS; roles come from database + allowlists, never from the client.
- **Least privilege** — the API connects as `sportsweek_api` (no DDL, no `auth` schema, append-only `audit_events`).
- **PII discipline** — emails and enrollment numbers masked by default; `reveal=true` and sensitive exports are audited and fail closed.
- **Integrity** — immutable resolved fixtures, forward-only migrations, optimistic `version` checks, CSV formula-injection guards.

Full threat register: [docs/SECURITY.md](docs/SECURITY.md).

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | Layers, data flow, design decisions |
| [API reference](docs/API.md) | Request/response shapes |
| [Security](docs/SECURITY.md) | Threat register and pre-production checklist |
| [Integrations](docs/INTEGRATIONS.md) | Supabase, Google OAuth, email provider setup |
| [Logic audit](docs/LOGIC_AUDIT.md) | Every business rule ↔ its test |
| [Roadmap](docs/ROADMAP.md) | Status and known gaps |

<div align="center"><sub>Built for Bahria University Sports Week · deployment and hosting are planned separately.</sub></div>
