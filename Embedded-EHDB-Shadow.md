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

**Prod, flag ON — armed 2026-09-08** (`shastaratech-noetl-prod`, ns `noetl`,
server v3.106.0). Env-only change, applied after a full-spec diff whose entire
substance was two lines:

```
-  generation: 110
+  generation: 111
+        - name: NOETL_EHDB_EMBEDDED
+          value: "true"
```

The image digest sat on an unchanged line. Post-apply the whole live object was
re-diffed against the before-snapshot: the only spec change was
`env: len 60 -> 61`; `volumes: ['sm-secrets']` unchanged, image identical,
rollout clean with 0 restarts and 0 ERROR lines.

⚠ **The engine opens lazily**, on the first `shadow_append` — so a freshly
rolled pod reports all six series at 0 until prod projects an event. That zero
is *"not yet exercised"*, not *"broken"*, and the two are indistinguishable on
a scrape without knowing this. It is the same absent-vs-zero trap the pinned
series exist to defuse, one level up: pinning makes the *series* present, but
it cannot make the *engine* opened.

## ⚠⚠ On prod the shadow is on a path the traffic does not take

**Found within the first hour of arming, and it invalidates the agreement
measurement — not the arming.**

`shadow_append` is called from `services::internal::project_events`. This
module's own header says what that means:

> The two **sink** writers — `handlers::internal::events_materialize` and
> `services::internal::project_events` — are NOT routed here: they ARE the
> materializer, the one path that writes when the gate is on.

So the hook sits on the **gate-on** writer. With the CQRS gate **off** — which
is prod's configuration — `handle_event` writes through
`event_write::emit_events`, a synchronous INSERT that never reaches
`project_events` and therefore never reaches the shadow.

The evidence, from one hourly scheduled execution after arming:

| | observed |
| :-- | :-- |
| events persisted for execution `355880007697965056` | **23**, logged by `handlers::events` |
| `noetl_events_projected_total` | **0**, unchanged |
| `noetl_events_materialized_total` | **0** (materializer off) |
| `ehdb_embedded` log lines | **0** |
| all six `noetl_ehdb_embedded_shadow_total` series | **0** |

Kind validated `agreed=24` because kind exercised `project_events`. Prod does
not. **This is a configuration difference, not a code difference** — the same
binary, the same flag, a different reachable writer. It is the
[noetl/ai-meta#326](https://github.com/noetl/ai-meta/issues/326) lesson landing
a second time: *which writer is reachable is a config question*, and validating
on kind cannot answer it.

⚠ The trap it sets is that **the armed shadow's output is indistinguishable
from a healthy one**: `agreed=0, diverged=0, append_failed=0` is exactly what a
correct, quiet shadow reports. Left unexamined it would have been written up as
"prod agrees, zero divergence" — a clean result computed over an empty
population. Publish the denominator: here the denominator is **zero appends**,
and no agreement claim can rest on it.

The flag stays armed: nothing is unsafe, no divergence exists to act on, and it
still captures whatever minority traffic does reach `project_events`. But the
hook must move to `event_write::emit_events` — the header calls it "the one
server-side chokepoint every server-originated event passes through" — before
any agreement number from prod means anything. That is a code change and a
release, tracked on
[noetl/ai-meta#332](https://github.com/noetl/ai-meta/issues/332).

## ⚠⚠ The default directory does not fail closed

`DEFAULT_EMBEDDED_DIR` is documented in-code as landing "under `/data` so it
lands on a mounted volume when one exists and **fails loudly at open when it
does not**". That second clause is false. `LocalFsSubstrate::new` calls
`fs::create_dir_all`, so when no volume is mounted the engine silently creates
the path on the container's **ephemeral writable layer** — and on prod that
layer has a hard `ephemeral-storage` limit of **1Gi**, past which the kubelet
**evicts the pod**. A shadow taking down serving is precisely what the rest of
this design forbids.

It is safe at the current rate, and the distinction matters: the safety comes
from measurement, not from the guard the comment promises.

| | measured |
| :-- | :-- |
| prod projection rate | 33 events / 97 min ≈ **500/day** |
| disk touched per append | none — buffered until `writer.should_seal()` |
| manifest growth | capped, `DEFAULT_MANIFEST_RETAIN = 32` |
| ⇒ consumption | low single-digit **MB/day** against 1Gi |

A pod restart clears the layer as well, so it never accumulates in practice.
**If the rate rises, or a retention driver is added, mount a bounded
`emptyDir` with a `sizeLimit` before trusting this again** — the write would
then fail (and be swallowed into `append_failed`) instead of evicting the pod.
Tracked as part of [noetl/ai-meta#332](https://github.com/noetl/ai-meta/issues/332).

⚠ **Full-spec `kubectl diff --server-side` against live before the apply**, per
`agents/rules/apply-safety.md`. The entire diff was **two lines** — the image
digest and the server-assigned `generation`. No phantom volume, no annotation
change, no env change.

## Related

- [Sharding and Owner Routing](Sharding-And-Owner-Routing) — the partition table
  and fail-closed forwarding this builds on.
- Central: [noetl/ai-meta#332](https://github.com/noetl/ai-meta/issues/332).
