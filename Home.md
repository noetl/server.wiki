# noetl-server

> **NATS is fully removed from noetl-server (2026-08-01).** No NATS client,
> publisher or KV; commands and events ride the EHDB bus. See
> [deployment-specification](deployment-specification) and
> [noetl/ai-meta#220](https://github.com/noetl/ai-meta/issues/220).
>
> **Scope: the internal bus.** NoETL's own command bus, event bus and KV store
> no longer speak NATS. This says nothing about the **`nats` tool kind**, which
> is a supported user-facing integration for business-logic data and messaging
> against the *user's own* broker — one of several such kinds alongside
> `postgres`, `duckdb`, `http` and the object stores. It runs in the worker from
> the separate `noetl-tools` crate and was untouched by this removal. EHDB is
> internal transient infrastructure and is never exposed as a user store.

## Current release

Latest GitHub release: **[v3.165.4](https://github.com/noetl/server/releases/tag/v3.165.4)** (published 2026-11-30, 9:51 AM PT). Image: `ghcr.io/noetl/server:3.165.4`. **Not deployed.** Prod is still **[v3.165.2](https://github.com/noetl/server/releases/tag/v3.165.2)** (published 2026-11-18, 2:38 PM PST; last called out as serving on 2026-11-22).

Released 2026-11-30, not on prod:

- **[v3.165.3](https://github.com/noetl/server/releases/tag/v3.165.3)** ([#597](https://github.com/noetl/server/pull/597)): empty `NOETL_*` values are treated as unset for that field only, so a blank var no longer makes config parsing fail and fall back to all defaults. A value that is present but malformed is a fatal startup error that names the variable (ERROR, then exit), not a WARN plus `AppConfig::default()`. This is the fix for the 2026-11-16 outage triggered by `NOETL_EVENT_PUBLISH_BATCH=''`. [#606](https://github.com/noetl/server/pull/606) (`test:`, catalog/list kind spellings) is in this range and does not cut a version.
- **v3.165.4** ([#607](https://github.com/noetl/server/pull/607), fixes [#546](https://github.com/noetl/server/issues/546)): auth `user_id` is decoded and bound as `i64`. Queries use `user_id::bigint`, so both INT4 (prod) and INT8 / BIGSERIAL (e2e) columns work. The matching gateway change is [gateway#70](https://github.com/noetl/gateway/pull/70) / [v3.22.2](https://github.com/noetl/gateway/releases/tag/v3.22.2).

Mid-November additions, documented from `src/config/app.rs` and `src/main.rs`:

- `NOETL_POOL_ROUTES`, `NOETL_EVENT_PUBLISH_BATCH`
- local-drive sweeper (`NOETL_LOCAL_DRIVE_SWEEP` and related flags; active only with `NOETL_SERVER_ADVANCE_API`)
- `POST /api/events/seq` (v3.165.0)
- 64 MB body cap on the execution routes (v3.165.2, #594)

See [Event-sourced execution](event-sourced-execution), [API surface](api-surface), and [deployment-specification](deployment-specification) (including the post-#605 release-image flow: amd64 from GitHub Actions, arm64 on the Mac Studio, `assemble-multiarch-manifest`, `:latest` only after the manifest).

The async Rust **control plane** for distributed NoETL orchestration.  Axum + sqlx + PostgreSQL + the EHDB bus.

## What this crate is

The Rust port of the NoETL control plane (the Python implementation lives in [noetl/noetl][noetl] under `noetl/server/`).  Both implement the same external contract — same HTTP routes, same event-log table layout — so a deployment can flip between them. Command and event transport on this binary is the EHDB bus, not NATS.

`noetl-server` is responsible for:

- **Workflow orchestration** — execute playbooks; derive workflow state by replaying events.
- **Catalog management** — register + retrieve playbooks, tools, resources.
- **Credential management** — encrypted credential storage at rest; decryption on resolve.
- **Event processing** — ingest worker events; emit command notifications on the EHDB bus.
- **Execution management** — track + manage playbook executions.

Its primary consumers:

- The [Rust noetl-worker][worker] is notified of commands via the EHDB bus, fetches command details via the server's HTTP API, and emits events back to the server.
- The [Python orchestrator][noetl] (when running side-by-side during migration) operates on the same event log.
- [noetl/gateway][gateway] forwards external requests to this server's HTTP API.

## Architecture

Event-sourced.  All state derives from events stored in PostgreSQL:

```
worker / CLI                  noetl-server                 PostgreSQL
    │                              │                            │
    ├── POST /api/events ──────────┤                            │
    │                              ├── INSERT into noetl.event ─►
    │                              │                            │
    │                              ├── orchestrator evaluates ──┤
    │                              │                            │
    │                              ├── INSERT noetl.command ────►
    │                              │                            │
EHDB command bus ◄────────────────┘                            │
    │                                                            │
    └── notification ──────────────► worker claims               │
                                          │                      │
                                          ├── GET /api/commands/<id> ◄─┘
```

## Module layout

| Module | Purpose |
|---|---|
| [`config`][src-config] | Environment + DB configuration. |
| [`db`][src-db] | sqlx pool + models (`noetl.event` + `noetl.command` + `noetl.execution` tables). |
| [`error`][src-error] | Custom error enum with Axum `IntoResponse` integration. |
| [`handlers::events`][src-events] | `POST /api/events` (and `/api/events/seq`) — ingests worker events; appends to event log; emits notifications on the EHDB bus. |
| [`handlers::commands`][src-commands] | `GET /api/commands/<id>` — returns full command details to a claiming worker. |
| [`handlers::catalog`][src-catalog] | Playbook / tool / resource catalog routes. |
| [`handlers::credentials`][src-creds] | Encrypted credential CRUD; integrates with [`crypto`][src-crypto]. |
| [`handlers::executions`][src-execs] | Execution tracking; replays events to project state. |
| [`handlers::variables`][src-vars] | `GET/POST /api/vars/<execution_id>/<name>` — per-execution variable storage. |
| [`handlers::keychain`][src-keychain] | Keychain integration for credential aliases. |
| [`handlers::runtime`][src-runtime] | Runtime capability metadata (`/api/runtime/...`). |
| [`handlers::dashboard`][src-dash] | Dashboard / health / system info. |
| [`engine::commands`][src-eng-cmd] | Command generation from events. |
| [`engine::evaluator`][src-eng-eval] | Case / when / then evaluation (server-side). |
| [`engine::orchestrator`][src-eng-orch] | Drives execution forward in response to events. |
| [`engine::state`][src-eng-state] | Event-log projection helpers. |
| [`nats`][src-nats] | JetStream publisher for command notifications. |
| [`playbook`][src-playbook] | Playbook parser + types. |
| [`crypto`][src-crypto] | Credential encryption at rest. |

## Pages

- **[Event envelope](https://github.com/noetl/server/wiki/event-envelope)** — wire format for `POST /api/events`; the four-shape divergence currently in flight (server `EventRequest` ↔ Python `EventEmitRequest` ↔ worker `WorkerEvent` ↔ executor `ExecutorEvent`); reconciliation tracked on [noetl/ai-meta#30](https://github.com/noetl/ai-meta/issues/30).
- **[Event-sourced execution](https://github.com/noetl/server/wiki/event-sourced-execution)** — how events drive state and produce command notifications.
- **[API surface](https://github.com/noetl/server/wiki/api-surface)** — full HTTP route inventory (`/api/events`, `/api/commands`, `/api/catalog`, `/api/credentials`, `/api/executions`, `/api/vars`, `/api/keychain`, `/api/runtime`).
- **[Runtime shape (compiled + plug-in ring)](https://github.com/noetl/server/wiki/runtime-shape)** — **proposed.** The four-binary crate layout (`server` / `publisher` / `projector` / `system_pool`), the compiled-core vs WASM-plug-in split, the system worker pool, and the sequencing for the full Python → Rust migration. Tracked under [noetl/ai-meta#45](https://github.com/noetl/ai-meta/issues/45) + [noetl/ai-meta#46](https://github.com/noetl/ai-meta/issues/46).
- **[Sharding design (Phase F)](https://github.com/noetl/server/wiki/sharding-design)** — Phase F of [noetl/ai-meta#49](https://github.com/noetl/ai-meta/issues/49).  Natural shard boundary is the execution; `hash(execution_id) % N` on the full snowflake; gateway-aware routing for F; single-master cluster-wide tables.  R1 (design + endpoint inventory codification) shipped via [noetl/server#40](https://github.com/noetl/server/issues/40).
- **[Cursor / claim loop mode](https://github.com/noetl/server/wiki/cursor-loop-mode)** — `loop.spec.mode: cursor` orchestrator semantics: entry → claim → fan-out body per row → re-claim → drain; `LoopMode::Cursor`, `CursorClaim`, `FrameSpec`; the `output` namespace for arc `when:` / step `set:`; difference from sequential/parallel loops and from the Python frame-leasing model.  Added in v3.8.0 ([noetl/server#196](https://github.com/noetl/server/pull/196)); validated via the full PFT flow (noetl/ai-meta#100).
- **[Deployment specification](https://github.com/noetl/server/wiki/deployment-specification)** — durable reference for deploying noetl-server: runtime contract, resource sizing, ports, health probes, full env-var catalogue with rationale, secrets handling, observability, kind-validation procedure.  Updated in lockstep with code per `wiki-maintenance.md`.

## Relationship to the Python control plane

Both implementations exist concurrently.  Python lives in [noetl/noetl][noetl-server-path]; Rust is this crate.  Migration plan:

1. **Today**: Python serves prod; Rust serves dev / local-kind validation.
2. **R-1.3 → R-2**: feature-parity sweep; same event-log table, same NATS subjects, same external API.
3. **Eventually**: deprecate the Python path once Rust has parity + sufficient cluster runtime.

The migration cadence is driven by the broader [Appendix H roadmap](https://noetl.dev/docs/architecture/noetl_global_hybrid_cloud_grid_distributed_architecture_blueprint#h-rust-migration-path-and-unified-executor-roadmap).

## Distribution channels

- **Crates.io**: [`noetl-server`][crate]
- **Container image**: GHCR/GCR (recommended primary runtime channel)
- **Cloud Build**: for image builds + GKE deploy

## Related

- [noetl/cli wiki — executor-crate-architecture](https://github.com/noetl/cli/wiki/executor-crate-architecture) — shared execution core both CLI + worker depend on.
- [noetl/worker wiki](https://github.com/noetl/worker/wiki) — NATS pull consumer that emits events here.
- [noetl/tools wiki](https://github.com/noetl/tools/wiki) — tool registry both worker + CLI dispatch through.
- [noetl/noetl wiki](https://github.com/noetl/noetl/wiki) — Python implementation (twin of this crate during migration).
- [noetl/ops wiki](https://github.com/noetl/ops/wiki) — Helm + manifests for deploying this server.
- [§ H — Rust migration roadmap](https://noetl.dev/docs/architecture/noetl_global_hybrid_cloud_grid_distributed_architecture_blueprint#h-rust-migration-path-and-unified-executor-roadmap)

[noetl]: https://github.com/noetl/noetl
[noetl-server-path]: https://github.com/noetl/noetl/tree/main/noetl/server
[worker]: https://github.com/noetl/worker
[gateway]: https://github.com/noetl/gateway
[crate]: https://crates.io/crates/noetl-server
[src-config]: https://github.com/noetl/server/tree/main/src/config
[src-db]: https://github.com/noetl/server/tree/main/src/db
[src-error]: https://github.com/noetl/server/blob/main/src/error.rs
[src-events]: https://github.com/noetl/server/blob/main/src/handlers/events.rs
[src-commands]: https://github.com/noetl/server/blob/main/src/handlers/mod.rs
[src-catalog]: https://github.com/noetl/server/blob/main/src/handlers/catalog.rs
[src-creds]: https://github.com/noetl/server/blob/main/src/handlers/credentials.rs
[src-execs]: https://github.com/noetl/server/blob/main/src/handlers/executions.rs
[src-vars]: https://github.com/noetl/server/blob/main/src/handlers/variables.rs
[src-keychain]: https://github.com/noetl/server/blob/main/src/handlers/keychain.rs
[src-runtime]: https://github.com/noetl/server/blob/main/src/handlers/runtime.rs
[src-dash]: https://github.com/noetl/server/blob/main/src/handlers/dashboard.rs
[src-eng-cmd]: https://github.com/noetl/server/blob/main/src/engine/commands.rs
[src-eng-eval]: https://github.com/noetl/server/blob/main/src/engine/evaluator.rs
[src-eng-orch]: https://github.com/noetl/server/blob/main/src/engine/orchestrator.rs
[src-eng-state]: https://github.com/noetl/server/blob/main/src/engine/state.rs
[src-nats]: https://github.com/noetl/server/tree/main/src/nats
[src-playbook]: https://github.com/noetl/server/tree/main/src/playbook
[src-crypto]: https://github.com/noetl/server/tree/main/src/crypto
- [Sharding and Owner Routing](Sharding-And-Owner-Routing) — the partition table, and why a failed forward is a 503 (noetl/ai-meta#332)
- [Embedded EHDB Shadow](Embedded-EHDB-Shadow) — the in-process engine, default-off, serving nothing (noetl/ai-meta#332 step 5)
- [The execution-partitioned chain store on the read path](execution-chain-store) — how the advance decision is made off the chain store, the guards, and why a behind snapshot is staleness rather than conflict.
- [Reconcile give-up](reconcile-give-up) — the cap that bounds re-driving, the guards that keep it live, and how to tell whether it is firing (noetl/ai-meta#315)
- [Static guards](static-guards) — what each source-scanning `#[test]` prevents, and the two scanning hazards (`split("#[cfg(test)]")` truncation, vacuous filters) that have produced false passes (noetl/ai-meta#361)

- [Runtime registry (D8)](runtime-registry)
- [Event-log retention + archival](event-log-retention-archival)
- [Off-box replication + the unsealed tail](off-box-replication-and-sealing)
- [Catalog refuses secret material](catalog-secret-material)
- [Content-addressed catalog and execution pinning](Content-Addressed-Catalog) (noetl/ai-meta#548, flag-gated off)
- [DSL artifacts and the resource model](dsl-artifacts) (schema, manifest, `resource-model.json`; drift-guarded; noetl/ai-meta#552)
