# Architecture — SportWeek Bahria

This document explains how SportWeek Bahria is built, why it is built that way, and where to look in the code. It is written for new contributors, reviewers and maintainers. Setup steps are in `SETUP.md`; the endpoint list is in `API.md`.

## 1. What the system does

SportWeek Bahria runs a university sports week from registration to final result. Spectators follow fixtures, brackets and standings without an account. Captains register teams. Scorers run tournaments: they review teams, draw brackets, schedule matches and record scores. Admins read records, view the audit trail and export data. A Stakeholder role sees aggregate counts only.

Three goals shape the design:

1. **The server decides everything that matters.** The browser shows information and collects input. It never decides a role, a winner or whether an action is allowed.
2. **History is protected.** A recorded result and an audit entry should not silently change or disappear.
3. **Rules are testable without infrastructure.** The tournament engine runs as plain C# code, with no database or web server.

## 2. System context

```
                     Google OAuth
                          │
 Browser ── sign in ──► Supabase Auth ──► access token (JWT)
   │
   │  HTTPS + JSON + Bearer token
   ▼
 ASP.NET Core 8 API ──── SQL (Dapper / Npgsql) ────► Supabase PostgreSQL
   │
   └── optional email ──► SMTP server or Resend
```

There are four runtime parts:

| Part | Technology | Responsibility |
|---|---|---|
| Web client | React 18, TypeScript, Vite | Pages, forms, polling, route guards |
| API | ASP.NET Core 8 minimal APIs | Authentication, authorisation, business rules |
| Database | PostgreSQL on Supabase | Storage, constraints, row level security |
| Identity | Supabase Auth with Google | Proving who the user is |

The client uses the Supabase library for one purpose: signing in and keeping the session. All application data goes through the API. This keeps one place where rules are enforced.

## 3. Repository layout

| Path | Contents |
|---|---|
| `frontend/` | React application and a development mock API |
| `backend/Api/` | HTTP host, endpoints, middleware, authentication, email worker |
| `backend/Application/` | Use cases, store interfaces, role mapping, masking |
| `backend/Domain/` | Bracket engine, advancement, regeneration, clash detection, enums |
| `backend/Infrastructure/` | SQL statements, Dapper stores, email senders |
| `backend/Contracts/` | Data transfer objects shared at the API boundary |
| `backend/Tests/` | Unit tests |
| `supabase/` | Migrations, one-paste setup script, security tests, runbooks |
| `e2e/` | Playwright browser flows |
| `tools/` | Contract drift check and setup script builder |
| `scripts/` | PowerShell helpers for local running |

## 4. Backend design

### 4.1 Layers

The backend is split so that dependencies point inwards.

```
Api ──► Application ──► Domain
 │            ▲
 └──► Infrastructure (implements Application interfaces)
```

**Domain** holds the tournament rules. It knows nothing about HTTP, SQL, Supabase or email. Its inputs and outputs are ordinary objects.

**Application** holds use cases such as registering a team or recording a result. It checks the caller's role and ownership, validates input, calls the domain engine and talks to storage through interfaces such as `IOpsStore`, `ICaptainStore` and `IAdminReadStore`.

**Infrastructure** implements those interfaces with Dapper and Npgsql. SQL is written by hand and parameterised.

**Api** is the composition root. `Program.cs` reads configuration, registers services, builds the middleware pipeline and maps endpoints.

The benefit is that most business rules can be tested with in-memory stand-ins. The cost is some extra interfaces and mapping code.

### 4.2 Startup

The API fails immediately if `Supabase:Url` or `ConnectionStrings:Supabase` is missing. A clear startup error is better than a server that accepts requests and fails later. If an email provider is configured, `Email:From` is also required.

Most services are registered as singletons. They hold no per-request state, and the shared `NpgsqlDataSource` manages the connection pool.

Kestrel is configured not to send a server header and to reject request bodies larger than 64 KB. If a `PORT` environment variable exists, the API binds to it, which suits common hosting platforms. Outside Development, logs are written as JSON and HTTPS redirection and HSTS are enabled. Swagger is available only in Development.

### 4.3 Request pipeline

Each request passes through these steps in order:

1. **Forwarded headers** — recovers the client address when a trusted proxy is in front.
2. **Correlation ID** — accepts a safe `X-Correlation-Id` or creates one, then returns it in the response.
3. **Exception shield** — turns unhandled errors into the standard error format.
4. **Security headers** — adds `nosniff`, frame denial, a strict content security policy and `no-store` for non-public data.
5. **CORS** — allows only configured origins, the `GET`, `POST` and `OPTIONS` methods and a fixed header list.
6. **Authentication** — validates the token.
7. **Rate limiting** — applies the policy of the endpoint group.
8. **Authorisation** — checks the role policy.

The order matters. The correlation ID is set before the exception shield so that even a failed request can be traced.

### 4.4 Endpoint groups

| Prefix | Access | Rate policy |
|---|---|---|
| `/api/public` | Anyone | 120 per minute per IP |
| `/api/me` | Signed in | 240 per minute |
| `/api/captain` | Captain | 240 per minute |
| `/api/ops` | Scorer | 240 per minute |
| `/api/admin` | Admin | 240 per minute; exports 5 per 10 minutes |
| `/api/insights` | Stakeholder or Admin | 240 per minute |
| `/health`, `/health/ready` | Anyone | Not limited by these policies |

Public responses may be cached for 5 seconds, which matches the client's refresh interval.

### 4.5 Errors

Application services return a `ServiceResult` with a kind such as Ok, NotFound, Forbidden, Invalid or Conflict. A single mapper converts it to a status code. Every error body has the same shape:

```json
{ "code": "...", "message": "...", "fieldErrors": null, "correlationId": "..." }
```

Domain rule violations raise a `DomainException` and become status 422. Database errors and timeouts become 503. Anything unexpected becomes 500 with a generic message. Stack traces and SQL stay in server logs.

## 5. Identity and authorisation

### 5.1 Sign-in sequence

1. The client starts Google sign-in through Supabase using the PKCE flow.
2. Google returns the user to Supabase, which returns them to `/auth/callback` with a session.
3. The client calls `GET /api/me` with the access token.
4. The API validates the token.
5. The API creates or updates the profile and assigns a role.
6. The client opens the workspace for that role.

### 5.2 Token validation

The API checks issuer, audience, signature and expiry, with 30 seconds of clock tolerance. Signing keys come from the project's published key set. They are cached for 10 minutes and fetched again sooner if an unknown key ID appears, which handles key rotation. Older Supabase projects can use a shared secret instead.

### 5.3 Role assignment

A valid token proves identity, not permission. Roles come from three server-side lists: `Auth:Admins`, `Auth:Scorers` and `Auth:Stakeholders`. Anyone else who passes the checks is a Captain.

Email addresses are normalised before comparison. For Gmail, dots and `+tag` suffixes are ignored, so aliases cannot create duplicate accounts or avoid a list. An allowed-domain policy restricts which addresses may sign in. An unverified address is never given an elevated role.

The result is cached for 60 seconds per user. This avoids a database write on every request. The trade-off is that a change to a user's profile can take up to a minute to apply. Changing the allowlists themselves requires an API restart.

### 5.4 Multiple roles

One address may appear in more than one list. The client can send `X-Active-Role` to choose which role to act as. The server accepts only a role it already grants to that address; any other value is ignored. Each request acts as exactly one role. The API logs a warning at startup for addresses in several lists, because this suits solo testing but not real use.

### 5.5 Layers of checking

Permission is checked in several places: the client route guard (for user experience), the API endpoint policy, the application service (role and ownership) and the database (constraints and grants). Only the client guard is optional from a security point of view. A user who bypasses it still reaches a server that refuses the action.

## 6. Data model

### 6.1 Tables

| Table | Holds |
|---|---|
| `profiles` | Users, normalised email, role, verification state |
| `sports` | Sport catalogue and roster limits |
| `tournaments` | A competition within one sport, its status and settings |
| `teams` | Registered teams, owner, status, idempotency key |
| `team_players` | Rosters |
| `fixtures` | Bracket matches, links to the next match, scores, schedule |
| `audit_events` | Record of sensitive and operational actions |
| `notifications` | In-app messages for users |
| `email_outbox` | Emails waiting to be sent, sent or failed |

```
sports ─1:N─ tournaments ─1:N─ teams ─1:N─ team_players
                  │              │
                  └──1:N── fixtures (home, away, winner → teams)
profiles ─1:N─ teams (owner)      profiles ─1:N─ notifications
```

Keys are UUIDs and times are stored with time zone in UTC. Tournaments default to the `Asia/Karachi` time zone for display. Foreign keys on historical data use `restrict`, so a sport or tournament that is in use cannot be deleted.

A nullable `tenant_id` column exists on several tables. It prepares for multiple organisations, but the system is **not** multi-tenant: there is no isolation or testing for that.

### 6.2 Database-enforced rules

Some rules must hold even when two requests arrive at the same moment, so the database enforces them:

- A captain has at most one active team in a tournament.
- An active team name is unique within a tournament.
- A player with the same enrolment number cannot be active in two teams of one tournament.
- The same owner and idempotency key cannot create two teams.
- Home and away teams must differ, and a winner must be one of them.
- Scores cannot be negative.

"Active" means a team that is Pending or Approved. When a team is rejected or withdrawn, a trigger marks its players inactive, which frees them and the team name for a new registration.

### 6.3 Public views

Public data is served from views such as `public_tournament_summary`, `public_fixture_feed` and `public_team_directory`. They contain no email addresses, enrolment numbers or rosters. A query cannot leak a column the view does not have.

The department leaderboard gives 3 points for each completed or walkover win.

### 6.4 Row level security and database roles

Row level security is enabled on all nine tables. Anonymous clients can read only the public views. A signed-in Supabase client can read only its own profile and notifications and cannot write.

The API connects as `sportsweek_api`, a role created for it. It is not a superuser and cannot change the schema. It can insert and read audit events but cannot update or delete them. It has delete rights only where needed: fixtures (for regeneration), sports and tournaments (for unused entries). A trigger blocks deletion of resolved fixtures.

### 6.5 Audit trail

`audit_events` is append-only. Triggers block update, delete and truncate. The actor column has no foreign key, so history survives even if a profile is removed. This protects against mistakes and a compromised API credential. It does not protect against a database owner who removes the triggers.

### 6.6 Migrations

Schema changes are numbered files in `supabase/migrations/`, from `0001` to `0008`. `tools/build_setup_sql.py` joins them into `supabase/setup/setup_all.sql`. For an existing database, add a new migration instead of editing an applied one.

## 7. Tournament engine

### 7.1 Lifecycle

```
Draft → RegistrationOpen → RegistrationClosed → InProgress → Completed
                    (Cancelled is possible from any non-final state)
```

Registration may be reopened only while no fixtures exist.

Team status is separate: Pending, Approved, Rejected or Withdrawn. Only approved teams enter a draw.

### 7.2 Bracket generation

`BracketGenerator` builds a single-elimination bracket for 2 to 64 teams. It finds the next power of two, places seeds in the standard order (1 against the last seed, top seeds kept apart) and gives empty positions as byes to the top seeds. Seeding follows registration time: the earliest approved team is seed 1.

For example, 6 teams need a bracket of 8. Seeds 1 and 2 receive byes and advance directly to round two. An optional third-place match is added when the bracket has at least four positions.

Each fixture stores where its winner goes (`next_round`, `next_slot`, `next_is_home`) and, for semi-finals, where its loser goes. The bracket therefore advances without recalculating its shape.

### 7.3 Fixture states

| State | Meaning |
|---|---|
| Pending | Waiting for one or both teams |
| Ready | Both teams known, not scheduled |
| Scheduled | Time and venue set |
| Live | In progress |
| Completed | Result recorded from scores |
| Walkover | One team wins without playing |
| DoubleForfeit | Neither team advances |
| Abandoned | Match ended without a winner |
| Bye | One team advances alone |

The last five states are resolved. A resolved fixture cannot be overwritten by normal score entry.

### 7.4 Results and advancement

`ScoreValidator` derives the winner from the scores. A tie is rejected because a knockout match needs a winner. For a walkover, the scorer names the winner, who must be one of the two teams.

`BracketAdvancer` then places the winner in the next fixture and the loser in the third-place match where applicable. Its settle step resolves chains of byes and marks fixtures Ready or Pending. It never downgrades a scheduled or live fixture, and it has a loop limit as a safety guard.

### 7.5 Scheduling

Before a schedule is saved, `ScheduleClashDetector` checks that the end is after the start, that the venue is free, that neither team is already playing and that teams have at least 30 minutes to recover. A clash returns status 409.

### 7.6 Withdrawal and regeneration

When a team withdraws, opponents in unplayed matches can advance by walkover. Some cases need a manual walkover, and the system reports them instead of inventing a result.

Regeneration builds a continuation bracket in two steps, preview and confirm. It keeps history, excludes withdrawn, rejected, unapproved and eliminated teams, includes eligible teams that have not played, and avoids repeating a completed matchup. It is blocked while a match is live.

## 8. Consistency and concurrency

**Optimistic versions.** Teams and fixtures carry a `version`. A client sends the version it saw. If another change happened first, the request fails with a conflict and the user reloads. This avoids silent lost updates without holding long locks.

**Idempotency.** Team registration requires an `Idempotency-Key` header. A repeated request with the same key returns the same team, so a retry on a poor connection does not create a duplicate.

**Transactions and constraints.** Related writes are saved together, and the database constraints act as the final guard in a race.

## 9. Frontend design

### 9.1 Structure

`frontend/src` has three folders. `lib/` holds the API client, authentication, data hooks, formatting and types. `components/` holds the shared interface kit, fixture and bracket views and layouts. `pages/` holds screens grouped by audience.

### 9.2 Routing

| Area | Base path | Role |
|---|---|---|
| Public | `/` | None |
| Captain | `/captain` | Captain |
| Operator desk | `/ops` | Scorer |
| Admin console | `/workspace` | Admin |
| Insights | `/insights` | Stakeholder or Admin |

An error boundary shows a recovery screen if a page crashes. The home page has five selectable designs, previewed at `/preview/1` to `/preview/5` and chosen with `VITE_HOME_VARIANT`.

### 9.3 Server state

TanStack Query manages data from the API. Live public data refreshes every 5 seconds, captain fixtures every 15 seconds, notifications every 30 seconds and the admin dashboard every 60 seconds. After a change, related queries are invalidated and loaded again.

Polling was chosen over push connections because it is simple and works on basic hosting. The cost is up to a few seconds of delay and repeated requests.

### 9.4 API client

One client adds the token and active role, converts error bodies into an `ApiError`, reads `Retry-After` and handles CSV downloads. A 401 response signs the user out and shows that the session expired.

### 9.5 Mock mode

With `npm run mock-api` and `npm run dev:mock`, the interface runs against an in-memory Node server with a role picker. It is for interface work only. It is not the source of truth for rules. Both the build configuration and the running application refuse mock mode in production.

### 9.6 Contract check

`tools/check_contract.py` compares TypeScript types with the C# data transfer objects. CI fails if they drift.

## 10. Notifications and email

In-app notifications are stored in the database. Email is optional and off by default. Emails are written to an outbox table; if `Email:Provider` is `Smtp` or `Resend`, a background worker processes up to 20 due messages every 30 seconds.

A failed message is retried after 1 minute, 5 minutes, 30 minutes, 2 hours and 6 hours, then marked failed. A unique key prevents the same event from being queued twice. Line breaks are removed from subjects to prevent header injection. A worker error is logged and does not stop the API.

## 11. Privacy and export safety

Admin screens mask email addresses and enrolment numbers by default. Revealing a user's email is audited. A sensitive export needs a written reason of at least 10 characters. CSV values that could run as spreadsheet formulas are prefixed so they are treated as text. The admin role has no endpoint that edits users, teams, tournaments or fixtures.

## 12. Observability and health

`/health` shows that the process is running and does not touch the database. `/health/ready` connects to the database with a 4-second limit and checks that all nine tables exist. It reports "unreachable" or "not migrated" without exposing connection details. The correlation ID shown to users matches the server logs.

## 13. Quality and delivery

The GitHub Actions workflow builds and tests the backend, checks packages for known problems, type-checks, tests and builds the frontend, runs the contract check, applies migrations and security tests to PostgreSQL 16 and scans for secrets. Browser flows in `e2e/` run against the mock API and are not part of this workflow.

## 14. Known limits and next steps

- Production hosting is planned but not part of the current setup.
- Updates use polling, not realtime push.
- Seeding is automatic; there is no manual seeding screen.
- Each match has one score per side; sets and innings are not modelled.
- Sports that allow draws need a tiebreak rule.
- The role cache and rate limiter are held in memory, so several API instances would not share them.
- Backup, restore, load and penetration testing still need to be done before production.

## 15. Where to change things

| To change | Start here |
|---|---|
| Bracket or scoring rules | `backend/Domain/Engine/` and its tests |
| A business rule or permission | `backend/Application/Services/` |
| A query | `backend/Infrastructure/Data/Sql.cs` |
| An endpoint | `backend/Api/Endpoints/Endpoints.cs` |
| Authentication, CORS, limits | `backend/Api/Setup/SecuritySetup.cs` |
| The schema | A new file in `supabase/migrations/` |
| A screen | `frontend/src/pages/` and `App.tsx` |

When a response shape changes, update the C# object and the TypeScript type together, then run the contract check.
