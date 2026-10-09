# Event-log retention and object-store archival

A completed execution older than a configurable window is copied to an object store,
indexed for discovery by date, and only then removed from the hot EHDB volume. The hot
volume becomes a **window** rather than an unbounded accumulator.

Program: [noetl/ai-meta#459](https://github.com/noetl/ai-meta/issues/459) · closes
[#457](https://github.com/noetl/ai-meta/issues/457) · spec
[`noetl/ehdb design/retention-archival-tier.md`](https://github.com/noetl/ehdb/blob/main/design/retention-archival-tier.md)

Source: [`src/services/event_archive.rs`](https://github.com/noetl/server/blob/main/src/services/event_archive.rs),
[`src/services/archive_store.rs`](https://github.com/noetl/server/blob/main/src/services/archive_store.rs),
[`src/handlers/archive_read.rs`](https://github.com/noetl/server/blob/main/src/handlers/archive_read.rs).

## ⚠⚠ What this prunes, and what it does not

The store this prunes — `/data/ehdb-embedded`, **2.4 GiB** on a 9.7 GiB PVC — is a
**shadow**. Verified 2026-10-09 with a control grep: the only readers of `engine()` are the
shadow writer itself and the parity verifier, and `GET /api/executions/{id}` serves events
from **Postgres `noetl.event`**, which is append-only and never purged.

**So pruning it cannot make API history unreadable** — the API never read it. The archive
is the only place EHDB-format history survives a prune, which is what the read routes are
for.

⚠ **Not the same store as the serving tier.** `NOETL_EHDB_EVENTLOG=primary` on the worker
pools points at `noetl-cmdbus-writer-0:9110` — a different process, a different volume, and
that one *is* primary-serving. Pruning **that** would need the fall-through helper wired
into its read path.

## Environment variables

Catalogued on [deployment-specification](deployment-specification); summarised here:

| variable | default | meaning |
| :-- | :-- | :-- |
| `NOETL_EHDB_RETENTION_HOURS` | **48** | a completed execution older than this is archivable; 24 supported |
| `NOETL_EHDB_ARCHIVE_ENABLED` | **false** | run the archive pass — additive, deletes nothing |
| `NOETL_EHDB_PRUNE_ENABLED` | **false** | allow the floor to advance and parts to drop — **deletes hot data** |
| `NOETL_EHDB_ARCHIVE_BUCKET` | unset | archive target; unset ⇒ archiving is off regardless of the flag |
| `NOETL_EHDB_ARCHIVE_ENDPOINT` | falls back to `NOETL_OBJECT_STORE_GCS_ENDPOINT` | GCS or an emulator |
| `NOETL_EHDB_ARCHIVE_INTERVAL_SECS` | 900 | pass cadence |
| `NOETL_EHDB_ARCHIVE_MAX_PER_PASS` | 200 | work bound per pass |

⭐⭐ **Archive and prune are two independent flags, deliberately.** Archiving is additive;
pruning destroys the only other copy. There has to be a reachable state where the archive
is provably complete and *nothing has been deleted* — a single flag makes "verify before
deleting" impossible to express. **Pruning with archiving off is refused, not obeyed.**

⚠ A `0` window is **refused, not clamped**, and an unparseable flag is an **error, not a
silent false**: a typo in a data-deleting flag must not look like "off".

## Layout

```
gs://<bucket>/execution_id=<id>/events-<min>-<max>.jsonl   zero-padded: lexicographic = sequence order
gs://<bucket>/execution_id=<id>/manifest.json              digest, count, seq range, status, archived_at
gs://<bucket>/date=YYYY-MM-DD/execution_id=<id>.json       the execution's START date
```

⭐⭐ **One object per execution under `date=`, not one appended per-day manifest.** GCS has
no append, so a per-day object would be read-modify-write and two concurrent archives would
lose an entry **with nothing reporting it**. One object per execution makes each write
independent and idempotent, and discovery becomes `list(prefix)`. A rolled-up daily index
may be *derived* later; it must never be the write path.

## The constraint that shapes it

`Dataset::partition` for D1 is `shard_for_execution(execution_id, shard_count)` with
`shard_count = 1` in prod, and `index_key` is the execution id. **A part therefore holds
many executions interleaved by append sequence.** Consequences:

- an execution **owns no part** → archival is an extraction, not a file move;
- `PartMeta.execution_bloom` answers *"might X be here"* and **cannot enumerate**;
- ⚠⚠ **dropping an old part can destroy the early events of a still-running execution.**

**Resolution:** archive **per execution** (exact), prune **per part** (coarse), with a
**floor** as the bridge — `min(global_sequence)` over every execution not yet safe to
prune. A part entirely below the floor holds only archived executions.
`ehdb_l0::plan_retention` never splits a part; one straddling the floor is kept whole.

## Order is the guarantee

**upload → read-back verify (digest + record count) → record durably → then prune.** A
crash anywhere leaves the hot copy intact, because the prune's floor derives only from
durably recorded, verified archives. There is no window in which the only copy is in
flight.

The prune gate (`archive_state`) requires **all three**: a verified data object, a matching
record count, **and** the date reference. An execution archived but unindexed is data that
exists and cannot be found, so it blocks the prune.

## ⚠⚠ The hazard to watch: the pinned floor

**One stuck non-terminal execution blocks all reclamation while every other counter reads
healthy** — archiving keeps succeeding, verification keeps passing, and zero bytes come
back. This is the drift hazard of the whole design.

```
noetl_ehdb_retention_oldest_non_archivable_age_seconds   0 = nothing blocking
noetl_ehdb_retention_floor_blocked_by_execution          the id (0 = none)
noetl_ehdb_retention_floor_sequence
noetl_ehdb_archive_scan_examined / _archivable           the selection WITH its population
noetl_ehdb_prune_bytes_reclaimed_total
noetl_ehdb_archive_total{outcome}                        10 pinned outcomes
```

⭐ **The alert that matters pairs two series: archiving succeeding while reclaimed bytes
stay 0.** It is invisible in either series alone.

All pinned at 0 **unconditionally** at startup — a pin inside an `if archive_enabled`
branch is not a pin, it leaves the series absent on exactly the configuration whose value
someone would be reading (the server#315 mistake). Both floor gauges are **reset** when the
block clears, because a stale id names an execution that is no longer blocking anything.

## Reading archived history

```
GET /api/archive/executions/{execution_id}
GET /api/archive/executions?date=YYYY-MM-DD[&limit=N]
```

Both are **gated** (the by-date route enumerates, which is a capability distinct from
reporting on an id the caller already holds) and **read-only by construction** — the
`ArchiveStore` trait has no `delete`, so once the hot part is pruned the layer that wrote
the archive cannot remove it.

`ReadSource` is **three states, never two**: `hot`, `archive`, `not_found`.

- ⚠⚠ An **empty** hot result is a MISS that falls through, never an answer. After a prune
  the hot store legitimately holds zero records, and treating that as "no events" would
  turn every pruned execution into a silent empty success.
- ⚠⚠ A **broken** archive is an error, never a `not_found`. A present manifest means the
  execution was archived, so a missing or corrupt data object is data loss — reporting it
  as absence would hide that behind a clean 404.
- **503 with a reason** when the archive is unconfigured. "Not configured" and "nothing
  archived" are different facts and must not share a response.
- A **malformed date is refused**, not turned into a prefix that matches nothing and
  returns a clean empty — a quiet day that never existed.

Every listing carries its denominator: `keys_seen`, `unrecognised`, `truncated`,
`limit_applied`.

## Rolling it out

1. **IAM** — the server SA needs `roles/storage.objectAdmin` on the archive bucket. It has
   no binding there and no project-level roles; archiving fails closed until granted.
2. Deploy.
3. `NOETL_EHDB_ARCHIVE_BUCKET` + `NOETL_EHDB_ARCHIVE_ENABLED=true` — **archive-only**,
   deletes nothing. Leave it until the output is checked.
4. Only then `NOETL_EHDB_PRUNE_ENABLED=true`, and measure `du` before and after.

## Testing it locally

The object client already supports an open emulator (`GcsAuth::None` for any non-Google
endpoint), so the whole tier runs against fake-gcs-server:

```bash
podman run -d --name fake-gcs -p 4443:4443 docker.io/fsouza/fake-gcs-server:latest \
  -scheme http -port 4443 -external-url http://127.0.0.1:4443 -public-host 127.0.0.1:4443
curl -X POST localhost:4443/storage/v1/b -H 'Content-Type: application/json' -d '{"name":"ehdb-archive-test"}'

NOETL_TEST_GCS_ENDPOINT=http://127.0.0.1:4443 NOETL_TEST_GCS_BUCKET=ehdb-archive-test \
  cargo test --test archive_execution --test archive_date_index --test archive_retrieval \
  emulator -- --ignored --nocapture
```

⚠ `GcsBackend::open_unauthenticated` **refuses a `googleapis.com` host**: an unauthenticated
client against real GCS fails every request, and the first guess would be the credential
rather than the constructor.

## Related

- [deployment-specification](deployment-specification) — env-var source of truth.
- [runtime-registry](runtime-registry) — the sibling #455 work.
- [ehdb#345](https://github.com/noetl/ehdb/issues/345) — a full volume is silent; why this matters.
