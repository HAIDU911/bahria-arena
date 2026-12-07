# E2E (Playwright)

Browser flows are in `flows.mjs` and run against the dev mock API. They are not part of CI.

1. In `frontend/`, start `npm run mock-api` and `npm run dev:mock` in two terminals.
2. From the repository root, run `node e2e/flows.mjs`.

Playwright must be installed. Set `PW_MODULES` (module folder, ending in a slash), `CHROME` (browser path) or `BASE` (site address) if the defaults do not match your machine.
