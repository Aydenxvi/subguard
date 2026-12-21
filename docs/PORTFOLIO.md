# SubGuard

A closer look at renewal dates, import validation and reminder delivery.

[Source](https://github.com/Aydenxvi/subguard) · [Static interface showcase](https://aydenxvi.github.io/subguard/) · [Screenshot gallery](https://aydenxvi.github.io/subguard/#gallery) · [Simulated bot flow](https://aydenxvi.github.io/subguard/#bot) · [Desktop](screenshots/showcase-desktop-ru.png) · [Mobile](screenshots/showcase-mobile-ru.png) · [Architecture](ARCHITECTURE.md)

## Why keep the original billing date?

Take a monthly subscription that starts on January 31. The next bill falls on the last day of February. Adding a month to that adjusted date would move the March payment several days early. SubGuard keeps the original day and uses March 31 for the next renewal.

The [billing code](../backend/app/services/billing.py) also keeps amounts in integer minor units. A balance in Turkish lira stays separate from a balance in euros.

## Project structure

| Area | Implementation |
|---|---|
| Frontend | React state/forms, responsive UI, three locales, accessible motion, CSV preview |
| Backend | FastAPI request validation, ownership checks, signed sessions, money/date services |
| Database | PostgreSQL relations and constraints, Alembic migrations, transaction locks |
| Integrations | Telegram initData verification, aiogram commands, durable reminder delivery |
| Delivery | Docker/nginx, environment configuration, CI and isolated backup/restore checks |
| Quality | API isolation tests, billing edge cases, concurrency tests and browser workflows |

## Running the demo

Start the Docker browser demo without Telegram credentials. Create a trial, move its end
date and see the first paid date adjust. Import the sample CSV, preview errors/duplicates
and select rows. Record an actual test payment; compare recorded totals with estimates.
Prepare a refund message in English, Russian or Turkish. Reload to verify persistence.

![Desktop application](screenshots/desktop-002.png)

The public landing page gives two entry paths: try the Mini App interface with fictional
data, or explore a labelled Telegram-style command simulation. The latter runs entirely
in the browser; it does not connect to Telegram or demonstrate live message delivery.
[View the bot simulation screenshot](screenshots/showcase-bot-simulation-ru.png).

## Design choices

| Decision | Why it matters | Evidence |
|---|---|---|
| Integer minor units | Avoids floating-point money storage and rounding drift | Billing/unit tests; server estimates |
| Original billing anchor | Jan 31 returns to Mar 31 after February | Month-end billing tests |
| Separate currency totals | Does not invent an exchange rate | Analytics/API tests |
| Server-verified Telegram initData | Does not trust client Telegram IDs | HMAC/expiry/forged-session tests |
| Ownership in private queries | Prevents another account accessing a known record ID | Cross-account API tests |
| PostgreSQL reminder queue | Jobs survive worker restarts; retry state is observable | Deduplication/retry and DST tests |
| Revalidate CSV on commit | Preview cannot be used to bypass input validation | Invalid selection and import tests |
| Per-user import lock | Concurrent/repeated imports do not duplicate records | Concurrent import test |
| Explicit isolated demo | Reviewers can try real DB-backed behavior without a bot | Browser demo/reset tests |
| Reduced-motion support | Motion remains optional and does not block navigation | Mobile/reduced-motion browser test |

## Architecture

```mermaid
flowchart LR
    Browser[Browser demo] --> UI[React / TypeScript]
    Telegram[Telegram Mini App] --> UI
    UI --> Web[nginx]
    Web --> API[FastAPI]
    API --> DB[(PostgreSQL)]
    Migration[Alembic] --> DB
    Worker[Reminder worker] --> DB
    Worker --> TG[Telegram Bot API]
    Bot[aiogram commands] --> DB
    Bot --> TG
```

The frontend is built with Vite/Tailwind; Python uses SQLAlchemy async sessions. Docker
Compose runs database, migration, API, worker and web containers; the bot is an optional
profile. A browser session and a Telegram account use the same domain logic.

## Test coverage

The first version used an existing Python backend. Later versions added the API, React UI, reminder worker and CSV import. The [release notes](../PROGRESS.md) list the checks for each version. [GitHub Actions](https://github.com/Aydenxvi/subguard/actions) runs the migrations, Python and frontend tests, build and browser scenarios.

## Tradeoffs and current limits

- Telegram sending is **at least once**: a crash after send but before commit can duplicate
  a message. Telegram sendMessage has no idempotency key. Routine retries/concurrency are
  handled; an exactly-once guarantee is deliberately not made.
- Cancellation/refund outcomes are user-entered records, not verified provider integrations.
- The full FastAPI/PostgreSQL/Telegram service is not publicly hosted; only the
  static interface showcase is on GitHub Pages.
- Demo accounts are isolated but not automatically expired by a retention job.
- Native Windows Docker Desktop acceptance, production load and production recovery are
  separate from the Linux development checks.
- The inherited category/activity tables are extension points, not finished user features.

## Пример для проверки

Загрузи [пример CSV](../downloads/subscriptions_example.csv) в локальной версии и повтори импорт в соседней вкладке. После сохранения в первой вкладке проверь, что вторая не добавила дубликаты. Для этого сервер повторно проверяет строки внутри транзакции.
