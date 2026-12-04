# CI Guidelines

## Workflow Scope

- GitHub Actions workflow lives at `.github/workflows/playwright.yml`, split into a
  credential-free `static` job (typecheck, eslint, AUT order, advisory audits) and a
  `test` job that needs it. Keep cheap checks in `static` so failures surface fast.
- `test` runs only from `workflow_dispatch`, and its suite comes from the `suite` input
  (default `test:smoke`). Do not hardcode a suite.
- **Nothing runs automatically.** The nightly cron (removed 2026-12-04), the push/PR
  triggers on `playwright.yml`, and k6's weekly smoke (removed the same day) were all
  deleted on request: this is a single-person repo and every run is manual. Both workflows
  are dispatch-only. Do not reintroduce a `schedule:`, `push:` or `pull_request:` trigger
  without an explicit request.
- `audit:tags` and `audit:locators` are deliberately `continue-on-error` while the
  backlog in `AGENTS.md` → **Known backlog** stands. Removing that flag is only correct
  once the audit reports zero findings.
- `.githooks/pre-commit` mirrors the blocking checks locally. It is opt-in per clone
  (`git config core.hooksPath .githooks`), so never assume it ran.
- Keep workflow YAML readable; do not use dynamic secret lookups just to silence editor warnings.
- VS Code Problems from unknown `secrets.*` are editor diagnostics unless GitHub Actions itself fails.

## Required CI Environment

The Playwright workflow must provide:

- `YAPP_BASE_URL`
- `YAPP_CREATORS_BASE_URL`
- `YAPP_API_BASE_URL`
- `YAPP_TEST_ACCESS_TOKEN` (creator)
- `YAPP_TEST_ACCESS_TOKEN_BUYER` (buyer)
- `TESTMAIL_API_KEY`
- `TESTMAIL_NAMESPACE`

`YAPP_TEST_ACCESS_TOKEN_2` is optional and only needed to seed creator posts for E2E tests.

Tokens live about two days, so CI can refresh them itself: it also receives
`YAPP_CREATOR_LOGIN_EMAIL` and `PSQL_DB_HOST` / `PSQL_DB_NAME` / `PSQL_DB_USER` /
`PSQL_DB_PASSWORD` / `PSQL_DB_PORT` / `PSQL_DB_SSL_MODE` (the creator's OTP is read from
`otp_codes`). All of these are repository secrets, set from a local `.env` with
`gh secret set <NAME> --repo hendrarg/yapp-playwright` (value on stdin, never echoed). A token
refreshed inside CI is not written back to the secret — when the stored one expires, set it again.

## Secrets

- Use GitHub repository secrets for tokens and API keys.
- Do not hardcode secret values in workflow files.
- URL values may be literal defaults if they are not secret.

## Validation

- For config-only workflow edits, run `npx playwright test --project=chromium --list`.
- For TypeScript-impacting CI changes, also run `npx tsc --noEmit`.
- Do not run full E2E in CI-maintenance work unless explicitly requested.
