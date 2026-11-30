# Deployment Specification

> **NATS is fully removed from this binary (2026-08-01).**
> There is no NATS client, publisher or KV. Commands and events ride the **EHDB
> bus**: `NOETL_COMMAND_BUS=ehdb` + `NOETL_COMMAND_BUS_WRITER_ADDRS`, and
> `NOETL_EVENT_BUS=ehdb` + `NOETL_EVENT_BUS_WRITER_ADDRS`. `NOETL_NATS_URL` and
> `NOETL_REPLICA_COHERENCE=nats_kv` no longer exist; selecting `nats` on either
> bus logs an explicit "not delivered" / "no transport" rather than silently
> doing nothing. `GET /api/health` reports `"nats":"removed"` — a constant, kept
> so existing scrapers do not break on a missing key.
> The only path back is the DR IaC in
> [`playbooks/211-t3-events-migration/nats-dr/`](https://github.com/noetl/ai-meta/tree/main/playbooks/211-t3-events-migration/nats-dr).
> See [noetl/ai-meta#212](https://github.com/noetl/ai-meta/issues/212) and
> [#220](https://github.com/noetl/ai-meta/issues/220).
>
> **Scope: the internal bus.** NoETL's own command bus, event bus and KV store
> no longer speak NATS. This says nothing about the **`nats` tool kind**, which
> is a supported user-facing integration for business-logic data and messaging
> against the *user's own* broker — one of several such kinds alongside
> `postgres`, `duckdb`, `http` and the object stores. It runs in the worker from
> the separate `noetl-tools` crate and was untouched by this removal. EHDB is
> internal transient infrastructure and is never exposed as a user store.


This page is the durable reference for **deploying noetl-server**
into any environment.  It covers the runtime contract the binary
expects, the resources it consumes, the network surface it
exposes, and — critically — every environment variable it reads,
with the **why** behind each one.

This page is the single source of truth for the deployment shape.
**Any code change that adds, renames, removes, or shifts the
meaning of an env var MUST update the
[Environment Variables](#environment-variables) section in the
same change set.**  Same rule for ports, dependencies, and runtime
requirements.  See [`agents/rules/wiki-maintenance.md`](https://github.com/noetl/ai-meta/blob/main/agents/rules/wiki-maintenance.md).

The matching deployment manifests live in
[noetl/ops](https://github.com/noetl/ops) (Helm chart + kind
overlays).  This wiki page describes what the manifests need to
provide; the manifests are the implementation.

## Component summary

| Field | Value |
| :-- | :-- |
| Repo | [noetl/server](https://github.com/noetl/server) |
| Binary | `noetl-control-plane` |
| Container image | `noetl-server` (built from the repo's Dockerfile) |
| Image versioning | Semver GitHub releases tagged `vX.Y.Z`; images at `ghcr.io/noetl/server:<ver>` (see [Release images](#release-images-after-605)). `Cargo.toml` `package.version` is not kept in lock-step with those tags. |
| Current version | **[v3.165.2](https://github.com/noetl/server/releases/tag/v3.165.2)** (GitHub release, 2026-11-18, 2:38 PM PST). `Cargo.toml` `package.version` on `main` is still `3.112.3` and is not what semantic-release tags. |
| Language / runtime | Rust 1.91+; Tokio multi-threaded |
| Process model | Single binary, single process per pod |

## Runtime contract

What the binary expects from its environment to start cleanly:

1. **Postgres reachable** at `${POSTGRES_HOST}:${POSTGRES_PORT}`
   with the noetl schema migrated.  See [Database](#database).
2. **EHDB command-bus writer reachable** at
   `${NOETL_COMMAND_BUS_WRITER_ADDRS}` (ingest `:9100`) and the events writer at
   `${NOETL_EVENT_BUS_WRITER_ADDRS}` (ingest `:9103`). Without them the server
   cannot dispatch commands or publish events — the publish path reports "no
   transport" and falls back to synchronous `noetl.event` INSERTs.
3. **Encryption key** present in `NOETL_ENCRYPTION_KEY` — required
   to decrypt credentials at rest.  Absent → credential routes
   return 500.
4. **Machine ID** in `NOETL_SERVER_MACHINE_ID` per replica (Phase F
   R1.5; see [Snowflake ID generation](#snowflake-id-generation)).
   Absent → derives from `HOSTNAME`; fine for single-replica
   dev, NOT fine for production replicas (hash collisions
   produce duplicate snowflakes).

## Network surface

### Ports

| Port | Protocol | Purpose | Bind |
| :-: | :-- | :-- | :-- |
| `8082` | HTTP | Main API surface — `/api/events`, `/api/events/seq` (v3.165.0), `/api/commands/*`, `/api/executions/*`, `/api/catalog/*`, `/api/credentials/*`, `/api/keychain/*`, `/api/worker/pool/*`, `/api/runtime/*` (incl. `/api/runtime/shard-info` for the Phase F R3b drift-guard), `/api/vars/*`, `/api/result/*` (PUT `/{eid}` + GET `/resolve?ref=…`; durable result-store landed v2.58.0 via [noetl/ai-meta#70](https://github.com/noetl/ai-meta/issues/70)), `/api/internal/*`. Full map: [API surface](api-surface). | `${NOETL_HOST}:${NOETL_PORT}` (default `0.0.0.0:8082`) |
| `8082/metrics` | HTTP | Prometheus scrape endpoint.  Gated by `NOETL_DISABLE_METRICS` | same |
| `8082/healthz` | HTTP | Liveness probe (returns 200 once Axum is serving) | same |
| `8082/readyz` | HTTP | Readiness probe (200 only when Postgres is reachable) | same |

The metrics + health endpoints share the same port as the API
intentionally so the LB only routes one port per replica.

### Request body limits

- **Execution routes** (`/api/execute`, `/api/execute/batch`, `/api/events`, `/api/events/seq`, `/api/events/batch`, `/api/commands/*`, and `POST /api/executions/{id}/advance` when mounted): **64 MB** (`EXECUTION_ROUTES_BODY_LIMIT_BYTES = 64 * 1024 * 1024` in `src/handlers/events.rs`), layered in `src/main.rs`. Shipped in [v3.165.2](https://github.com/noetl/server/releases/tag/v3.165.2) via [#594](https://github.com/noetl/server/pull/594) (adiona/frontend#122). Axum's default is 2 MB; a parked `__orchestrate__` drive result over that cap returned 413 and left executions RUNNING.
- **Result-store and object-store routes** already used the same 64 MB cap.

See [Event-sourced execution](event-sourced-execution) and [API surface](api-surface).

### Dependencies (outbound)

| Target | Protocol | Why |
| :-- | :-- | :-- |
| PostgreSQL | TCP 5432 (default) | Event log, command queue, catalog, credentials, runtime registration.  See [Data Access Boundary](https://github.com/noetl/ai-meta/wiki/Data-Access-Boundary). |
| EHDB command bus | TCP 9100 (writer ingest) | Publish command notifications routed by subject `commands.<pool>.shard.<n>`.  Workers claim them from the writer's coordinator on `:9101`. |
| EHDB events bus | TCP 9103 (writer ingest) | Publish every `noetl.event` payload.  The materializers claim from named groups on `:9104`; the gateway reads the broadcast face on `:9105`. |

The server does **not** call out to gateway, worker, or any
third-party API.  All third-party traffic flows through workers.

## Resources

Recommended starting point for production.  Scale on RAM (Postgres
connection pool) and CPU (axum request handling); requests/sec
scale linearly with replica count once each replica's Postgres
pool is saturated.

| Resource | Request | Limit | Notes |
| :-: | :-: | :-: | :-- |
| CPU | 250m | 1000m | One replica handles ~1k req/s sustained at p95 < 100ms on the Phase B R4 load smoke. |
| Memory | 256Mi | 512Mi | Dominated by sqlx pool + Tokio runtime; no large in-memory state. |

Phase F (sharding) scales this horizontally — see
[sharding-design](sharding-design).

## Retention / archival (noetl/ai-meta#459)

| Variable | Default | Effect |
| :-- | :-- | :-- |
| `NOETL_EHDB_RETENTION_HOURS` | **48** | a completed execution older than this becomes archivable; 24 is supported. `0` is **refused**, not clamped. |
| `NOETL_EHDB_ARCHIVE_ENABLED` | **false** | run the archive pass. Additive — writes to the object store, deletes nothing. |
| `NOETL_EHDB_PRUNE_ENABLED` | **false** | allow parts to drop. **Deletes hot data.** Refused when archiving is off. |
| `EHDB_BLOOM_SCHEME` | unset = legacy (prod: **`2`** since 2026-11-07 16:09Z, [ai-meta#517](https://github.com/noetl/ai-meta/issues/517)) | Read by the ehdb library, not by the server's own config, hence no `NOETL_` prefix. **Selects the bloom scheme for NEWLY sealed parts** in this server's embedded stores (`d1_event_log`, `d8_runtime`). `2` = scheme 2 (independent probes, which removes the legacy probe collapse that let one key false-hit every part sharing a bit). Any other value or unset = legacy, byte for byte. Readers accept both regardless. ⚠⚠ Once a scheme-2 part exists, **no image below ehdb v0.15.0 may open this store**: v0.14.x silently falls back to an older manifest. v0.15.1+ (server ≥ v3.151.4) refuses an undecodable manifest loudly ([ehdb#439](https://github.com/noetl/ehdb/issues/439)). **Rollback = unset it**, never downgrade. Verify with `playbooks/517-floor-exact/bloom_fp_check.py`. |
| `NOETL_EHDB_FLOOR_EXACT` | **false** (prod: **`true`** since 2026-11-04 17:24Z, [ai-meta#517](https://github.com/noetl/ai-meta/issues/517)) | **Confirm the retention-floor holder by exact read** ([noetl/ai-meta#506](https://github.com/noetl/ai-meta/issues/506) P0b). The floor is the lowest first-sequence among hot executions, and the footprint behind it comes from part blooms (`hot_footprint`). Those count an execution as present in every part whose bloom says *maybe*, so one false positive on an old part pins the floor there. ⚠ Measured on prod 2026-11-03: the floor sat on a part whose only records belong to a cold Oct 27 `system/scheduled_cleanup` run, because a hot Nov 1 execution matched its 128-bit bloom. The next predicted floor was a false positive too. When on, each pass reads the holder's records exactly (`exact_extent`, at most 32 reads) and replaces its bloom minimum with the real one, repeating until the lowest holder is exact. **Safe by construction:** blooms have no false negatives, so the exact minimum is never below the bloom minimum, and any read failure keeps the bloom floor. ⚠⚠ **Arming it reclaims a backlog:** with `NOETL_EHDB_PRUNE_ENABLED` on, the next pass drops every verified-archived part below the corrected floor. Metric: `noetl_ehdb_floor_refinement_total{outcome=refined|absent|unreadable|bounded}`, pinned at 0. ⚠ **With the flag OFF, every prune pass counts one `unreadable`**: the exact read returns `None` by construction, so a rising `unreadable` on an un-armed server is not an error. Only with the flag ON does `unreadable` mean a failed exact read. `absent` = a holder the engine holds no records for (e.g. a stale RUNNING execution matching only by false positive); `bounded` = a pass hit `MAX_FLOOR_REFINEMENTS` (32) and the floor finishes on the next pass. Kind 2026-11-04: a forced false-positive stall (6 passes on one part) cleared on the first pass after arming. Roll and verify recipe: `playbooks/517-floor-exact/` in ai-meta. |
| `NOETL_EHDB_ARCHIVE_RETOUCH` | **off** | **Detect, and repair, an archived execution that received a late event** ([noetl/ai-meta#506](https://github.com/noetl/ai-meta/issues/506) P3, server#551, v3.150.0). `off` \| `shadow` (detect and count only) \| `on` (also stop treating it as archived, so it constrains the prune floor again, and re-archive it). Before this, an archived execution was never re-examined: a late record landed in a newer engine part while the execution still counted as satisfied, and once the floor passed that part the record left the hot store with no archive copy, silently (`noetl.event` still had it). Detection: a part that **ends** above the archived `max_sequence` and whose bloom may hold the execution is a suspect; at most 32 exact reads per pass confirm; a cleared suspect is not re-read until a newer sealed part may hold it. ⚠⚠ Re-archive happens only if the hot read still starts at or below the archived `min_sequence`, or a rewrite would replace the archive with the late records alone; otherwise it stays pinned under the floor and counts `re_touch_incomplete`. Nothing is deleted: the old data object stays and the manifest moves. Metric: `noetl_ehdb_archive_total{outcome=re_touch_suspect\|re_touched\|re_archived\|re_touch_incomplete}`, pinned at 0; `re_touched` non-zero means the settle window or a hold class is wrong. **Prod: `shadow` since 2026-11-03 09:22Z.** |
| `NOETL_EHDB_ARCHIVE_KNOWN_PERSIST` | **off** | **Persist the archived set across restarts** ([noetl/ai-meta#506](https://github.com/noetl/ai-meta/issues/506) RFC question 5, server#552, v3.151.0). `off` \| `shadow` (write the snapshot after each pass; after a restart load it UNTRUSTED and only measure it via `noetl_ehdb_archive_persisted_known{state=confirmed\|unconfirmed}`) \| `on` (load it at start and trust it). Why: `known_archived` is in memory, so every restart re-verified the whole archived backlog from GCS before trusting any of it — on prod ~35 min at ~4/s for ~7.2k executions, then ~4 more passes re-finding ~2.5k out-of-coverage executions, with the prune refusing throughout. ⚠⚠ `on` trusts an earlier process's "verified durable" claim and the prune deletes engine parts on it: arm only after a `shadow` restart shows `unconfirmed` back at 0. The snapshot is bucket-bound and versioned (mismatch ⇒ start empty, the old behaviour), written atomically (temp + rename) off the runtime, and never invents a re-touch extent. Metric: `noetl_ehdb_archive_known_persist_total{outcome=loaded\|load_failed\|bucket_mismatch\|written\|write_failed}`, pinned at 0. **Prod: `shadow` since 2026-11-03 10:48Z.** |
| `NOETL_EHDB_ARCHIVE_KNOWN_PATH` | `<NOETL_EHDB_EMBEDDED_DIR>/archive-known.json` | no | Where the archived-set snapshot lives. With neither this nor `NOETL_EHDB_EMBEDDED_DIR` set, persistence is off and a WARN says so. Prod: `/data/ehdb-embedded/archive-known.json` (~300 KB). |
| `NOETL_EHDB_ARCHIVE_BUCKET` | unset | archive target. Unset ⇒ archiving off regardless of the flag, and the read routes answer **503 with a reason**. |
| `NOETL_EHDB_ARCHIVE_ENDPOINT` | falls back to `NOETL_OBJECT_STORE_GCS_ENDPOINT` | real GCS or an emulator; auth resolves from the host. |
| `NOETL_EHDB_ARCHIVE_INTERVAL_SECS` | 900 | pass cadence. `0` refused. |
| `NOETL_EHDB_ARCHIVE_MAX_PER_PASS` | 200 | work bound per pass. `0` refused. |
| `NOETL_EHDB_REPLICA_GCS_BUCKET` | unset | **A2 off-box replica.** Set ⇒ the engine opens N-way (`open_replicated`) with a GCS replica in a `Remote` failure domain, so parts **sealed from then on** leave the node. ⚠ Unset = RF=1. ⚠⚠ Three limits, all of them easy to misread as covered: (1) it does **not** protect the unsealed tail, still RF=1; (2) replication is async, so recovery is a bounded-loss **consistent prefix**, not "no data loss"; (3) ⚠⚠⚠ it replicates **nothing that already exists** — uploads are enqueued on seal and nowhere else, so every part sealed before the bucket was configured stays single-copy until `NOETL_EHDB_REPLICA_BACKFILL` runs. Measured on prod 2026-10-10: 40 parts in the remote manifest, **39 at `replica_count` 1**, while `survives_node_loss` read 1 the whole time — that gauge describes the replica *set*, not the parts. |
| `NOETL_EHDB_REPLICA_GCS_PREFIX` | `""` | key prefix inside the replica bucket. Normalised to exactly one trailing `/`. |
| `NOETL_EHDB_REPLICA_GCS_ENDPOINT` | falls back to `NOETL_OBJECT_STORE_GCS_ENDPOINT` | real GCS or an emulator, so a kind run needs one variable rather than three. |
| `NOETL_EHDB_REPLICA_BACKFILL` | `false` | **Repairs existing history.** At engine open, enqueues every manifest part whose replica count is below the configured one onto the background uploader (`backfill_under_replicated`, noetl/ehdb#400). Only meaningful with a replica bucket set. Does **not** block startup — it enqueues; the uploader drains. Default off because it is real egress and real object writes on existing data, so it is opted into rather than firing on the first restart after a bucket is configured. ⚠ With a bucket armed and this off, the server logs that the remote is **not a recoverable copy** — the bucket then holds a manifest naming every part and the bytes of only the recent ones, which reads as a complete store. Watch `ehdb_l0_backfill_uploads` (and `parts_under_replicated` falling) to confirm it ran. |
| `NOETL_EHDB_TAIL_REPLICATION` | `false` | **B3 — replicate the UNSEALED tail off-box.** A2/A3 cover *sealed* parts; a part is local-only until it seals, so the loss window was the seal interval. With this on, records still held in an active writer are copied to the replica set as write-once per-batch objects and replayed on cold load (noetl/ehdb#394). ⚠ Only meaningful with a replica bucket set — copying the tail to the disk it is already on buys nothing. ⚠⚠ Inert without the driver, the same both-halves trap `NOETL_EHDB_SEAL_MAX_AGE_SECS` has; `spawn_tail_replication_task` is the other half and `the_tail_replicator_has_both_halves` guards that they ship together. Watch `noetl_ehdb_tail_records_total` rising and `noetl_ehdb_tail_failed_total` flat. |
| `NOETL_EHDB_TAIL_REPLICATION_TICK_SECS` | `15` | How often the tail replicator runs. ⚠⚠ **This value IS the loss window** — a record appended just after a tick is unreplicated until the next one — so it is the number to quote when describing what B3 buys, *not* the seal interval. On prod it takes the window from **900 s** (`SEAL_MAX_AGE`) to this. **Bounded, not zero:** no remote ack gates the local append, so this is neither consensus nor a quorum. The trade is put volume: one object per active shard per tick that has new records. |
| `NOETL_EHDB_TAIL_CLEANUP` | **`true`** | **B3 D2 — delete tail objects a durable part already covers.** ⚠⚠ Note the default: this is the **only** flag in this table that defaults ON, and the asymmetry is deliberate. Omitting cleanup does not leave the system as it was — it leaves tail objects accumulating in the replica bucket indefinitely (~1,440/day at a 60 s tick against prod's measured 314 appends/hour). The operation itself is safe **by construction**: ehdb deletes an object only when a **contiguous** run of durable parts covers its whole interval, so what goes is a redundant second copy of something already off-box. ⚠ "Contiguous" is load-bearing — `max`-over-durable would skip a local-only part in the middle and delete the only off-box copy of those records. Set `false` to retain everything (e.g. while auditing what the replicator writes); the server logs a warning when you do. Watch `ehdb_l0_tail_objects_reclaimed` and ⚠ `ehdb_l0_tail_objects_retained` — **retained rising with reclaimed flat is a stalled seal or upload, not a quiet cleanup**. |
| `NOETL_EHDB_SEAL_MAX_AGE_SECS` | unset | **B2 age-based seal trigger.** How old an un-sealed part may get before it is sealed and becomes eligible for off-box replication. Unset ⇒ off (prod today): parts seal only on record/byte limits. ⚠ `0` is **refused**, not clamped — it would seal on every tick and grow the manifest without bound. ⚠⚠ Needs the timer too; `the_trigger_has_both_halves` guards that they ship together. |
| `NOETL_EHDB_SEAL_TICK_SECS` | 60 | how often the seal timer runs. The exposure gauges publish on this tick **regardless of whether the trigger is on**. |

⭐⭐ **Two independent flags, deliberately.** Archiving is additive; pruning destroys the
only other copy. There must be a reachable state where the archive is provably complete and
*nothing has been deleted*, so roll out as **archive-only first**, check the output, then
enable the prune.

⚠ An unparseable flag value is an **error, not a silent false** — a typo in a data-deleting
flag must not look like "off". (Note the contrast with the gateway's `NOETL_AUTH_SYNC`,
which takes only exactly `"true"`/`"1"` and silently means false otherwise.)

⚠ **One IAM grant is required** before archiving works on prod: the server's SA needs
`roles/storage.objectAdmin` on the archive bucket. It has no binding there and no
project-level roles, so archiving **fails closed** until granted — correct behaviour, but it
blocks the rollout.

Full design, the layout, the prune ordering and the pinned-floor hazard:
[event-log-retention-archival](event-log-retention-archival).


## Health probes

| Probe | Path | Initial delay | Period | Failure threshold | Effect |
| :-- | :-- | --: | --: | --: | :-- |
| Liveness | `/healthz` | 10s | 10s | 3 | Pod restart |
| Readiness | `/readyz` | 5s | 5s | 3 | Removed from Service endpoints |
| Startup | `/healthz` | — | 5s | 30 | Gives the bin 150s to come up before liveness kicks in |

`/readyz` checks Postgres reachability; the LB takes the replica out of
rotation while it's not ready instead of restarting the pod.  The EHDB writer
is deliberately **not** in the readiness gate: its publish path retries across
a writer pod restart (a ~10 s window, [noetl/ai-meta#208](https://github.com/noetl/ai-meta/issues/208)),
so a rolling writer should not pull the whole control plane out of rotation.

**mTLS caveat.** When `NOETL_TLS_CLIENT_CA` is set (mTLS), an
HTTP(S) `httpGet` probe **cannot** pass — Kubernetes probes don't
present a client certificate, so the TLS handshake is rejected
before the path is ever evaluated.  Switch the liveness/readiness
probes to `tcpSocket` (a port-open check), or terminate mTLS at a
sidecar / serve health on a separate non-mTLS port.  Server-only
TLS (no client CA) works with an `httpGet` probe at `scheme: HTTPS`.
See [Transport security](#transport-security-tls--mtls).

## Snowflake ID generation

Phase F R1.5 of [noetl/ai-meta#49](https://github.com/noetl/ai-meta/issues/49)
moved `event_id` / `command_id` / `execution_id` generation out of
the DB-side `noetl.snowflake_id()` function into an app-side
generator.  See [sharding-design](sharding-design) and
[`src/snowflake.rs`](https://github.com/noetl/server/blob/main/src/snowflake.rs).

**Each replica MUST set `NOETL_SERVER_MACHINE_ID` to a distinct
10-bit value.**  Without that:

- Local dev / single-node deployments: the server derives a
  machine_id by hashing `HOSTNAME`.  Fine.
- Multi-replica deployments: two pods with hostname-derived ids
  can collide on the same 10-bit value.  Collisions produce
  duplicate snowflakes (same `execution_id` minted by two
  replicas in the same ms).  Set the env var explicitly.

Typical patterns:

- **StatefulSet**: derive from the pod ordinal —
  `valueFrom: { fieldRef: { fieldPath: metadata.labels['apps.kubernetes.io/pod-index'] } }`,
  pipe through an initContainer that emits the integer.  Sub-1024
  replicas all distinct.
- **Deployment**: assign a fixed integer per replica via Helm
  values (`replicaIndex`), or generate from a CRD operator.
- **Last resort**: leave unset and let `HOSTNAME` hashing
  do its job; accept the collision risk if replica count stays
  small.

The id is **not security-sensitive**; it's a deployment
coordination knob.  Leaking it does not weaken anything.

## Sharding

Phase F R2 of [noetl/ai-meta#49](https://github.com/noetl/ai-meta/issues/49)
added the `ShardConfig` + `shard_for(execution_id, N)` helper in
`src/sharding.rs`.  R2 is **infrastructure only** — the helper is
available to handlers but no live request path enforces shard
membership yet.

**Default behavior (current deployments):**

`NOETL_SHARD_COUNT=1`, `NOETL_SHARD_INDEX=0` (both unset).
`ShardConfig::owns(execution_id)` short-circuits to `true` for
every execution — no routing change vs. pre-R2 behavior.

**Enabling sharding (Phase F R4+ cutover):**

1. Decide `N` for the cluster (typically a small power of two:
   2, 4, 8, 16).
2. Set `NOETL_SHARD_COUNT=N` cluster-wide (Helm value or
   ConfigMap reference).
3. Set `NOETL_SHARD_INDEX={0..N-1}` per-pod — distinct for each
   replica.  See the patterns in [Snowflake ID
   generation](#snowflake-id-generation) (StatefulSet ordinal /
   Deployment Helm value).
4. Update the gateway / ingress LB to route by
   `hash(execution_id) % N` (Phase F R3 — not yet implemented).
5. Partition the per-execution DB tables (Phase F R4).

**Routing key derivation:**

The shard for a given `execution_id` is
`hash(execution_id) % shard_count` where `hash` is
[`twox_hash::XxHash64`](https://crates.io/crates/twox-hash) with
fixed seed `0`.  The seed + hash crate version pin the
assignment forever — changing either invalidates every existing
shard mapping, so neither must change once a deployment has
started sharding.

`src/sharding.rs` documents the hash-function choice (xxhash for
good avalanche on sequential snowflake i64s; alternatives
rejected: `DefaultHasher` is release-unstable; `ahash` default is
seed-randomized; FNV-1a has weak distribution on sequential
i64s).

### Diagnostic endpoint (Phase F R3b-1)

Added in noetl-server v2.12.0 ([noetl/server#46](https://github.com/noetl/server/issues/46)).  Public, deterministic, no auth gate.

```
GET /api/runtime/shard-info?execution_id=<i64>&shard_count=<u32>
```

Returns the shard the server's `shard_for()` selects for the given pair, plus the server's own configured shard for diagnostic completeness:

```json
{
  "execution_id": 320816801799737344,
  "shard_count": 4,
  "shard_index": 2,
  "source": "noetl-server",
  "hash_function": "twox_hash::XxHash64",
  "seed": 0,
  "server_config": {
    "shard_index": 0,
    "shard_count": 1
  }
}
```

Validation:

- `execution_id` parses as `i64` (decimal); non-numeric → 400.
- `shard_count` is required, range `1..=1024`; 0 or > 1024 → 400.
- No default for `shard_count` — explicit param to avoid silently mixing the math output with the server's own deployment topology.

**Companion endpoints**:

- noetl-gateway's twin endpoint (Phase F R3b-2) returns the same shape with `source: "noetl-gateway"`.
- The integration test in noetl/ops (Phase F R3b-3) POSTs to both and asserts they agree across a battery of `(execution_id, N)` pairs — catches end-to-end drift in the deployed `twox-hash` versions, seed constants, or byte-encoding choices.

The endpoint is intentionally cheap: pure math, no DB access, no NATS publish.  Safe to leave reachable from internal networks; the shard math is not sensitive.

## Environment variables

All env vars the binary reads at startup, with the **why** behind
each one.

The envy prefix convention varies by config section:

- **`NOETL_*`** — main app config (`src/config/app.rs`).
- **`POSTGRES_*`** — DB config (`src/config/database.rs`).
- A few unprefixed vars (`DATABASE_URL`, `HOSTNAME`) for
  compatibility with standard tooling.

### Main app (`NOETL_*`)

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_HOST` | `0.0.0.0` | no | Bind address for the HTTP server.  Override only when you don't want to accept traffic on all interfaces (rare in containers). |
| `NOETL_PORT` | `8082` | no | Port the HTTP server listens on.  Match this in the Service spec + readiness probe. |
| `NOETL_WORKERS` | (CPU count) | no | Tokio worker thread count.  Default of CPU count is correct for most workloads; reduce only for memory-constrained pods. |
| `NOETL_DEBUG` | `false` | no | Enable debug-level tracing + verbose error responses.  **NEVER true in production** — exposes internal error details to clients. |
| `NOETL_SERVER_NAME` | `noetl-control-plane` | no | Identifier the server uses in self-reporting (health endpoints, log fields).  Useful when running multiple servers behind one LB. |
| `NOETL_ENCRYPTION_KEY` | — | **yes** | Base64-encoded 32-byte AES-256-GCM key for encrypting credentials at rest.  Read at startup; never logged.  Rotation is a multi-step procedure (re-encrypt all existing credential rows under the new key before retiring the old).  Absent → credential routes return 500. |
| `NOETL_INTERNAL_API_TOKEN` | — | when `/api/internal/*` used | Constant-time-compared bearer token gating `/api/internal/*` routes (outbox claim, event projection, etc.).  Only the system worker pool's K8s ServiceAccount should hold this token; user playbooks must NOT see it.  Absent → internal routes return 401. |
| `NOETL_PUBLIC_SERVER_URL` | — (localhost fallback) | yes for kind/GKE | URL workers should call back on when they receive a NATS command notification.  Embedded verbatim in the `server_url` field of each NATS message.  When unset, a `http://localhost:<port>` fallback is used; this won't work cross-pod in kind or GKE, so the deployment manifest must override. |
| `NOETL_DISABLE_METRICS` | `false` | no | If `true`, the `/metrics` route is not registered.  Use only when running behind a separate metrics-export sidecar. |
| `NOETL_EHDB_WORKER_QUERY_URL` | — (relay disabled) | for EHDB raw-tier queries | **EHDB Data Query Interface** ([noetl/ai-meta#178](https://github.com/noetl/ai-meta/issues/178)).  Base URL of the worker data-plane query port the server relays raw-tier queries (`GET /api/ehdb/tiers/{tier}`) to — the worker metrics/query Service on `:9090` (e.g. `http://noetl-worker-rust-metrics.noetl.svc.cluster.local:9090`).  The server stays control-plane: it **never opens EHDB tier storage**; it makes a synchronous HTTP read straight to the worker (not over the NATS drive) and relays the tier `*Outcome`.  Unset → raw-tier queries return `501` with a "relay-not-configured" body (the projection/read-model `/api/ehdb/*` endpoints are unaffected — they serve directly from Postgres).  Harmless when EHDB is disabled on the worker (returns `outcome=disabled`).  ~~Point it at a single-replica pool for coherent reads (the mirror is pod-local).~~ **Superseded 2026-08-13:** when the workers carry `NOETL_EHDB_TIER_QUERY_SOURCE=service` the relay target resolves through the writer's tier service rather than its own pod, so a multi-replica pool is coherent — verified in prod with all five replicas returning the same 29 records for one execution. Live prod value: `http://noetl-worker-rust-metrics.noetl.svc.cluster.local:9090`. |
| `NOETL_EHDB_EVENTLOG_MIRROR_SOURCE` | `worker` | no | **Which component mirrors into the EHDB event-log tier** ([noetl/ai-meta#258](https://github.com/noetl/ai-meta/issues/258)).  `worker` (default) is the pre-existing behaviour: the worker's emit chokepoint mirrors what it emits, which is structurally only part of the log — the server authors `playbook_started`, `command.issued`, `step.enter`, `playbook.completed` and the in-transaction `command.claimed` itself, so the tier holds **6 of 13** events on a `tests/gate_fast_probe` run and the comparator reports the rest as `unmirrored_by_design`.  `server` moves the mirror to `handlers::event_write::emit_events`, the one chokepoint every authoritative event passes through (worker events included — they reach `noetl.event` via `POST /api/events`), so the tier receives the **complete** set in one ordered pass.  The server does **not** open tier storage: it POSTs to the same `NOETL_EHDB_WORKER_QUERY_URL` relay route it already reads through, so the append lands in whatever store the read resolves to.  **Must be set to the same value on the worker**, which disarms its own mirror when it reads `server` — with both halves mirroring, every worker-emitted event is appended twice and the comparator reports a count divergence.  Anything unrecognised resolves to `worker`, so a typo restores the old mirror rather than disarming both.  Widens the comparator's `mirror_expected` scope to every event when set to `server`.  Metrics: `noetl_ehdb_eventlog_mirror_total{outcome}` over a closed set (`mirrored`/`unconfigured`/`unavailable`/`degraded`), pinned at 0 unconditionally. |
| `NOETL_EHDB_CROSSSTORE_PARITY_ENABLED` | `false` | no | **Cross-store parity comparator** ([noetl/ai-meta#258](https://github.com/noetl/ai-meta/issues/258)).  Arms `GET /api/ehdb/parity/executions/{id}` and `GET /api/ehdb/parity/self-test`, which compare the EHDB event-log tier against the authoritative `noetl.event` log per execution.  It exists because the tier's own parity signal is self-referential: the worker's mirror passes `authoritative_sequence: None`, which reduces `compare_shadow_parity` to the engine's own count + ordering.  Unset → both endpoints return `501` with the reason and the sampler task returns immediately; the four `noetl_ehdb_crossstore_*` metric families are pinned at 0 regardless, so "off" is legible rather than absent.  Requires `NOETL_EHDB_WORKER_QUERY_URL` to reach the tier at all (otherwise the outcome is `ehdb_unconfigured`, never `match`). |
| `NOETL_EHDB_EMBEDDED` | `false` | no | **Arms the embedded EHDB engine in SHADOW** ([noetl/ai-meta#332](https://github.com/noetl/ai-meta/issues/332)).  Opens an `ehdb-l0` `L0Engine<D1EventLog>` **in-process** and appends to it alongside `services::internal::project_events`, comparing counts only.  It serves **no read and no write** — the authoritative Postgres path is byte-identical whether this is on or off.  ⚠ Strict `== "true"`: `1`, `yes`, `TRUE` and `on` all read as off, so the armed state is unambiguous from a manifest.  The engine opens **lazily on the first append**, not at startup, so all six `noetl_ehdb_embedded_shadow_total{outcome}` series read 0 on a freshly-rolled pod that has not yet projected an event — **zero here means "not yet exercised", not "broken"**.  Every failure arm is swallowed into a metric (`open_failed`, `append_failed`) and never propagates: a shadow that could fail a real write would be a liability rather than evidence.  Rollback is the flag alone — no image change.  Live in prod since **2026-09-08** (v3.106.0). |
| `NOETL_EHDB_EMBEDDED_DIR` | `/data/ehdb-embedded` | no | Local root for the embedded engine (`<dir>/substrate` for the durable substrate, `<dir>/local` for the engine).  ⚠⚠ **The default does NOT fail closed when no volume is mounted there.**  The code comment on `DEFAULT_EMBEDDED_DIR` claims `/data` "fails loudly at open when [no volume] exists"; it does not — `LocalFsSubstrate::new` calls `fs::create_dir_all`, so a missing volume is **silently** substituted by the container's ephemeral writable layer.  On prod that layer carries a hard `ephemeral-storage` limit of **1Gi**, and exceeding it **evicts the pod** — a shadow causing a serving outage.  Safe today because of the write *rate*, not because of a guard: prod projects ~500 events/day, appends buffer in memory until `should_seal()` fires, and `DEFAULT_MANIFEST_RETAIN = 32` caps manifest snapshots (the [cmdbus disk-full](https://github.com/noetl/ehdb/issues/345) fix), giving low single-digit MB/day against 1Gi.  **If the rate rises or a retention driver is added, mount a bounded `emptyDir` (`sizeLimit`) before trusting this again.** |
| `NOETL_CHAIN_POPULATE` | `false` | no | **Arms the execution-partitioned chain store in SHADOW** ([noetl/ai-meta#357](https://github.com/noetl/ai-meta/issues/357), RFC #355).  Every event passing the `emit_events` chokepoint is also written into an `ehdb-l0` `DurableChainStore`, keyed by `execution_id` and linked by `prev_event_id`.  It serves **no read**; Postgres stays the system of record.  Read by `ehdb_l0::chain_populator::populator_enabled()` — one flag authority shared with the engine crate, so there is no second, divergent reader.  ⚠⚠ **NOT strict `== "true"`** — unlike `NOETL_EHDB_EMBEDDED` above, this one accepts `1`, `true`, `yes` and `on` (case-insensitive).  This row claimed strict `== "true"` when first written on 2026-09-28; corrected 2026-09-29 after reading the function.  The divergence matters when reading an armed state off a manifest: `NOETL_EHDB_EMBEDDED=1` is **off** and `NOETL_CHAIN_POPULATE=1` is **on**.  The store opens **lazily on the first populate**, so `noetl_chain_populate_total{outcome="opened"}` is the ONLY series that separates *never ran* from *ran and rejected everything*; all seven labels are pinned at 0 unconditionally, so absence never masquerades as zero.  Never propagates an error and never panics on a poisoned lock.  ⚠⚠⚠ **ROLLED BACK 2026-09-30 00:10Z — the gates are NOT armed.** The 772/0 comparator reading was real but the window was too short; an hour later the same deployment read **13 divergences over 839 engagements (98.45%)** and all three vars were removed (env 67 → 64). The cause is a THIRD mechanism: an event commits into the MIDDLE of an `ORDER BY event_id` read, because a snowflake `event_id` is minted before insert so commit order is not id order ([noetl/ai-meta#362](https://github.com/noetl/ai-meta/issues/362)). Proven by position arithmetic — the store held at position 72 what the log holds at 73, one missing INTERIOR row. server v3.117.2 remains deployed and inert. Prior claim, withdrawn: ⭐ **ARMED IN PROD since 2026-09-29 17:30Z on v3.117.2**, together with `NOETL_CHAIN_SOURCE=chain` and `NOETL_CHAIN_ADVANCE`.  ⚠⚠ **This row previously said v3.117.1, and that was wrong by the time it was written:** the v3.117.1 ramp was ROLLED BACK at 13:28Z on 6.3% comparator divergence (5 in 79), which turned out to be a FALSE alarm — a log snapshot behind the store misclassified as a conflict ([noetl/ai-meta#360](https://github.com/noetl/ai-meta/issues/360)).  v3.117.2 fixes it; the re-ramp measured **772 comparisons, 0 failures, 100.00% agreement**, up to 6 concurrent executions, 80/80 COMPLETED.  ⚠ **v3.117.1 is the rollback digest but PREDATES the fix**, so rolling the image back also restores the false-divergence behaviour — prefer removing the three vars (~17s).  ⚠⚠ With the emit-path writer removed ([noetl/ai-meta#358](https://github.com/noetl/ai-meta/issues/358)) this flag is **inert on its own**: nothing writes the store except `populate_from_log`, which runs on the READ path via the source.  So arming it alone changes nothing — it only satisfies the third gate.  ⚠ The earlier warning that a high `rejected` count is expected after arming no longer applies: the `rejected`/`populated`/`partial`/`skipped`/`append_rejected` labels were removed with the emit-path writer.  ⭐ **The pinned set is now 13 series** — v3.117.2 adds `stale_log` (a snapshot behind the store; benign) and `stale_log_unresolved` (a second attempt whose outcome stayed undecided, so the read was not taken atomically and the caller falls through).  **Their presence on `/metrics` is the cheapest proof that the v3.117.2 binary is running**, since neither label exists in any earlier build — more direct than reading the image tag, which is a different representation and can disagree with what is running.  Canary measured 2026-09-29: 0 divergence over the driven volume, hydration `failed=0`, hotel-cards p50 9.13s against an 8.78s gates-off reference. |
| `NOETL_CHAIN_POPULATE_DIR` | `/data/ehdb-chain` | no | Local root for the chain store.  ⚠⚠ **Under `/data`, and a bare `/data` default does NOT fail closed with no volume mounted** — `LocalFsSubstrate::new` calls `create_dir_all`, so a missing volume is silently substituted by the container's ephemeral layer (the same trap documented on `NOETL_EHDB_EMBEDDED_DIR` above, and noetl/server#419).  The open is therefore gated by `ehdb_embedded::durable_root_usable`, **reusing that one copy of the mount-point test rather than restating it**: if the root is neither an existing directory nor inside a mount point, the populator logs, records `open_failed`, and stays OFF.  Mount a bounded volume before arming. |
| `NOETL_CHAIN_SOURCE` | unset (off) | no | Where the advance decision's chain comes from.  `postgres`/`pg` = the `WHERE execution_id` read; `chain`/`chain_store` = the execution-partitioned store, populated from the authoritative log on each read.  Anything else, including a typo, resolves to **off** — a typo must never move the execution-advance path.  ⚠⚠ **THREE gates, not two:** `chain` resolves to off unless `NOETL_CHAIN_ADVANCE` **and** `NOETL_CHAIN_POPULATE` are both on.  Both advance gates can be on while the thing that *fills* the store is off, and that combination is the data-integrity cliff ([noetl/ai-meta#357](https://github.com/noetl/ai-meta/issues/357)): a source reading an unpopulated store makes `decide()` report `Empty` on a **running** execution.  ⚠⚠⚠ **ROLLED BACK 2026-09-30 00:10Z — the gates are NOT armed.** The 772/0 comparator reading was real but the window was too short; an hour later the same deployment read **13 divergences over 839 engagements (98.45%)** and all three vars were removed (env 67 → 64). The cause is a THIRD mechanism: an event commits into the MIDDLE of an `ORDER BY event_id` read, because a snowflake `event_id` is minted before insert so commit order is not id order ([noetl/ai-meta#362](https://github.com/noetl/ai-meta/issues/362)). Proven by position arithmetic — the store held at position 72 what the log holds at 73, one missing INTERIOR row. server v3.117.2 remains deployed and inert. Prior claim, withdrawn: ⭐ **LIVE IN PROD as `chain` since 2026-09-29 17:30Z** (v3.117.2 — **not** v3.117.1, whose ramp was rolled back on what proved to be a false divergence, [noetl/ai-meta#360](https://github.com/noetl/ai-meta/issues/360)).  ⚠⚠ **This is the flag that puts the chain store on the read path** — it is the one whose rollback matters, and rollback is removing the three vars (a flag flip, no migration; measured at 17s).  ⚠⚠ **v3.117.2 added a SECOND LOG READ on this path, and it is load-bearing.**  When `populate_from_log` reports `StaleLog` (the store holds more than the caller's snapshot), the source **re-reads the log**: if the log has caught up it was benign staleness and the store is the fresher answer; if the log still ends short while the store runs ahead, those events are not in the authoritative log and a second writer put them there — recorded as `diverged` and refused.  This is what keeps the [noetl/ai-meta#358](https://github.com/noetl/ai-meta/issues/358) two-writer alarm armed after `StaleLog` stopped being a divergence, and a single snapshot genuinely cannot tell the two apart.  The extra read costs one query, only on an outcome that should be rare.  ⚠ Populate and the guarded read also run under **one lock hold** now: releasing it between them let a concurrent reader advance the store, producing 2 `length_disagreement` refusals in 800 concurrent reads — safe, but the same false alarm one step downstream.  ⭐ Side effect worth knowing: the longer critical section makes readers queue in read order, so the reordering that creates a behind snapshot largely stops happening; prod has measured `stale_log=0` since.  ⚠ The engagement signal is `noetl_chain_populate_total{outcome="in_sync"} + {outcome="extended"}`, NOT `in_sync` alone: both are `FromLog::InSync`, split only on whether anything was appended, so a healthy system can read `in_sync=0` while `extended` climbs.  Watching `in_sync` alone reports a false failure. |
| — | — | — | **No env var: chain-head hydration is unconditional.**  A cold `ChainHeads` miss consults `max(event_id)` from `noetl.event` instead of stamping `prev_event_id = NULL`.  Deliberately ungated — a correct chain link is not a feature, and with no chain store armed it only makes the existing column right.  Watch `noetl_chain_head_hydrate_total{outcome="failed"}`: that is the one arm where the write path proceeds on worse information than it asked for, and it falls back to stamping a chain ROOT.  Before this, 534 of 595 kind executions carried more than one null-prev root. |

> 🟢 **Live in prod since 2026-08-13** (`shastaratech-noetl-prod`, ns `noetl`,
> server **v3.81.0**): all three variables above are **set**, because the EHDB
> event-log tier is now `primary` and serving.
>
> | variable | live value |
> | :-- | :-- |
> | `NOETL_EHDB_EVENTLOG_MIRROR_SOURCE` | `server` (worker half set to `server` too, disarming its hook) |
> | `NOETL_EHDB_WORKER_QUERY_URL` | `http://noetl-worker-rust-metrics.noetl.svc.cluster.local:9090` |
> | `NOETL_EHDB_CROSSSTORE_PARITY_ENABLED` | `true` |
>
> The `6 of 13` figure in the `MIRROR_SOURCE` row describes the **`worker`**
> setting and is the reason the mirror moved. Measured on `server`: **29 of 29**
> per `test/simple_loop` execution, `unmirrored_by_design=0`, across 28
> executions with 0 divergence.
>
> ⚠ Both halves must agree. `server` on one side only means every worker-emitted
> event is appended twice and the comparator reports a count divergence — loud,
> which is the direction to be wrong in.

| `NOETL_EHDB_CROSSSTORE_PARITY_CONTENT` | `false` | no | **Widen the comparator from the three identifying fields to the CONTENT fields the fold reads** — `context`, `result`, `meta`, `error`, `worker_id`, `parent_execution_id` ([ai-meta#325](https://github.com/noetl/ai-meta/issues/325)). Off, every verdict is byte-identical to before and the widened SQL columns are not even selected. ⚠⚠ **Do not flip this without re-pointing the paging alert in the same change** — the tier diverges in content on a large share of executions and **has all along**; the comparator simply could not see it, because `MirroredEvent` deserialised five fields and `payload_divergence` compared three. Arming the flag converts those `match` verdicts to `divergent`, and `noetl_ehdb_crossstore_divergence_total` pages. Procedure: `playbooks/325-content-parity/ALERT-RETUNE.md`. Adds divergence kind `content` (pinned at 0, so "off" reads as zero rather than absent) and two controls — `content` (a payload difference is caught) and **`result_representation`** (Postgres's `reference` vs the tier's inlined `context` is ONE logical result and must **not** be a divergence; that negative half is the load-bearing one). ⚠ The collapse asserts the two forms are *equivalent, not equal* — the pointer is never dereferenced. |
| `NOETL_EHDB_CROSSSTORE_PARITY_INTERVAL_SECS` | `300` | no | Seconds between background parity ticks.  **`0` disables the sampler while leaving the on-demand endpoints armed** — the split exists so an operator can gather evidence by hand without putting a recurring `GROUP BY execution_id` on the database.  Only read when `..._ENABLED` is true. |
| `NOETL_EHDB_CROSSSTORE_PARITY_SAMPLE_SIZE` | `10` | no | Executions compared per sampler tick.  Each is one indexed read plus one relay round-trip; the evidence this produces is a *rate* over a soak, which does not need volume per tick. |
| `NOETL_EHDB_CROSSSTORE_PARITY_SETTLE_SECS` | `120` | no | How long an execution must have been quiet before it is eligible.  **Load-bearing, not a tuning knob**: the mirror is best-effort and lands after the authoritative write, so an execution that is still emitting has a tier copy legitimately a few records behind.  Comparing it reports a `count` divergence that is a race rather than a defect — and a comparator that cries wolf on healthy executions gets ignored exactly when it matters. |
| `NOETL_EHDB_CROSSSTORE_PARITY_LOOKBACK_SECS` | `3600` | no | How far back the candidate scan looks.  Bounded on purpose: the tier's default backend is a pod-local log reset on restart, so an execution older than the current pod's lifetime would compare as wholly missing through no fault of the platform. |

| `NOETL_EHDB_CROSSSTORE_PARITY_LAG_TOLERANCE_SECS` | `0` | no | **The comparator's lag tolerance window** ([noetl/ai-meta#155](https://github.com/noetl/ai-meta/issues/155)).  Mirror-expected events younger than this are treated as *in flight* rather than as missing.  `0` (the default) is no tolerance, which is the pre-#155 comparator byte-for-byte.  **Required whenever `NOETL_EHDB_EVENTLOG_MIRROR_ASYNC` is `true`, and meaningless otherwise.**  With the mirror inline an event is in the tier before `emit_events` returns, so an immediate comparison is sound; with it queued, an execution sampled mid-flight has a tier copy that is legitimately behind — and this comparator is what demotes a `primary`-serving tier, so without a window it demotes healthy tiers on their own liveness.  The cut is a **prefix** taken at the first event newer than the window and excludes it from **both** sides, so a fast mirror is not scored as holding extra records.  A *latency* concession, never a coverage one: a genuinely lost event is invisible for the window and then reports `missing_event` forever.  Set it just above the observed `noetl_ehdb_eventlog_mirror_lag_seconds` p99 and no higher — a wider window is a longer blind spot.  An execution wholly inside the window scores the parity outcome `pending_mirror`, never `match`.  Published as `noetl_ehdb_crossstore_parity_lag_tolerance_seconds` so the ops alert reads the configured value instead of a copy of it.  Metrics: `noetl_ehdb_crossstore_pending_total{tier}`, parity outcome `pending_mirror`, and the two sampler controls `lag_within_window` / `lag_beyond_window`. |

### Mid-November 2026 flags (v3.163–v3.165)

Documented from `src/config/app.rs` defaults on `main` (`acc956a`). Envy maps each field from the `NOETL_*` name below. None of these were on this page before this update.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_SERVER_ADVANCE_API` | `false` | no | Worker-local drive (noetl/ai-meta#558). When true, mounts `POST /api/executions/{id}/advance` (`begin` / `apply` / `abort`) and honours the `x-noetl-local-drive` header on `command.completed`. With the flag off the route is not mounted (404) and the header is ignored. Requires `NOETL_STATE_BUILDER=offserver` plus publish-only ingest for `begin` to succeed; otherwise `begin` falls back. **Revert:** `false`. |
| `NOETL_LOCAL_DRIVE_TAIL_CAP` | `256` | no | Event-tail ring depth handed to the driving worker on `begin`. Only read when `NOETL_SERVER_ADVANCE_API` is on. |
| `NOETL_LOCAL_DRIVE_CLAIM_TTL_MS` | `5000` | no | How long a local-drive mark suppresses the normal trigger before `begin` arrives. After it lapses, the next trigger or the 8 s reconcile poller drives normally. |
| `NOETL_LOCAL_DRIVE_SWEEP` | `true` | no | Re-drive abandoned local-drive claims promptly (noetl/ai-meta#561) instead of waiting for the 8 s poller. **Inert unless `NOETL_SERVER_ADVANCE_API` is on.** |
| `NOETL_LOCAL_DRIVE_DRIVE_DEADLINE_MS` | `5000` | no | How long a `begin`-taken (Driving) local drive may run before the sweeper treats it as abandoned and drives normally. A late `apply` is refused (`not_driving`) so a step is not issued twice. |
| `NOETL_INGEST_CATALOG_FROM_DESCRIPTOR` | `false` | no | Serve the per-event `catalog_id` from the warm execute-time descriptor under the default `event_scan` read path (noetl/ai-meta#561 slice 2). A cold descriptor falls through to the scan. |
| `NOETL_PLAYBOOK_PARSE_CACHE` | `false` | no | Reuse the parsed playbook (keyed by immutable `catalog_id`) on the orchestration dispatch and apply paths. Off, every drive re-reads `noetl.catalog.content` and re-parses the YAML. |
| `NOETL_POOL_ROUTES` | *(empty)* | no | Path-prefix → command-pool routes (noetl/ai-meta#562). Comma-separated `prefix=pool` pairs, e.g. `api_integration/auth0/=auth`. An execution whose catalog path starts with a prefix (and that carries no explicit `execution_pool`) is routed to `noetl.commands.<pool>.<eid>` for its whole life. `system/` paths are never rerouted. Empty = today's routing. |
| `NOETL_EVENT_PUBLISH_BATCH` | `false` | no | Publish a multi-row event batch onto the EHDB events feed as one pipelined burst instead of one acknowledged round-trip per row (noetl/ai-meta#561). The writer already group-commits whatever is queued on a connection; a failure falls back to the per-row retry loop from the first unacknowledged row. |
| `NOETL_EXECUTION_WAIT` | `false` | no | When true, mounts `GET /api/executions/{id}/wait?timeout=s`, a long poll woken when a terminal row is written (noetl/ai-meta#559). With the flag off the route is not mounted and the tool keeps polling. **Revert:** `false`. |
| `NOETL_PLAYBOOK_AWAIT_PARK` | `false` | no | When true, `/api/execute` accepts an `await_park` request, records it in `noetl.execution_await_park`, and the server resumes the parent step when the child is terminal (noetl/ai-meta#559 2b). Drain open parks before reverting. |

`POST /api/events/seq` (v3.165.0) accepts exactly one tool's `call.done` followed by its `command.completed`. Details: [Event-sourced execution](event-sourced-execution).

Since [v3.165.3](https://github.com/noetl/server/releases/tag/v3.165.3) ([#597](https://github.com/noetl/server/pull/597), merged 2026-11-30): empty `NOETL_*` values are treated as unset (that field only; other vars still apply). A value that is present but malformed is a fatal startup error that names the variable — there is no fallback to `AppConfig::default()`. That fallback was the 2026-11-16 outage: `NOETL_EVENT_PUBLISH_BATCH=''` failed to parse as a bool and the process started with every field at its default, including an unset command bus. **Not deployed;** prod is still v3.165.2. `DatabaseConfig::from_env` still has its own defaults fallback.

## Release images (after #605)

As of [#605](https://github.com/noetl/server/pull/605) (merged to `main` 2026-11-29, 8:47 AM PST; not itself a new version tag):

1. **`release.yml`** builds and pushes the **linux/amd64** image as `ghcr.io/noetl/server:<ver>-amd64`. The `linux/arm64` GitHub Actions build is **skipped** unless the repo variable `ARM_BUILDS_ON_GITHUB=true` (rollback switch).
2. When arm64 is missing, `publish-manifest` still publishes `ghcr.io/noetl/server:<ver>` from the amd64 image (this is also what is copied to Artifact Registry; prod is amd64) and **does not move `:latest`**.
3. The **linux/arm64** image is built on the Mac Studio by `noetl/ops` `scripts/local-build/noetl-publish-mac.sh --repo server --version X.Y.Z --push`: stamps the version like `release.yml`, `podman build --platform linux/arm64`, pushes `<ver>-arm64`, then dispatches the assemble workflow.
4. **`assemble-multiarch-manifest.yml`** (`workflow_dispatch`, metadata only, no image build, about a minute) joins `<ver>-amd64` and `<ver>-arm64` into the multi-arch list `ghcr.io/noetl/server:<ver>`. Input `move_latest` defaults to true and is what moves `:latest`.

⚠ Until the Mac script has run for a given release, `ghcr.io/noetl/server:<ver>` is amd64-only and `:latest` stays on the previous release. Local kind on the Mac pulls `:latest` / version tags from GHCR, so the script has to run after each release that should be usable there. `--push` needs a GHCR credential with `write:packages` for the `noetl/server` package.

Workflow: [`.github/workflows/assemble-multiarch-manifest.yml`](https://github.com/noetl/server/blob/main/.github/workflows/assemble-multiarch-manifest.yml).

### Async event-log mirror (noetl/ai-meta#155)

The server-side mirror used to run inline on `emit_events`, so every
authoritative event paid a relay round trip plus a tier append before the write
returned — measured at **110 ms per call, 76 calls, 8.4 s per Muno planner
turn** on prod.  Behind `NOETL_EHDB_EVENTLOG_MIRROR_ASYNC` it goes through a
bounded in-process queue drained by a single task.

Backpressure is a three-rung ladder and **every rung keeps the event**:
`try_send`, then wait for capacity with a timeout, then deliver inline.  There
is no drop rung.  The third rung is the only path that can deliver out of order
relative to batches still queued for the same execution, so it is metered
separately (`queue_full_inline`) and alerted on.

⚠ **`..._MIRROR_ASYNC=true` with `..._LAG_TOLERANCE_SECS=0` is the dangerous
pairing** — the mirror is queued and the comparator has no window, so it will
demote the tier on its own liveness.  Set both or neither.  The alerts and the
revert are in
[`runbooks/noetl-ehdb-mirror-async.md`](https://github.com/noetl/ops/blob/main/runbooks/noetl-ehdb-mirror-async.md).

| variable | default | required | meaning |
| :-- | :-- | :-- | :-- |
| `NOETL_EHDB_EVENTLOG_MIRROR_ASYNC` | `false` | no | Arms the queue and the drain task, once, at startup (not lazily on first mirror — a lazy arm would make "armed" depend on traffic).  Off, `mirror_rows` takes the inline path byte-identically and this is four gauges reading 0.  Published as `noetl_ehdb_eventlog_mirror_async_enabled` so "off" and "on but the drain never started" are not the same scrape. |
| `NOETL_EHDB_EVENTLOG_MIRROR_MAX_RETRIES` | `7` | no | **The fix for [noetl/ai-meta#320](https://github.com/noetl/ai-meta/issues/320)** — how many times a failed mirror delivery is retried before the batch is declared lost. Up to 5 attempts by default. Before this, `deliver` POSTed **once** and returned `()`; every failure arm ended in a `warn!` and a discard, so a transport failure was permanent data loss in a `primary`-serving tier. Measured on prod: **9 of 144 batches (6.25%) dropped in six hours with the queue completely idle** — `enqueued 144 = drained 144`, `queue_full_inline 0` — which is why the concurrency mitigation did not stop it. Retrying is safe **only because the tier deduplicates on `event_id`** ([ehdb#352](https://github.com/noetl/ehdb/pull/352) + [worker#309](https://github.com/noetl/worker/pull/309), shipped in worker v5.131.0): the common failure here is *ambiguous* — request applied, response lost — and before the dedupe a retry of one would have written the record twice. **`0` restores the pre-fix behaviour exactly** (one attempt, then drop) and is the no-redeploy rollback. Clamped to 10. **7 is measured, not guessed:** at 4 retries / 250 ms prod still dropped 11 events at realistic load — every one the worker's tier append returning `502 ... "timed out after 2s"` while the durable writer was slow. At 7/500 the same load moved 1350 events with zero dropped, so the defaults were raised to match what prod runs (a default quietly worse than the deployed value is the [ai-meta#267](https://github.com/noetl/ai-meta/issues/267) shape). |
| `NOETL_EHDB_EVENTLOG_MIRROR_RETRY_BACKOFF_MS` | `500` | no | Base delay between retry attempts, doubled each time. Sized against **two** measured outages that differ by an order of magnitude: a liveness kill of the single relay endpoint lasts ~1.5 s, but a slow durable writer refuses appends for far longer. 500 ms doubling across 7 retries spans 0.5+1+2+4+8+16+32 = 63.5 s, and with the worker's own 2 s append timeout per attempt the window is ~80 s. ⚠ **The window trades against drain throughput.** With `DRAIN_CONCURRENCY=1` a batch that retries for 80 s blocks the drain for 80 s: a 42-execution burst backed the queue up to 446 batches and pushed 404 of them to inline delivery (rung 3), i.e. back onto the request path. It drained fully with **zero** loss, but widening the window further without raising drain concurrency would make that worse. Clamped to 10 s; junk or zero falls back to the default. |
| `NOETL_EHDB_EVENTLOG_MIRROR_QUEUE_CAPACITY` | `512` | no | Queue depth in **batches** (one `emit_events` call each), so ~40 Muno turns of headroom.  Sized to absorb a burst, not to hide a stall: past this the producer is meant to feel it, because a queue deep enough never to push back is one whose lag can exceed the parity window with nothing noticing.  A junk value falls back to the default rather than producing a zero-capacity queue. |
| `NOETL_EHDB_EVENTLOG_MIRROR_ENQUEUE_TIMEOUT_MS` | `5000` | no | How long the emit path waits for room before falling back to inline delivery.  Matches the inline relay's own timeout, so the worst case a caller can see is unchanged from the synchronous mirror. |
| `NOETL_EHDB_EVENTLOG_MIRROR_DRAIN_MAX_BATCHES` | `64` | no | Most batches one drain pass takes off the queue before delivering.  Bounds how large one execution's coalesced request can grow, so a deep queue cannot build a request past the tier's page cap.  The coalescing is what finally gives the batch-capable tier append (ehdb#317) multi-record work — it was measured inert under the synchronous mirror. |
| `NOETL_EHDB_EVENTLOG_MIRROR_DRAIN_CONCURRENCY` | `8` | no | How many **independent executions** one drain pass delivers at once, as a sliding window.  The drain used to POST strictly one batch at a time, so throughput was `1 / relay-round-trip` no matter how many executions were waiting — and on prod that was nowhere near enough: mean queue lag **170 s**, the queue permanently full, and **24.6% of batches** falling through to inline delivery **on the `/api/execute` request path**, which was the whole p95 tail (~15-17 s at concurrency 1) and the whole run-to-run bistability ([noetl/ai-meta#319](https://github.com/noetl/ai-meta/issues/319)).  ⚠ Concurrency is safe here because of this queue's shape, not because ordering is unimportant: a pass coalesces to **at most one batch per `execution_id`** and pass *N+1* does not start until pass *N* completes, so two in-flight requests are always for two different executions.  **Set to `1` to restore the old serial drain exactly** — that is the rollback, and it needs no image change.  Read per pass rather than captured at startup, so a value that changes takes effect on the next pass — but in Kubernetes the env itself only changes with a pod restart, so this is *not* tunable without a rollout.  Raise it if `queue_full_inline` is non-zero under load; lower it if the tier relay is the thing saturating. |
| `NOETL_STATE_BUILDER` | `server` | no | **LIVE ON PROD: `offserver`.** Where the orchestrator's `WorkflowState` is built. `offserver` routes the drive dispatch from the execute-time descriptor instead of rebuilding state from the event log — **zero `noetl.event` reads on the drive path**. Default `server` is the pre-change behaviour. |
| `NOETL_CHAIN_CERT` | `false` | no | **NOT ON PROD — default OFF.** Arms the chain-certified fold skip ([noetl/ai-meta#366](https://github.com/noetl/ai-meta/issues/366)): the server advances a per-execution rolling SHA-256 as it writes events, then skips `WorkflowState::from_events` when the digest proves the chain has not moved. Off, `observe` returns before taking any lock and **no path reaches a skip** — byte-identical behaviour. Revert = unset the var; per-deployment, immediate, no rebuild. ⚠⚠ **REQUIRES A SINGLE SERVER REPLICA.** The roller is a *change detector*, not a chain identity, so it is only valid while ONE process ingests the chain. Prod runs `noetl-server-rust-embedded` as a 1-replica StatefulSet, which is what makes this sound; **a replica increase MUST unset this flag first.** `divergences()` fails the skip closed globally if this process is ever proven to have missed an event, but that is a backstop, not a licence to scale. ⚠ Also **do not raise `MAX_COMMIT_BATCH`** while this is on: measured -0.90% append throughput at 512 (in-gate) and -2.66% at 2000 (out-of-gate). See [chain-certified-fold-skip](chain-certified-fold-skip). |
| `NOETL_RECONCILE_MAX_NOOPS` | `225` | no | ⚑ **Incident knob — bounds a re-drive loop.** The reconcile poller ticks every 8 s, so 225 is ~30 minutes of an execution not advancing before its cache entry is evicted. `0` disables the cap and restores the pre-fix behaviour: **re-drive forever**. That is what prod was running when a truncated event log left **53 executions whose WAL chain could never complete**, each re-driven every 8 s indefinitely ([noetl/ai-meta#315](https://github.com/noetl/ai-meta/issues/315)). Hitting the cap is **not destructive** — it evicts a cache entry, emits nothing to the event log, and is self-healing: any later real event recreates the slot and resumes driving. ⚠⚠ **This is a count of POLLER ITERATIONS, not minutes.** "225 ≈ 30 min" assumes an 8 s tick; measured on prod 2026-09-24 the loop ticked once per **299 s** (~37x slower, two independent signals), making 225 polls **18.7 hours**. The cap had never fired in production through three rounds of fixes; see [Reconcile give-up](reconcile-give-up). Check `noetl_reconcile_giveup_total{reason="max_noops"}` before assuming it is bounding anything — a **0 there with `offserver_retry` still climbing means the cap is inert, not that nothing is stuck**. |
| `NOETL_NONCONVERGENCE_SWEEP_ENABLED` | `false` | no | ⚑ **Incident knob — default OFF, and prod does not set it.** Arms the non-convergence sweep, which terminates executions that are provably stuck. Off, the task spawns and returns immediately, scanning nothing, so behaviour is byte-identical. Instant rollback = flip back to `false`; no state is carried between ticks. ⚠ Worth knowing it exists during an incident: it *would* have bounded the #315 re-drive, but it was off and prod never set the flag, so all seven of its outcome series read 0. |
| `NOETL_NONCONVERGENCE_GRACE_SECS` | `86400` (24 h) | no | How long an execution must be non-advancing before the sweep will consider it. **A safety margin, not a tuning knob.** Values below `MIN_NONCONVERGENCE_GRACE_SECS` are raised to it at startup, loudly. |
| `NOETL_NONCONVERGENCE_STUCK_CLAIM_SECS` | *(see field docs)* | no | ⚠⚠ **Read the field docs before setting this.** It treats a long-held command claim as evidence of a wedged worker — but there is **no per-command progress signal** on prod, so nothing distinguishes "held by a live worker grinding through a slow step" from "held by a live worker and wedged". Absent that signal **this is a timeout, not a proof, and it can terminate healthy work.** Reinstating a per-command progress signal is the prerequisite for making it safe. |
| `NOETL_NONCONVERGENCE_SWEEP_INTERVAL_SECS` | `300` | no | Sweep tick interval. Cadence, not transaction latency. |
| `NOETL_NONCONVERGENCE_SWEEP_MAX_PER_TICK` | `20` | no | Most executions the sweep will act on per tick — the blast-radius bound. |
| `NOETL_NONCONVERGENCE_SWEEP_SCAN_LIMIT` | `500` | no | Rows the sweep scans per tick. |
| `NOETL_EHDB_SINK_MIRROR` | `false` | no | ⚑ **Gated OFF deliberately.** Mirrors the projector sink into the event-log tier ([noetl/ai-meta#307](https://github.com/noetl/ai-meta/issues/307)). Accepts `1`/`true`/`on`/`enabled`. ⚠ It is off because enabling it produced the **opposite** defect: 45 tier records against 30 authoritative, mechanism unpinned ([noetl/ai-meta#313](https://github.com/noetl/ai-meta/issues/313)). ⚠⚠ Its first verification **passed for the wrong reason** — `extra_event` read 0 at the same instant `compared` read 0, i.e. the comparator had not sampled those executions yet. "It looked fine in a burst" is what produced this flag. |
| `NOETL_ORPHAN_SWEEP_INTERVAL_SECS` | `60` | no | Orphan-sweep tick interval. The sweep itself is armed by `NOETL_ORPHAN_SWEEP_ENABLED` (live `true` on prod). |
| `NOETL_ORPHAN_SWEEP_GRACE_SECS` | `180` | no | How long a candidate must look orphaned before the sweep acts. |
| `NOETL_ORPHAN_SWEEP_LOOKBACK_SECS` | `500` | no | How far back the sweep looks for candidates. |
| `NOETL_ORPHAN_SWEEP_MAX_PER_TICK` | `20` | no | Blast-radius bound per tick. |
| `NOETL_ORPHAN_SWEEP_SCAN_LIMIT` | `500` | no | Rows scanned per tick. |
| `NOETL_ORPHAN_WORKER_TTL_SECS` | `90` | no | How long a worker registration survives without a heartbeat before its claims are treated as orphaned. |
| `NOETL_EVENT_READ_PATH` | `event_scan` | no | **LIVE ON PROD: `event_scan`** (the default). Where hot-path reads resolve from. `audit_only` serves `inherit_parent_trace` from the in-memory execute-time descriptor, taking another `noetl.event` read off the path; a cold descriptor falls through to the scan and is counted `scan`. |
| `NOETL_PERMANENT_LOG_LEAN` | `false` | no | **LIVE ON PROD: `true`.** Stages an oversized command context to the result store and keeps a reference in the event, rather than the whole payload. Recovery/status readers resolve it via `hydrate_result_reference`. Metric: `noetl_permanent_log_lean_stage_failed_total`. |
| `NOETL_ORCH_RETRIGGER_ON_CLEAR` | `false` | no | **LIVE ON PROD: `true`.** Re-drives a trigger dropped by the orchestrate serialisation guard as soon as the in-flight marker clears, instead of waiting out the 8 s reconcile poller. Kind measurement: 5 drops → 5 re-drives at 637-1603 ms, stalls 3/40 → 0/30. **Revert:** set `false` — per-deployment, immediate, no rebuild. |
| `NOETL_ORPHAN_SWEEP_ENABLED` | `false` | no | **LIVE ON PROD: `true`.** Arms the orphan sweep. Off, the sweep scans nothing each tick and behaviour is byte-identical to before it existed. Instant rollback = flip back to `false`. Interval / grace / lookback / scan-limit / max-per-tick have their own `NOETL_ORPHAN_SWEEP_*` vars. |
| `NOETL_SHARD_SUBJECT_ROUTE` | `false` | no | **LIVE ON PROD: `true`.** Publishes commands on a shard-qualified subject. A broad-filter consumer still receives the command and falls through to the Phase-4 NAK path, so this is additive rather than a cutover. |
| `NOETL_CATALOG_SNAPSHOT` | `off` | no | **LIVE ON PROD: `digest`.** Whether, and how much, to snapshot at execution start — `off` / `digest` / a content-carrying mode. ⚠ Because prod runs `digest`, the snapshot's catalog read is **not** free; it was a fourth read of the same row until noetl/ai-meta#319 P2 collapsed them. Cap: `NOETL_CATALOG_SNAPSHOT_MAX_BYTES`. |
| `NOETL_CATALOG_LOG` | `off` | no | **LIVE ON PROD: `shadow`.** Whether catalog registrations are also recorded to the catalog tier. `shadow` records without serving. |
| `NOETL_CATALOG_CAS` | unset (off) | no | Content-addressed catalog (noetl/ai-meta#548). Strict `"true"`. At boot, creates `noetl.catalog_blob` / `catalog_digest` / `catalog_source` / `execution_catalog_pin` best-effort, then **detects** them; when they are absent every CAS flag behaves as off and one ERROR line says so. With it on, register computes the `sha256:` digest, skips the new version when the body equals the path's latest, and records sources; mounts `/api/catalog/{resolve,blob/{digest},sources,pin/{id}}`. See [Content-Addressed-Catalog](Content-Addressed-Catalog). |
| `NOETL_CATALOG_PINNING` | unset (off) | no | Execution pinning (noetl/ai-meta#548). Strict `"true"`; needs `NOETL_CATALOG_CAS`. Execute writes a pin (root's `catalog_id` watermark) before `playbook_started`; a child of a pinned execution resolves inside it. ⚠ **Behaviour change when flipped:** `version`/`digest` on `/api/execute` (and the playbook tool's `version:`) start being honoured — they were silently ignored. Fail-closed: if the pin cannot be written, the execute fails. |
| `NOETL_CATALOG_HOT_RELOAD` | unset (off) | no | Lets `path@latest` inside a pinned tree float to the newest version, only for paths the **root** playbook lists in `metadata.catalog.hot_reload`. Off → such a call is refused by name, never silently pinned. |
| `NOETL_CATALOG_DISCOVERY` | unset (off) | no | Cross-cluster catalog discovery (noetl/ai-meta#548 Phase 2): the advertiser, `POST /api/catalog/peer/resolve` (signed) and `POST /api/catalog/locate` (internal token), plus locate-on-miss in execute for roots. Needs `NOETL_CATALOG_CAS`, `NOETL_INSTANCE_REGISTRY` and `NOETL_CATALOG_PEER_KEY_FILE`; any missing one is logged at ERROR and discovery stays off. |
| `NOETL_CATALOG_PEER_KEY_FILE` | unset | with discovery | Path to this server's ML-DSA-87 instance key: the `noetl instance init` JSON `{alg, instance_id, seed}`. **Secret**: GSM → Secret Store CSI in GKE. A file whose `instance_id` disagrees with its seed is refused. |
| `NOETL_CATALOG_PEERS` | empty | no | Control planes to advertise to: `url[#audience],…` (audience defaults to `noetl`). Empty means this server answers and locates but does not advertise. |
| `NOETL_CATALOG_SELF_URL` | `NOETL_PUBLIC_SERVER_URL` | with peers | The endpoint peers fetch from, advertised in the registration. |
| `NOETL_CATALOG_ADVERT_SECS` | `60` | no | Advert period (5..=3600). |
| `NOETL_CATALOG_URI_FETCH` | unset (off) | no | Allows direct source fetch (`minio+http(s)://`, `s3://`, `gs://`, `az://`, `https://`). Fail-closed: nothing is fetched without a matching `NOETL_CATALOG_URI_ALLOW` glob. |
| `NOETL_CATALOG_URI_ALLOW` | empty | with fetch | Comma-separated globs over full source URIs (`*` matches any run). |
| `NOETL_CATALOG_READ_SOURCE` | `postgres` | no | **LIVE ON PROD: `verify`.** Where `get_latest` resolves from. `verify` compares the relation's answer against Postgres and records the outcome, **serving the Postgres answer either way**; `tier` is the cutover and is a held owner decision. Cache TTL: `NOETL_CATALOG_READ_CACHE_SECS` (default 60 s). |
| `NOETL_DATABASE_ROUTES_AUTH` | *(see below)* | no | **LIVE ON PROD: `disable_execute`.** Which of [noetl/ai-meta#312](https://github.com/noetl/ai-meta/issues/312)'s four options governs the database routes. `disable_execute` refuses `POST /api/postgres/execute`, the arbitrary-SQL surface that had no authentication. |
| `NOETL_INTERNAL_AUTH_MODE` | `credentials` | no | Which credential source the internal auth gate resolves against — `credentials` / `keychain` / `internal`. Governs the router-level bearer gate over the privileged route groups ([noetl/ai-meta#303](https://github.com/noetl/ai-meta/issues/303)), which shipped in **shadow: it records what it would reject and rejects nothing**. Enforcement is a separate per-group decision. |
| `NOETL_OFFSERVER_ATTACH_TAIL` | `false` | no | **LIVE ON PROD: `false`** (the default). Carries the freshly-published event tail to the worker on the drive dispatch so it can advance its WAL index without waiting on the global-stream drain. ⚠ Left off deliberately — enabling it previously broke auth ([noetl/ai-meta#156](https://github.com/noetl/ai-meta/issues/156)). Ring cap: `NOETL_OFFSERVER_TAIL_CAP`. |
| `NOETL_OFFSERVER_TAIL_PLAYBOOK_PREFIXES` | *(empty)* | no | **LIVE ON PROD: `muno/playbooks/itinerary-planner,automation/agents/mcp/`.** Comma-separated catalog-path prefixes the tail-attach applies to. ⚠ Inert while `NOETL_OFFSERVER_ATTACH_TAIL` is `false` — which it is, so this list currently selects nothing. |
| `NOETL_EHDB_EVENTLOG_MIRROR_FLUSH_TIMEOUT_MS` | `10000` | no | How long SIGTERM waits for the queue to empty.  Without the flush a rolling restart drops queued events permanently — nothing retries a mirror — and they surface later as `missing_event` divergence with nothing pointing at the cause.  Whatever is still pending at the deadline is counted as `shutdown_abandoned` so it stays attributable. |

Metrics: `noetl_ehdb_eventlog_mirror_queue_total{outcome}` over the closed set
`enqueued` / `enqueued_after_wait` / `queue_full_inline` / `queue_closed_inline`
/ `drained` / `shutdown_abandoned`; `noetl_ehdb_eventlog_mirror_lag_seconds`
(enqueue → durable, the evidence the parity window is respected rather than
assumed); `noetl_ehdb_eventlog_mirror_pending_events` (the coverage gauge — a
stalled queue publishes **no** lag observations, so its histogram reads exactly
like an idle system and only this gauge separates the two);
`noetl_ehdb_eventlog_mirror_queue_depth`; `noetl_ehdb_eventlog_mirror_async_enabled`.
All pinned at 0 unconditionally.


### Dead-letter listing — noetl/ai-meta#422

**New endpoint, v3.123.0** — `GET /api/internal/events/dead-letter`
(noetl/server#495). The sibling `POST` on the same path parks events; this reads them
back. Until it existed the table was **write-only**: the only other `SELECT` read back
the rows an insert had just written, to decide whether the caller may ack, which is
durability confirmation rather than a reader.

```
GET /api/internal/events/dead-letter?execution_id=<id>&include_resolved=<bool>&limit=<1..1000>
→ { outstanding, returned, limit, rows }
```

| field | meaning |
| :-- | :-- |
| `outstanding` | **total** unresolved rows in the table, ignoring `limit` and `execution_id` |
| `returned` | rows in this response |
| `limit` | the limit actually applied, after clamping to `1..=1000` (default 100) |
| `rows` | `execution_id, event_id, catalog_id, event_type, node_name, reason, parked_by, parked_at, resolved_at` |

`outstanding` is reported separately **on purpose**: a list truncated by `limit` tells
you what you can see, not how much there is, and the failure this table exists for is a
backlog nobody noticed. It is the first query to use
`idx_event_dead_letter_outstanding`, the partial index on
`parked_at DESC WHERE resolved_at IS NULL`.

#### ⚠⚠ No `payload`, and that is the security design

A parked row carries the raw event payload, and an event payload can carry **resolved
credential values** — which is why every response surfacing execution state goes
through the response-boundary scrub. This listing does not wire a reader through scrub:
**it does not read the column at all.** The cheapest way to be certain a credential
cannot leak through a response is for the response never to contain the field.

Enforced by `the_listing_select_never_reads_payload`, which asserts the column constant
**and** the serialised struct — adding the field to only one would still change what
reaches a client — and which checks the constant parses to 9 columns before asserting
what is absent, so a truncated constant cannot satisfy it vacuously.

The consequence is deliberate: **enough to triage, not enough to replay.** `reason` plus
`event_type` identifies the poison class. Reconstructing an event needs the payload, and
that is a separate decision with its own scrub design — tracked on
[noetl/ai-meta#422](https://github.com/noetl/ai-meta/issues/422) together with a
`/metrics` gauge for the backlog, which does not exist yet (you can *ask* for
`outstanding`; nothing publishes it, so nothing can alert on it).

#### Auth

`RequireInternalApiToken`, identical to the writer, because it **enumerates execution
ids**. Registered on the same route in the same router group, so it also inherits that
group's `auth_gate::gate` layer. No new auth posture — compare
[noetl/ai-meta#303](https://github.com/noetl/ai-meta/issues/303), where an enumerating
endpoint answered 200 with decrypted data and no `Authorization` header.

#### When it returns anything

`NOETL_MATERIALIZER_DEAD_LETTER` is **off on every prod workload**, so nothing is parked
and this returns `outstanding: 0`. That flag changes delivery guarantees — an event that
would be redelivered for ever is instead acked and parked — so arming it is a deliberate
decision, and the recorded sequencing is **build the reader first**, which this is half
of.

### Mirror repair sweep — noetl/ai-meta#342

Added here 2026-10-04. These four were read by the binary and documented nowhere,
which Rule 2a forbids; `drift-audit.sh env-docs` reported them.

⚠⚠ **`NOETL_EHDB_MIRROR_REPAIR_SWEEP=true` is LIVE on prod** (on
`StatefulSet/noetl-server-rust-embedded`), so this is an armed background writer
that had no row on this page. The module header says it "deploys inert and arming
is a separate, reversible step" — the arming happened and was not written down.

⚠ And it is currently **unobservable**: every metric this sweep records comes from
the server, whose pod has been scraped by nothing since 2026-09-09
([noetl/ai-meta#410](https://github.com/noetl/ai-meta/issues/410)). Treat its
counters as unknown rather than zero until that apply lands.

| Variable | Default | Required | Notes |
| :-- | :-- | :-- | :-- |
| `NOETL_EHDB_MIRROR_REPAIR_SWEEP` | `false` (off) | no | **Arms the background tier-repair sweep.** Re-mirrors events the comparator reports absent from the EHDB event-log tier, reading Postgres (authoritative, never written here) and re-appending through the same `mirror_rows` chokepoint the live path uses. ⚠ Strict: `sweep_armed` is `matches!(raw.map(str::trim), Some("true"))`, so `1`, `yes`, `TRUE` and `on` all read as **off** — the armed state is unambiguous from a manifest. ⚠ The predicate is a pure function on purpose: the original test asserted only that the parse agreed with the env, which *any* parse satisfies including one armed by default, and a mutation flipping the default survived it. **Live on prod = `true`.** |
| `NOETL_EHDB_MIRROR_REPAIR_INTERVAL_SECS` | `120` | no | Seconds between passes. Parsed by `env_u64`, which **discards 0 and non-numeric values and falls back to the default** (`.filter(|v| *v > 0)`) — so unlike the sampler below there is no "0 disables it" escape. Disabling is `SWEEP=false`. |
| `NOETL_EHDB_MIRROR_REPAIR_MAX_PER_PASS` | `25` | no | Maximum executions repaired per pass. The cap exists because unbounded repair against a `primary`-serving tier is its own hazard. |
| `NOETL_EHDB_MIRROR_REPAIR_LOOKBACK_MINS` | `180` | no | How far back each scan looks for executions to check. Bounded for the same reason. |

A fifth knob is **deliberately not an env var**: the in-memory hint set is capped at
`HINT_CAPACITY = 4096` in code. It is a latency hint, not the correctness mechanism —
if the process dies or the set overflows the scan still finds the gap, because the
gap *is* the record. Making it durable would create a second source of truth about
work the data already implies.

### Chain root-invariant sampler — noetl/ai-meta#362

Added here 2026-10-04, same Rule 2a gap.

| Variable | Default | Required | Notes |
| :-- | :-- | :-- | :-- |
| `NOETL_CHAIN_INVARIANT_SAMPLE_SECS` | `300` | no | Interval for the background sampler publishing how many executions have one root, multiple roots, or none, as `noetl_chain_root_invariant` labelled by kind. ⭐ **`0` disables it** — an off switch that is not a code change. It also publishes a sampled-at marker, because a gauge with no freshness marker reads identically whether it was written a second ago or the sampler died an hour ago. Exists because the equivalent endpoint sits behind the internal-token gate and the image carries no `curl`, which made the number unmeasurable on prod; this puts it on the unauthenticated `/metrics` surface where the other signals live. |
| `NOETL_CHAIN_INVARIANT_WINDOW_HOURS` | `168` (7 days) | no | How far back each sample counts, **clamped to 1..=9600** (400 days), so a mistyped value cannot turn one grouped query into a full-table scan. Costs one grouped query per interval. |
| `NOETL_CHAIN_RETENTION_HOURS` | unset (off) | no | **Chain-store retention sweeper** ([noetl/ai-meta#506](https://github.com/noetl/ai-meta/issues/506)). Deletes a partition under `NOETL_CHAIN_POPULATE_DIR/chain/` when its execution is not in the active orchestration cache, its `wm` (rewritten on every populate) is older than this many hours, and it has a `cov` file. Unset or `0` = off, and `noetl_chain_retention_hours` then reads 0. Also off when `NOETL_CHAIN_POPULATE` is off. ⚠ Why it exists: the store keeps 2 files per event + 6 inodes per execution and nothing else removes them; prod `/data` reached 92% of inodes at 33% of bytes on 2026-11-03. Safe because the store is a cache of `noetl.event`: the only writer repopulates a missing partition from the log on the next read, and finished executions are never read again. ⚠ A partition with no `cov` is never deleted: `populate_from_log` removes `cov` on a detected divergence and keeps the events as evidence. Each delete re-checks age and activity while holding the chain-store lock. |
| `NOETL_CHAIN_RETENTION_INTERVAL_SECS` | `600` | no | Seconds between sweeps, floored at 30. A sweep reads one directory listing plus one `stat` per partition; it never walks event files. `noetl_chain_retention_swept_at_seconds` is the freshness marker. |
| `NOETL_CHAIN_RETENTION_MAX_PER_PASS` | `500` | no | Most partitions deleted in one sweep; the rest count as `deferred` and go next pass. Bounds both the lock hold count and the unlink I/O per pass (~170 unlinks per partition at prod's average size). |

### References in state

| Variable | Default | Required | Notes |
| :-- | :-- | :-- | :-- |
| `NOETL_REFS_IN_STATE` | **`true`** | no | **References-in-state** ([noetl/ai-meta#115](https://github.com/noetl/ai-meta/issues/115) Phase 1, from #101). When true the orchestrator stops resolving over-budget result references back to inline data: it keeps the reference plus an `extracted` predicate block, and the `_ref`/`_store` locator accessors, on the event — so state and command context carry references rather than bulk payloads. A 1.7 MB step output no longer balloons every `command.issued`, and drive state stays bounded. The orchestrator evaluates `when:`/`set:` off the small `extracted` block; the worker resolves the full reference at render time only for inputs that bind the bulk. ⚠ Mapped by `envy` from the struct field, **not** a literal `env::var`, which is why a read-set scan grepping `env::var` misses it — the same undercount that made the August server read-set read 56 instead of 152. Set `false` to revert to resolve-inline. Prod sets it nowhere, so prod runs the `true` default. |

### EHDB projection tier (tier 2) — noetl/ai-meta#265

**Built, kind-gated, and NOT serving anywhere.** Every variable below is
default-off, and prod sets none of them. Turning any of them on is a per-step
decision recorded in
[`playbooks/265-projection-tier/CUTOVER.md`](https://github.com/noetl/ai-meta/blob/main/playbooks/265-projection-tier/CUTOVER.md)
and needs an explicit go from the owner.

The tier mirrors **`noetl.projection_snapshot`** — the orchestrator read model —
and NOT `noetl.projection`, which is a dead Python-era table with 0 rows and no
Rust writer. A comparator pointed at that one would report perfect parity
forever against a tier that mirrors nothing.

Two facts that shape everything here:

- **The incumbent writes sparsely.** A 13-event execution completes and gets
  **no** snapshot row: the orchestrator's self-write needs a throttled
  consistency COUNT to land in the same pass, and on a short execution the two
  never coincide. So "0 divergences" over an unmeasured population is a vacuous
  pass — read `noetl_ehdb_projection_snapshot_gate_total` (the coverage
  denominator) in the same breath.
- **`tier` read mode makes the tier an input to the incumbent.**
  `POST /api/internal/projection/advance` rebuilds *then* saves, so a wrong
  snapshot that got served would be folded forward and written back — and the
  comparator would then report `match`, because both stores agree on the
  corrupted value. `verify` mode cannot do this. That is why `verify` is not an
  optional intermediate step.

| variable | default | required | meaning |
| :-- | :-- | :-- | :-- |
| `NOETL_EHDB_PROJECTION_MIRROR_SOURCE` | unset (no mirror) | no | Arms the server-authored mirror on the **exact** string `server`; anything else is off. The mirror sits **inside** `orch_snapshot::save`, the single `INSERT INTO noetl.projection_snapshot` in the service, so a bypass would have to be a second INSERT — which a guard test counts rather than names. Fires only after the upsert succeeds, so the tier can never be ahead of the incumbent by way of a write that did not happen. A **separate variable** from the event log's: sharing one would arm tier 2 on the next rollout, since prod already sets tier 1's. Metrics: `noetl_ehdb_projection_mirror_total{outcome}` over `mirrored`/`unconfigured`/`unavailable`/`degraded`, pinned at 0. |
| `NOETL_EHDB_PROJECTION_PARITY_ENABLED` | `false` | no | The cross-store comparator against `noetl.projection_snapshot`. Read-only; it has no serve effect. Content parity here is **stronger than the event log's**: `orch_snapshot::save` already computes `sha256(snapshot)` and the mirror carries that value verbatim, so the comparator compares two copies of **one** value rather than two derivations. Scoped per execution — a whole-table presence check would report ~3,320 missing rows on day one, because snapshots outlive their events by 138×. Metrics: `noetl_ehdb_crossstore_parity_total{tier="projection",outcome}`, `..._divergence_total{tier="projection",kind}` over 8 kinds, and `noetl_ehdb_projection_control_total{control,result}` — 9 self-controls that make a zero readable. |
| `NOETL_EHDB_PROJECTION_READ_SOURCE` | `postgres` | no | **The only variable here that changes what a caller receives.** `postgres` is the pre-#265 read exactly — no relay call, no extra query, so a tier that is off costs nothing. `verify` reads **both** and serves the tier only when it agrees on version *and* checksum: safe by construction rather than by the checks being right, because the fallback is already in hand. `tier` serves from the tier and reads the incumbent only on a demote. Anything unrecognised resolves to `postgres`, warned once per distinct value — a typo must not take reads off the incumbent. Metrics: `noetl_ehdb_projection_read_total{outcome}`, one label per demote reason. |
| `NOETL_EHDB_RECOVERY_SOURCE` | `spine` | no | **Where a recovery fold resolves its events (noetl/ai-meta#307).** `spine` is the pre-#307 behaviour exactly: fold only from the worker's in-memory state-builder index. That index holds **in-flight** executions and evicts them on completion, while the comparator by its nature asks about **completed** ones — so coverage was ~0 *by construction*, and nothing said so except a zero, which reads the same as healthy and quiet. `verify` attempts the durable EHDB event-log tier when the spine refuses, records what it *would* have done, and still returns the spine's refusal — the dark-launch rung, so coverage becomes measurable without anything unproven driving an execution. `tier` serves from it. Unrecognised resolves to `spine`, warned once per distinct value; the direction matters, because falling *forward* would let a typo silently change which store drives executions. Metrics: `noetl_ehdb_recovery_fold_total{source,outcome}` (every pair pinned at 0 — the value being read here *is* a zero, and an absent series would be indistinguishable from one) and `noetl_ehdb_recovery_source_info{mode}`, which publishes the mode because otherwise "the tier never folded" and "the tier fallback is off" are the same evidence. |
| `NOETL_EHDB_PROJECTION_MIRROR_ASYNC` | `false` | no | Takes the mirror off the orchestrator's write path — `save` is called from the inline self-write in `trigger_orchestrator_inner`. Never-drop ladder: `try_send`, then `reserve().await` with a timeout (real backpressure), then inline delivery. **Requires a non-zero tolerance window below**; with a zero window the process **refuses to arm**, stays inline, logs `REFUSING to arm the async projection mirror`, and leaves `noetl_ehdb_projection_mirror_async_enabled` at 0. Set both or neither. |
| `NOETL_EHDB_PROJECTION_PARITY_LAG_TOLERANCE_SECS` | `0` | no | How long the comparator forgives a tier that is merely **behind**. Forgives **lateness only** — `missing_execution` and `stale_version`, the two shapes an in-flight snapshot produces. A tier **ahead** of the event log is divergent at any window size, because a mirror that has not caught up cannot produce a record claiming an event that does not exist. An execution inside the window scores `pending_mirror` and publishes **no** divergence evidence (an untaken comparison is not a divergence — server#354/ai-meta#264 is the record of getting that wrong on tier 1). Published as `noetl_ehdb_projection_parity_lag_tolerance_seconds` so an alert reads the value rather than a copy of it. Set it just above the observed `noetl_ehdb_projection_mirror_lag_seconds` p99 and no higher: a wider window is a longer blind spot. |
| `NOETL_EHDB_PROJECTION_MIRROR_QUEUE_CAPACITY` | `512` | no | Queue depth in snapshots. Sized to absorb a burst, not to hide a stall. |
| `NOETL_EHDB_PROJECTION_MIRROR_ENQUEUE_TIMEOUT_MS` | `5000` | no | How long the writer waits for room before delivering inline. Matches the inline relay's own timeout, so the worst case a caller sees is unchanged. |
| `NOETL_EHDB_PROJECTION_MIRROR_DRAIN_MAX` | `64` | no | Most snapshots one drain pass takes before delivering. |
| `NOETL_EHDB_PROJECTION_MIRROR_FLUSH_TIMEOUT_MS` | `10000` | no | How long SIGTERM waits for the queue to empty. What is still pending at the deadline is counted `shutdown_abandoned`, because a snapshot lost at exit surfaces later as a divergence with nothing pointing at the cause. |

Demote reasons on `noetl_ehdb_projection_read_total{outcome}` — one label each,
never a single `demoted`, because they want opposite operator responses:

| outcome | fault? | meaning |
| :-- | :-- | :-- |
| `served_tier` | — | the read came from the tier |
| `disabled` | no | `READ_SOURCE=postgres`; the read never touched the tier |
| `missing` | **no** | the tier holds nothing for this execution — every execution predating the mirror arming |
| `no_incumbent` | **no** | neither store has a snapshot yet; the normal state of a short execution |
| `unconfigured` | **no** | `NOETL_EHDB_WORKER_QUERY_URL` unset |
| `stale_within_window` | **no** | behind, inside the tolerance window — the async mirror working |
| `stale_version` | yes | behind, past the window |
| `version_ahead` | **yes — the dangerous one** | the tier claims a version above `MAX(event_id)`. Serving it would skip events and return a state that never existed |
| `checksum` | yes | the record's digest does not describe its own body |
| `no_body` | yes | a digest with no snapshot: verifiable, not servable |
| `divergent` | yes | `verify` mode: same version, different digest |
| `unavailable` / `unreadable` | yes | the relay failed / answered with something that is not a record set |
| `undeserialisable` | yes | the body does not parse as a `WorkflowState` |

Coverage: `noetl_ehdb_projection_snapshot_gate_total{outcome}` —
`written` / `skipped_unsettled` / `skipped_interval` / `skipped_projector_owns`
/ `skipped_no_state`, recorded at the **gate** rather than at the writer,
because the writer only sees the passes that got through. ⚠ This counter has
never been observed moving end-to-end: the kind cluster's executions do not
reach `trigger_orchestrator_inner`. Its labels are unit-tested; **watch it on
the first prod shadow.**

Kind-gate evidence: `playbooks/265-projection-tier/RESULTS.md` (phase A, 9 arms),
`RESULTS-B1.md` (read-serve, 8 arms / 129 assertions),
`RESULTS-G3.md` (async mirror + window, 6 arms / 75 assertions).

**`GET /api/ehdb/parity/executions/{id}` — the `tier_query_source` reply field**
([ai-meta#257](https://github.com/noetl/ai-meta/issues/257) PR 4; introduced by
[server#347](https://github.com/noetl/server/pull/347), worker half
[worker#272](https://github.com/noetl/worker/pull/272)).  The verdict
body now names **which store it compared against**, echoed from the worker
tier-route reply the relay hop returned: `local` (that pod's own tier store) or
`service` (the writer-fronted tier service).

This exists because a `match` verdict is only as meaningful as the store behind
it.  With workers on the default `NOETL_EHDB_TIER_QUERY_SOURCE=local` and more
than one replica, the relay hop resolves the pool's ClusterIP Service and the
comparator reads **whichever pod it happened to reach** — measured at three
replicas, the same execution returned `divergent` / `match` / `divergent`
depending only on which pod the relay was pinned at.  Without this field the
three verdicts are indistinguishable in the response body, and a soak that
sampled one replica would report a clean tier that is two-thirds empty.

⚠ **The field is for attribution, not proof.**  A defect can keep
`tier_query_source: service` truthful-looking while the pod serves from its
local store — one mutation did exactly that, passing the label check and failing
only the data checks.  Read it to know *what was compared*; read `matched` /
`authoritative_count` / `divergences` to know *whether it agreed*.  A soak that
produced no `divergent` verdict **and** no `match` verdict has measured nothing:
require positive matches, sampled from more than one replica.

**The mirror outcome metrics — `dropped` is the loss counter**
([ai-meta#320](https://github.com/noetl/ai-meta/issues/320)).  `noetl_ehdb_eventlog_mirror_total{outcome}`
is one sample per **batch**, and the closed set is now
`mirrored` / `recovered` / `dropped` / `unconfigured` / `unavailable` / `degraded`,
all pinned at 0.

| outcome | means |
| :-- | :-- |
| `mirrored` | delivered on the first attempt |
| `recovered` | delivered on a retry — a flapping relay stays visible instead of reading as healthy |
| **`dropped`** | **retries exhausted; these authoritative events will never reach the tier** |
| `unconfigured` | 501/405 — a rollout state, deliberately **not** retried |
| `unavailable` / `degraded` | terminal only when `..._MAX_RETRIES=0`; otherwise counted per-attempt on `noetl_ehdb_eventlog_mirror_attempt_total{outcome}` |

⚠⚠ **Why this counter had to exist.**  Before it, a discarded batch was filed under
`unavailable`, which reads like a transport blip rather than data loss — and **none of
the 18 prod alert policies referenced it**.  All four mirror alerts watch
`..._mirror_queue_total` (queue-full, stalled, shutdown-abandoned) or the lag histogram,
i.e. **the enqueue ladder that the module header documents as "never a drop"**, and not
the delivery step that actually drops.  The queue read perfectly healthy for days while
events were being lost.  The alert to add is
`increase(noetl_ehdb_eventlog_mirror_total{outcome="dropped"}[10m]) > 0`.

A drop also logs at **`error`** level with the `event_ids`, so a loss is repairable from
logs via `POST /api/ehdb/repair/executions/{id}` rather than only discoverable by
diffing both stores afterwards.

**`POST /api/ehdb/repair/executions/{execution_id}` — scoped tier repair**
([ai-meta#313](https://github.com/noetl/ai-meta/issues/313) /
[ai-meta#320](https://github.com/noetl/ai-meta/issues/320); introduced by
[server#399](https://github.com/noetl/server/pull/399), v3.101.0).  Re-mirrors
**only** the event IDs the cross-store comparator reports as absent from the
EHDB event-log tier for one execution.  No env var arms it — it is an
unconditional route, inert until called.

It exists because #320 dropped a failed mirror delivery silently, so the tier
carries a completeness deficit that no amount of waiting closes: a lost event
is not late, and the comparator's lag tolerance window (above) forgives
lateness only.  Measured over the 100 executions the parity API exposes, the
structural lag was **0** and the real deficit **318 events across 52
executions**, 303 of them inside the #320 load-run window.

Four properties, each held by a gate that a mutation breaks:

| property | what it means |
| :-- | :-- |
| **scoped** | fetches and re-mirrors only the absent IDs (`WHERE execution_id = $1 AND event_id = ANY($2)`), never the whole execution |
| **idempotent** | a second call is a no-op, because the tier append path deduplicates on `event_id` ([ehdb#352](https://github.com/noetl/ehdb/pull/352) + [worker#309](https://github.com/noetl/worker/pull/309)) |
| **non-inflating** | both the before and after comparisons run under `ParityRecording::Inspect` |
| **honest** | the outcome is keyed on the **post-repair missing count**, not on rows delivered, so an ID unrecoverable from `noetl.event` is reported as unrecoverable rather than laundered into success |

⚠ The non-inflating property is the one to hold onto.
[ai-meta#264](https://github.com/noetl/ai-meta/issues/264) recorded that the
parity *endpoint* writes the counter its own paging alert reads, so
investigating a divergence inflates it.  A repair endpoint comparing under
`Record` would do the same thing **twice**, while claiming to fix it — the
divergence counter would climb during a successful repair.

The comparator's `CrossStoreReport` gained `missing_event_ids: Vec<i64>` in the
same change (`skip_serializing_if = "Vec::is_empty"`, so the wire shape is
unchanged when nothing is missing).  That list is this endpoint's input.

**Not yet run against prod.**  Released in v3.101.0; whether that image is
rolled is a separate question, and invoking the route is an operator action
either way — there is no sampler and nothing calls it on a timer.  Repairing
the measured deficit is an owner scope decision, not a background task.
| `NOETL_AUTO_RECREATE_RUNTIME` | `true` | no | If `true`, the server re-registers the `noetl.runtime` row for itself at startup if missing.  Set `false` in environments where runtime rows are managed externally (operator). |
| `NOETL_RUNTIME_SWEEP_INTERVAL` | `30` | no | Seconds between runtime-pool offline-detection sweeps.  Larger value = workers take longer to be marked offline after a crash.  Default is appropriate for production. |
| `NOETL_RUNTIME_OFFLINE_SECONDS` | (see code) | no | Heartbeat staleness threshold before a runtime row is marked offline.  Increase only when worker heartbeats are unreliable (poor network). |
| `NOETL_SERVER_MACHINE_ID` | (derived from HOSTNAME) | **per-replica in prod** | 10-bit machine id (0–1023) for the application-side snowflake generator.  Each pod in a deployment MUST set a distinct value to avoid id collisions.  See [Snowflake ID generation](#snowflake-id-generation). Added in Phase F R1.5 ([noetl/server#42](https://github.com/noetl/server/pull/42)). |
| `NOETL_SHARD_INDEX` | `0` | **per-replica when sharded** | Phase F R2 ([noetl/server#44](https://github.com/noetl/server/issues/44)).  Shard index `0..N-1` this replica owns.  Single-replica / pre-sharding deployments leave it unset (defaults to `0` with `NOETL_SHARD_COUNT=1` — no enforcement).  When `NOETL_SHARD_COUNT > 1` each replica MUST set a distinct value.  Startup validates `shard_index < shard_count` and panics otherwise (fail fast on config bug rather than silently mis-route).  See [Sharding](#sharding) below + [sharding-design](sharding-design) for the cross-cluster routing context. |
| `NOETL_SHARD_COUNT` | `1` | **cluster-wide when sharded** | Phase F R2.  Total shard count for the cluster.  `1` (the default) disables sharding — every replica owns every `execution_id` and `ShardConfig::owns` short-circuits to `true`.  Every replica MUST agree on this value or routing diverges.  When operators raise it to `N > 1` (Phase F R4 cutover), the `NOETL_SHARD_INDEX` per replica must be set in lockstep. |
| `NOETL_SCHEMA` | `noetl` | no | Postgres schema the server reads from / writes to.  Override only when running multiple NoETL deployments in one DB. |
| `NOETL_SYSTEM_PLUGIN_DIR` | `/opt/noetl/plugins` | no | Directory the server scans on boot for built-in **system plug-in** `.wasm` files, seeding each into `noetl.plugin_module` as `system/<file-stem>@1` (e.g. `orchestrate.wasm` → `system/orchestrate@1`).  The digest is recomputed each boot, so a new image with new plug-in bytes hot-reloads the pool (digest-keyed) without a version bump.  The image bakes the orchestrate plug-in at the default path ([noetl/ai-meta#108](https://github.com/noetl/ai-meta/issues/108) slice 3).  Absent dir → no-op (local dev without the baked image); seed failures are logged, never fatal.  Seeding goes direct to the DB query (in-process) — it does **not** use the token-gated `/api/internal/plugins` surface, which is for external registration. |
| `NOETL_ORCHESTRATE_PLUGIN_DRIVE` | `true` | no | **Worker-driven orchestrator drive** ([noetl/ai-meta#108](https://github.com/noetl/ai-meta/issues/108) slice 3).  When `true`, on a triggering event the server issues the `system/orchestrate` plug-in as a command to the **worker pool** (step `__orchestrate__`, `entry: run_state`) instead of evaluating in-process; the worker runs the drive and the server applies the `OrchestrationResult` on the command's `call.done`.  The drive CPU moves off the server onto the pool (the dissolution).  **Default true** since [noetl/ai-meta#108](https://github.com/noetl/ai-meta/issues/108) (c) — the deliberate default-flip, after the scale soak proved the drive runs off-server with **zero `noetl.event` burst** (the `__orchestrate__` meta-command's lifecycle is suppressed; it touches `noetl.event` zero times) and **full system-pool isolation** (the drive routes to `noetl.commands.system.>`, claimed only by the system worker pool, never the user-compute pool).  The deployment must carry a system worker pool with the `wasm-plugin` feature (on by default) and the seeded `system/orchestrate@1` plug-in — the standard ops manifests provide both.  **Revert:** set this to `false` to fall back to the in-process drive (`trigger_orchestrator_inner`, kept as the untouched fallback) — per-deployment, immediate, no rebuild.  Metric `noetl_orchestrate_drive_total{stage=dispatched\|applied\|event_suppressed\|decode_error\|skipped_in_flight}`.  The drive needs no server-side `wasmtime` — it runs on the **worker's** wasmtime host.  (The in-server shadow + `orchestrate-shadow` build feature + `NOETL_ORCHESTRATE_PLUGIN_SHADOW` were the slice-4 cutover-confidence harness; retired in [noetl/ai-meta#110](https://github.com/noetl/ai-meta/issues/110) once the drive was default-on and proven, dropping the heavy `wasmtime` server dependency.) |
| `NOETL_TLS_CERT` | — | with `NOETL_TLS_KEY` | PEM server-certificate-chain path.  Set together with `NOETL_TLS_KEY` to serve **HTTPS** instead of plain HTTP.  Setting exactly one of cert/key is a fail-fast misconfiguration (startup errors).  See [Transport security](#transport-security-tls--mtls). |
| `NOETL_TLS_KEY` | — | with `NOETL_TLS_CERT` | PEM private-key path for `NOETL_TLS_CERT` (PKCS#8 / PKCS#1 / SEC1).  Never logged. |
| `NOETL_TLS_CLIENT_CA` | — | for mTLS | PEM CA-bundle path.  When set (cert+key already on), the listener **requires + verifies client certs (mTLS)** against this CA.  Absent → server-only TLS (any client).  Enables the authenticated worker↔server credential channel (Secrets Wallet Phase 4). |

### Authentication (`/api/auth/*` fast-path + JWT verification)

The synchronous auth handlers (`POST /api/auth/session/validate`,
`/api/auth/login`, `/api/auth/check-playbook-access`, and for gateway auth
providers `/api/auth/provider-session` and `/api/auth/logout`) run the auth
playbooks' logic **in-process** against the `pg_auth` credential's auth
Postgres.  They are inert unless the gateway opts in — the gateway,
not the server, reads `NOETL_AUTH_SYNC` / `NOETL_AUTHZ_SYNC` and only
then calls these routes.  The server-side gate below is
`NOETL_AUTH_VERIFY_SIGNATURE`, which hardens the login token check.

| Variable | Default | Required | Purpose |
| :-- | :-- | :-- | :-- |
| `NOETL_AUTH_VERIFY_SIGNATURE` | `off` | no | **Auth0 ID-token RS256 signature verification** ([noetl/ai-meta#169](https://github.com/noetl/ai-meta/issues/169)), shipped dark.  Tri-state: `off` (default — verification never runs; the `POST /api/auth/login` decision is byte-identical to the historical claims-only decode), `shadow`/`log` (verification runs and is logged + metered via `noetl_auth_jwt_verify_total{mode="shadow"}`, but a would-reject token **still logs in** — the canary-observation lever), `enforce`/`true`/`1` (a token that fails signature or a standard claim is **rejected** with the same `token_error` envelope a bad claims-decode returns).  When `off` there is no new failure mode and no dependency on the JWKS endpoint.  **Roll out canary-style: `shadow` until `noetl_auth_jwt_verify_total` reads success-only for live traffic, then `enforce`; revert is one variable.** Only the login path decodes a JWT — validate/check-access take an opaque NoETL session token, so they are unaffected. |
| `NOETL_AUTH0_DOMAIN` | — (request-supplied) | no | Fallback Auth0 tenant domain used to derive the issuer (`https://<domain>/`) and JWKS URL (`https://<domain>/.well-known/jwks.json`) when a login request omits `auth0_domain`.  Prod requests already carry the domain (the gateway defaults it to `mestumre-development.us.auth0.com`), so this is a safety net.  Only consulted when `NOETL_AUTH_VERIFY_SIGNATURE` is `shadow`/`enforce`. |
| `NOETL_AUTH0_AUDIENCE` | — (not enforced) | no | Comma-separated allowed token audiences.  **Unset ⇒ the `aud` claim is NOT enforced** (signature + `iss` + `exp` + `nbf` still are).  The Muno SPA requests an Auth0 ID token with **no** `audience` param, so the token's `aud` is the SPA **client_id** (a deployment secret, deliberately not hard-coded here).  Set this to that client_id — confirmed from `shadow`-mode logs — to also pin the audience.  Only consulted under `shadow`/`enforce`. |
| `NOETL_AUTH_JWT_LEEWAY_SECS` | `60` | no | Clock-skew leeway (seconds) applied to `exp` / `nbf` during signature verification. |
| `NOETL_AUTH_JWKS_TTL_SECS` | `600` | no | JWKS cache TTL (seconds).  A token whose `kid` is not in the cached JWKS forces an immediate refresh regardless of TTL, so Auth0 key rotation is transparent.  Cache events are metered via `noetl_auth_jwks_total{event="cache_hit"\|"cache_miss"\|"unknown_kid_refresh"}`. |
| `NOETL_AUTH_MINT_KEY` | — (route off) | no | **Gateway auth providers** (spec `2026-10-21-gateway-auth-providers`). Key (≥ 32 bytes) the gateway sends as `X-NoETL-Auth-Mint` to `POST /api/auth/provider-session`, which turns an identity a provider playbook verified into a user (`auth0_id = ap:<provider>|<subject>`) and a session. Unset or short = the route answers 404. Give it to the gateway and the server only, never to workers (they run tenant playbooks; `NOETL_INTERNAL_API_TOKEN` is not accepted here). An email already used by another identity is refused (`email_in_use`), never merged. `POST /api/auth/logout` (by session token, no key) deactivates a session. |

Observability: `noetl_auth_jwt_verify_total{mode,outcome}` (outcome ∈
`success` / `bad_signature` / `bad_claims` / `unknown_kid` /
`malformed` / `jwks_unavailable` / `no_domain`) and
`noetl_auth_jwks_total{event}`.  Rejection reasons are logged at WARN
with a fixed error taxonomy — **never** the token, key, or claim
values.

### Cloud-provider credential minting

> Documented 2026-08-05 — read by the binary, previously on no page of this
> wiki. None is set in prod, so every one runs on the default below.

These configure how the server mints short-lived cloud credentials while
resolving a keychain alias. They are endpoint/scope overrides: correct values
are baked in, and the variables exist for sovereign clouds, emulators and
tests.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_KMS_PROVIDER` | `local` | no | Key manager backing envelope encryption. `local` uses the configured master key; the alternative is GCP KMS. |
| `NOETL_GCP_KMS_KEY` | unset | when `NOETL_KMS_PROVIDER` is GCP | Full KMS key resource name. |
| `NOETL_GCP_IMPERSONATE_SA` | unset | no | Default service account to impersonate when minting a token. |
| `NOETL_GCP_IAM_LIFETIME_SECS` | `3600` | no | Requested token lifetime. Non-numeric values fall back to the default silently. |
| `NOETL_GCP_IAM_CREDENTIALS_ENDPOINT` | `https://iamcredentials.googleapis.com/v1` | no | IAM Credentials API endpoint. Override for a sovereign cloud or a test double. |
| `NOETL_AWS_STS_DURATION_SECS` | `3600` | no | Requested STS session duration; same silent numeric fallback. |
| `NOETL_AWS_STS_ENDPOINT_OVERRIDE` | unset (global STS) | no | STS endpoint override, e.g. a regional endpoint or a local mock. |
| `NOETL_AZURE_AAD_HOST` | `https://login.microsoftonline.com` | no | AAD authority host. Override for Azure Government / China. |
| `NOETL_AZURE_OAUTH_SCOPE` | `https://graph.microsoft.com/.default` | no | Default OAuth scope requested. |

⚠ The numeric ones (`…_LIFETIME_SECS`, `…_DURATION_SECS`) parse with
`.ok().and_then(parse)` and fall back to the default on **any** unparseable
value — a typo shortens or lengthens nothing visibly, it just leaves the
default in place.

### Insecure-default guard

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_ALLOW_INSECURE_DEFAULT_KEY` | off | **must stay off in prod** | Permits startup with the built-in default master key instead of a supplied one. Intended for local development only; enabling it in a deployed environment makes envelope encryption decorative. |

### Result-tier and state-shard GC

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_STATE_SHARD_GC` | off | no | Enables garbage collection of closed state shards. |
| `NOETL_STATE_SHARD_OPEN_GRACE_MULTIPLIER` | `7` | no | Multiplier applied to the shard open-TTL before GC may reclaim a shard, so a shard still being written is not collected. Values `< 1` are **rejected and the default used** — the one variable in this group that validates rather than silently accepting. |
| `NOETL_RESULT_TIER_GC_SINK_GATE` | off | no | Gates result-tier GC on the `SinkGate` signal ([#199](https://github.com/noetl/ai-meta/issues/199)); default-off and not in prod. |

### Secret providers (keychain resolution)

The keychain resolver fetches a `provider:`-backed credential alias from an
external secret manager on a credential-store miss (Secrets Wallet Phase 3,
[noetl/ai-meta#61](https://github.com/noetl/ai-meta/issues/61)).
`build_secret_provider(provider)` selects the backend by the keychain entry's
`provider` id; each reads its config from the environment.

**GCP Secret Manager (`provider: gcp`)** — REST `:access` + ambient GKE
Workload-Identity token.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `GOOGLE_CLOUD_PROJECT` / `GCP_PROJECT` | — | when a `gcp` entry omits its project | Default project for a `gcp` secret ref that isn't a fully-qualified `projects/.../secrets/...` path. |
| `NOETL_GCP_SM_ENDPOINT` | `https://secretmanager.googleapis.com/v1` | no | Secret Manager base URL.  Override for a mock in tests. |
| `NOETL_GCP_METADATA_TOKEN_URL` | (GKE metadata server) | no | Workload-Identity token URL.  Override for tests. |

**Kubernetes Secrets (`provider: k8s` / `kubernetes`)** — reads a `Secret`
object from the in-cluster API server with the pod's ServiceAccount token,
trusting the cluster CA.  No cloud credentials; the only dependency is the API
server, so this is the one secret backend fully kind-validatable end-to-end.  A
keychain entry references a value as `[<namespace>/]<secret>/<key>` (a bare
`<secret>` requires the Secret to hold exactly one `data` key).

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_K8S_API_URL` | `https://$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT`, else `https://kubernetes.default.svc` | no | API server URL.  In-cluster the `KUBERNETES_SERVICE_*` vars are injected automatically; override only for an out-of-cluster / mock endpoint. |
| `NOETL_K8S_NAMESPACE` | projected `<sa>/namespace`, else `default` | no | Namespace used when a `k8s` ref omits its own (`<secret>/<key>` form).  In-cluster the projected file supplies the pod's own namespace. |
| `NOETL_K8S_CA_FILE` | `/var/run/secrets/kubernetes.io/serviceaccount/ca.crt` | no | Cluster CA bundle, added as a trust root.  Absent (e.g. an `http://` mock) → system roots. |
| `NOETL_K8S_TOKEN_FILE` | `/var/run/secrets/kubernetes.io/serviceaccount/token` | no | ServiceAccount bearer token path; re-read per fetch so projected-token rotation is honored. |
| `NOETL_K8S_TOKEN` | — | no | Inline bearer token override (tests / mock API servers).  Takes precedence over `NOETL_K8S_TOKEN_FILE`. |

**RBAC.** The server's ServiceAccount needs `get` (and `list`) on `secrets` in
each namespace it resolves from — the default ServiceAccount has none.  The
deployment manifests in [noetl/ops](https://github.com/noetl/ops) must bind a
Role granting `secrets: [get, list]` to the server SA before a `provider: k8s`
keychain entry can resolve.  (Kind validation uses a manually-applied
`noetl-server-secrets-reader` Role/RoleBinding.)

**HashiCorp Vault (`provider: vault`)** — reads a **KV v2** secret via the
Vault REST API (`GET <addr>/v1/<mount>/data/<path>`), authenticating with
`X-Vault-Token`.  Like Kubernetes Secrets, Vault can run in-cluster, so this
backend is fully kind-validatable.  A keychain entry references a value as
`[<mount>/]<path>#<key>` (a bare `[<mount>/]<path>` requires the secret to hold
exactly one key); the `metadata.version` is carried as the value version.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `VAULT_ADDR` | `http://127.0.0.1:8200` | yes (real Vault) | Vault server address.  In kind: `http://vault.<ns>.svc:8200`. |
| `VAULT_TOKEN` | — | one of token sources | Vault token for the `X-Vault-Token` header.  A **platform credential** (the server's own auth to Vault), so env/Secret is acceptable per the secrets rule.  Production should prefer the Vault Kubernetes auth method (SA JWT → Vault token) over a static token — a follow-up. |
| `NOETL_VAULT_TOKEN_FILE` | — | alt to `VAULT_TOKEN` | Token file path; re-read per fetch (rotating tokens). |
| `VAULT_NAMESPACE` | — | Enterprise only | Sent as `X-Vault-Namespace`. |
| `NOETL_VAULT_KV_MOUNT` | `secret` | no | Default KV v2 mount when a ref omits `<mount>/`. |
| `NOETL_VAULT_CA_FILE` | — | for `https://` Vault | CA bundle, added as a trust root. |

**AWS Secrets Manager (`provider: aws` / `aws_sm`)** — JSON-over-POST against
`https://secretsmanager.<region>.amazonaws.com/` action
`secretsmanager.GetSecretValue`, authenticated with hand-rolled **AWS Signature
Version 4** signing (no aws-sdk dependency).  A keychain entry references a
value as `[<region>:]<secret-id>[#<json-key>]` — bare `<secret-id>` returns the
entire `SecretString`; `#<json-key>` picks a key out of a JSON-encoded secret
(the common AWS convention for multi-field credentials).  Cloud-only backend
(like GCP); kind validation is at the unit-test layer.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `AWS_ACCESS_KEY_ID` | — | yes | Access key id for SigV4 signing.  In production this comes from EKS IRSA's temporary credentials (which set all three together). |
| `AWS_SECRET_ACCESS_KEY` | — | yes | Secret access key; never logged. |
| `AWS_SESSION_TOKEN` | — | with temp creds | Session token sent as `X-Amz-Security-Token`.  Set by IRSA / `aws sts assume-role`; omit for long-lived IAM-user credentials. |
| `AWS_REGION` (or `AWS_DEFAULT_REGION`) | — | yes | Default region for the regional endpoint; a `<region>:` prefix on a single ref overrides this. |
| `NOETL_AWS_SM_ENDPOINT` | — | tests | Override the endpoint host (mock / VPC endpoint).  Production uses the regional default. |

**IRSA follow-up.**  This round consumes the static env triple — which IRSA
already populates in the pod via its injected credentials.  A direct
web-identity-token → STS `AssumeRoleWithWebIdentity` exchange (no env-injection
step) is a clearly-scoped follow-up.

**Azure Key Vault (`provider: azure` / `azure_kv`)** — REST `GET
https://<vault>.vault.azure.net/secrets/<name>[/<version>]?api-version=7.4`,
authenticating with an OAuth2 bearer token from the **Azure Instance Metadata
Service** (IMDS, used by Managed Identity on AKS / VMs) at
`http://169.254.169.254/metadata/identity/oauth2/token`.  A keychain entry
references a value as `[<vault>/]<secret-name>[#<version>]` (a bare
`<secret-name>` uses the default vault; the `.vault.azure.net` suffix is
appended automatically).  Cloud-only backend.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `AZURE_KEYVAULT_VAULT` | — | when refs omit `<vault>/` | Default vault short name (e.g. `prod-eu`).  The `.vault.azure.net` suffix is added by the provider. |
| `AZURE_KEYVAULT_TOKEN` | — | tests / mocks | Pre-fetched bearer token used in lieu of IMDS.  Production should leave this unset and rely on Managed Identity. |
| `NOETL_AZURE_KEYVAULT_DNS_SUFFIX` | `vault.azure.net` | sovereign clouds | DNS suffix for the vault host (`vault.azure.cn` China, `vault.usgovcloudapi.net` US gov). |
| `NOETL_AZURE_KEYVAULT_API_VERSION` | `7.4` | no | Key Vault REST API version. |
| `NOETL_AZURE_IMDS_TOKEN_URL` | `http://169.254.169.254/metadata/identity/oauth2/token` | tests | Override the IMDS endpoint for mocks. |

**AAD client-credentials follow-up.**  This round supports IMDS (Managed
Identity) + a pre-fetched token.  The AAD client-credentials flow (tenant id +
client id + client secret) is a follow-up — needed only when a workload is
deployed somewhere IMDS isn't available.

#### Region routing (Phase 6a)

Secrets Wallet Phase 6a (residency-aware distributed resolution) plumbs the
keychain entry's home region through the resolver into the provider, so each
fetch hits the right regional endpoint / vault / cluster instead of the
server's default.

- **`KeychainDef.region`** — optional field on each keychain entry
  (`region: us-east-1`, `region: europe-west4`).  When set, it propagates into
  the [`SecretRef::region`] the provider receives.
- **AWS** consumes it as the regional endpoint host
  (`secretsmanager.<region>.amazonaws.com`) — same shape as the existing
  `<region>:` ref-prefix override; the prefix wins when both are set.
- **Azure / Vault** use it for vault / cluster routing (a per-region vault or
  Vault cluster lives behind a region-shaped DNS name).
- **GCP** includes it in the resource id where the project is region-bound.

When `KeychainDef.region` is unset, the resolver falls back to
`NOETL_SERVER_REGION` (server-side env, see below).  When that is also unset
(legacy mode), the provider falls back to its own default (e.g. `AWS_REGION`)
and the metric records `region="-"`.

Per `agents/rules/observability.md` Principle 1 every resolution increments
**`noetl_secret_resolve_total{provider, region, status}`** — `status` is `ok` /
`provider_fetch_error` / `template_error`.  Region is a low-cardinality label
(operators deploy into low-tens of regions); resolution latency lives on the
matching `secret.resolve` tracing span (with `execution_id` per Principle 4),
not on the metric.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_SERVER_REGION` | (empty) | yes for residency-aware deployments | Server's home region (e.g. `us-east-1`).  Used as the fallback when a keychain entry doesn't declare its own `region:`.  Phase 6c (residency enforcement) will additionally compare this against an entry's region to fail-closed on cross-region fetches when `residency: strict`. |
| `NOETL_SECRET_PROVIDER_TTL_SECONDS` | `0` (no TTL) | no | Phase 6b — TTL for the [`ProviderRegistry`] cache of `(provider_id, region) → Arc<dyn SecretProvider>`.  When set, an entry older than the TTL is rebuilt on next access.  Useful as an operator escape hatch before Phase 6d's dynamic-secret refresh path lands (short-lived AWS STS / Azure IMDS creds expire faster than the registry's process-lifetime default).  Unset or `0` ⇒ cache for process lifetime. |

#### Cross-region broker (Phase 6e)

Phase 6c's residency gate is **fail-closed**: a server in `us-east-1`
denied a credential whose home is `eu-central-1` returns HTTP 403 — the
workflow step fails.  That's correct for hard-isolation use cases, but
the more common operational shape is "the credential should be resolved
IN the EU and the cleartext should never leave EU memory, but the
worker that needs it happens to run in US."  Phase 6e wires this
pattern up by chaining residency-denied resolutions through a **broker
server in the credential's home region** that re-seals the result to the
requesting worker via the Phase-5 sealing primitives.  Only the sealed
envelope crosses the wire; only the addressed worker can open it.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_SECRET_BROKER_REGISTRY` | `""` | when running with cross-region fallback | JSON object mapping `region → broker_url`, e.g. `{"eu-central-1": "https://noetl-broker-eu.example.com"}`.  Empty / malformed → fail-closed pre-6e behaviour (a strict-mode residency denial bubbles up as 403). |
| `NOETL_SECRET_BROKER_TIMEOUT_SECS` | `10` | no | Per-request timeout for the cross-region broker call.  Tune up for high-latency interconnects. |

**New endpoint** — `POST /api/internal/cross-region/resolve` (peer-server
side).  Body: `{alias, worker_public_key_b64, worker_id, execution_id,
parent_execution_id, expected_entry_region, requesting_region}`.
Response: a `SealedEnvelope` addressed to the requesting worker's
pubkey.

Defense in depth: before sealing, the broker compares its own
`server_region()` against the request's `expected_entry_region` and
returns 403 on mismatch.  Stale or misconfigured peer registries can't
silently coerce a server into serving credentials for the wrong region.

**Resolver fallback** — when `GET /api/credentials/{id}/sealed?worker_id=...`
fails with `AppError::ResidencyViolation` and `NOETL_SECRET_BROKER_REGISTRY`
has an entry for the credential's region, the requesting server forwards
the call to the broker (with the worker's pubkey carried across) and
returns the broker's sealed envelope directly.  Cleartext stays in the
home region.

**Per-credential opt-out** — `KeychainDef.no_broker_fallback: true`
forces the strict-mode behaviour regardless of registry config.  Used
for credentials whose policy says "this data physically cannot leave
its home region, full stop."

**Two new metrics:**

- `noetl_secret_broker_call_total{broker_region, outcome}` — counter.
  `outcome ∈ {ok, unreachable, denied_by_broker, wrong_region,
  bad_pubkey, resolve_error, serialize_error, seal_error}`.
  `wrong_region` is the alert-worthy combination — it means a peer's
  broker registry is out of date.
- `noetl_secret_broker_call_duration_seconds{broker_region}` —
  histogram of cross-region round-trip latency, bucketed `[0.05, 0.1,
  0.25, 0.5, 1, 2, 5]` seconds.  Observed regardless of outcome so a
  dashboard surfaces "broker is slow" + "broker is failing"
  independently.

#### Token auto-renewal (Phase 7c primitives)

OAuth2 / JWT access tokens with `expires_in` are the dominant
short-lived credential shape in production.  Phase 6d added
`SecretValue.expires_at` + cache-TTL plumbing so the Phase-3c cache
doesn't store something already dead.  But that path is **reactive**:
when `expires_at` is past, the row is evicted; on the next worker
fetch, the resolver re-runs the auth playbook (slow path — 200ms – 2s
of round-trips).

Phase 7c adds **proactive refresh-before-expiry**.  When a cached
row's remaining lifetime drops below
`KEYCHAIN_CACHE_REFRESH_WINDOW_SECS`, the resolver returns the still-
valid cached value AND spawns a background refresh.  The worker
that triggered the refresh sees the cached fast path; subsequent
workers hit the freshly-refreshed value.  Tail latency stays flat
across token rotations.

This round ships the **decision primitive** + the metric surface.
The actual cache + resolver wire-up + stampede collapse mutex land
in Phase 7c.2.

**API surface:**

- `secrets::dynamic::should_refresh(expires_at, refresh_window, now) -> bool`:
  - Returns `false` when `expires_at` is None (long-lived secret;
    eviction-only path).
  - Returns `false` when `expires_at <= now` (already past; eviction,
    not refresh).
  - Returns `true` when `expires_at - refresh_window <= now`
    (inside the window, still valid).
- `secrets::dynamic::should_refresh_default(expires_at, now)` —
  reads `refresh_window` from env.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `KEYCHAIN_CACHE_REFRESH_WINDOW_SECS` | `60` | no | How long before `expires_at` to mark a cached row "renewable."  Tighter for short-lived tokens (OAuth refresh round-trip < 1 s); wider for long-lived ones.  Operator tunes per fleet. |

**Two new metrics:**

- `noetl_secret_refresh_total{outcome}` — counter.  `outcome ∈
  {triggered, succeeded, failed, stampede_collapsed}`.
  - `triggered` — refresh decision made.
  - `succeeded` — refresh ran and the new value landed in the cache.
  - `failed` — refresh ran but the provider errored.  The cached
    row is **preserved** (defensive — don't poison the cache on a
    transient outage; the natural cache miss after `expires_at`
    re-resolves).
  - `stampede_collapsed` — concurrent request found a refresh in
    flight; piggy-backed on it.
  - `failed` at sustained rate is alert-worthy.
- `noetl_secret_refresh_duration_seconds` — histogram of refresh
  wall-clock.  Buckets `[0.05, 0.1, 0.25, 0.5, 1, 2, 5]`.  Observed
  regardless of outcome.

Per `agents/rules/observability.md` Principle 4: aliases are NOT a
label (cardinality blowup); per-alias detail rides the
`secret.refresh` tracing span carrying `execution_id` + `alias` +
`outcome`.

#### Dynamic short-lived secrets (Phase 6d primitives)

Some providers return secrets the issuer expires on a clock — AWS STS
bearer tokens (15 min – 12 h), AAD access tokens (1 h default), GCP
`iamcredentials.generateAccessToken` (1 h default, 12 h max), OAuth2
access tokens with `expires_in`.  The Phase-3c keychain cache previously
used a fixed 600 s TTL; caching a token past its `expires_at` means the
next worker fetch gets a 401 and the playbook step fails.

Phase 6d adds two primitives so the concrete cloud-specific dynamic
providers can land cleanly in follow-up rounds (6d.1 / 6d.2 / 6d.3):

- `SecretValue.expires_at: Option<DateTime<Utc>>` — issuer-reported
  expiry; providers that don't know leave it `None`.
- `secrets::dynamic::effective_cache_ttl(expires_at, default_ttl, now)`
  returns `CacheFor(secs)` for normal-case secrets, or
  `SkipCacheAlreadyExpired` when the issuer's deadline is already past
  (or inside the safety margin).  Honours `min(default_ttl, expires_at
  - now - safety_margin)`, floored at 5 s.

The cache-write site (`CredentialService::resolve_via_provider`) now
asks the helper for the cache TTL instead of using
`KEYCHAIN_CACHE_TTL_SECS` unconditionally.  When the helper returns
`SkipCacheAlreadyExpired` the resolver logs a WARN, bumps the
`noetl_secret_cache_skip_total{reason="already_expired"}` counter, and
returns the freshly-resolved value to the caller without writing the
cache.

For a `map`-shaped keychain entry that bundles several secrets, the
effective `expires_at` is the **earliest** of any contributing secret's
expiry — caching the bundle past the soonest expiry would mean the
next worker fetch gets a 401 from whichever member already expired.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `KEYCHAIN_CACHE_DYNAMIC_SAFETY_MARGIN_SECS` | `60` | no | How long before the issuer-reported `expires_at` to stop caching.  Wider buffer for high-latency networks; narrower buffer when the operator wants to squeeze more reuse out of short-lived tokens. |

**Two new metrics:**

- `noetl_secret_dynamic_ttl_seconds` — histogram of issuer-reported
  TTL at resolution time.  Buckets `[60, 300, 900, 3600, 14400,
  43200]` (1 min / 5 min / 15 min / 1 h / 4 h / 12 h).  Tells operators
  whether their fleet is hot-pathing through short-lived creds.
- `noetl_secret_cache_skip_total{reason}` — counter; `reason` is
  `already_expired` (other reasons may follow in 6d.x rounds).

Concrete dynamic-secret providers (STS / AAD / iamcredentials) ride
follow-up rounds.

#### Residency policy (Phase 6c)

Phase 6c puts a fail-closed gate in front of the resolver.  A credential
tagged `region: eu-central-1` exists for a reason — usually data-residency
obligations (GDPR's "data must stay in the EU") or contractual constraints.
Without enforcement, a server in `us-east-1` resolving an EU-locked
credential routes the *fetch* to the EU endpoint (Phase 6a), but the
*cleartext* still lands in this server's memory.  This module is the gate
that prevents the crossing.

Three values for `KeychainDef.residency`:

| Value | Behavior on `server_region` ≠ `entry_region` |
| :-- | :-- |
| `none` (default) | Resolution proceeds.  Back-compat for entries that pre-date 6c. |
| `advisory` | Resolution proceeds AND `noetl_secret_residency_check_total{policy="advisory", decision="violation_allowed"}` bumps.  Operator-facing surface for the migration window before flipping to `strict`. |
| `strict` | **Fail-closed.**  Resolver short-circuits with `AppError::ResidencyViolation` (HTTP 403, clear "credential X is region-locked to Y; this server is in Z" message that NEVER includes the value).  Cleartext never enters this server's memory.  Metric bumps with `decision="violation_blocked"` — alert-worthy. |

Operators can grant per-credential allowlist exceptions via
`KeychainDef.allowed_regions: [...]` — when this server's region appears
there, resolution is allowed under any policy (`decision="allowed_in_allowlist"`).
The empty string never matches an empty server region (defensive: a
misconfigured allowlist can't silently disable the gate).

The gate runs BEFORE the provider registry lookup, so a `strict`-mode
violation does NOT create a `ProviderRegistry` entry, does NOT call
`fetch`, and does NOT increment the Phase 6b duration histogram.  Only
the residency-check counter records the denial.

Cross-region routing is the natural follow-up (Phase 6e): "if a server
in A is denied a credential whose home is B, route the request through a
broker in B that re-seals to A's worker."  Until that ships, `strict`
mode is a fail-closed boundary, not a routed-around constraint.

**New metric.** `noetl_secret_residency_check_total{policy, decision}`:

| policy | decision | When |
| :-- | :-- | :-- |
| `none` | `allowed_no_policy` | Default policy or empty `entry_region`; no enforcement happened. |
| `advisory` | `allowed_same_region` | Server region matches entry region. |
| `advisory` | `allowed_in_allowlist` | Server region is in `allowed_regions`. |
| `advisory` | `violation_allowed` | Mismatch, but advisory mode lets it through.  **Migration-window signal**. |
| `strict` | `allowed_same_region` / `allowed_in_allowlist` | Same as advisory. |
| `strict` | `violation_blocked` | **Fail-closed denial.  Alert.** |

#### Provider registry caching (Phase 6b)

The resolver's cache-miss path (`resolve_keychain_entry`) used to call
`build_secret_provider(provider)` on every fetch — re-reading env vars,
rebuilding the `reqwest::Client` (TLS bundle reparse on the rustls path),
reparsing IMDS / token state.  Phase 6b adds a server-side
**`ProviderRegistry`** keyed by `(provider_id, region)` so the per-region
instance is built once and reused.

Two new metrics per `agents/rules/observability.md` Principle 1:

- **`noetl_secret_provider_build_total{provider, region, status}`** —
  counter.  `status` is `cache_hit` / `ok` / `error`.  Together with the
  Phase 6a `noetl_secret_resolve_total` this answers two operator
  questions: "is the cache effective?" (`cache_hit / (ok + cache_hit)`
  ratio) and "is a region's provider down?" (`error` per-region rate).
- **`noetl_secret_resolve_duration_seconds{provider, region}`** —
  histogram of resolve wall-clock latency, bucketed
  `[5 ms, 10 ms, 25 ms, 50 ms, 100 ms, 250 ms, 500 ms, 1 s, 2 s, 5 s]`
  to span the range where cloud secret managers and Vault clusters
  actually live.  Observed regardless of outcome so a dashboard surfaces
  "everything's slow" + "everything's failing" independently (timeouts
  dominate failure-mode wall-clock).

`execution_id` is NOT a label on either — it lives on the matching
`secret.resolve` tracing span per Principle 4.

### Transport security (TLS / mTLS)

Secrets Wallet Phase 4a ([noetl/ai-meta#61](https://github.com/noetl/ai-meta/issues/61),
[noetl/server#103](https://github.com/noetl/server/pull/103)) — the
transport half of sealed secret delivery.  The control-plane API serves
**plain HTTP by default** (unchanged); the listener opts in to TLS purely
through the three `NOETL_TLS_*` env vars above:

| `NOETL_TLS_CERT` | `NOETL_TLS_KEY` | `NOETL_TLS_CLIENT_CA` | Mode |
| :-: | :-: | :-: | :-- |
| unset | unset | — | Plain HTTP (default) |
| set | set | unset | HTTPS, any client |
| set | set | set | **mTLS** — client cert required + verified against the CA |
| exactly one of cert/key | | — | Startup error (fail fast) |

TLS is built on the **`ring`** rustls provider the rest of the stack already
uses (no aws-lc-rs clash); `axum-server` `bind_rustls` serves the encrypted
listener with graceful shutdown.  mTLS uses a `WebPkiClientVerifier` over the
`NOETL_TLS_CLIENT_CA` bundle.

The cert/key/CA are mounted into the pod from a K8s `Secret`; the manifests
that wire the volume + env live in [noetl/ops](https://github.com/noetl/ops).
mTLS is what authenticates + encrypts the worker→server credential fetch
(`GET /api/credentials/<alias>`) so the resolved secret no longer travels
plaintext on the wire.  The **worker-side** mTLS client (`ControlPlaneClient`)
is Phase 4b; encrypting the payload to the worker's key is Phase 5.

**Probe interaction:** see the [mTLS caveat](#health-probes) — with a client
CA set, switch K8s probes to `tcpSocket`.

### Sealed credential delivery (Phase 5)

Secrets Wallet Phase 5 ([noetl/ai-meta#61](https://github.com/noetl/ai-meta/issues/61))
adds defense-in-depth on top of the Phase-4 mTLS transport: mTLS encrypts the
*wire*, sealing encrypts the *payload* to a key only the recipient worker
holds.  The cleartext exists only briefly inside the server process at seal
time; an operator with `kubectl exec` on the server pod sees only ciphertext
in the response body.

- Phase 5a ([noetl/server#107](https://github.com/noetl/server/pull/107),
  v2.32.0) — `src/crypto/sealed.rs` primitives.
- Phase 5b ([noetl/server#108](https://github.com/noetl/server/pull/108)) —
  wire format + endpoint (this section).
- Phase 5c — worker side (ephemeral keypair + unseal + `zeroize`).

**Worker registration:** the worker opts in by including a base64-encoded
32-byte X25519 public key in the `runtime` JSONB blob of `POST
/api/worker/pool/register`:

```json
{
  "name": "worker-rust-pool",
  "kind": "worker_pool",
  "status": "ready",
  "runtime": {
    "worker_public_key": "<base64-32-byte-x25519-pub>"
  }
}
```

No schema migration is needed — the `runtime` column already accepts
arbitrary metadata.  Workers that don't send a key keep working unchanged
(only the sealing endpoint reads the field).

**Endpoint:** `GET /api/credentials/{identifier}/sealed?worker_id=<name>`

Returns a `SealedEnvelope` JSON addressed to the worker named by
`worker_id` (matched against the `kind=worker_pool` row in
`noetl.runtime`):

```json
{
  "alg": "x25519-hkdf-sha256-chacha20-poly1305",
  "v": 1,
  "eph_pub":    "<32 bytes b64>",
  "ciphertext": "<n+16 bytes b64>"
}
```

The plaintext that the AEAD ciphertext encrypts is the same JSON
`CredentialResponse` shape `GET /api/credentials/{identifier}` returns with
`include_data=true`.  The worker recovers it by running X25519 ECDH against
its long-lived secret + the envelope's `eph_pub`, deriving the AEAD key + a
12-byte nonce via HKDF-SHA256 with info `"noetl-sealed-v1"`, and ChaCha20-
Poly1305 decrypting with AAD `<alg>|v=<v>`.

`400 BadRequest` is returned when the worker_pool row exists but didn't
register a `worker_public_key` (or the row is missing entirely) — the error
message points at the runtime-row condition so the operator can fix
registration.

**Observability:** `noetl_credentials_sealed_total{status}` counter where
`status` ∈ {`ok`, `no_pubkey`, `worker_not_found`, `seal_error`,
`credential_error`}; pairs with a `credential.seal` span that carries
`worker_id`, `identifier`, and (when provided) `execution_id`.

### Database (`POSTGRES_*` + `DATABASE_URL`)

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `DATABASE_URL` | — | when set, overrides individual `POSTGRES_*` | Full Postgres connection URL.  Standard ecosystem env var; honored as an override for cases where the connection comes from a managed Postgres service that emits a URL. |
| `POSTGRES_HOST` | `localhost` | yes | Postgres host.  In kind: `postgres.noetl.svc`; in GKE: the Cloud SQL Proxy sidecar address. |
| `POSTGRES_PORT` | `5432` | no | Postgres port. |
| `POSTGRES_USER` | `noetl` | yes | Postgres user; needs SELECT/INSERT/UPDATE/DELETE on `noetl.*` plus EXECUTE on `noetl.snowflake_id()` (the latter is the DB-side fallback per `observability.md`). |
| `POSTGRES_PASSWORD` | (empty) | yes for non-trust auth | Postgres password.  Should come from a K8s Secret, not the Deployment env directly. |
| `POSTGRES_DATABASE` | `noetl` | no | Postgres database name. |
| `POSTGRES_MAX_CONNECTIONS` | `10` | no | sqlx pool max.  Phase F R4 sharding will partition this across shards; until then, the math is `replicas × 10 ≤ Postgres max_connections − headroom`.  See `agents/rules/data-access-boundary.md`. |
| `POSTGRES_MIN_CONNECTIONS` | `1` | no | sqlx pool min — keep at least one connection warm. |
| `POSTGRES_ACQUIRE_TIMEOUT` | `30` | no | Seconds before a `pool.acquire()` call fails.  Increase only when Postgres is known to be slow under load. |
| `NOETL_PG_STATEMENT_CACHE_CAPACITY` | `100` (sqlx default) | **set to `0` behind a transaction-mode pooler** | sqlx prepared-statement cache capacity per connection.  Default preserves sqlx's behaviour for direct/session-mode Postgres (kind, a dedicated server).  **Set to `0` when the server connects through a transaction-mode connection pooler** (pgbouncer `pool_mode=transaction` in front of Cloud SQL — the GKE `noetl-demo-19700101` path): named prepared statements live on a backend connection the pooler can hand to another client mid-session, producing `prepared statement "sqlx_s_N" does not exist`.  Capacity `0` switches sqlx to one-shot unnamed statements, safe under transaction pooling.  Added in v3.5.1 (noetl/server#191). |

### CQRS write path (`NOETL_EVENT_STREAM_*`)

The CQRS write-path **producer** ([noetl/ai-meta#103](https://github.com/noetl/ai-meta/issues/103)
phase 2a) is a background **tailer**: it reads committed `noetl.event` rows by a
persisted cursor (`noetl.stream_cursor`) and batch-publishes them onto the
`noetl_events` stream — **this tailer has been removed**; events publish through the EHDB events bus.  Historical note only, for the
`system/projector` playbook (phase 2b) to fold into the read model.  It is *not*
a DB trigger — a trigger welds the producer to Postgres internals and doesn't
travel across a storage-type change; the tailer is ordinary application code, and
at the 2d cutover (worker publishes to JetStream directly) it is simply deleted —
the same stream, no downstream change.  **Default off**: landing publishes nothing
until ops opts in.  **Removed in the NATS cleanup** — see the banner at the top of this page.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_EVENT_STREAM_ENABLED` | `false` | no | Master gate for the event-log → JetStream tailer.  Off → the task is not spawned (no-op; production write path unchanged).  Truthy (`true`/`1`/`yes`/`on`) → ensures the `noetl_events` stream + `noetl.stream_cursor` and starts publishing.  Added via [noetl/server#202](https://github.com/noetl/server/pull/202) (release version stamped on merge). |
| `NOETL_EVENT_STREAM_BACKFILL` | `false` | no | On **first** enable (no persisted cursor), `false` starts the cursor at `MAX(noetl.event.id)` — tail new events only, no history replay.  `true` starts at `0` to replay the whole event history into the stream (one-time backfill).  Ignored once the cursor row exists. |
| `NOETL_EVENT_STREAM_BATCH` | `500` | no | Max events published per poll.  Larger drains backlog faster at the cost of a bigger per-poll DB read + publish burst. |
| `NOETL_EVENT_STREAM_POLL_MS` | `500` | no | Sleep between polls when caught up (ms).  A full batch re-polls immediately, so this only governs idle latency. |
| `NOETL_EVENT_STREAM_DEDUP_SECS` | `120` | no | `noetl_events` stream message-dedup window (s).  Must be ≥ the restart re-scan overlap so a re-published event is collapsed rather than re-delivered.  Applied only when the stream is **created** (existing stream config is left untouched). |
| `NOETL_EVENT_STREAM_RETENTION_SECS` | `86400` | no | `noetl_events` stream `max_age` (s) at creation.  The projector folds into the durable projection well inside this; during dual-write `noetl.event` remains the source of truth so the stream may age out. |
| `NOETL_PROJECTOR_OWNS_SNAPSHOT` | `false` | no | **Read-model ownership** ([noetl/ai-meta#103](https://github.com/noetl/ai-meta/issues/103) phase 2b).  When true, the `system/projector` playbook owns `noetl.projection_snapshot`: it folds the `noetl_events` stream and advances each execution's snapshot via `POST /api/internal/projection/advance`, so the orchestrator **stops self-writing** the snapshot in `trigger_orchestrator` and only reads it — making "orchestrator reads the projection" literally true.  **Default off** — the orchestrator self-writes the snapshot exactly as block-b (the OOM fix) does.  Flip on **only once the projector playbook is confirmed running**, otherwise the snapshot stops advancing and *rebuild* cost grows (steady-state orchestrator memory stays bounded by its in-memory cache regardless).  Reversible: turning it back off restores orchestrator self-write at the next trigger.  Added via [noetl/server#204](https://github.com/noetl/server/pull/204). |
| `NOETL_EVENT_INGEST_PUBLISH_ONLY` | `false` | no | **The CQRS write-path cutover gate** ([noetl/ai-meta#103](https://github.com/noetl/ai-meta/issues/103) phase 2d-3).  Off → the server writes `noetl.event` **synchronously** (today's behavior; every one of the ~15 producer sites + the 2 `ExecutionService` cancel/finalize sites INSERTs through the `emit_event` chokepoint).  Truthy → the server writes **zero** `noetl.event` rows and instead **publishes** each event to the `noetl_events` JetStream stream; the worker-side **materializer** (system pool, `NOETL_MATERIALIZER_ENABLED`) becomes the **sole** `noetl.event` writer, acking each batch only after a durable insert (ack-after-materialize, no loss).  Available v3.29.0+; the last synchronous writers (cancel/finalize) joined the chokepoint in **v3.29.3** ([noetl/server#240](https://github.com/noetl/server/pull/240)) — the server is a complete non-writer under the gate.  **Default off in every environment; flipping it on is a staged operator decision.** Because materializer availability becomes load-bearing under the gate, flip only behind the materializer-lag alerts (see the ops wiki [Production monitoring (GMP)](https://github.com/noetl/ops/wiki/monitoring-gmp) + the flip runbook [`noetl-cqrs-publish-only-flip.md`](https://github.com/noetl/ops/blob/main/runbooks/noetl-cqrs-publish-only-flip.md)).  **Revert is one command** — set back to `false` and the server resumes synchronous INSERTs immediately; in-flight published events drain idempotently (`ON CONFLICT`).  Confirming metric `noetl_event_ingest_published_total{event_type}` advances only while the gate is on.  The prod (GKE) roll-forward manifest pins this `false` explicitly. |
| `NOETL_REPLICA_COHERENCE` | `local` | no | **Local-only since the NATS removal.** The `nats_kv` mode backed the off-server drive's per-execution watermark + descriptor on two JetStream KV buckets so 2+ replicas resolved the same value ([noetl/ai-meta#115](https://github.com/noetl/ai-meta/issues/115)); that backing went with NATS and the variant no longer exists. The maps are pure in-process state, which is correct for the single replica prod runs. The seam is kept in `src/coherence.rs` — every read returns `Unavailable` ("no shared store; use your local map") and the `Hit`/`Miss`/`Unavailable` distinction is preserved because live call sites in `state.rs` branch on it. A future multi-replica backing belongs on an EHDB L0 KV dataset over the writer's KV face (`:9107`), the same store the gateway moved its buckets onto ([noetl/ai-meta#214](https://github.com/noetl/ai-meta/issues/214)). |
| `NOETL_RESULT_URI_ACCEPT` | `false` | no | **Shadow-accept the canonical result URI** ([noetl/ai-meta#104](https://github.com/noetl/ai-meta/issues/104) Phase A — Event-WAL + derivable result storage).  The worker stamps the stable logical Resource Locator `reference.uri = noetl://<tenant>/<project>/results/<eid>/<step>/<frame>/<row>/<attempt>` additively on over-budget references (#104 R02b), but nothing on the server consumes it — the resolve path still keys off the legacy server-minted `reference.ref` (`noetl://execution/<eid>/result/<name>/<id>`).  `false` (default) → the canonical URI is ignored exactly as today; **byte-identical no-op**.  Truthy → when an event's `result` carries a `reference.uri`, the server parses + validates it via the shared `noetl_tools::locator` (accepting **both** the canonical logical locator and the legacy execution ref) and records `noetl_result_uri_accept_total{outcome}` (`canonical` / `legacy` / `malformed`).  A **malformed** URI is logged (WARN, with `execution_id`) + counted but **never fails the event** — Phase A introduces no new failure path, does not yet resolve by the URI (Phase C), and does not write the Feather tier (Phase B).  The URI is already persisted in the `reference` JSON (the worker stamped it); this flag adds acceptance + validation, **not storage** — no schema change.  The accept hook runs on the shared `normalize_event_to_row` chokepoint, so under `NOETL_EVENT_INGEST_PUBLISH_ONLY` both the publish pass and the materializer pass accept the same event (the shadow counter advances twice; harmless).  Available v3.40.0+ ([noetl/server#260](https://github.com/noetl/server/pull/260)).  **Default `false` in every environment; flipping it on is an opt-in, reversible shadow step.**  **Revert is one variable** — set back to `false` (or unset) and the canonical URI is ignored again. |
| `NOETL_OBJECT_STORE_BACKEND` | (unset → Postgres) | no | **Result object-store backend selector** ([noetl/ai-meta#104](https://github.com/noetl/ai-meta/issues/104) Phase C — the resolve-by-URN read path).  Unset/empty/unknown → the Postgres object backend (`noetl.result_store`, today's path; byte-identical no-op).  `gcs` → the GCS-compatible backend that holds the Feather/JSON result tier the materializer writes and the worker's resolve-by-URN read path serves from.  With `gcs` but an **empty** `NOETL_OBJECT_STORE_GCS_BUCKET` the server logs a WARN and falls back to Postgres (fail-safe, never a hard start failure).  Lands via [noetl/server#262](https://github.com/noetl/server/pull/262) (review).  **Default Postgres in every environment; `gcs` is an opt-in, reversible step.** |
| `NOETL_OBJECT_STORE_GCS_BUCKET` | — | with `BACKEND=gcs` | GCS bucket holding the derived §7 physical result keys.  Required when `BACKEND=gcs`; empty → the server falls back to the Postgres backend. |
| `NOETL_OBJECT_STORE_GCS_ENDPOINT` | `https://storage.googleapis.com` | no | GCS endpoint base.  Override for an emulator — kind validation points it at `http://fake-gcs-server.<ns>.svc.cluster.local:4443`.  A trailing slash is trimmed.  In the default `auto` auth mode this also **selects** the auth path: a `*.googleapis.com` host → ADC, any other host → no-auth emulator (see `NOETL_OBJECT_STORE_GCS_AUTH`). |
| `NOETL_OBJECT_STORE_GCS_AUTH` | `auto` | no | **GCS auth-mode selector** ([noetl/ai-meta#104](https://github.com/noetl/ai-meta/issues/104) — the real-GCS auth prerequisite).  Chooses how the GCS backend authenticates each request: `none` (no `Authorization` header — the open fake-gcs-server emulator on kind), `static` (the configured `NOETL_OBJECT_STORE_GCS_TOKEN` rides as a bearer), `adc` (mint + **auto-refresh** a short-lived OAuth token from **Workload Identity / Application Default Credentials**, scope `devstorage.read_write` — the prod path: the bucket enforces public-access-prevention and the server runs under a WI-bound KSA).  `auto` (default) → a non-empty static token wins (`static`); else a real-GCS (`*.googleapis.com`) endpoint → `adc`; else (custom/emulator endpoint) → `none`.  Set explicitly to force a mode (e.g. `adc` against a private-google endpoint).  The ADC provider is initialized lazily on first GCS I/O and caches + refreshes the token internally (`gcp_auth`'s `TokenProvider`) — a token per request, **not** a mint per request.  Proof metric `noetl_object_store_gcs_auth_total{mode, outcome}` (`mode` = `adc`/`static`; `outcome` = `acquired`/`error`); the no-auth path never increments.  Lands via [noetl/server#265](https://github.com/noetl/server/pull/265) (review).  **No effect on the Postgres default backend or the no-auth emulator path; the ADC path is unit-tested and first exercised live at prod enablement.** |
| `NOETL_OBJECT_STORE_GCS_TOKEN` | — (empty → no token) | no | **Static** bearer token for GCS auth (an explicit override — e.g. a short-lived token injected by a sidecar).  In `auto` mode a non-empty value selects the `static` auth mode.  Empty → no static token: `auto` falls through to `adc` (real GCS) or `none` (emulator).  For prod, **prefer Workload Identity / ADC** (`NOETL_OBJECT_STORE_GCS_AUTH=adc` or `auto`) over a static token — ADC auto-refreshes; a static token expires ~hourly. |
| `NOETL_RESULT_CELL` | `local-0` | no | **Cell id** the server's cell registry homes results on — the `default_cell` returned by `GET /api/internal/cells`.  MUST match the materializer's write-side cell so the derived §7 write keys equal the read keys.  Part of the §7 physical-key derivation (#104 Phase C). |
| `NOETL_RESULT_CELL_ENV` | `dev` | no | Cell **environment** segment of the §7 physical key.  Keep identical across server + materializer. |
| `NOETL_RESULT_CELL_REGION` | `local` | no | Cell **region** segment of the §7 physical key.  Keep identical across server + materializer. |
| `NOETL_RESULT_SHARD_COUNT` | `256` | no | **Shard count** for the stable shard-hash that places a result on a cell (min `1`).  Every component must agree on this value or write keys ≠ read keys.  (Distinct from `NOETL_SHARD_COUNT`, the execution-routing shard count.) |
| `NOETL_RESULT_MINT_AUTHORITATIVE` | `false` | no | **Phase D minting flip** ([noetl/ai-meta#104](https://github.com/noetl/ai-meta/issues/104) Phase D).  When ON the URN → Feather/GCS result tier is the **authoritative** result store and `noetl.result_store` is demoted to the transitional **dual-write fallback**.  The authoritative tier write and the tier-primary consume path are **worker-side** (the slim control plane does not encode Feather); the server's role under this flag is the **dual-write window** — it keeps minting + storing `result_store` as the reversible fallback leg and counts each such write on `noetl_result_store_dual_write_total`.  `false` (default) → `result_store` is the authoritative store exactly as Phase A–C; the dual-write counter never moves; **byte-identical no-op**.  Truthy → the worker treats the tier as authoritative; the server keeps the fallback leg and counts it.  The actual **retirement** of `result_store` (stopping the dual-write) is the **OQ5-gated operational decision — NOT Phase D**, so flag-off rolls back cleanly.  **Default `false` in every environment; opt-in, reversible, kind-validated before any rollout.** |
| `NOETL_RESULT_STORE_DUAL_WRITE` | `true` | no | **`result_store` dual-write switch — the OQ5 retirement gate** ([noetl/ai-meta#104](https://github.com/noetl/ai-meta/issues/104) OQ5).  Under the Phase D minting flip the URN → Feather/GCS result tier is the authoritative byte source and `noetl.result_store` is only the reversible **dual-write fallback leg**; once the OQ5 soak proved tier resolution never falls back to the store (`mint_authoritative{path="legacy_fallback"}` / `result_resolve_total{outcome=~"fallback_.*"}` held at 0), the store write is dead weight.  `true` (default) → the `PUT /api/result/{eid}` handler mints + INSERTs the `noetl.result_store` row exactly as before; **byte-identical no-op** until explicitly flipped.  `false` → the handler still mints + returns a **byte-identical** `ResultPutResponse` (so the worker's `reference` block is unchanged) but **skips the `noetl.result_store` INSERT**, counted on `noetl_result_store_dual_write_skipped_total` (which climbing while `noetl_result_store_put_total{status="ok"}` stays flat is the on-prod retirement signal).  The #104 result-tier write path (producer-stage / materializer / object store) is **untouched** and resolution still serves from the tier.  Scope: only the worker→server tool-result dual-write through this handler is gated — the server-internal `__command_context__` offload ([noetl/ai-meta#114](https://github.com/noetl/ai-meta/issues/114)) is a direct service call and is **not** affected.  Existing `result_store` rows are **never deleted** (frozen), so flipping back to `true` re-arms the dual-write **one step away**.  Kind-validated both ways before rollout (flag-on → row written; flag-off → 0 new rows, `dual_write_skipped` climbs, over-budget results resolve from the tier with 0 fallback, executions COMPLETE).  **Default `true` in every environment; the only behavioral change is the explicit OQ5 operational flip.** |
| `NOETL_RESULT_TIER_GC` | `false` | no | **Result-tier garbage collection** ([noetl/ai-meta#104](https://github.com/noetl/ai-meta/issues/104) Phase F).  Gates the `POST /api/internal/result-tier/gc` sweep endpoint the `system/scheduled_cleanup` playbook calls.  `false` (default) → the endpoint returns a **disabled no-op report** and deletes nothing (byte-identical no-op).  Truthy → the conservative, dry-run-first sweeper runs: it lists/reclaims **only provably-dead** objects in the Feather/JSON result tier — an object whose §7 key parses an `execution=<eid>` segment, whose execution has **no surviving `noetl.event` row** (aged out of event retention, or an orphan), and which is **past a grace window** (derived from the execution_id mint time).  It **NEVER deletes a live-referenced object** — `decide()` skips any object whose execution still has events before any deletion is considered, in dry-run and delete mode alike (the safety invariant, unit-tested).  The sweep is **dry-run by default** (the playbook's `result_tier_gc_dry_run`), so even with the flag on it lists candidates and deletes nothing until explicitly told to.  Deliberately scoped OUT: attempt-version reaping (OQ1, open) and `result_store` retirement (OQ5) — tier GC keys off execution retention, independent of both.  Outcomes on `noetl_result_tier_gc_total{outcome}` (`no_op` / `scanned` / `deleted` / `skipped_live` / `skipped_grace` / `skipped_unparseable` / `error`).  **Default `false` in every environment; opt-in, reversible.** |
| `NOETL_REGISTRY_ENABLED` | (unset → off) | no | **Model/dataset/eval/release registry** ([noetl/ai-meta#146](https://github.com/noetl/ai-meta/issues/146), SLM platform foundation **G3**).  Off (default) → the `noetl.registry` table is **not created** and the `/api/internal/registry/*` routes are **not mounted** (byte-identical no-op; default deployments carry no new schema or surface).  Truthy (`1`/`true`/`yes`/`on`, case-insensitive) → the table is created at startup and the registry routes (`register` / `list` / `resolve`, all service-account gated) are mounted.  The registry is a typed, versioned catalog index built on the #104 object backend: an entry records a `kind` (`model`/`dataset`/`eval`/`release`), `name`, monotonic `version`, an `artifact_uri` (an object-store key under `noetl/registry/…`, distinct from the result tier's `…/results/…` so the #104 GC sweep never touches it), `metadata` (metrics/base-model/recipe), and `lineage` (parent `registry://` refs).  Addressed by a `registry://<kind>/<name>/<version>` URN (or fully-qualified `registry://<tenant>/<project>/<kind>/<name>/<version>`; `<version>` is an int or `latest`) that resolves like a result-tier `noetl://` URN.  Outcomes on `noetl_registry_ops_total{op,outcome}` (`register`/`list`/`resolve`).  Artifact blob bytes go through the existing object endpoint (`PUT/GET /api/internal/objects/{*key}`).  Lands via [noetl/server#266](https://github.com/noetl/server/pull/266) (review).  **Default off in every environment; additive opt-in, reversible.** |

**Metrics:** `noetl_projection_advanced_total` (counter — executions advanced
by the projector).

This previously also listed `noetl_event_stream_published_total{event_type}`
and `noetl_event_stream_cursor`, which measured the CQRS write-path **tailer**
publishing onto the `noetl_events` JetStream stream. T5 deleted JetStream and
the tailer with it; both metrics — and `noetl_event_stream_skipped_total`,
whose skip condition was "payload over the NATS max" — are removed in
[noetl/ai-meta#242](https://github.com/noetl/ai-meta/issues/242). Because they
were lazily registered and nothing called their recorders, they were never
present on `/metrics` to read as zero.

**Endpoint:** `POST /api/internal/projection/advance` (service-account gated,
like the rest of `/api/internal/*`) — body `{"execution_ids": [..]}`; recomputes
+ saves `projection_snapshot` per execution.  The projector playbook is its only
caller.

The producer is the server-side half of the CQRS write path; the system-pool
consumer API (`/api/internal/outbox/{claim,mark-published,mark-failed,pending-count}` +
`/api/internal/events/project`) already ships.  See
[`data-access-boundary.md`](https://github.com/noetl/ai-meta/blob/main/agents/rules/data-access-boundary.md)
for the system-pool boundary and the
[Orchestrator-Scaling umbrella design note](https://github.com/noetl/ai-meta/wiki/Umbrella-Orchestrator-Scaling#design-note--cqrs-event-log--batched-projection)
for the full sequence.

### Command bus — NATS or EHDB ([noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194) L1 T4)

> **This is live in production, and since 2026-07-30 it is faster than NATS.**
> Since **2026-07-27** the shastaratech prod cluster runs
> `NOETL_COMMAND_BUS=ehdb` — the server publishes command notifications to the
> EHDB command-bus writer instead of NATS (`NATS_pub=0` measured across the
> flip). On **2026-07-30** prod moved to **v3.58.3** (worker **v5.81.3**, ehdb
> `86a24f9`) and dispatch `command.issued → command.claimed` measured **p50
> 138.5 ms / p95 156.4 / p99 181.0** (n=60, unsaturated) against the **338 ms**
> NATS baseline — **~2.4× faster than NATS**
> ([noetl/ai-meta#205](https://github.com/noetl/ai-meta/issues/205), closed).
> NATS is still installed as the rollback path; deleting it (T5) is a separate,
> irreversible approval, now gated on the user pool's EHDB-lag autoscaler
> ([noetl/ai-meta#210](https://github.com/noetl/ai-meta/issues/210)).

The server is the **producer** side of the bus. It is not in the delivery path
either way: in `ehdb` mode it appends the command notification to the owning
shard's writer via `PublishRouter`, and the writer owns delivery to whichever
worker claims it.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_COMMAND_BUS` | `nats` | no | Transport selector: `nats` (default) / `ehdb` (publish to the shard writer) / `shadow` (publish to **both**; NATS stays authoritative and EHDB is mirrored, which is how the 0-divergence parity gate is run before a flip). Read **once at process start**. |
| `NOETL_COMMAND_SHARD_COUNT` | `1` | no | Shard modulus for the **command bus**. **Must match every worker's value.** Distinct from the #166 state/event sharding axis (`NOETL_RESULT_SHARD_COUNT` and the separate event stream) — collapsing this to `1` on prod left #166 state sharding untouched ([#202](https://github.com/noetl/ai-meta/issues/202)). |
| `NOETL_COMMAND_BUS_WRITER_ADDRS` | — | in `ehdb`/`shadow` mode | `shard@host:port,…` — the writers' **ingest** addresses. `PublishRouter` keeps one client per shard and **errors on a missing shard**, so every shard in the modulus needs an entry. Use DNS names (`noetl-cmdbus-writer.noetl.svc.cluster.local`), never IP literals — resolution happens at connect time. |

**Ordering note (why v3.58.1 exists).** The server used to assign each feed
record's sort key from the command's snowflake `event_id`. Snowflake ids are
sparse, so under concurrent publish a lower id could reach the single writer
after a higher one, land below the follower cursor, and be dropped from the
feed silently — with `lag=0`, because the lag metric is cursor-relative. The
fix moves key assignment to the **writer**
([noetl/ehdb#300](https://github.com/noetl/ehdb/pull/300)); the server's
publish path is byte-identical, and v3.58.1 simply re-pins ehdb. See
[noetl/ai-meta#203](https://github.com/noetl/ai-meta/issues/203).

**Publish path — why v3.58.3 exists.** Two changes, both on the producer side,
both prod-validated 2026-07-30:

- **Pipelined publish** ([server#289](https://github.com/noetl/server/pull/289)).
  The publish client used to hold **one mutex across the whole round trip** to
  the writer, so concurrent publishes serialised behind each other and queued
  `concurrency × writer-fsync` — 282 ms at 64 in-flight publishers. Paired with
  the engine-side group commit + off-lock `fsync`
  ([noetl/ehdb#301](https://github.com/noetl/ehdb/pull/301)), bus-level p50 went
  **281 ms → 6.7 ms** on the loopback harness and prod end-to-end dispatch p50
  went **285–557 ms → 138.5 ms**. Note this was *not* the poll-claim interval
  (claim delivery measures 16–33 µs, flat) and *not* the #203 key assignment —
  both were ruled out by per-hop attribution before the fix was written.
- **Publish retry across a writer restart**
  ([server#290](https://github.com/noetl/server/pull/290)).
  `EhdbCommandPublisher` holds live sockets; a writer pod going away broke the
  first publish that used one, losing **exactly one command per restart** —
  `command.issued` durable in the event log, nothing on the bus, HTTP 500 to
  the caller, and the symptom looked identical to the #203 loss class. The fix
  redials and retries (3 attempts, 250 ms apart); a retry can only duplicate,
  and duplicate delivery is already what `ack_wait` produces.
  **Known gap:** 3 × 250 ms does not span a ~2.7 s pod restart — prod saw 2 ×
  HTTP 500 during the writer's absence. Fail-closed (the caller is told;
  nothing is silently lost), widened to a 10 s wall-clock deadline in
  [server#291](https://github.com/noetl/server/pull/291), **open / held for
  review**.

**Rollback** was a single env flip back to `nats` on the server and every
worker pool. ⚠ **That is no longer available.** T5 completed and NATS is
deleted from the shastaratech prod cluster — `kubectl get ns nats` returns
`NotFound` and no workload in ns `noetl` or ns `gateway` carries a `NATS_*`
variable. Rolling back now means rolling the *image* back, not flipping a flag
([noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194)).

Full cutover procedure, the four-round prod execution log, and the T5
checklist:
[ehdb wiki — Runbook: L1 Command-Bus Cutover](https://github.com/noetl/ehdb/wiki/Runbook-L1-Command-Bus-Cutover).

### Events bus — the durable log's transport ([noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194) T3)

> **Live in production and undocumented here until 2026-08-05.** All three
> variables below are set on `noetl-server-rust` in shastaratech prod today.
> They were found by diffing `env::var("NOETL_*")` call sites in `origin/main`
> against this page — which is the check Rule 2a exists to make unnecessary.

Distinct from the command bus above. The command bus carries *dispatch*
notifications; this carries the **event append path**, and post-T5 it is the
sole writer of the durable log — so a misconfiguration here does not degrade
throughput, it stops the log.

One writer process hosts both buses over three PVCs; the events face listens on
**9103** (ingest), 9104 (claim), 9105 (SSE), 9106 (metrics), 9107 (KV), 9108
(WAL fan-out). There is no separate events-bus workload, which reads easily as
"the events bus is not deployed".

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_EVENT_BUS` | unset (empty) | yes, in prod | Transport selector, parsed from the raw string; anything not naming EHDB leaves the EHDB publisher unconstructed. **Prod: `ehdb`.** |
| `NOETL_EVENT_BUS_WRITER_ADDRS` | unset (empty) | yes, when `ehdb` | Shard→writer routing table, `<shard>@<host>:<port>` comma-separated. Empty parses to no routes and `is_configured()` is then false — the publisher is silently inert rather than erroring. **Prod: `0@noetl-cmdbus-writer-0.noetl.svc.cluster.local:9103`.** |
| `NOETL_EVENT_SHARD_COUNT` | `1` | no | Number of event shards the router hashes across. Non-numeric values fall back to `1` without complaint, so a typo here silently collapses sharding. **Prod: `1`.** |

⚠ The failure mode these share is worth stating once: each falls back to a
quiet default rather than refusing to start. A missing `NOETL_EVENT_BUS_WRITER_ADDRS`
does not crash the server — it produces a publisher that reports itself
unconfigured, and the symptom appears downstream as an empty log.

### NATS

> ⚠ **Retired.** NATS is deleted from the shastaratech prod cluster (T5). This
> section is kept because the variables still exist in the code path, but
> nothing in prod sets them and there is no NATS server to point them at.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NATS_URL` | — | recommended | NATS server URL (`nats://<host>:4222`).  Without it, the server runs in degraded mode and doesn't publish command notifications.  Workers see no work; useful for read-only deployments. |
| `NATS_USER` | — | when NATS auth | NATS user. |
| `NATS_PASSWORD` | — | when NATS auth | NATS password.  Should come from a K8s Secret. |

The NATS connection accepts a `user:pass@` segment embedded in
`NATS_URL`; the `NATS_USER` / `NATS_PASSWORD` form is the
preferred shape per `async_nats::ConnectOptions::with_user_and_password`.

### Misc / standard tooling

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `HOSTNAME` | (set by container runtime) | — | Fallback source for the snowflake machine_id when `NOETL_SERVER_MACHINE_ID` is unset.  Read at startup, hashed via FNV-1a to 10 bits. |
| `COMPUTERNAME` | (Windows) | — | Same fallback as `HOSTNAME` on Windows hosts (rare for production but useful for local dev). |
| `RUST_LOG` | (build default) | no | Standard `tracing-subscriber` filter.  Default sufficient; set to `noetl_server=debug,axum=info` for targeted debugging. |

### Execution-status derivation (`NOETL_EXECUTION_STATUS_FROM_STEPS`)

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_EXECUTION_STATUS_FROM_STEPS` | **off** | no | Derive an execution's status from its **step outcomes** as well as its terminal lifecycle event, so an execution whose step errored reports `FAILED` instead of `COMPLETED` ([ai-meta#251](https://github.com/noetl/ai-meta/issues/251) / [#254](https://github.com/noetl/ai-meta/issues/254)). |

Off is the pre-fix behaviour: status comes only from the terminal
`playbook.completed` / `playbook.failed` event, so a run whose step emitted
`command.completed` with `status=error` still reports `COMPLETED`.

Two details worth knowing before enabling:

- **Case matters and is asymmetric.** Lifecycle events carry UPPERCASE status
  (`RUNNING`, `COMPLETED`); step outcomes carry lowercase (`success`, `error`).
  The comparison normalises with `lower(status)`; a case-sensitive match silently
  matches nothing.
- **Any step error flips the whole execution to `FAILED`** — including a *handled*
  error branch that the playbook deliberately recovers from. That is a deliberate
  choice, not an oversight: it is the semantics being opted into.

Status is derived in **five** places (list SQL, `get_status`, `determine_status`,
the `failed_steps` aggregate, and `has_errored_step`); the flag gates all of them
together. Unifying those five is tracked separately in
[#254](https://github.com/noetl/ai-meta/issues/254) — an earlier fix patched a
helper **no endpoint calls**, which is why the flag's acceptance gate asserts
endpoint behaviour rather than a source call site.

### Secret-resolution audit service (Phase 7b primitives)

Phase 7b adds a durable audit trail of every credential resolution.
Compliance regimes (SOC 2, ISO 27001, FedRAMP, PCI-DSS) require a
queryable trail with retention measured in years; the tracing-span
surface alone evaporates with log retention.  This round ships the
**in-process service** — `AuditSink` trait, `AuditEvent` shape, sync
+ async write modes, the strict-mode env gate, and the new metric.
Phase 7b.2 wires the actual `noetl.secret_audit` table + the
`GET /api/internal/secret-audit` query endpoint + the handler
integration site.

**Wire shape (`AuditEvent`):**

| Field | Type | Notes |
| :-- | :-- | :-- |
| `audit_id` | i64 | Application-side snowflake (per observability.md Principle 3). |
| `occurred_at` | TIMESTAMPTZ | Wall-clock at event construction. |
| `credential` | TEXT | Alias / identifier the resolver was asked for. |
| `operation` | TEXT | Bounded enum: `get_sealed` / `cross_region_broker_serve` / `resolve_keychain` / `get_credential`. |
| `outcome` | TEXT | Bounded enum: `ok` / `residency_violation` / `broker_unreachable` / `credential_not_found` / `no_pubkey` / `wrong_region` / `provider_fetch_error` / `template_error`. |
| `worker_id` | TEXT? | When the surface knew one (sealed path). |
| `execution_id`, `parent_execution_id` | i64? | Forwarded execution context. |
| `server_region` | TEXT? | Which server-region served the request. |
| `broker_region` | TEXT? | When the resolution chained through Phase-6e cross-region routing. |
| `kek_version` | TEXT? | The KEK version on the record at access time (Phase-7a). |
| `notes` | TEXT? | Short free-text for operators.  **Never the secret value.** |

**Two write modes:**

- **Async fire-and-forget** (default) — `SecretAuditService::record_async`
  spawns a tokio task; the resolver doesn't block.  Failed writes log
  a span warning and increment
  `noetl_secret_audit_writes_total{status="dropped_async"}`.  Used
  when the audit is for forensics, not gate.
- **Strict** — `SecretAuditService::record_strict` awaits the write.
  If it fails, the resolution propagates the error.  Used when
  compliance requires the row exist BEFORE the value is released.
  Flip via `NOETL_SECRET_AUDIT_REQUIRED=true`.

| Variable | Default | Required | Why |
| :-- | :-- | :-: | :-- |
| `NOETL_SECRET_AUDIT_REQUIRED` | `false` | no | When `true` (or `1` / `yes`), strict-mode is on: a failed audit write blocks the resolution.  Used for compliance regimes that mandate the row exist before the value is released. |

**New metric.** `noetl_secret_audit_writes_total{operation, outcome, status}`
— counter.  `status ∈ {written, dropped_async, failed_strict}`.
`failed_strict` is the alert-worthy combination — it means the wallet
refused to release a credential because the audit couldn't be
recorded.

### Wallet KEK rotation primitives (Phase 7a)

Phase 7 of the Secrets Wallet umbrella ([noetl/ai-meta#61](https://github.com/noetl/ai-meta/issues/61))
hardens the wallet for the operational lifecycle — rotation, audit, and
auto-renewal.  Phase 7a ships the rotation **primitives**: per-record
KEK version tracking surfaces (already present in the Phase-1 storage
format via `WrappedDek.key_version`), the `KeyManager` trait reports
its current key version, and `EnvelopeCipher::rewrap_storage_string`
turns one stored envelope into a re-wrapped one without ever
reconstructing the plaintext.

The actual rotation endpoint + table scans land in Phase 7a.2 — this
round establishes the in-process API the rotation job will iterate.

**API surface:**

- `KeyManager::current_key_version() -> &str` — what the next
  `wrap_dek` call will tag.  `LocalDevKms` reports the version string
  from its constructor (`"v1"` by default); real KMS implementations
  override with their provider-reported version.
- `EnvelopeCipher::rewrap_storage_string(raw: &str) -> AppResult<RewrapOutcome>`:
  - Parses `raw` as a stored envelope (`StoredEnvelope` JSON).
  - If `wrapped.key_version == current_key_version()` → returns
    `RewrapOutcome::Skipped { key_version }`.
  - Else: unwraps the DEK under the historical KEK version, re-wraps
    under the current version, returns
    `RewrapOutcome::Rewrapped { old_key_version, new_key_version, new_storage_string }`.
  - **Plaintext is never reconstructed** — pure DEK re-wrap; AES-GCM
    ciphertext bytes stay byte-identical.

**New metric:**

`noetl_wallet_rotate_total{table, status}` — counter, per
`agents/rules/observability.md` Principle 1.  `table ∈ {credential,
keychain}`; `status ∈ {skipped, rewrapped, failed_unwrap, failed_wrap,
parse_error}`.  `failed_unwrap` is the alert-worthy combination — it
means the rotation can't complete without operator intervention (the
KMS deleted the historical key version).

**Operator workflow (Phase 7a.2 endpoint surface, pending):**

1. Operator bumps the KEK version in the KMS provider (GCP KMS:
   `:rotateAtTime`; AWS KMS: `aws kms create-key-rotation-schedule`).
2. New records (`POST /api/credentials`) automatically use the new
   version — no migration needed for them.
3. To re-wrap existing records, operator triggers the rotation job
   (`POST /api/internal/wallet/rotate-kek`, 7a.2).  Each row's stored
   envelope flows through `rewrap_storage_string`; skips are cheap
   (no KMS call), rewraps emit the new storage string back to the row.
4. Diagnostic `GET /api/internal/wallet/key-status` (7a.2) reports
   per-table per-version counts so operators can confirm the rotation
   completed before deleting the old KMS version.

## Secrets handling

Secrets must NOT be passed via plain `Deployment.spec.template.spec.containers[].env[].value`.

| Secret | Storage | Mount as |
| :-- | :-- | :-- |
| `NOETL_ENCRYPTION_KEY` | K8s Secret (production) / sealed-secret (kind) | `valueFrom.secretKeyRef` |
| `POSTGRES_PASSWORD` | K8s Secret | `valueFrom.secretKeyRef` |
| `NATS_PASSWORD` | K8s Secret | `valueFrom.secretKeyRef` |
| `NOETL_INTERNAL_API_TOKEN` | K8s Secret | `valueFrom.secretKeyRef` |

In Cloud Build / GKE the K8s Secrets are projected from GCP
Secret Manager via the standard CSI driver.

Per [`agents/rules/execution-model.md`](https://github.com/noetl/ai-meta/blob/main/agents/rules/execution-model.md)
"Secrets and credentials rule": **business-logic** secrets (third-
party API tokens, tenant database DSNs) belong in the NoETL
keychain, NOT in env vars.  The env vars above are the
**platform-runtime** secrets — the server's own keys for talking
to its own infrastructure.

## Observability

- **`noetl_server_build_info{version}`** — always `1`; the `version` label
  identifies the running binary.

  Read this first when a metric you expect is missing. `Registry::gather`
  prunes metric families with no children, so **every labelled metric is absent
  from `/metrics` until something increments it** — registering it is not
  enough. Absence is therefore ambiguous between "this has never happened" and
  "this binary predates the metric", and the two want opposite responses. A
  freshly-started server exposes only a handful of families; prod exposes 10 of
  the 136 defined.

  Where the label set is closed, the series are pinned at `0` at startup — see
  `noetl_ehdb_command_publish_failed_total{reason}` and
  `noetl_event_ingest_publish_skipped_total{reason}` below. The pinning happens
  in `main`, unconditionally: it was briefly inside the EHDB config branch,
  which left the series absent on exactly the configuration whose
  `no_transport` reason someone would be reading. Added in
  [noetl/ai-meta#238](https://github.com/noetl/ai-meta/issues/238).

- **`noetl_event_ingest_publish_skipped_total{reason}`** — events that took the
  INSERT path instead of the publish path, and which of `should_publish`'s
  three conditions sent them there:

  | `reason` | meaning | is it a fault? |
  | :-- | :-- | :-- |
  | `gate_off` | `NOETL_EVENT_INGEST_PUBLISH_ONLY` unset | no |
  | `no_transport` | gate on, no usable publisher | **yes** — the durable log stops growing while executions keep completing ([#212](https://github.com/noetl/ai-meta/issues/212)) |
  | `system_execution` | system-pool playbook, exempt by design | no |

  `noetl_event_ingest_published_total` counts only the publish side, so a
  server publishing nothing has no series there at all. On production today
  that is the normal reading: every label is `pool="system"`, so every event is
  exempt. Distinguishing that from a missing transport is what these three
  reasons are for. Pair with `noetl_ehdb_event_publisher_configured` (0 means
  `NOETL_EVENT_BUS` selected EHDB but the writer addresses resolved to no
  routes).

- **Silent-failure signals** — counters added 2026-08-05 while closing the
  warn/error-without-metric triage ([#238](https://github.com/noetl/ai-meta/issues/238)).
  Each covers a path that previously logged and counted nothing. All label sets
  are closed and **pinned at 0 at startup**, so a healthy server reads zeros
  rather than being absent.

  | metric | labels | what a non-zero value means |
  | :-- | :-- | :-- |
  | `noetl_ehdb_command_publish_failed_total` | `reason` | A command did not reach the bus. `no_writers` = `NOETL_COMMAND_BUS=ehdb` with no writer routes, so the publish was **not attempted** and every affected execution stalls. `gave_up` = retry window exhausted. `attempt` = one retried failure. `shadow_failed` = shadow only; authoritative path unaffected. |
  | `noetl_command_row_insert_failed_total` | `mode` | A `noetl.command` row was not written (`single` \| `batch`). Not a correctness failure — the event log is the source of truth for replay — but `container_callback.rs` resolves `catalog_id` from that table, so a later container resume may not find its catalog entry. |
  | `noetl_system_plugin_seed_total` | `outcome` | `skipped_non_utf8` / `skipped_unreadable` mean a built-in `.wasm` plug-in is **absent from the catalog**; it surfaces much later as a drive that cannot route to `system/<name>`. The startup log reports only the count that succeeded, so 3-of-4 and 3-of-3 read identically there. |
  | `noetl_orphan_sweep_total` | `outcome` | Orphaned-command guardrail activity. `terminated` emits `playbook.failed`; the `skipped_*` values are the negative controls. |
  | `noetl_nonconvergence_sweep_total` | `outcome` | Systemic non-convergence sweep. Seven outcomes; `terminated` is the one that fails an execution. |
  | `noetl_secret_refresh_total` | `outcome` | Keychain refresh. `decision_failed` means the refresh-decision read failed and the background refresh was **skipped** — the cached credential is still served, so nothing fails now, but it can go stale into a later auth failure. |
  | `noetl_sharding_config_parse_failed` | — | `1` when `NOETL_SHARDS` / `NOETL_CLUSTER_DSN` did not parse and the server fell back to **single-pool**. The fallback is safe and deliberate; it is also silent, so an operator who configured sharding is not getting it. Set on both startup arms, so a healthy server reads `0`. |
  | `noetl_permanent_log_lean_stage_failed_total` | — | A command-context stage failed and the context stayed inline. Correctness unaffected; the lean-log saving simply did not happen. |

  ⚠ **A metric here registers when its accessor first runs.** Every metric in
  this crate is behind a `OnceLock`, so one that no live path touches is
  **absent** from `/metrics` rather than reading 0 — and absent is
  indistinguishable from a binary too old to have it. `init_unlabelled_series()`
  in `main` exists for exactly this: 11 metrics were absent from a released
  image until it was added, including `noetl_state_build_event_scans_total`,
  which exists to prove the never-scan invariant and *cannot prove zero while
  absent*. Verified on kind against released images: v3.77.0 served 17 metric
  families, v3.77.2 serves 28.

- **Metrics**: Prometheus surface at `/metrics` per
  [`agents/rules/observability.md`](https://github.com/noetl/ai-meta/blob/main/agents/rules/observability.md).
  Cardinality discipline: `execution_id` is a span attribute, NOT
  a metric label (would blow up the registry).
- **Tracing**: `tracing` spans on every boundary; `execution_id`
  is a span field.
- **Logs**: structured JSON via `tracing-subscriber`'s `json`
  layer.  Default filter suppresses health endpoint noise per
  [`agents/rules/logging.md`](https://github.com/noetl/ai-meta/blob/main/agents/rules/logging.md).
- **Snowflake ID** is logged once at startup with its derivation
  source (`NOETL_SERVER_MACHINE_ID` vs derived from HOSTNAME).
  Useful for confirming the per-replica configuration is correct.

## Validation procedure

When changing any of the above, validate per
[`agents/rules/deployment-validation.md`](https://github.com/noetl/ai-meta/blob/main/agents/rules/deployment-validation.md):

1. `cargo build --release --bins`
2. `cargo test --quiet`
3. Build image locally + load into kind: `kind load docker-image …`
4. Apply the manifests against `kubectl --context kind-noetl`
5. Smoke-test the changed surface:
   - For env-var changes: confirm the var lands in
     `kubectl exec … env | grep <VAR>` AND that the binary
     behaves as documented when the value is present, absent,
     or invalid.
   - For port / probe changes: confirm `kubectl get svc` shows
     the right port + `kubectl describe pod` shows the probes
     passing.

Only after kind passes does the change roll forward to
Cloud Build + GKE.

## See also

- [Event-sourced execution](event-sourced-execution)
- [API surface](api-surface)


- [sharding-design](sharding-design) — Phase F design that
  introduced `NOETL_SERVER_MACHINE_ID`.
- [event-envelope](event-envelope) — the wire format the
  server's HTTP API uses.
- [runtime-shape](runtime-shape) — the 4-binary deployment
  blueprint (server + publisher + projector + system_pool).
- [noetl/ops Helm chart + manifests](https://github.com/noetl/ops) — the deployment-time implementation.
- [`agents/rules/wiki-maintenance.md`](https://github.com/noetl/ai-meta/blob/main/agents/rules/wiki-maintenance.md) — the rule that requires this page to update in lockstep with code.


## The tier payload contract (`mirror_payload_version`)

Records the server mirrors into the EHDB event-log tier carry
`mirror_payload_version`. **v1 (the absent value) omitted `context`.**

That was invisible while the tier was only ever compared on an identifying
projection — `event_id`, `event_type`, `step`, `status` — none of which touch it.
It stops being invisible the moment anything **folds** a tier record, because
`WorkflowState::apply_event` reads `context`: it is where `workload`, `path` and
`version` come from on the start event. A v1 record therefore folds into a
*different state* than the same event read from `noetl.event`.

v2 carries `context`. A folding reader refuses a pre-v2 record with its own
reason, `payload_too_old`, rather than folding it short and reporting the missing
`context` as a **digest divergence** — those are different facts and want
different operator responses. One stale record refuses the whole execution,
because folding the v2 majority and dropping the v1 remainder produces a state
for a history that never happened.

The version is written explicitly rather than inferred from whether `context` is
present: a genuinely-null `context` and a pre-v2 record are indistinguishable by
that test, and one is foldable while the other is not.

**Operational consequence.** Immediately after a deploy that introduces v2, the
equivalence sweep
(`GET /api/ehdb/projection-recovery/equivalence?limit=N`) reports mostly
`payload_too_old`, because existing tier records predate it. It fills in as new
executions complete. That is correct behaviour, not a fault — but it does mean
the sweep can only ever attest to executions completed **after** the deploy.
