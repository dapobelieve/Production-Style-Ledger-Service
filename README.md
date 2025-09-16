# Senior Golang Take-Home Assessment (Production-Style Ledger Service)

> Timebox: Aim for 8–12 hours. Prioritize correctness, clarity, and completeness. If you de-scope anything, document it in the README.

## Goal
Build a **production-style ledger microservice** in Go. Record **double-entry transactions**, expose a **REST API**, persist to **PostgreSQL**, run **background jobs** with **Redis + Asynq**, support **full-text search** via **Typesense**, and include **observability** (health/readiness, metrics/traces, structured logs). Provide a good DX via **Docker/Compose** and a **Makefile**. Add a small **CLI** for ops tasks.

---

## Functional Scope

### 1) Accounts
- `POST /accounts` → create `{name, currency (ISO 4217), metadata}`.
- `GET /accounts/{id}` → details incl. **computed balance**.
- `GET /accounts` → list with basic filters (currency, name contains, pagination).

### 2) Double-Entry Transactions
- `POST /transactions` with `reference`, optional `metadata`, and **legs**: `[{account_id, amount, direction: debit|credit}]`.
- Validate **sum(debits) == sum(credits)** **in the same currency**.
- Use **decimal** arithmetic (no floats).
- Persist immutable journal rows.
- **Idempotency**: support `Idempotency-Key` header for safe retries.
- `GET /transactions/{id}` and `GET /transactions` (filters: account, reference contains, date range, pagination).

### 3) Balances & Snapshots
- `GET /accounts/{id}/balance?at=ISO8601` → point-in-time balance.
- Background job (daily): compute `balance_snapshots(account_id, as_of, amount)`.

### 4) Search
- Index **accounts** and **transactions** in **Typesense**.
- `GET /search?q=...` → search across account names, transaction reference, and metadata.

### 5) Webhooks
- Register webhooks for `transaction.created`.
- On creation, enqueue delivery:
  - **HMAC-sign** payloads.
  - **Retry with exponential backoff**; dead-letter after N attempts.
  - Include **idempotency key**.

### 6) Security & QoS
- **API key auth** via header (e.g., `X-API-Key`).
- **Rate limiting** per API key.
- Request validation + consistent error schema.

---

## Non-Functional Requirements

**Tech (suggested):**  
Gin (or equivalent), PostgreSQL (+ SQL migrations), Redis + **Asynq**, **Typesense** (official Go client), `shopspring/decimal`, env-driven config (envconfig/viper), structured logs (logrus/zerolog), **OpenTelemetry** traces/metrics, CLI (Cobra or flags).

**CLI commands:**  
`ledger migrate`, `ledger seed` (optional), `ledger serve`, `ledger worker`.

**Docker & Makefile:**  
- Multi-stage **Dockerfile**.  
- **docker-compose.yml** with service, Postgres, Redis, Typesense.  
- **Makefile** targets: `build`, `test`, `migrate`, `serve`, `worker`, `compose-up`, `compose-down` (+ `lint` optional).

**Testing:**  
Unit tests: double-entry invariant, decimal math, idempotent create, webhook HMAC.  
Integration: at least one handler path with a test DB (or compose).

---

## Minimal Data Model (suggested)

```
accounts(id UUID PK, name, currency, metadata JSONB, created_at)
transactions(id UUID PK, reference, metadata JSONB, created_at)
transaction_legs(id, transaction_id FK, account_id FK, amount DECIMAL, direction ENUM[debit,credit])
balance_snapshots(account_id, as_of TIMESTAMP, amount DECIMAL, PRIMARY KEY (account_id, as_of))
webhooks(id, url, hmac_secret, owner_id, created_at)
api_keys(id, token_hash, owner, rate_limit_rps, created_at)
```

> Use DB transactions to post a transaction atomically. Consider row-level locks when computing/updating balances.

---

## Quickstart

1. Copy `.env.example` → `.env` and adjust if needed.  
2. `make compose-up` to start Postgres/Redis/Typesense (and API if you wire it).  
3. `make migrate` then `make serve` (and `make worker` for background jobs).  
4. `make test` to run tests.

---

## How to Submit

1. Work in this private repo created for you. **Don’t** fork publicly.  
2. Keep secrets out of source; use `.env.example`.  
3. Ensure these work:  
   - `make build` · `make test` · `make compose-up` · `make compose-down`  
4. Submit by tagging a release:
   ```bash
   git tag v1.0-submission && git push origin v1.0-submission
   ```
5. Complete the short form we shared (repo URL, tag, time spent, notes).

**Resubmits:** push a new tag, e.g. `v1.1-submission`, and update the form.

---

## Evaluation Rubric

| Area | What Great Looks Like | Weight |
|---|---|---|
| **Correctness** | Double-entry enforced; atomic posting; accurate balances/snapshots; idempotent create; reliable webhooks | 30% |
| **Code Quality** | Idiomatic Go, clear packages, small focused funcs, good errors/logs, context/timeouts | 20% |
| **Operational Maturity** | Compose runs cleanly; Make targets work; migrations reliable; env config; sensible Dockerfile | 15% |
| **Observability & Resilience** | Health/ready; traces/metrics; structured logs; retries/backoff; dead-letter; rate limits | 15% |
| **Search & Webhooks** | Useful Typesense indexing/query; HMAC webhooks; idempotent delivery; backoff | 10% |
| **Testing** | Solid unit tests + ≥1 integration path | 10% |

**Bonus (not required):** RBAC/multi-tenant isolation, OpenAPI/Swagger, CI config, minimal k8s manifests.
