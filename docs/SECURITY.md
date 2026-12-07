# Security — SportWeek Bahria

This document describes what the system protects, how it protects it, what has not been verified and what operators must do. It reflects the code in this repository. It is not a penetration test or a certification.

## 1. Reporting a problem

If you find a vulnerability, do **not** open a public issue with details. Contact the repository owner privately; if GitHub private vulnerability reporting is enabled for this repository, use it. Include what you did, what happened, the affected version or commit and why it matters. Do not access, change or keep other people's data while testing, and test only on systems you are allowed to test.

## 2. What we protect

| Asset | Why it matters |
|---|---|
| Student names, enrolment numbers and email addresses | Personal data |
| Roles | Control who can change tournaments |
| Results and brackets | The integrity of the competition |
| Audit log | Evidence of who did what |
| Database password, SMTP and provider keys, Google client secret | Full or partial control of services |
| Availability on event day | The system is most needed then |

## 3. Actors

| Actor | Trust |
|---|---|
| Anonymous visitor | Untrusted |
| Signed-in captain | Identified, but untrusted beyond their own teams |
| Scorer | Trusted to run operations; actions are recorded |
| Admin | Trusted to read; sensitive reads and exports are recorded |
| Stakeholder | Aggregate figures only |
| Database owner and hosting administrator | Fully trusted; can bypass application controls |

Insiders matter as much as outsiders: a captain may try to see another team, and a privileged user may make a mistake or misuse access.

## 4. Trust boundaries

```
 Untrusted            Trusted server side
┌─────────┐        ┌───────────┐      ┌────────────┐
│ Browser │ ─────► │    API    │ ───► │ PostgreSQL │
└─────────┘        └───────────┘      └────────────┘
     │                   ▲
     └──► Supabase Auth ─┘  (signed token)
```

Everything from the browser is untrusted: headers, bodies, identifiers and any role it claims. The anon key in the frontend is public by design, so the database must stay safe even when someone uses it directly.

## 5. Authentication

Google sign-in through Supabase Auth is the intended only method; the Email provider should be disabled in the Supabase dashboard. This is a dashboard setting, so the code cannot guarantee it.

The client uses the PKCE flow. The API validates every token:

- issuer matches the configured Supabase project;
- audience matches;
- signature is valid;
- expiry is present and in the future, with 30 seconds of tolerance;
- the algorithm is ES256, RS256 or HS256.

Public signing keys are cached for 10 minutes and refreshed sooner for an unknown key ID. A legacy shared secret can be configured for older projects. Prefer asymmetric keys, because anyone holding a shared secret can create tokens.

## 6. Authorisation

### 6.1 Roles
The token proves identity only. Admin, Scorer and Stakeholder come from lists in server configuration. Other permitted users are Captains. An unverified email is never elevated and cannot register a team. Allowed email domains are configurable.

Gmail addresses are normalised by removing dots and `+tag` suffixes, so an alias cannot create a second identity or slip past a list.

### 6.2 Active role
A user listed for several roles may send `X-Active-Role`. The server accepts it only if it already grants that role to the address.

### 6.3 Defence in depth
Endpoint groups require a role policy, and services check role and ownership again. Captain queries take the user ID from the token, not from a parameter, which prevents reading another captain's teams by changing an ID. The frontend route guard exists for usability only.

### 6.4 Revocation
Role results are cached for 60 seconds. Changing the lists requires an API restart. Removing someone from a list does not by itself end their Google session; it changes what the server lets them do. For urgent removal, update the configuration, restart the API and review the audit log.

## 7. Input handling

| Concern | Control |
|---|---|
| SQL injection | Parameterised queries; search wildcards escaped |
| Oversized requests | Request body limit of 64 KB |
| Invalid values | Server-side validation and database check constraints |
| Header injection in logs | Correlation ID accepted only if it matches a safe pattern |
| Email header injection | Line breaks removed from subjects |
| Spreadsheet formula injection | Cells starting with `=`, `+`, `-`, `@`, tab or carriage return are prefixed |
| Cross-site scripting | React escapes output; deployed pages should also send a content security policy |
| Duplicate submissions | Idempotency key and unique constraints |
| Lost updates | Version numbers checked on change |

## 8. Database security

### 8.1 Row level security
It is enabled on all nine tables. The anonymous role can read only safe public views. A signed-in Supabase client can read only its own profile and notifications and cannot write.

The public views run with their owner's rights, so they bypass the closed base tables on purpose. **Anyone adding a column to a public view is publishing it.** Review view changes as carefully as API changes.

### 8.2 Least privilege
The API connects as `sportsweek_api`, which is not a superuser and cannot change the schema. It can read and insert audit events but not change or delete them. It has limited delete rights for fixtures, sports and tournaments. A trigger blocks deleting resolved fixtures.

The policies give this role broad access to rows, because the API decides who may see what. A stolen API password would therefore expose personal data. Protect it accordingly.

The `service_role` key is not used. Never add it to this project.

### 8.3 Audit log
Triggers block update, delete and truncate for audit events, and the actor column has no foreign key so entries survive other deletions. A database owner can still disable triggers. For stronger evidence, copy logs to storage that operators cannot edit.

Recorded actions include profile creation and role changes, team registration and withdrawal, approvals and rejections, tournament status changes, fixture generation, scheduling and results, sport creation, admin views, email reveals and exports. The list is not every possible action; check the services before relying on a particular event being present.

## 9. Personal data

### 9.1 Minimisation and visibility
Public pages show team names, departments, fixtures and results, not email addresses, enrolment numbers or rosters. Team names are user-written, so scorers should reject offensive names or ones containing personal details.

### 9.2 Masking
Admin lists show only part of an email address or enrolment number. Revealing an email is an explicit, audited action.

### 9.3 Exports
Exports are limited to 5,000 rows and 5 requests per 10 minutes. Including sensitive values requires a reason of at least 10 characters. Every export is audited. Once downloaded, a file is outside the system's control: store it securely, share only when needed and delete it when finished.

### 9.4 Retention
No automatic retention or deletion process exists. Before real use, decide how long data is kept, how a student can ask for correction or removal, and how that works with the append-only audit log. Check applicable university policy and law.

## 10. Transport, headers and errors

Outside Development the API enables HTTPS redirection and HSTS. It sends `nosniff`, frame denial, `no-referrer`, a restrictive permissions policy and a content security policy of `default-src 'none'`. Non-public responses are marked `no-store`. The server header is removed.

CORS allows configured origins only. CORS limits browsers, not other programs, so it is not authentication.

Errors return a code, a safe message and a correlation ID. Stack traces and SQL are logged on the server only. Swagger is available only in Development.

## 11. Rate limiting and availability

| Policy | Limit | Keyed by |
|---|---|---|
| Public | 120 per minute | IP address |
| Authenticated | 240 per minute | User |
| Export | 5 per 10 minutes | User |

Limits are kept in memory, so each API instance counts separately and a restart resets them. Users behind one campus address share the public limit. These limits do not stop a large distributed attack; hosting-level protection is needed for that.

Set `Proxy:TrustForwardedHeaders` to true **only** if the API can be reached solely through a trusted platform proxy. Otherwise clients could forge their address and avoid IP limits.

## 12. Frontend security

Only public values belong in `VITE_` variables. Supabase keeps the session in browser storage, so a script injection could read it; this is why avoiding unsafe HTML and sending a strict policy matter. The files `_headers` and `vercel.json` contain placeholders that must be replaced before deployment.

Mock authentication is for development. The build and the application refuse it in production, and the real API does not accept mock tokens.

## 13. Secrets management

| Secret | Keep it in | If exposed |
|---|---|---|
| API database password | Host settings or local ignored file | Change the role password, update the API |
| Database owner password | Password manager | Reset in Supabase |
| Google client secret | Google and Supabase dashboards | Create a new one and update Supabase |
| SMTP password or Resend key | Host settings | Revoke and create another |
| Legacy JWT secret | Host settings | Rotate it; users may need to sign in again |

Git ignores `.env` files, the development settings file, local SQL and client secret files. Ignoring does not protect a file that was already committed or force-added. Deleting a secret from the latest version does not remove it from history: **rotate first**, then clean up.

## 14. Dependencies and automated checks

CI lists vulnerable .NET packages, runs `npm audit` on production dependencies at high severity, applies migrations with security tests and scans for secrets.

Two limitations matter:

- The .NET package listing reports problems but may not fail the job by itself, so someone should read its output.
- The secret scan currently fails on pull requests because the workflow does not pass `GITHUB_TOKEN` to the scanner. Until fixed, do not treat a pull request as scanned.

## 15. Threat register

| ID | Threat | Main control | Remaining risk |
|---|---|---|---|
| T01 | Forged or expired token | Full token validation | Compromised identity provider |
| T02 | Stolen session | Short-lived tokens, HTTPS | Usable until expiry |
| T03 | Self-assigned role | Server lists only | Wrong address in configuration |
| T04 | Gmail alias abuse | Normalisation | One person with several accounts |
| T05 | Reading another captain's data | Identity taken from token | Mistake in a new query |
| T06 | Admin altering results | No admin write endpoints | Same person also listed as scorer |
| T07 | Dishonest or mistaken scorer | Audit, no silent overwrite | No second-person approval |
| T08 | SQL injection | Parameters | Future unsafe query |
| T09 | Script injection | Escaping, headers | Unsafe code or missing host policy |
| T10 | Formula in export | Cell prefixing | Other software behaviour |
| T11 | Leaked anon key | Row level security | A view exposing too much |
| T12 | Leaked API password | Limited role | Personal data readable |
| T13 | Request flooding | Rate limits | Distributed traffic |
| T14 | Audit tampering | Triggers and grants | Database owner |
| T15 | Error information leak | Standard errors | Detail in logs |
| T16 | Data loss | Restrictive keys | No backup process yet |

## 16. Before production

- [ ] Replace every placeholder password and header value
- [ ] Review role lists and use separate people for Admin and Scorer
- [ ] Disable the Supabase Email provider
- [ ] Publish Google consent settings
- [ ] Confirm proxy settings match the hosting
- [ ] Protect the `main` branch and require review
- [ ] Fix the pull request secret scan
- [ ] Remove personal or environment-specific values from tracked files
- [ ] Enable backups and complete a restore drill
- [ ] Test token tampering, data access between users and rate limits
- [ ] Set up monitoring and decide who responds
- [ ] Agree data retention rules

## 17. Incident response

1. **Notice and record.** Write down the time, what was seen and any correlation IDs.
2. **Contain.** Disable the affected account or key, or take the API offline if necessary.
3. **Preserve evidence.** Keep server logs and audit records before changing things.
4. **Rotate.** Replace every possibly exposed secret.
5. **Assess.** Work out what data or results were affected.
6. **Recover.** Restore from a checked backup where needed and verify results with score sheets.
7. **Tell people.** Inform organisers and affected users as university rules and law require.
8. **Learn.** Fix the cause, add a test and update this document.

Before an event, write down who can restart the API, reset database passwords, change Google settings and make decisions.

## 18. Review checklist for changes

For each pull request, ask:

- Does a new endpoint have the correct role policy and rate limit?
- Is ownership checked on the server?
- Are all query values parameters?
- Does any response or view add personal data?
- Should the action be audited?
- Are errors free of internal detail?
- Are new settings secret, and documented with placeholders?
- Is there a test showing that an unauthorised user is refused?

## 19. Verification status

Rules for roles, ownership, masking, CSV safety and tournament operations have unit tests under `backend/Tests`, and database protections have SQL tests under `supabase/tests`. See `LOGIC_AUDIT.md` for the mapping.

Not established by this repository: an independent security assessment, a load test, a restore drill, or the security of any particular hosted deployment. Treat those as open until someone records evidence.

## 20. Responsibilities by role

Software controls work only when people use them correctly.

### 20.1 Project owner
- Decide who may be an Admin or Scorer and review the lists before every event.
- Keep ownership of the Supabase, Google, hosting and GitHub accounts with more than one trusted person, so one lost account does not stop the event.
- Turn on two-step verification for all of those accounts.
- Remove access promptly when someone leaves the team.

### 20.2 Developers
- Never use real student data on a development machine.
- Keep secrets in ignored files or host settings.
- Add tests for refused actions as well as allowed ones.
- Read dependency warnings instead of only looking for a green tick.
- Do not weaken a control to make a test pass.

### 20.3 Scorers
- Sign in only with your own account and never share it.
- Sign out on shared computers and lock your screen when away.
- Check team names and rosters before approval.
- Confirm a score with the match official before recording it.
- Report a wrong result at once; do not try to work around the system.

### 20.4 Admins
- Reveal an email address or export sensitive data only for a real need.
- Write a reason that another person could understand later.
- Keep exported files off public drives and chat groups, and delete them when done.
- Review the audit log during and after the event for unexpected actions.

### 20.5 Captains
- Enter only the information the form asks for.
- Register players with their knowledge.
- Be careful of messages asking for your Google password; this application never asks you to type it into its own forms.

## 21. Security testing guide

Run these checks on a staging copy with test accounts only. Record the date, commit and result.

| Check | How | Expected |
|---|---|---|
| No token | Call a captain endpoint without authorisation | 401 |
| Changed token | Alter a character in a valid token | 401 |
| Wrong role | Captain calls an operator endpoint | 403 |
| Admin write attempt | Admin calls an operator action | 403 |
| False active role | Send `X-Active-Role: Admin` as a captain | Header ignored, access refused |
| Other captain's team | Withdraw using another team's ID | Refused |
| Stale version | Submit an older fixture version | 409 |
| Repeat registration | Send the same idempotency key twice | Same team returned |
| Search characters | Search with `%` and quotes | Treated as text |
| Formula export | Use a name starting with `=` then export | Value is prefixed |
| Missing export reason | Request sensitive values without one | Rejected |
| Rate limit | Exceed the export limit | 429 with a retry delay |
| Direct database access | Query a base table with the anon key | Refused |
| Audit change | Try to update an audit row as the API role | Refused |
| Error detail | Stop the database and call the API | Generic 503, no connection details |

If any result differs from the expected value, treat it as a defect and do not go live until it is understood.
