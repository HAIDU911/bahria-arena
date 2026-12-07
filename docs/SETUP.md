# Setup Guide — SportWeek Bahria

This guide takes you from a fresh computer to a working local copy of SportWeek Bahria. It also explains configuration, testing and common problems. For how the system is designed, read `ARCHITECTURE.md`.

## 1. Choose your path

There are two ways to run the project.

| Path | What you get | What you need | Time |
|---|---|---|---|
| **A. Mock mode** | The full interface with fake data | Git and Node.js | A few minutes |
| **B. Full stack** | Real database, real Google sign-in, real roles | Git, Node.js, .NET 8, Supabase, Google Cloud | Longer, mostly account setup |

Start with mock mode if you only want to look at the screens or work on the design. Use the full stack to test real behaviour. Business rules live in the C# backend, so mock mode cannot prove that a rule works.

## 2. Install the tools

| Tool | Version | Used for |
|---|---|---|
| Git | Any recent | Downloading the code |
| Node.js | 22 (the version CI uses) | Frontend |
| .NET SDK | 8.0 | Backend |
| Python 3 | Any recent | Optional helper scripts |
| PowerShell | Built into Windows | Optional start scripts |

Download Node.js from <https://nodejs.org> and .NET from <https://dotnet.microsoft.com/download/dotnet/8.0>. After installing, open a **new** terminal and check:

```bash
git --version
node --version
npm --version
dotnet --version
```

If a command is "not recognised", reinstall that tool or restart the computer so the system path updates.

You do not need Docker or a local PostgreSQL server for normal development.

## 3. Get the code

```bash
git clone https://github.com/HAIDU911/bahria-arena.git
cd bahria-arena
```

Create a branch before changing anything, so `main` stays safe:

```bash
git checkout -b my-change
```

Important folders are `frontend/` (website), `backend/` (API), `supabase/` (database) and `docs/`.

## 4. Path A — Mock mode

Open two terminals.

**Terminal 1**, the fake API on port 5000:

```bash
cd frontend
npm install
npm run mock-api
```

**Terminal 2**, the website:

```bash
cd frontend
npm run dev:mock
```

Open <http://localhost:5173>. Use **Sign in** and pick a role such as captain, scorer or admin. A banner shows that you are in mock mode. Data is held in memory, so restarting the mock server resets it.

Mock mode needs no `.env.local` file; its settings are in `frontend/.env.mock`. If your own `.env.local` sets different values and mock mode behaves strangely, rename that file temporarily.

Stop either server with `Ctrl+C`. Stop the mock API before starting the real one, because both use port 5000.

## 5. Path B — Full stack overview

Follow these steps in order:

1. Create a Supabase project.
2. Create the database tables.
3. Set up Google sign-in.
4. Configure the backend.
5. Configure the frontend.
6. Start both and verify.

Keep a private note of these values as you go:

| Value | Where you get it | Secret? |
|---|---|---|
| Project URL | Supabase project settings | No |
| Project reference | The first part of the project URL | No |
| Anon (publishable) key | Supabase API settings | No |
| API role password | You create it | **Yes** |
| Google Client ID | Google Cloud | No |
| Google Client secret | Google Cloud | **Yes** |

Never put a secret in Git, a screenshot or a chat message. If you do, replace it with a new one.

## 6. Create the Supabase project

1. Sign in at <https://supabase.com>.
2. Choose **New project**.
3. Pick a name, a database password and a region close to you.
4. Wait until the project is ready.
5. Copy the project URL and the anon key from the API settings.

This application does **not** need the `service_role` key. Do not copy it into any file.

Dashboard menu names can change over time. If a label differs, look for the closest matching item.

## 7. Create the database tables

### 7.1 Choose a password for the API

The API logs in to the database as its own limited user, `sportsweek_api`. Choose a long password of 16 to 64 letters and digits. Avoid symbols such as `;`, which can break a connection string.

### 7.2 Prepare the script

If you have Python, run this from the repository root, replacing the example value:

```bash
python tools/build_setup_sql.py --api-password YourLongPasswordHere123
```

It writes `supabase/local/setup_all.local.sql` with your password filled in. That folder is ignored by Git. The command also rewrites `supabase/setup/setup_all.sql`; run `git status` afterwards and discard any change to that file that you did not intend.

Without Python, open `supabase/setup/setup_all.sql`, copy its contents into the Supabase SQL editor and replace **every** `CHANGE_ME_BEFORE_APPLYING` with your password there. Do not save the real password into the repository file.

### 7.3 Run it

1. In Supabase, open **SQL Editor** and create a new query.
2. Paste the whole script.
3. Select **Run**.
4. If asked to confirm a destructive operation, check that you are on your new, empty project, then confirm.

The expected result is success with no rows returned.

Run the script **once** on an empty project. Running it again fails because the tables already exist.

### 7.4 Check the result

The Table Editor should show nine tables:

`profiles`, `sports`, `tournaments`, `teams`, `team_players`, `fixtures`, `audit_events`, `notifications`, `email_outbox`.

### 7.5 Optional sports

Run `supabase/setup/optional_sports.sql` to add standard sports, or add them later from the operator desk.

Do **not** run `supabase/seed.sql` on a database meant for real use. It adds demonstration data.

## 8. Set up Google sign-in

### 8.1 Google Cloud

1. Open <https://console.cloud.google.com> and create a project.
2. Configure the OAuth consent screen: external users, an app name, a support email and the `openid`, `email` and `profile` scopes.
3. Create an **OAuth client ID** of type **Web application**.
4. Add `http://localhost:5173` as an authorised JavaScript origin.
5. Add this authorised redirect URI, using your project reference:

```text
https://YOUR-PROJECT-REF.supabase.co/auth/v1/callback
```

6. Copy the Client ID and Client secret.

While the app is in **Testing** status, only accounts listed as test users can sign in. Add every Gmail address you plan to use.

### 8.2 Supabase

1. Open **Authentication**, then the providers list.
2. Enable **Google** and paste the Client ID and secret.
3. Disable the **Email** provider so Google is the only way in.
4. In URL configuration, set the site URL to `http://localhost:5173`.
5. Add this redirect URL:

```text
http://localhost:5173/auth/callback
```

Note the difference: Google redirects to **Supabase**, and Supabase redirects to **your site**. Mixing up these two addresses is the most common sign-in mistake.

## 9. Configure the backend

Create the file `backend/Api/appsettings.Development.json`. It is ignored by Git.

```json
{
  "Supabase": {
    "Url": "https://YOUR-PROJECT-REF.supabase.co",
    "Audience": "authenticated"
  },
  "ConnectionStrings": {
    "Supabase": "Host=YOUR-POOLER-HOST;Port=5432;Database=postgres;Username=sportsweek_api.YOUR-PROJECT-REF;Password=YOUR-API-PASSWORD;SSL Mode=Require"
  },
  "Cors": {
    "Origins": [ "http://localhost:5173" ]
  },
  "Auth": {
    "AllowedDomains": [ "gmail.com", "googlemail.com" ],
    "Admins": [ "admin-address@gmail.com" ],
    "Scorers": [ "scorer-address@gmail.com" ],
    "Stakeholders": []
  }
}
```

### 9.1 The database host

In Supabase, open **Connect** and find the **Session pooler** details. Copy the host exactly. With the pooler, the username includes your project reference, as shown above.

The direct database host usually needs IPv6, which many home networks lack. The pooler avoids that problem.

### 9.2 Roles

Put real Gmail addresses in the lists. Any other allowed account becomes a Captain. To test all roles, use three different addresses:

| Account | Listed in | Opens |
|---|---|---|
| First | `Admins` | `/workspace/dashboard` |
| Second | `Scorers` | `/ops` |
| Third | Nowhere | `/captain` |

If one address is in two lists, the interface lets you switch with **Acting as**. This is useful when testing alone.

Restart the API after editing the lists.

### 9.3 Settings reference

| Setting | Required | Meaning |
|---|---|---|
| `Supabase:Url` | Yes | Project URL |
| `ConnectionStrings:Supabase` | Yes | Database connection |
| `Supabase:Audience` | No | Defaults to `authenticated` |
| `Supabase:JwtSecret` | No | Only for older projects using a shared secret |
| `Cors:Origins` | For the website | Allowed browser origins |
| `Auth:AllowedDomains` | Yes, for sign-in | Permitted email domains |
| `Auth:Admins`, `Auth:Scorers`, `Auth:Stakeholders` | No | Role lists |
| `Proxy:TrustForwardedHeaders` | No | Only behind a trusted hosting proxy |
| `Email:Provider` | No | `None`, `Smtp` or `Resend` |

You can use environment variables instead of the file. Replace each colon with two underscores, and number list items from zero, for example `Auth__Admins__0`. The root `.env.example` lists the names. The API does not load a `.env` file by itself; your shell or host must set the variables.

## 10. Configure the frontend

Copy the example file.

macOS or Linux:

```bash
cp frontend/.env.example frontend/.env.local
```

Windows PowerShell:

```powershell
Copy-Item frontend\.env.example frontend\.env.local
```

Edit `frontend/.env.local`:

```ini
VITE_SUPABASE_URL=https://YOUR-PROJECT-REF.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR-ANON-KEY
VITE_API_BASE_URL=http://localhost:5000
VITE_AUTH_MODE=supabase
```

Every `VITE_` value is visible to anyone using the website, so never put a password or secret there. Optionally, set `VITE_HOME_VARIANT` to a number from `1` to `5` to change the home page design.

Restart the website after changing this file.

## 11. Start the application

### 11.1 Backend

```bash
cd backend
dotnet restore
dotnet run --project Api
```

The first run downloads packages and takes longer. The API listens on <http://localhost:5000>. In Development mode, interactive API documentation is at <http://localhost:5000/swagger>.

### 11.2 Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open <http://localhost:5173>.

### 11.3 Windows shortcut

From the repository root:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\start-all.ps1
```

This opens the API and website in separate windows and then runs a diagnosis. The files `appsettings.Development.json` and `.env.local` must exist first.

Note: `scripts\diagnose.ps1` contains a fixed Supabase project reference in its `$ref` variable. Change it locally to your own reference, or its database check will test the wrong host. Do not commit that change unless the team agrees.

## 12. Verify the installation

Check these in order:

1. <http://localhost:5000/health> reports healthy. The API is running.
2. <http://localhost:5000/health/ready> reports `Healthy`. The database is reachable and has all nine tables.
3. <http://localhost:5000/api/public/sports> returns a list, which may be empty.
4. <http://localhost:5173> shows the home page.
5. Google sign-in opens the correct workspace.

If step 2 fails, read the `detail` text in the response. It states whether the database is unreachable or not migrated.

## 13. First tournament walkthrough

Use separate browser profiles or private windows for different accounts.

1. **Scorer:** open **Sports** and add a sport with minimum and maximum players, if none exist.
2. **Scorer:** create a tournament, then open registration.
3. **Captain:** register a team with the required number of players.
4. **Second captain:** register another team. A bracket needs at least two approved teams, and one captain can hold only one active team per tournament.
5. **Scorer:** approve both teams in team review.
6. **Scorer:** close registration and generate fixtures.
7. **Scorer:** schedule a match with a venue, start time and end time.
8. **Scorer:** start the match, then record a score. Ties are not accepted.
9. **Visitor:** confirm the result appears on the public pages.
10. **Admin:** check the dashboard and audit log.

This walkthrough needs two captains. If you have only three Gmail addresses, put one address in both `Admins` and `Scorers`, switch between those roles with **Acting as**, and keep the other two addresses as captains.

## 14. Optional email

In-app notifications work without email. To send email, set a provider and sender in the backend configuration:

```json
"Email": {
  "Provider": "Smtp",
  "From": "SportsWeek <sender@example.com>",
  "Smtp": {
    "Host": "smtp.example.com",
    "Port": 587,
    "User": "YOUR-SMTP-USER",
    "Password": "YOUR-SMTP-PASSWORD"
  }
}
```

For Resend, set `Provider` to `Resend` and add `ResendApiKey`. Provider limits and sender verification rules are set by the provider, so check their current documentation. Restart the API afterwards. The worker checks for due messages every 30 seconds and retries failures with increasing delays.

## 15. Run the checks

From the repository root:

```bash
dotnet test backend/Tests
python tools/check_contract.py
```

From `frontend/`:

```bash
npm run typecheck
npm test
npm run build
```

Run these before opening a pull request. A build without the `VITE_` values succeeds with a warning but cannot sign anyone in. A build with mock mode is refused.

### 15.1 Browser flows

`e2e/flows.mjs` runs against mock mode. Start `npm run mock-api` and `npm run dev:mock`, install Playwright and a Chromium browser in a location outside the project, then run `node e2e/flows.mjs`. The script reads `PW_MODULES` (the folder containing Playwright, ending in a slash), `CHROME` (the browser path) and `BASE` (the site address). Its default module path suits a specific Linux environment, so set `PW_MODULES` on your machine.

### 15.2 Database tests

`supabase/tests/security_tests.sql` checks security rules. CI runs it against a temporary PostgreSQL 16 database. Run tests like this only on a disposable database, never on one with real data.

## 16. Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| `Missing required configuration` | Settings file absent or misspelled | Check the file name, location and JSON |
| Port 5000 already in use | Mock API or another program | Stop it. On macOS, AirPlay Receiver may use port 5000 |
| `database unreachable` | Wrong host, user or password | Use the Session pooler and re-check the username |
| `schema not migrated` | Setup script not run or incomplete | Run it on an empty project |
| Site shows *Temporarily offline* | API not answering | Check both health addresses |
| CORS error in browser console | Origin differs | Match scheme, host and port exactly |
| Google says access is blocked | Account is not a test user | Add it in Google Cloud |
| `redirect_uri_mismatch` | Wrong redirect address in Google | Use the Supabase callback address |
| Returns to the wrong address | Supabase URL settings | Add the local `/auth/callback` |
| API returns 401 after sign-in | Frontend and backend use different projects | Make both project URLs identical |
| Sign-in not permitted | Unverified email or domain not allowed | Check the account and allowed domains |
| Wrong role | Address missing or mistyped | Fix the list, restart, sign in again |
| Too many requests | Rate limit reached | Wait, then retry |
| `npm install` fails | Old Node.js or network problem | Check the version and try again |

For other errors, copy the reference (correlation ID) shown in the interface and search for it in the API terminal.

### 16.1 Resetting a test database

If setup failed halfway, the simplest fix is a new Supabase project. Dropping the schema also works but destroys all data and may require restoring default permissions. Never do this on a database you care about.

## 17. Daily development workflow

After the first setup, a normal working session is short.

1. Get the latest code and create a branch:

```bash
git checkout main
git pull
git checkout -b feature/short-name
```

2. Run `npm install` in `frontend/` if `package.json` or the lock file changed.
3. Check `supabase/migrations/` for new files. The setup script is only for an empty project, so apply each new migration to your existing database separately, in number order.
4. Start the API and the website.
5. Make one focused change at a time.

The website reloads automatically when you save a frontend file. The API does not reload with `dotnet run`: stop it with `Ctrl+C` and start it again after a backend change, or use `dotnet watch --project Api run` from the `backend/` folder.

Where to make common changes:

| Change | Location |
|---|---|
| A screen or text on a page | `frontend/src/pages/` |
| A shared button, table or layout | `frontend/src/components/` |
| A tournament rule | `backend/Domain/Engine/` |
| Permission or validation | `backend/Application/Services/` |
| A database query | `backend/Infrastructure/Data/Sql.cs` |

If you change the shape of an API response, update the C# object and the TypeScript type together and run the contract check. Add or adjust a test for every rule you change.

Before committing, run the checks in section 15, then review your changes:

```bash
git status
git diff
```

Stage only the files that belong to your change, write a clear commit message, push the branch and open a pull request. Wait for the automated checks to pass before merging.

## 18. Safety rules for contributors

- Do not commit `.env.local`, `appsettings.Development.json`, `supabase/local/` or Google secret files.
- Run `git status` before every commit and read the file list.
- Never edit a migration that has already been applied; add a new one.
- Keep mock mode out of production.
- Work on a branch and open a pull request.
- If a secret is exposed, replace it; deleting the message or commit is not enough.

## 19. Before going live

This guide covers local development only. Before real users depend on the system, plan hosting with HTTPS, separate production accounts and secrets, published Google consent settings, database backups with a tested restore, monitoring of `/health/ready`, load testing and a security review. See `docs/later/DEPLOYMENT.md` and `SECURITY.md`.
