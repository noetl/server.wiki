# The embedded EHDB engine — shadow mode

**Since v3.106.0** (noetl/ai-meta#332 step 5). Deployed to prod 2026-09-08 with
the flag **off**.

## What it does

The server opens an `ehdb-l0` event-log engine **in-process** and appends to it
in parallel with the authoritative Postgres write, then compares the counts. It
**serves nothing** — `project_events` returns its rows unchanged, Postgres
remains the system of record, and no read or write is answered from the embedded
engine.

Flipping the serve path is a **separate, later checkpoint**.

## Configuration

| var | default | meaning |
| :-- | :-- | :-- |
| `NOETL_EHDB_EMBEDDED` | **`false`** | arms the shadow. ⚠ Strict `== "true"` — `1`, `yes`, `on`, `TRUE` do **not** arm it |
| `NOETL_EHDB_EMBEDDED_DIR` | `/data/ehdb-embedded` | local root; needs a mounted volume in prod |

⚠ The strictness is deliberate: **a flag that accepts many spellings is one
nobody can read off a manifest with confidence.**

With the flag off the engine is never opened — the `OnceLock` is not initialised,
no directory is touched, and the module costs nothing. That is what makes the
release **inert on arrival** and reversible by configuration rather than redeploy.

## Metrics

`noetl_ehdb_embedded_shadow_total{outcome}` — a **closed, pinned** label set:
`opened` · `open_failed` · `agreed` · `diverged` · `skipped` · `append_failed`.

⚠ Pinned at 0 in `init_embedded_shadow_series()` because **absent and zero are
different answers**: an unpinned metric is missing until it first fires, so "the
shadow never ran" would look identical to "the exporter is broken".

⚠ `skipped` is distinct from `agreed` **on purpose**. A shadow reporting
agreement when it compared nothing is a clean result computed over zero rows —
which reads exactly like a healthy one.

## Invariants worth not breaking

- **Shadow errors are recorded and swallowed.** A shadow that can fail a real
  write is a liability, not evidence. `append_failed` is how a silently-degraded
  shadow stays visible; a bare swallow here would repeat the `serve_ingest`
  mistake that hid a full disk for hours.
- **Rows are serialised with `EventRow::to_stream_json`** — the same function the
  networked publish path uses. A shadow storing a different shape would prove
  nothing about the engine's fitness to replace that path.
- **A poisoned lock is recovered with `into_inner()`**, never unwrapped. The
  shadow must not be able to panic the write path.

## Dependency: git **tag**, not rev

`ehdb-l0` and `ehdb-feed` come from `tag = "v0.2.0"`, replacing rev pins that let
two consumers drift **70 commits apart** on the same engine. Tolerable while they
talked over a wire protocol; a corruption vector once both open one on-disk
layout. `ehdb-l0`'s `FORMAT_VERSION` gate is the belt to this braces and fires at
exactly this open.

## Validation performed

**Kind, flag on:** `opened=1`, `agreed=24`, `diverged=0`, `append_failed=0`, and a
dispatched execution still COMPLETED in ~5 s — serving unaffected.

**Prod, flag off (v3.106.0):** all six series at **0** (so the engine was never
opened), `NOETL_EHDB_EMBEDDED` unset, dispatch COMPLETED, 0 ERROR lines, 0
unexpected restarts.

⚠ **Full-spec `kubectl diff --server-side` against live before the apply**, per
`agents/rules/apply-safety.md`. The entire diff was **two lines** — the image
digest and the server-assigned `generation`. No phantom volume, no annotation
change, no env change.

## Related

- [Sharding and Owner Routing](Sharding-And-Owner-Routing) — the partition table
  and fail-closed forwarding this builds on.
- Central: [noetl/ai-meta#332](https://github.com/noetl/ai-meta/issues/332).
