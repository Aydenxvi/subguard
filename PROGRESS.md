# SubGuard release notes

## 0.1.0

The starting point was commit `458564c` with Python models, schemas, billing utilities and authentication helpers.

## Implemented

1. FastAPI API, PostgreSQL persistence, Alembic migration, Telegram HMAC auth and private
   expiring sessions; isolated demo accounts; calendar-safe billing and validation.
2. Subscription CRUD, trial deadlines, manual charge records, cancellation tracking,
   refund cases/history/localized drafts and currency-separated analytics.
3. PostgreSQL reminder scheduling, event deduplication, retries, quiet hours/timezones,
   failed-job retry; aiogram commands and actual Telegram API delivery code.
4. React/TypeScript/Vite/Tailwind interface; responsive navigation, EN/RU/TR, demo/reset,
   functional forms and charts; CSV payment export.
5. Docker Compose with db/migration/API/worker/web and optional bot; configuration template,
   Windows-friendly commands, deployment, backup and testing documentation.

## Observed verification (2026-11-03)

- **26 backend tests passed** on dedicated PostgreSQL 16: CRUD, ownership, validation,
  signed Telegram login, forged-session rejection, multicurrency, refund lifecycle,
  reminder retries/deduplication, DST and EN/RU/TR bot command rendering.
- **3 frontend unit tests passed**: exact minor-unit conversion and locale coverage.
- **3 Playwright scenarios passed** against the production Docker site: core end-to-end
  workflow, mobile navigation/overflow, and trial edit/delete. The first two also passed
  against native Vite/API during development.
- TypeScript check and Vite production build passed. Python Ruff checks passed.
- Alembic upgrade → downgrade → upgrade passed on a disposable database; `alembic check`
  reported no new operations. These operations were never run on user data.
- Docker images built; migration exited 0; API/database healthy; worker/web running.
- A control subscription survived restart of db/API/worker/web; the test account was removed.
- Chromium smoke inspection observed no uncaught page errors and no mobile horizontal overflow.

Failures encountered and fixed: async SQLAlchemy timestamp refresh during serialization,
accessible select labels, demo-reset navigation, CSS closing brace, Vitest accidentally
collecting Playwright tests, and non-root Docker image file permissions.

## Explicitly not verified

- Telegram login and delivery were tested with signed fixtures and a test transport. A live bot still needs a separate check.
- Docker Desktop on a physical Windows machine; tested Docker platform was Linux.
- Public deployment, production load, backup restore and fresh-cloud snapshot restoration.

## Boundaries

Delivery is at least once; an acknowledgment/commit crash can duplicate a Telegram message.
No automatic cancellation, refund submission, bank sync, guaranteed refunds or invented FX
rates exist. Evidence uploads, provider integrations and automatic demo
retention are not implemented. Inherited category/activity tables remain extension points.


## 0.2.0 — SUBGUARD_002 (2026-11-10)

The main changes were CSV import and improvements to the trial form.

- Replaced charcoal/sage identity with a cobalt rail, light work surfaces and blue accents.
- Added short page/card/modal/chart transitions and hover/press feedback, with complete
  reduced-motion support. Visually inspected desktop 1440px and mobile 390px screenshots.
- Trial checkbox/status stay synchronized. Moving trial end later adjusts an earlier
  first paid date. Paid-date explanation and late-cancellation warning are localized.
- Localized API failure messages; accepted decimal commas; added empty search feedback.
- Implemented UTF-8 CSV import: bounds, delimiter/quoted-field parsing, column mapping,
  preview, row selection, validation, account-isolated duplicate detection, atomic commit
  and a transaction lock against concurrent repeat imports. No schema change.
- Verification: **32 PostgreSQL backend tests**, **3 frontend unit tests**, **6 production
  Docker Playwright scenarios** passed; TypeScript/Vite build succeeded. All pre-existing
  functional browser scenarios still pass. Python lint passed before packaging.
- Pytest inside the non-root image initially reported cache permission warnings; configured
  its disposable cache under /tmp. Test execution itself passed.
- Live Telegram/Windows/production restore acceptance remains as documented above.

### Example CSV
Added downloads/subscriptions_example.csv: four explicitly fictional subscriptions, including annual billing and a trial. Verified with the actual importer: all four rows ready, automatic column mapping successful. No application code change.


## Demo and deployment checks (2026-11-11)

- Added a [local Telegram setup guide](docs/TELEGRAM_RU.md) and an [HTTPS deployment guide](docs/HOSTING_RU.md).
- Tested PostgreSQL backup and restore in temporary databases using the application schema and a synthetic account. A production restore is still untested.
- Published a [static interface preview](https://aydenxvi.github.io/subguard/) with a bot simulation and a [desktop and mobile gallery](docs/screenshots/owner/). All preview data stays in the browser.
