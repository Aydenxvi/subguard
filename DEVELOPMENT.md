# Working on SubGuard

Use the [local setup](README.md#quick-start--docker-desktop-windows-macos-linux) and [test guide](docs/TESTING.md). The [architecture notes](docs/ARCHITECTURE.md) explain the API, worker and database.

- Check account ownership in every private query and verify Telegram login data on the server.
- Store amounts as integer minor units. Keep currencies separate and test month ends, leap years and daylight saving changes.
- Only a user can confirm cancellations or refunds. Never store card details or assume a provider's policy.
- Use a disposable PostgreSQL database for migration and restore tests. Keep local configuration and credentials out of Git.
- Record test results and remaining limitations in [PROGRESS.md](PROGRESS.md) when preparing a release.
