# Software Requirements Specification — SportWeek Bahria

Version 1.0 · December 2026 · Based on the code and documents in this repository

## 1. Introduction

### 1.1 Purpose
This document states what SportWeek Bahria must do and the qualities it must have. It is written for developers, testers, organisers and evaluators.

### 1.2 Scope
SportWeek Bahria manages Bahria University Sports Week: team registration, team review, single-elimination brackets, scheduling, live scoring, public results and a read-only admin console.

Not in the current scope: online deployment, realtime push, manual seeding, sport-specific scoring (sets, innings) and multi-tenant use.

### 1.3 Definitions
| Term | Meaning |
|---|---|
| Fixture | One match in a tournament bracket |
| Bye | A team advances without playing |
| Walkover | A team wins because the opponent cannot play |
| RLS | PostgreSQL Row Level Security |
| PII | Personally identifiable information |

## 2. Overall description

### 2.1 System context
A React + TypeScript web client talks to an ASP.NET Core 8 API, which stores data in Supabase PostgreSQL. Sign-in is Google OAuth through Supabase Auth.

### 2.2 User classes
| User | Access |
|---|---|
| Visitor | Public pages, no login |
| Captain | Own teams, fixtures and notifications |
| Scorer | All tournament operations |
| Admin | Read-only records, audit log and exports |
| Stakeholder | Aggregate counts only |

### 2.3 Assumptions and dependencies
- Users who sign in have a Google account.
- Elevated roles come from server-side email allowlists.
- Supabase (database and authentication) is available.

## 3. Functional requirements

### 3.1 Public
| ID | Requirement |
|---|---|
| FR-01 | The system shall show sports, tournaments, fixtures, brackets, standings and the overall leaderboard without login. |
| FR-02 | The system shall show only approved teams to the public. |
| FR-03 | The home page shall refresh live data every 5 seconds. |

### 3.2 Authentication and roles
| ID | Requirement |
|---|---|
| FR-04 | The system shall sign users in with Google. |
| FR-05 | The server shall assign roles; a client shall not be able to claim or upgrade a role. |
| FR-06 | An unverified email shall never receive an elevated role or register a team. |
| FR-07 | A user holding more than one granted role shall be able to switch the active role. |

### 3.3 Captain
| ID | Requirement |
|---|---|
| FR-08 | A captain shall register a team with its name, department and players while registration is open. |
| FR-09 | A captain shall have at most one active team per tournament, and a player shall not be in two active teams of the same tournament. |
| FR-10 | A repeated registration request with the same idempotency key shall not create a second team. |
| FR-11 | A captain shall view and withdraw only their own teams. |
| FR-12 | A captain shall see their own fixtures and notifications. |

### 3.4 Scorer
| ID | Requirement |
|---|---|
| FR-13 | A scorer shall create, edit, deactivate and delete sports; a sport used by a tournament shall not be deleted. |
| FR-14 | A scorer shall create tournaments and move them through Draft, Registration Open, Registration Closed, In Progress and Completed, or cancel them. |
| FR-15 | A scorer shall approve or reject pending teams; rejection needs a reason of 5–300 characters. |
| FR-16 | The system shall generate a single-elimination bracket for 2–64 approved teams, seeded by registration time, with byes for top seeds and an optional third-place match. |
| FR-17 | The system shall refuse a schedule with a venue clash, a team overlap or less than 30 minutes of recovery. |
| FR-18 | A scorer shall start matches, update the live period and clock, and record results, walkovers, double forfeits and abandoned matches. |
| FR-19 | The server shall decide the winner, reject tied scores and advance the winner. A resolved result shall not be overwritten. |
| FR-20 | A scorer shall withdraw a team and preview and confirm a regenerated bracket without replaying completed matches. |

### 3.5 Admin and stakeholder
| ID | Requirement |
|---|---|
| FR-21 | An admin shall view the dashboard, users, participants, teams, departments and audit log. |
| FR-22 | An admin shall not be able to change users, teams, tournaments or fixtures. |
| FR-23 | An admin shall export users and participants to CSV; a sensitive export needs a reason of at least 10 characters and every export is audited. |
| FR-24 | A stakeholder shall see aggregate counts only. |

## 4. External interfaces
- **User interface:** responsive web pages for desktop and mobile.
- **API:** JSON over HTTP with bearer tokens; see [docs/API.md](docs/API.md).
- **Database:** PostgreSQL on Supabase.
- **Email:** outbox worker using SMTP or Resend.

## 5. Non-functional requirements
| ID | Requirement |
|---|---|
| NFR-01 | Tokens shall be checked for issuer, audience, signature and expiry. |
| NFR-02 | Emails and enrollment numbers shall be masked by default for admins. |
| NFR-03 | SQL shall be parameterised, and RLS shall be enabled on every table. |
| NFR-04 | The audit log shall be append-only. |
| NFR-05 | Rate limits: public 120/min per IP, authenticated 240/min, export 5 per 10 minutes. |
| NFR-06 | Concurrent edits shall be detected with version numbers. |
| NFR-07 | Errors shall use one format with a correlation ID and no internal details. |
| NFR-08 | Domain and application logic shall stay independent of HTTP and database packages. |
| NFR-09 | CSV exports shall be protected against formula injection. |

## 6. Verification
Backend unit tests (`backend/Tests`), frontend tests, database security tests (`supabase/tests`), Playwright flows (`e2e`) and the contract check (`tools/check_contract.py`). Rule-to-test mapping is in [docs/LOGIC_AUDIT.md](docs/LOGIC_AUDIT.md).
