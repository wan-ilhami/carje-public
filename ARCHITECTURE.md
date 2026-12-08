# Architecture

```mermaid
flowchart LR
  B[Browser] --> F[Next.js frontend]
  F -->|/api/v1 rewrite| A[NestJS API]
  A -->|tenant transaction, row-level security| P[(Postgres)]
  A --> S[(S3-compatible photo storage)]
  A --> R[(Redis, optional)]
  A --> M[Mail]
  I[Identity provider, OIDC] <--> A
  C[Calendar app] -->|ICS feed, scoped token| A
  K[Scheduler] -->|secret bearer| A
```

The browser talks to one origin. The frontend rewrites `/api/v1/*` to the backend, so the session cookie is same-site:
no CORS and no tokens in JavaScript. The frontend holds no database access and no auth logic; its API client is
generated from the backend's OpenAPI description.

## Backend: module per feature

- **controller, service, repository.** Controllers handle HTTP and role checks, services hold the rules, repositories
  are the only code that touches the database.
- **Auth.** Single sign-on through an OIDC provider (code flow with PKCE), owned by the backend. Sessions are opaque
  cookies; only a hash of the token is stored. Optional two-factor, with step-up for sensitive actions.
- **Roles.** Owner, admin, mechanic and customer. Permissions are a data table checked by one decorator; a route
  without a permission is refused by default.
- **Pure rules.** Totals, tax rounding, due status and stock sums are plain functions with unit tests.

## Tenant isolation: two walls

Every tenant table carries a workshop id. The repository layer always takes a tenant context, and Postgres row-level
security enforces the same rule: each request runs in a transaction that sets the workshop for the database, and the
application connects as a role that cannot bypass row-level security. Composite foreign keys keep related rows in the
same workshop. A bug in one wall does not leak data through the other.

## Data and money

- Hand-written SQL migrations on Postgres, queried through Drizzle.
- Money is whole sen, tax in basis points, one rounding rule for every line.
- Stock is an append-only ledger; quantity on hand is a sum, never a stored counter.
- Writes that a client may replay take an idempotency key, so a retry cannot apply twice.
- An invoice turns paid in exactly one place, which also cancels payment links larger than the new balance.

## Reminders and scheduled work

A secret-protected scheduler endpoint sends due-service reminders, renewals and report emails, and purges expired
data. A per-workshop lock stops the scheduler and a manual "send now" from overlapping, and a sent-log prevents repeat
emails. Mail goes out after the database commit, through an outbox.

## Security headers

Pages carry a per-request nonce content security policy. State-changing requests that carry the session cookie must
come from the app's own origin. Public tokens are scoped and never appear in logs.

## Quality

Vitest unit and integration tests run on a real Postgres. Playwright journeys drive the app in a browser, including
accessibility checks. Biome handles lint and format.
