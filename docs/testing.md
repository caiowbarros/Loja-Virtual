# Testing and build verification

This guide lists how to run each test suite and what each one proves. Run commands from the repository root. The short overview is in the [README](../README.md#running-the-tests).

## One-command runner

`scripts/test.sh` runs the suites, prints a pass/fail summary, and exits non-zero when anything fails or is skipped. It is separate from `scripts/start.sh` on purpose: starting the store never runs tests.

```sh
sh scripts/test.sh              # quick: unit + contracts + openapi
sh scripts/test.sh all          # everything below
sh scripts/test.sh mysql legacy # pick suites: quick unit contracts openapi mysql legacy failure browser all
```

The database suites (`mysql`, `legacy`, `browser`) need a disposable MySQL schema named `e_store_integration`. If `TEST_MYSQL_URL`, `TEST_MYSQL_USER`, and `TEST_MYSQL_PASSWORD` are not exported, the script starts a throwaway MySQL container with Docker on port 3317 (`TEST_DB_PORT` changes it), uses it, and removes it. The browser suite also needs Playwright.

## Default suite

```sh
mvn -B clean verify
python scripts/test_repository_contracts.py
python -m pip install -r scripts/requirements.txt
python scripts/validate_openapi.py
```

The default suite includes isolated service and servlet tests and H2 JDBC integration checks. It packages `target/e-store-1.0.1.war` and `target/dependency/webapp-runner.jar`. JaCoCo writes measured coverage to `target/site/jacoco/`.

Passing default tests does not establish full project coverage. Accessor checks or assertions of configured mock returns are not sufficient evidence.

## Database suites (MySQL and legacy)

These suites clean and reseed a separate schema named exactly `e_store_integration` before each case. Create that schema and a schema-scoped test account, then export:

```text
TEST_MYSQL_URL=jdbc:mysql://127.0.0.1:3306/e_store_integration?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
TEST_MYSQL_USER=your_test_user
TEST_MYSQL_PASSWORD=your_test_password
```

```sh
mvn -B -Pmysql-integration clean verify
mvn -B -Plegacy-integration test
```

- The `mysql-integration` profile runs the default tests plus real MySQL checks: clean migration apply, validation, reapply, checkout rollback, decimal totals, duplicate orders, address ownership, and stock contention.
- The `legacy-integration` profile runs the older database tests and the English Cucumber scenarios with isolated fixtures.

Both profiles reject schema names other than `e_store_integration`. They are destructive: never provide production credentials.

## Browser journeys

Build first, then install the browser tooling and run the smoke runner:

```sh
python -m pip install -r scripts/requirements-browser.txt
python -m playwright install chromium
python scripts/run_browser_smoke.py
```

The runner starts and stops its own local Tomcat. Smoke tests cover CSRF and session boundaries, all four locale selections, local redirect restrictions, Swagger rendering, and guest API denial.

To include database shopping and administrator journeys:

1. Set `STORE_DATABASE_E2E=1`.
2. Point `MYSQL_CONNECTION_STRING`, `MYSQL_USER`, and `MYSQL_PASSWORD` at the disposable, migrated test schema.
3. Set `ALLOW_DEMO_CHECKOUT=true`, then repeat with `false` to verify that forged completion cannot change stock.

The runner then also runs:

- customer and administrator journeys: out-of-stock labels, review edit and delete, order cancellation, anonymous cart merge;
- hostile cases in `scripts/test_browser_hostile.py`: another customer or a guest touching someone else's review, address, or order;
- keyboard-focus, contrast, and control-naming checks in `scripts/test_browser_accessibility.py`;
- responsive checks in `scripts/test_browser_responsive.py`: eleven routes at 1440x900, 768x1024, 1024x768, 320x568, and 568x320, with screenshots in `target/responsive-screenshots`;
- password-recovery journey in `scripts/test_browser_recovery.py` (the runner points `EMAIL_OUTBOX_DIR` at a temporary folder).

These journeys add unique fixtures, so reset with the MySQL profile between independent runs.

Environment options:

- `STORE_JAVA` selects a Java executable.
- `STORE_BROWSER_CHANNEL=msedge` optionally uses an installed Edge.

## Infrastructure failure check

After packaging, run:

```sh
python scripts/run_infrastructure_failure_check.py
```

It verifies generic 500 responses with an unreachable database.

## What is verified where

| Layer | Proves | Where |
| --- | --- | --- |
| Unit and servlet tests (mocked boundaries) | Domain rules and request handling | `mvn verify` default suite |
| H2 JDBC checks | Data-access behavior without MySQL | `mvn verify` default suite |
| MySQL profile | Real migrations, transactions, concurrency | `-Pmysql-integration` |
| Legacy profile | Older database and Cucumber scenarios | `-Plegacy-integration` |
| Browser journeys | Rendered forms, sessions, redirects, real backend | `scripts/run_browser_smoke.py` |
| Contract and OpenAPI checks | Repository rules and API document validity | `test_repository_contracts.py`, `validate_openapi.py` |

Schema validation proves the OpenAPI file is valid, not that the running server matches it. Runtime checks provide that evidence.

The repository has no hosted CI workflow (see [engineering decisions](engineering-decisions.md)). Verification runs locally, and the results are recorded in [WORK_LOG.md](../WORK_LOG.md).
