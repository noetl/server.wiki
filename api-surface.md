# API surface

HTTP routes mounted by `noetl-control-plane` on `main` as of [`acc956a`](https://github.com/noetl/server/commit/acc956a8c8fffc47cbed2d4c46fb6882ba8f41b9) (2026-11-29), taken from `src/main.rs` (and `src/handlers/dsl.rs` for the DSL routes). Default bind is `${NOETL_HOST}:${NOETL_PORT}` = `0.0.0.0:8082`. Later commits through [v3.165.4](https://github.com/noetl/server/releases/tag/v3.165.4) did not add routes.

This is a route map, not a full request/response schema. Ingest shapes are on [Event envelope](event-envelope). How a run advances is on [Event-sourced execution](event-sourced-execution). Flags and ports are on [deployment-specification](deployment-specification).

Current GitHub release: [v3.165.4](https://github.com/noetl/server/releases/tag/v3.165.4) (2026-11-30, **not deployed**). Prod is still [v3.165.2](https://github.com/noetl/server/releases/tag/v3.165.2).

## Body limits

- **Execution routes** (the first table below, including the optional advance route): `64 * 1024 * 1024` bytes (`EXECUTION_ROUTES_BODY_LIMIT_BYTES`, [#594](https://github.com/noetl/server/pull/594), v3.165.2). Axum's default is 2 MB.
- **Result-store** (`PUT /api/result/{execution_id}` and `GET /api/result/resolve`) and **object-store** (`/api/internal/objects/{*key}`): also `64 * 1024 * 1024`, applied in `src/main.rs`.

## Health and metrics

| Method | Path | Notes |
| :-- | :-- | :-- |
| `GET` | `/health` | Liveness (`handlers::health_check`). |
| `GET` | `/api/health` | API health. `GET /api/health` reports `"nats":"removed"` as a constant so existing scrapers do not break on a missing key. |
| `GET` | `/api/health/ready` | Readiness (`handlers::health::readiness`). |
| `GET` | `/api/pool/status` | Pool status. |
| `GET` | `/metrics` | Prometheus scrape. **Not registered** when `NOETL_DISABLE_METRICS` is true. |

## Catalog, credentials, auth, keychain

| Method | Path |
| :-- | :-- |
| `POST` | `/api/catalog/register` |
| `POST` | `/api/catalog/register/batch` |
| `POST` | `/api/catalog/delete` |
| `POST` | `/api/catalog/list` |
| `POST` | `/api/catalog/restore` |
| `POST` | `/api/catalog/resource` |
| `GET` | `/api/catalog/{*tail}` |
| `POST` | `/api/credentials` |
| `GET` | `/api/credentials` |
| `GET` | `/api/credentials/{identifier}` |
| `DELETE` | `/api/credentials/{identifier}` |
| `GET` | `/api/credentials/{identifier}/sealed` |
| `POST` | `/api/auth/session/validate` |
| `POST` | `/api/auth/login` |
| `POST` | `/api/auth/check-playbook-access` |
| `POST` | `/api/auth/provider-session` |
| `POST` | `/api/auth/logout` |
| `GET` `POST` `DELETE` | `/api/keychain/{catalog_id}/{keychain_name}` |
| `GET` | `/api/keychain/catalog/{catalog_id}` |

`GET /api/catalog/{*tail}` is the UI schema handler (`handlers::catalog::ui_schema`); the path accepts slash-bearing catalog paths.

`POST /api/catalog/list` filters `resource_type` case-insensitively: `LOWER(kind) = $1` with the bound value lowercased (`src/db/queries/catalog.rs`, [#496](https://github.com/noetl/server/pull/496)). [#606](https://github.com/noetl/server/pull/606) adds tests that the list returns both stored spellings of a kind.

Auth `user_id` as of [v3.165.4](https://github.com/noetl/server/releases/tag/v3.165.4) ([#607](https://github.com/noetl/server/pull/607), fixes [#546](https://github.com/noetl/server/issues/546)) is an `i64`. `SELECT` / `RETURNING` uses `user_id::bigint`, so the same queries work on INT4 (prod) and INT8 / BIGSERIAL (e2e). The JSON field may be larger than `i32::MAX`.

## Execution, events, commands

Mounted together as `execution_routes` in `src/main.rs`, under the 64 MB cap.

| Method | Path | Notes |
| :-- | :-- | :-- |
| `POST` | `/api/execute` | Start an execution. Also the `await_park` entry when `NOETL_PLAYBOOK_AWAIT_PARK` is true. |
| `POST` | `/api/execute/batch` | |
| `POST` | `/api/events` | Single event ingest. |
| `POST` | `/api/events/seq` | **v3.165.0.** One tool's `call.done` + `command.completed` in one request. See [Event-sourced execution](event-sourced-execution). |
| `POST` | `/api/events/batch` | JSON worker batch, or Arrow (`application/vnd.apache.arrow.file`) when that ingest is enabled. |
| `GET` | `/api/commands/{event_id}` | Command payload for a claiming worker. |
| `POST` | `/api/commands/{event_id}/claim` | |
| `POST` | `/api/executions/{execution_id}/advance` | **Mounted only when `NOETL_SERVER_ADVANCE_API` is true** (default false). Worker-local drive: `begin` / `apply` / `abort`. |

## Executions and subscriptions

| Method | Path | Notes |
| :-- | :-- | :-- |
| `GET` | `/api/executions` | |
| `GET` | `/api/executions/{execution_id}` | |
| `GET` | `/api/executions/{execution_id}/status` | |
| `POST` | `/api/executions/{execution_id}/cancel` | |
| `GET` | `/api/executions/{execution_id}/cancellation-check` | |
| `POST` | `/api/executions/{execution_id}/finalize` | |
| `GET` | `/api/executions/{execution_id}/wait` | **Mounted only when `NOETL_EXECUTION_WAIT` is true** (default false). Long poll; `?timeout=s`. |
| `GET` `POST` | `/api/subscriptions` | |
| `POST` | `/api/subscriptions/register` | |
| `GET` | `/api/subscriptions/{id}` | |
| `POST` | `/api/subscriptions/{id}/{action}` | Lifecycle. |

## Variables, results, workers, runtime, system

| Method | Path | Notes |
| :-- | :-- | :-- |
| `GET` `POST` `DELETE` | `/api/vars/{execution_id}` | List / set / cleanup. |
| `GET` `DELETE` | `/api/vars/{execution_id}/{var_name}` | |
| `PUT` | `/api/result/{execution_id}` | 64 MB cap. |
| `GET` | `/api/result/resolve` | 64 MB cap. |
| `POST` | `/api/worker/pool/register` | |
| `DELETE` | `/api/worker/pool/deregister` | |
| `POST` | `/api/worker/pool/heartbeat` | |
| `GET` | `/api/worker/pools` | |
| `GET` | `/api/runtime/shard-info` | |
| `GET` | `/api/runtime/topology` | |
| `GET` | `/api/runtime/watch` | |
| `POST` | `/api/runtime/register` | |
| `POST` | `/api/runtime/deregister` | |
| `POST` | `/api/postgres/execute` | |
| `POST` | `/api/db/init` | |
| `GET` | `/api/db/validate` | |
| `GET` | `/api/status` | |
| `GET` | `/api/threads` | |
| `GET` | `/api/profiler/status` | |
| `POST` | `/api/profiler/memory/start` | |
| `POST` | `/api/profiler/memory/stop` | |
| `GET` | `/api/dashboard/stats` | |
| `GET` | `/api/dashboard/widgets` | |
| `GET` | `/api/replay/state` | |
| `GET` | `/api/archive/executions` | |
| `GET` | `/api/archive/executions/{execution_id}` | |

## DSL knowledge base

Mounted only when `handlers::dsl::dsl_kb_enabled()` is true (`src/main.rs`). Routes from `src/handlers/dsl.rs`:

| Method | Path | Notes |
| :-- | :-- | :-- |
| `GET` | `/api/dsl/version` | Version stamp (grammar `apiVersion`, schema digest). |
| `GET` | `/api/dsl/schema` | Playbook JSON Schema this process accepts. |
| `GET` | `/api/dsl/tools` | Tool-kind manifest under this process's gates. |
| `POST` | `/api/dsl/validate` | Dry-run registration plus `parse_playbook`. |

## EHDB, catalog-log, and admin diagnostics

These are mounted from `src/main.rs`. Several are operator/diagnostic surfaces rather than the hot worker path.

| Method | Path |
| :-- | :-- |
| `GET` | `/api/ehdb` |
| `GET` | `/api/ehdb/executions` |
| `GET` | `/api/ehdb/executions/{execution_id}` |
| `GET` | `/api/ehdb/executions/{execution_id}/events` |
| `GET` | `/api/ehdb/events` |
| `GET` | `/api/ehdb/tiers/{tier}` |
| `GET` | `/api/ehdb/object-parity/{tier}` |
| `GET` | `/api/ehdb/projection-recovery/equivalence` |
| `GET` | `/api/ehdb/projection-parity/executions/{execution_id}` |
| `GET` | `/api/ehdb/projection-fold/executions/{execution_id}` |
| `GET` | `/api/ehdb/projection-fold/determinism/{execution_id}` |
| `GET` | `/api/ehdb/projection-fold/diff/{execution_id}` |
| `GET` | `/api/ehdb/projection-recovery/{execution_id}` |
| `GET` | `/api/ehdb/projection-refold/executions/{execution_id}` |
| `GET` | `/api/ehdb/projection-parity/self-test` |
| `GET` | `/api/ehdb/parity/executions/{execution_id}` |
| `GET` | `/api/ehdb/embedded/verify/{execution_id}` |
| `POST` | `/api/ehdb/repair/executions/{execution_id}` |
| `POST` | `/api/ehdb/repair/parent-execution-id/{execution_id}` |
| `GET` | `/api/ehdb/parity/self-test` |
| `GET` | `/api/catalog-log/verify` |
| `GET` | `/api/catalog-log/coverage` |
| `POST` | `/api/catalog-log/backfill` |
| `GET` | `/api/admin/dead-data/report` |
| `POST` | `/api/admin/dead-data/rehearse` |

## Internal routes

`/api/internal/*` is gated by `NOETL_INTERNAL_API_TOKEN` (constant-time bearer compare). Absent token → 401. These should only be held by the system worker pool.

| Method | Path |
| :-- | :-- |
| `POST` | `/api/internal/projection/advance` |
| `POST` | `/api/internal/events/materialize` |
| `POST` | `/api/internal/events/project` |
| `GET` | `/api/internal/chain/invariant` |
| `POST` `GET` | `/api/internal/events/dead-letter` |
| `POST` | `/api/internal/cross-region/resolve` |
| `POST` | `/api/internal/wallet/rotate-kek` |
| `GET` | `/api/internal/wallet/key-status` |
| `GET` | `/api/internal/secret-audit` |
| `POST` | `/api/internal/container-callback/{execution_id}/{step}` |
| `POST` | `/api/internal/outbox/claim` |
| `POST` | `/api/internal/outbox/mark-published` |
| `POST` | `/api/internal/outbox/mark-failed` |
| `GET` | `/api/internal/outbox/pending-count` |
| `POST` | `/api/internal/cleanup/purge` |
| `POST` `GET` | `/api/internal/plugins/{*path}` |
| `PUT` `GET` | `/api/internal/objects/{*key}` |
| `POST` | `/api/internal/registry/register` |
| `GET` | `/api/internal/registry/list` |
| `GET` | `/api/internal/registry/resolve` |
| `GET` | `/api/internal/cells` |
| `POST` | `/api/internal/result-tier/gc` |
| `POST` | `/api/internal/sink-state/mark` |
| `POST` | `/api/internal/sink-state/confirm` |
| `POST` | `/api/internal/sink-state/release` |
| `GET` | `/api/internal/ingress/{listener}` |

## Other routers merged in `build_router`

These are assembled in `src/main.rs` and may be absent depending on config or feature gates. This page does not invent their paths when they are built behind a `if let Some(...)` and the concrete paths live in another module:

- **Instance / catalog-peer / catalog-remote** routes (signed instance envelopes; `/api/catalog/locate` and `/api/catalog/remote/calls/{id}` are mentioned in comments next to those merges).
- **Embedded ehgraph** routes, nested at `noetl_server::ehgraph_embedded::MOUNT` when that feature is on (`NOETL_EHGRAPH_EMBEDDED=true` is documented in `Cargo.toml` as the enable flag; default off).

## See also

- [Event-sourced execution](event-sourced-execution)
- [Event envelope](event-envelope)
- [deployment-specification](deployment-specification)
- [dsl-artifacts](dsl-artifacts)
