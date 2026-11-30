# Event-sourced execution

How noetl-server advances a playbook run. Written from `main` as of [`acc956a`](https://github.com/noetl/server/commit/acc956a8c8fffc47cbed2d4c46fb6882ba8f41b9) (2026-11-29). The current GitHub release is [v3.165.2](https://github.com/noetl/server/releases/tag/v3.165.2) (2026-11-18, 2:38 PM PST). `main` is 9 commits ahead of that tag; those commits are `test` / `style` / `ci` only.

The wire shape of a single ingested event is on [Event envelope](event-envelope). HTTP routes are on [API surface](api-surface). Flags and defaults are on [deployment-specification](deployment-specification).

## The loop

Execution state is derived from events stored in PostgreSQL (`noetl.event`). A typical hop:

1. A caller starts a run with `POST /api/execute` (or `POST /api/execute/batch`).
2. The server appends events and issues commands (`noetl.command`).
3. Command notifications are published on the **EHDB command bus** (NATS was removed from this binary on 2026-08-01; see the banner on [Home](Home) and [deployment-specification](deployment-specification)).
4. A worker claims a command (`POST /api/commands/{event_id}/claim`, then `GET /api/commands/{event_id}`), runs the step, and posts the result back as events.
5. The orchestrator evaluates the new log and may issue the next command. The cycle repeats until the execution is terminal.

```
worker / CLI                  noetl-server                 PostgreSQL
    │                              │                            │
    ├── POST /api/events ──────────┤                            │
    │   or /api/events/seq         ├── INSERT into noetl.event ─►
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

## Ingest paths

All of these are mounted in `src/main.rs` on the execution router and share the 64 MB body cap described below.

| Method | Path | What it does (from the code) |
| :-- | :-- | :-- |
| `POST` | `/api/events` | Ingest one worker event; append to the event log; run post-persist orchestration. |
| `POST` | `/api/events/seq` | **v3.165.0** (noetl/ai-meta#561). Body is `EventSeqRequest { events }`. The only accepted shape is exactly one tool's `call.done` followed by its `command.completed` — same execution, same step, producer-stamped ids, not the orchestrate meta-step. Each event is normalized and post-processed by the same per-event code; the two rows go through one `emit_events` (so `NOETL_EVENT_PUBLISH_BATCH` can publish them as one burst). The worker only calls this when its own `NOETL_WORKER_FUSE_LIFECYCLE` flag is on. Affinity does not forward the fused form: the server refuses it so the worker resends per event. Response: `{ status, event_ids, commands_generated }`. |
| `POST` | `/api/events/batch` | Dispatched by `handlers::events_arrow::batch_dispatch`. JSON worker batches use the existing batch handler; `application/vnd.apache.arrow.file` is the `noetl push` import and is off unless `NOETL_EVENTS_ARROW_INGEST=enabled` (comment in `src/main.rs`). |

## 64 MB body cap

Since [v3.165.2](https://github.com/noetl/server/releases/tag/v3.165.2) / [#594](https://github.com/noetl/server/pull/594) (`fix(events): lift the execution routes' body cap to 64 MB`).

`EXECUTION_ROUTES_BODY_LIMIT_BYTES` in `src/handlers/events.rs` is `64 * 1024 * 1024`. `src/main.rs` layers `DefaultBodyLimit::max(...)` on the execution router **after** the optional advance route, so it covers:

- `/api/events`, `/api/events/seq`, `/api/events/batch`
- `/api/execute`, `/api/execute/batch`
- `/api/commands/{event_id}` and `/api/commands/{event_id}/claim`
- `POST /api/executions/{execution_id}/advance` when that route is mounted

Axum's default is 2 MB. A parked playbook step whose child returned ~300 KB+ produced a `__orchestrate__` drive `call.done` over 2 MB: the server answered 413, the worker retried three times and gave up, and the execution stayed RUNNING. The result-store and object-store routes already used a 64 MB cap; this matches them.

This cap is **not** a fix for list-step results rendering as `{}` ([#595](https://github.com/noetl/server/issues/595)), which is a different failure mode and is still open.

## Orchestration and local drive

By default the next-step drive is issued as the `system/orchestrate` plug-in command to the system worker pool (`NOETL_ORCHESTRATE_PLUGIN_DRIVE`, default **true** in `src/config/app.rs`).

`NOETL_SERVER_ADVANCE_API` (default **false**) is the worker-local drive (noetl/ai-meta#558). When true:

- `POST /api/executions/{execution_id}/advance` is mounted (`begin` / `apply` / `abort`). With the flag off the route is not mounted (workers probing it get 404).
- A worker that completed a step may mark `command.completed` with the `x-noetl-local-drive` header; the server suppresses the normal trigger and the worker calls advance itself.
- Every refusal falls back to the normal dispatch path.

Related flags, all in `src/config/app.rs`, only meaningful with the advance API on:

| Variable | Default | Role |
| :-- | :-- | :-- |
| `NOETL_LOCAL_DRIVE_TAIL_CAP` | `256` | Event-tail ring depth handed to the driving worker on `begin`. |
| `NOETL_LOCAL_DRIVE_CLAIM_TTL_MS` | `5000` | How long a local-drive mark suppresses the normal trigger before `begin` arrives. After it lapses, the next trigger or the 8 s reconcile poller drives normally. |
| `NOETL_LOCAL_DRIVE_SWEEP` | `true` | Background sweeper that re-drives abandoned claims instead of waiting for the 8 s poller. Inert unless `NOETL_SERVER_ADVANCE_API` is on. |
| `NOETL_LOCAL_DRIVE_DRIVE_DEADLINE_MS` | `5000` | How long a `begin`-taken (Driving) local drive may run before the sweeper treats it as abandoned, clears the in-flight guard, and drives normally. A late `apply` is then refused (`not_driving`) so a step is not issued twice. |

## Publish batching and pool routing

| Variable | Default | Role |
| :-- | :-- | :-- |
| `NOETL_EVENT_PUBLISH_BATCH` | `false` | Publish a multi-row event batch onto the EHDB events feed as one pipelined burst instead of one acknowledged round-trip per row (noetl/ai-meta#561). A failure falls back to the per-row retry loop from the first unacknowledged row. |
| `NOETL_POOL_ROUTES` | empty | Comma-separated `prefix=pool` pairs (e.g. `api_integration/auth0/=auth`). An execution whose catalog path starts with a prefix, and that carries no explicit `execution_pool`, is routed to `noetl.commands.<pool>.<eid>` for its whole life. `system/` paths are never rerouted. |

Empty `NOETL_*` values are still parsed as present today. [#597](https://github.com/noetl/server/pull/597) (still open, not merged here) treats empty `NOETL_*` vars as unset and makes config parse errors fatal; that is the fix for the 2026-11-16 outage caused by an empty `NOETL_EVENT_PUBLISH_BATCH`. It does not change the defaults above.

## Waiting and parking (flag-gated)

| Variable | Default | Route / behaviour |
| :-- | :-- | :-- |
| `NOETL_EXECUTION_WAIT` | `false` | When true, mounts `GET /api/executions/{id}/wait?timeout=s`, a long poll woken when a terminal row is written (noetl/ai-meta#559). With the flag off the route is not mounted. |
| `NOETL_PLAYBOOK_AWAIT_PARK` | `false` | When true, `/api/execute` accepts an `await_park` request, records it in `noetl.execution_await_park`, and the server resumes the parent step when the child is terminal. Open parks should be drained before reverting the flag. |

## Projection snapshot

`NOETL_PROJECTOR_OWNS_SNAPSHOT` (default **false**). When true, the orchestrator stops self-writing `noetl.projection_snapshot` and only reads it; a projector is expected to advance snapshots via `POST /api/internal/projection/advance`. Flip on only once that projector is confirmed running. Phase 2b-1 (the endpoint and the gate) is on `main`; the projector drain loop (2b-2) is still open on [#203](https://github.com/noetl/server/issues/203).

## See also

- [Event envelope](event-envelope)
- [API surface](api-surface)
- [deployment-specification](deployment-specification)
- [Event-log retention + archival](event-log-retention-archival)
- [Cursor / claim loop mode](cursor-loop-mode)
