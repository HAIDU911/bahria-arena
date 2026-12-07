# Roadmap — SportWeek Bahria

This document records what is built, what is not, and what should happen next. It is meant to be honest rather than optimistic: a feature is called done only where code exists, and anything not verified against real services is marked as such.

The priorities and acceptance criteria for future work are **proposals**. The project team should adjust them. No delivery dates are promised.

## 1. How to read this document

| Mark | Meaning |
|---|---|
| ✅ Done | Implemented in the repository, usually with tests |
| ⚠ Partly verified | Implemented, but not proven against the real service or environment |
| ⏳ Planned | Not implemented |
| 💡 Idea | Worth discussing, not committed |

## 2. Product goal

SportWeek Bahria should let a university run its sports week without spreadsheets and chat-group confusion. Success means that:

- spectators can see live scores and what happens next, without an account;
- captains can register a team and learn its status without chasing an organiser;
- scorers can run a tournament from registration to final under time pressure;
- organisers can trust the record afterwards.

When two pieces of work compete, prefer the one that makes event day more reliable over the one that adds a new feature.

## 3. Current status

| Phase | Scope | Status |
|---|---|---|
| 0 | Decisions, read-only admin scope, interface prompt pack | ✅ Done |
| 1 | Solution structure, strict compiler settings, health checks, CI | ✅ Done (see section 6 on CI) |
| 2 | Tournament engine: brackets, advancement, regeneration, clash detection | ✅ Done, with randomised simulations |
| 3 | Identity: token validation and server-assigned roles | ⚠ Unit tested; record a real Google sign-in test |
| 4 | Public and captain API: registration, notifications, withdrawal | ✅ Done |
| 5 | Admin read-only console API | ✅ Done |
| 5b | Operator desk: review, lifecycle, draws, scheduling, live scoring, regeneration | ✅ Done |
| 6 | Frontend: public site and role workspaces, bracket view, route guards | ✅ Done; browser flows target the mock API |
| 6b | Sports catalogue, draft deletion, reset runbook, logic audit, email outbox | ✅ Done; real email delivery to be verified |
| 7 | Realtime updates, manual seeding, stakeholder dashboard improvements, sport-specific scoring | ⏳ Planned |
| 8 | Hosting, load test, security test, restore drill, sign-off | ⏳ Planned |

## 4. What works today

### 4.1 Public
Visitors can browse sports, tournaments, fixtures, brackets, standings, approved teams and a department leaderboard. The home page refreshes every 5 seconds and has five selectable designs.

### 4.2 Captains
Captains sign in with Google, register a team with its players, see its review status, follow their fixtures, read notifications and withdraw. Retrying a registration does not create a duplicate.

### 4.3 Scorers
Scorers manage sports and tournaments, approve or reject teams, draw brackets of 2 to 64 teams, schedule with clash detection, update the live period and clock, record results and walkovers, and regenerate a bracket after changes.

### 4.4 Admins and stakeholders
Admins view a dashboard, users, participants, teams, departments and the audit log, and export CSV files. They cannot change tournament data. Stakeholders see aggregate counts.

### 4.5 Platform
Row level security, a limited database role, an append-only audit table, rate limits, a standard error format, health endpoints and automated checks are in place.

## 5. Guiding rules for new work

1. The server enforces every rule. A hidden button is not a permission.
2. A recorded result is not silently overwritten.
3. A new rule needs a test.
4. Database changes are new numbered migrations.
5. Public responses never gain private fields by accident.
6. Keep the admin role read-only unless the team deliberately decides otherwise.
7. Update the documentation in the same pull request as the behaviour.

## 6. Priority 0 — Make the project trustworthy

These items should come before new features.

### 6.1 Fix the secret scan on pull requests
The `secrets` job fails on pull requests because the scanner action needs `GITHUB_TOKEN` and the workflow does not pass it. A check that is always red teaches people to ignore red checks.

**Done when:** the job passes the token and a pull request shows all jobs green.

### 6.2 Verify the real stack end to end
Mock-mode tests cannot show that token validation, database grants and the API work together.

**Done when:** a written checklist records, for a real Supabase project, a sign-in for each role, a team registration, an approval, a draw, a scored match and an admin export, with the date and the commit tested.

### 6.3 Remove personal and environment-specific values from tracked files
Setup notes and helper scripts should use placeholders, not real addresses or a particular project reference. Values already published remain in Git history, so any real secret must be replaced rather than only deleted.

**Done when:** tracked files contain placeholders only, and the diagnosis script reads the project reference from a parameter or local configuration.

### 6.4 Keep documents consistent
Several documents describe overlapping things. In particular, `LOCAL_SETUP.md` and `SETUP.md` both cover local running, and the deployment guide mentions a deployment workflow that is not in `.github/workflows/`.

**Done when:** there is one primary setup guide, the other links to it, and no document refers to a missing file.

## 7. Priority 1 — Ready for a pilot

A pilot means real students using a hosted copy for a limited event.

### 7.1 Hosting
Deploy the static frontend and the API over HTTPS, with separate production configuration. `docs/later/DEPLOYMENT.md` gives a starting point; provider limits must be checked at the time.

**Done when:** the public address serves the site, `/health/ready` is healthy, and the smoke test passes.

### 7.2 Browser security headers
Replace the placeholder API and project hosts in `frontend/public/_headers` or `vercel.json`.

**Done when:** the deployed site sends the policy and sign-in still works with no console violations.

### 7.3 Backups and restore
Decide how often to back up, where copies are kept and who can restore them. Back up before every migration.

**Done when:** a backup has been restored into an empty project and checked.

### 7.4 Monitoring
Monitor `/health/ready` and name the person who receives alerts.

**Done when:** a deliberate outage in a test environment produces an alert.

### 7.5 Load test
Simulate the expected number of spectators polling the public pages while scorers record results. The earlier plan used 300 users as the target.

**Done when:** results record response times, error rate and rate-limit behaviour. Note that many users behind one campus network may share an IP address and therefore a public rate limit; test this specifically.

### 7.6 Security review
Test token tampering, access to other users' data, role switching, rate limits and export controls against a staging copy.

**Done when:** findings are recorded and serious ones fixed.

### 7.7 Operator training and fallback
Scorers should rehearse a full tournament. Agree what to do if the network fails: keep paper score sheets and enter results afterwards.

**Done when:** each scorer has completed a rehearsal.

## 8. Priority 2 — Better event day

### 8.1 Result correction
Today a resolved result cannot be overwritten. That protects history, but a typing mistake needs a controlled fix.

**Proposal:** a correction action that requires a reason, is audited, and is refused if a later match that depends on it has started. Downstream effects need careful design before coding.

### 8.2 Manual seeding
Seeding follows registration time. Organisers may want to separate strong teams.

**Done when:** a scorer can reorder approved teams before generating fixtures, and the order is audited.

### 8.3 Draws and tiebreaks
Knockout results cannot be level. Chess and some other sports need a defined tiebreak.

**Done when:** each affected sport records how a level match was decided.

### 8.4 Sport-specific scoring
Cricket innings, badminton sets and similar detail are not modelled. The fixtures table has a flexible `detail` column that could hold it.

**Proposal:** add one sport at a time, beginning with the one most used, while keeping the winner decided by the server.

### 8.5 Venue schedule view
A multi-day view by venue would help scorers avoid gaps and conflicts.

### 8.6 Realtime updates
The site polls. Push updates would reduce delay and repeated requests.

**Decide first:** whether the load test shows polling is actually a problem. Do not add complexity without a measured need.

### 8.7 Email verification
The outbox and senders exist. Test delivery with the chosen provider, spam placement and failure handling.

## 9. Priority 3 — Later ideas

| Idea | Value | Main difficulty |
|---|---|---|
| 💡 Round-robin or group stage | Teams play more than once | New standings and scheduling rules |
| 💡 Player statistics | More interest for participants | Sport-specific data and privacy |
| 💡 Installable mobile web app | Easy access on event day | Offline behaviour must not mislead |
| 💡 Urdu interface | Wider audience | Translation and right-to-left layout |
| 💡 Printable brackets | Notice boards | Page layout for large brackets |
| 💡 Multiple events or years | Reuse and archive | Data model and navigation |
| 💡 Several organisations | Other universities | Tenant isolation and testing |

The `tenant_id` columns are preparation only. Do not describe the product as multi-tenant until isolation exists and is tested.

## 10. Technical debt

| Item | Risk | Suggested action |
|---|---|---|
| Role cache and rate limits are in memory | Behaviour differs with several API instances | Stay on one instance, or use shared storage |
| Browser flows are outside CI | Interface regressions go unnoticed | Add a CI job for mock mode |
| E2E module path suits one environment | Hard to run elsewhere | Add a local package file for `e2e/` |
| Build warnings from test analyzers | Noise hides real warnings | Clean up the assertions |
| GitHub Actions runtime deprecation notices | Future workflow failures | Update action versions |
| Large single frontend bundle | Slower first load on mobile | Split routes and measure |
| No accessibility audit recorded | Some users may be blocked | Check keyboard, contrast and screen readers |

## 11. Decisions already taken

| Decision | Reason | Consequence |
|---|---|---|
| Scorers run all operations | One clear operational role | Admins cannot approve teams |
| Admin is read-only | Limits damage from that account | Corrections need a scorer or database owner |
| Roles from server lists | The browser cannot grant itself access | Adding a person needs a configuration change and restart |
| Google sign-in only | No passwords to store | Users need a Google account |
| Single elimination first | Simple and predictable | No group stage yet |
| Seeding by registration time | Transparent and automatic | Early registrants get top seeds |
| Hand-written SQL with Dapper | Queries are easy to review | More mapping code |
| Polling before push | Simple to host | A few seconds of delay |

## 12. Open questions

The team should answer these before a pilot:

1. Which sports will run, and which of them can end level?
2. How many teams and spectators are expected?
3. Who are the scorers and admins, and who changes the lists?
4. May non-Gmail university accounts sign in?
5. How long should player names and enrolment numbers be kept?
6. Who is responsible for the database and backups after the event?
7. What happens if a result is disputed?
8. Who approves going live?

## 13. Risks

| Risk | Effect | Mitigation |
|---|---|---|
| Poor network at venues | Late scores | Paper fallback, simple mobile screens |
| Free hosting sleeps or pauses | Site unavailable at a bad moment | Test cold starts; consider a paid plan for event days |
| Only one person knows the setup | Delays during problems | Written guides and a second operator |
| Wrong result entered | Wrong team advances | Confirm before saving; design a correction workflow |
| Personal data exposed in an export | Harm to students | Masking, reasons, audit and limited admins |
| Late changes before the event | New bugs | Freeze features and allow fixes only |

## 14. Release checklist

- [ ] All automated checks pass on the commit being released
- [ ] Migrations applied and backed up first
- [ ] Production role lists reviewed
- [ ] Secrets stored only in the host's settings
- [ ] Mock mode absent from the build
- [ ] Security headers configured
- [ ] Smoke test passed for each role
- [ ] Monitoring active
- [ ] Rollback steps written
- [ ] Scorers briefed

## 15. Out of scope for now

To keep the first release focused, the following are not planned: ticket sales, payments, chat between teams, video streaming, social media features, betting of any kind and native mobile applications. Each would add cost, risk or moderation work without helping a tournament run correctly. They can be reconsidered if organisers show a clear need.

## 16. Measuring success

A pilot should be judged with a few simple measures, collected without tracking individuals more than necessary:

| Measure | How to collect |
|---|---|
| Teams registered without organiser help | Count registrations and support requests |
| Time from final whistle to published result | Compare score sheets with fixture update times |
| Results needing correction | Keep a dispute log |
| Availability during match hours | Uptime monitor |
| Failed requests | Server logs |

Review these after the event and use them to reorder this roadmap.

## 17. How to propose a change

1. Open an issue describing the problem and who has it.
2. Say what "done" looks like.
3. Note effects on security, data and migrations.
4. Agree the priority before starting large work.
5. Update this file when status changes.

## 18. Suggested order of work

The items above are easier to deliver in small stages. Each stage should leave `main` in a working state.

### Stage A — Clean foundation
Fix the secret scan, replace personal and environment-specific values with placeholders, and merge the overlapping setup guides. These are small changes with a large effect on confidence. One pull request per item keeps review simple.

### Stage B — Prove the real system
Create a staging Supabase project that holds no real student data. Run the full walkthrough from `SETUP.md` with separate accounts for each role. Record every problem as an issue. Fix problems that block the walkthrough before anything else, then repeat it from the beginning.

### Stage C — Deploy to staging
Host the frontend and API using the staging project. Configure security headers, CORS and the Google redirect settings for the staging address. Run the smoke test. Practise a rollback by redeploying an earlier commit, and note which database changes cannot be rolled back that way.

### Stage D — Rehearse the event
Invite a few students and the scorers. Run a short mock tournament that includes the awkward cases: a late team, a rejected roster, a withdrawal after the draw, a walkover, a venue clash and a regeneration. Time how long scorers take for each action and note where they hesitate.

### Stage E — Pilot
Freeze features. Take a backup, review the role lists, switch to the production project and monitor during match hours. Keep paper score sheets. Name one person to decide whether to continue if something goes wrong.

### Stage F — Review and improve
After the event, compare the measures in section 16 with expectations, collect feedback from captains and scorers, apply the data retention decision and then choose Priority 2 work.

## 19. Contributor starting points

New contributors can choose work by experience.

| Level | Suggested task | Files involved |
|---|---|---|
| Beginner | Fix outdated or duplicated documentation | `docs/`, `README.md` |
| Beginner | Clean up test analyzer warnings | `backend/Tests/` |
| Beginner | Check keyboard access and colour contrast and report findings | `frontend/src/` |
| Intermediate | Add a CI job for the browser flows | `.github/workflows/`, `e2e/` |
| Intermediate | Read the diagnosis project reference from a parameter | `scripts/diagnose.ps1` |
| Intermediate | Split the frontend bundle by route | `frontend/src/App.tsx` |
| Advanced | Design and build manual seeding | Domain, application, API, frontend |
| Advanced | Design the result correction workflow | All layers and a migration |

Before starting an advanced task, write a short design note. Describe the rule, the cases it must refuse, the database changes, the audit entries and the tests. Agree it with the team first, because these features affect results that students care about.

## 20. Keeping this roadmap current

A roadmap is useful only while it matches the code. Review it at the start of event planning, after each rehearsal and after the event. When an item is finished, move it to the status table and record how it was verified. When an item is dropped, say why, so the same discussion does not repeat later. If this document and the code disagree, trust the code and correct the document in the next pull request.
