# e-store

A Java storefront with a searchable catalog, customer accounts, saved addresses, favorites, reviews, carts, and demonstration checkout. Administrators manage products and stock.

Built with Java 8, Servlet 3.1 and JSP, Maven (WAR packaging), MySQL 8.4, and Flyway 9.

> **Status: local development project.** Checkout records orders and reduces stock, but charges no money and arranges no delivery. Password-reset emails are written to files, not sent. Read [docs/non-production-readiness.md](docs/non-production-readiness.md) before any real use.

## Features

- **Catalog:** paged storefront with 500+ synthetic development products; out-of-stock items stay visible and marked unavailable.
- **Accounts:** registration, sign-in, password reset by email (demo outbox), saved addresses.
- **Shopping:** carts that survive sign-in, demonstration checkout, order history, cancellation before shipment.
- **Reviews and favorites:** write, edit, and delete your own reviews; mark favorite products.
- **Administration:** product and stock management.
- **Languages:** English, Brazilian Portuguese, Spanish, and European Portuguese, switchable in the header.
- **API:** JSON endpoints documented with OpenAPI and Swagger UI.

## Quick start

You need Docker Engine with Compose v2, or Docker Desktop. From a POSIX shell at the repository root (on Windows, use Git Bash or WSL with Docker integration):

```sh
sh scripts/start.sh
```

The first start downloads dependencies and takes several minutes. Later starts are faster. When the store is ready, the script prints a banner with the address, by default **[http://localhost:8181](http://localhost:8181)**. Swagger UI is at `/swagger/`.

The script creates `.env` from `.env.example` if needed. Compose waits for MySQL, applies migrations and development fixtures, builds the WAR without running tests, and starts Tomcat.

Stop the stack with `docker compose down`. To reset the database and start fresh, run `docker compose down -v`; this also deletes the Maven cache volume.

### Local accounts

| Account | Password | Role |
| --- | --- | --- |
| `admin@example.test` | `development-password` | Administrator |
| `customer@example.test` | `development-password` | Customer |

These are synthetic fixtures with PBKDF2 password hashes.

### Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `MVN_PORT` | `8181` | Published port for the store |
| `MYSQL_PORT` | `3316` | Published MySQL port (chosen to avoid a MySQL already on 3306) |
| `ALLOW_DEMO_CHECKOUT` | `true` under Compose | Enables demonstration checkout; `false` disables completion |

Change ports in `.env` or in the shell if they are occupied. The passwords in `.env.example` are local development defaults; use independent secrets for any other environment.

Password-reset emails are written to `./outbox` (git-ignored). Open the newest file to find the reset link.

Useful commands:

```sh
docker compose logs -f app database
docker compose run --rm migrate validate
```

## Running on the host

To run the Java application outside Compose, install Java 8, Maven 3.9.9, MySQL 8.4.13, and Flyway 9.22.3. Migrate an empty schema with `database/migrations` (and optionally `database/dev-seeds`), then set the database variables. For example:

```text
MYSQL_CONNECTION_STRING=jdbc:mysql://127.0.0.1:3316/e_store?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
MYSQL_USER=...
MYSQL_PASSWORD=...
```

`.env.local` is a sample host configuration: copy it to `.env` and adjust it. Environment variables take precedence. Then:

```sh
mvn -B clean verify
java -jar target/dependency/webapp-runner.jar --port 8181 target/e-store-1.0.1.war
```

Host launches disable demonstration checkout unless `ALLOW_DEMO_CHECKOUT=true` is set. Windows maintainers can run `python scripts/bootstrap-local-tools.py` to download portable Java and Maven into the ignored `.local-tools/` folder; it does not install MySQL or Docker.

Before adopting data that matters, read [database/README.md](database/README.md).

## Running the tests

```sh
sh scripts/test.sh              # quick: unit, contracts, OpenAPI
sh scripts/test.sh all          # everything, including MySQL and browser suites
```

The runner prints a pass/fail summary and exits non-zero on any failure or skipped suite. Database suites need Docker or an explicit test schema, and browser suites need Playwright.

Each suite, its setup, and what it proves are described in [docs/testing.md](docs/testing.md). Passing default tests does not establish full coverage; the latest measured results are recorded in [WORK_LOG.md](WORK_LOG.md).

## Project layout

| Location | Responsibility |
| --- | --- |
| `src/main/java/.../core` | Business rules, service interfaces, DTOs. No HTTP, JDBC, or framework imports. |
| `src/main/java/.../application` | Composition root, servlets, security, API mapping |
| `src/main/java/.../infrastructure` | JDBC repositories, connection factory, formatting adapters |
| `src/main/webapp` | JSP pages, static assets, Swagger contract |
| `src/test` | Unit, H2 and MySQL integration, and Cucumber tests |
| `database` | Versioned migrations and optional development seeds |
| `scripts` | Startup, test runner, repository and OpenAPI checks, browser runner |
| `specs` | Behavior specifications, one file per area |
| `docs` | Testing guide, engineering decisions, non-production readiness |

## API

Open Swagger UI at `/swagger/` after startup. The OpenAPI 3.0.3 contract is served at `/swagger/openapi.json`. To call protected endpoints from Swagger UI, sign in at `/account` in the same browser; listing accounts requires an administrator. JSON uses English property names and never includes passwords.

Details are in [specs/api.md](specs/api.md).

## Documentation

| Document | Contents |
| --- | --- |
| [specs/](specs/README.md) | Expected behavior by area: catalog, accounts, cart and checkout, persistence, localization, operations |
| [docs/engineering-decisions.md](docs/engineering-decisions.md) | Why the main technical and product choices were made, and their costs |
| [docs/testing.md](docs/testing.md) | How to run each test suite and what it proves |
| [docs/non-production-readiness.md](docs/non-production-readiness.md) | What must change before real use |
| [TODO.md](TODO.md) | Backlog: completed work with evidence, and open items |
| [WORK_LOG.md](WORK_LOG.md) | Latest verified checkpoint and resume commands |
| [database/README.md](database/README.md) | Migration rules and adopting existing data |
| [AGENTS.md](AGENTS.md) | Contribution rules for all contributors and coding assistants |

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Slow startup or loading page at [http://localhost:8181](http://localhost:8181) | The first build downloads dependencies (5–10 minutes). Watch `docker compose logs -f app`. Check Docker memory and disk. |
| Port already allocated | Change `MYSQL_PORT` or `MVN_PORT` in `.env`, run `docker compose down`, and start again. |
| `UnknownHostException: database` from `migrate` | Stale containers or network from an earlier failed start. Run `docker compose down`, then start again. |
| Database connection refused on the host | Confirm the published MySQL port, the JDBC host (`127.0.0.1` on the host, `database` inside Compose), the schema, and the environment variables. |
| Flyway refuses an existing schema | Follow the adoption procedure in `database/README.md`. Do not enable automatic baselining for unknown data. |
| HTTP 403 after logout or session expiry on a form | Reload the form to get a token for the current session. |
| Checkout completion unavailable | Host launches need `ALLOW_DEMO_CHECKOUT=true`. Demo mode does not integrate payments. |
| Browser executable missing | Run the Playwright install command in [docs/testing.md](docs/testing.md), or select an installed browser channel. |

## AI-assisted development

This repository is also a place to practice AI-assisted engineering. [AGENTS.md](AGENTS.md) holds the shared rules that every coding assistant follows. Assistant entry points are [CLAUDE.md](CLAUDE.md), [.github/copilot-instructions.md](.github/copilot-instructions.md), and `.agents/` and `.claude/` skill folders. The shared skills and review roles are in [agents/](agents/README.md).
