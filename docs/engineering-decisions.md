# Engineering decisions

This document records the main technical and product choices of the e-store, why they were made, and what they cost. Use it when you wonder "why is it like this?" before proposing a change.

Decision IDs such as `1B` or `14B` are the project owner's decision labels, as cited in [TODO.md](../TODO.md) and [specs/](../specs/README.md). The full owner log is not yet in this repository (it is an open item in TODO.md). Each entry below states the resulting behavior, so it stays understandable without that log.

## Runtime and architecture

### Java 8, Servlet 3.1, and JSP stay for now (14B)

- **Decision:** keep the original Java 8 / Servlet 3.1 / JSP runtime on webapp-runner (Tomcat).
- **Why:** the codebase predates this refactor. Changing the runtime is a separate, tested change that needs a defined production target.
- **Cost:** the stack lacks newer language features and runtime support. Replacing it is an open item in [TODO.md](../TODO.md).

### Layered code with injected dependencies

- **Decision:** the `core` package holds rules and service interfaces with no HTTP, JDBC, or framework imports. `application` holds servlets and the composition root. `infrastructure` holds JDBC repositories and adapters.
- **Why:** rules can be tested without a database or server, and persistence can change without touching business logic.
- **Enforced by:** repository contract tests that fail when `core` imports infrastructure or HTTP code.

### Money uses `BigDecimal` (13B)

- **Decision:** monetary values are `BigDecimal` end to end. Prices round half-up to two decimal places before persistence and must fit `DECIMAL(11,2)`.
- **Why:** floating-point arithmetic cannot represent cents exactly.

### Explicit row mapping, not map-backed DTOs

- **Decision:** database rows map to typed DTOs through `RowMapper` in `infrastructure`. `core` does not accept `Map<String, Object>`.
- **Why:** type errors surface at compile time, and a contract test forbids the map-based style from returning.

## Data

### Schema changes only through versioned migrations (3A)

- **Decision:** tables, views, routines, reference data, and optional development seeds are Flyway migrations. Applied migrations are never edited. The application never restores a SQL dump at startup.
- **Why:** every environment can be rebuilt and checked the same way.
- **Consequence:** production data starts fresh from migrations. Legacy or unknown databases are not adopted automatically; see [database/README.md](../database/README.md).

### Order lines are snapshots (8A)

- **Decision:** `sale_lines` stores the product name, unit price, and quantity at checkout. Later product edits or deletions do not change order history.

### Cart edits cannot change a placed order (checkout consistency)

- **Decision:** checkout locks the cart and its lines, then writes order lines, totals, payment amount, and stock deduction from one locked read.
- **Why:** concurrent cart edits must not produce an order that differs from what the customer paid for.

### Address snapshots on payments and deliveries (6)

- **Decision:** the payment and delivery records keep an address snapshot (migration V11), so an order does not change when a saved address is edited.

## Commerce behavior

### Checkout is demonstration-only (6)

- **Decision:** completing checkout records an order and reduces stock, but charges no money and arranges no delivery. It is enabled only when `ALLOW_DEMO_CHECKOUT=true`. Compose sets this for local use; host launches default to disabled.
- **Why:** the store must run without real payment or shipping vendors.

### Payment, delivery, and email are generic ports (6, 4A)

- **Decision:** `IPaymentGateway`, `IDeliveryGateway`, and `IEmailSender` are interfaces with demo adapters only. No real vendor is chosen.
- **Why:** the project owner chose no real vendors for now and wants a clear path to production.
- **Consequence:** [docs/non-production-readiness.md](non-production-readiness.md) lists what must change before real use. A contract test fails if an adapter is missing from that list.

### Customers may cancel before shipment (7B)

- **Decision:** a customer can cancel an order before its status is `SHIPPED`. The cancellation restores stock. It uses a POST-only action.
- **Consequence:** no refund exists until a real payment adapter exists.

### Stock shown to customers is availability only (1B)

- **Decision:** anonymous and customer callers see whether a product is available. Administrators see the exact quantity. The single-product API uses the `PublicProduct` schema for non-administrators.
- **Why:** the owner decided that exact quantities are for administrators only.

### Out-of-stock products stay visible (2A)

- **Decision:** the storefront lists out-of-stock products marked "Out of stock," and the product page disables add-to-cart. The featured home list shows in-stock products only.

### Storefront paging (9C)

- **Decision:** 20 items per page by default. An optional `pageSize` from 1 to 100 is accepted; other values fall back to the default.

### Anonymous carts (2A, 5C)

- **Decision:** a guest cart stays in the session, merges into the account cart on sign-in, and expires after 30 days without activity.
- **Consequence:** a cart is not recoverable across browsers or sessions unless a signed token is added later.

### Reviews can be edited and deleted by their author (10C)

- **Decision:** customers can edit and delete their own reviews. Other customers and guests cannot.

## Accounts and security

### Password rule: at least 8 characters (11A)

- **Decision:** passwords set on account creation or replacement need at least 8 characters. No other composition rules apply. Existing hashes are not re-checked.

### Password storage and sessions

- **Decision:** PBKDF2 password hashes; legacy hashes are upgraded at sign-in; sessions rotate at sign-in; the remember-me feature stores the email only, never a password.

### Password recovery uses one-time hashed tokens (4A)

- **Decision:** a reset token is single-use and stored hashed. The demo email adapter writes files to an outbox folder; nothing is sent.

### Browser mutations are POST-only and CSRF-protected

- **Decision:** every state-changing browser action uses POST with a session-bound CSRF token. Redirects after sign-in are restricted to known local destinations.

## Delivery and operations

### Local-only deployment (12C)

- **Decision:** the project runs locally with Docker Compose or as a developer-run WAR. No production target is defined yet.
- **Still required before production:** a supported runtime lifecycle, observability, backups, secret management, and retention.

### No hosted CI workflow

- **Decision:** the GitHub Actions workflow was removed at the project owner's request. Verification is run locally and recorded in [WORK_LOG.md](../WORK_LOG.md).
- **Consequence:** a green build on a developer machine is the only evidence; CI would add an independent check.

### Local secrets are development defaults

- **Decision:** the sample passwords in `.env.example` are for local development only. Any other environment needs independent secrets.

## Code and test standards

These rules are applied to every change, by people and by AI coding assistants. The full rules are in [AGENTS.md](../AGENTS.md).

- **English names and text.** Identifiers, comments, logs, errors, and endpoints are English. Portuguese and Spanish appear only in translation bundles and deliberate locale fixtures.
- **Files under 300 lines.** Split by responsibility when a file grows past this.
- **SOLID and Clean Architecture, simple code.** Avoid speculative abstractions. Code should be readable by a junior developer.
- **Meaningful tests only.** Each test must prove behavior or an important invariant and catch a plausible defect. Tests that only assert mock setup, trivial getters, or object existence are rejected.
- **Honest reporting.** Unrun suites, missing tools, and unmeasured coverage are reported as such. No test is skipped or weakened to get a green result.
- **OpenAPI kept current.** Any change to routes, inputs, JSON responses, validation, authentication, or errors updates `src/main/webapp/swagger/` in the same change.

## Changing a decision

1. Read the entry and the spec it cites.
2. Propose the change with the cost and the affected specs, tests, and migrations.
3. Update this document, the specs, and TODO.md in the same change.
