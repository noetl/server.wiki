# Chain-certified fold skip (`NOETL_CHAIN_CERT`)

Spec: [noetl/ai-meta#366](https://github.com/noetl/ai-meta/issues/366).
Landed by noetl/server#483 (timestamp normalisation), noetl/ehdb#379 (the
in-engine certificate) and noetl/server#484 (this).

**Default OFF. Not enabled on prod.**

## What it does

The server is the producer for `noetl.event`, so it advances a per-execution
rolling SHA-256 once per event as it writes. Deciding "is my folded state still
valid?" then becomes a 32-byte compare instead of re-running
`WorkflowState::from_events`.

Measured: validation is **0.33–0.38 ns/compare, flat from n=36 to n=10000**
(O(1)); the per-event producer cost is ~0.2 µs.

## ⚠ The single-replica constraint

**The skip is sound only while ONE process ingests the chain.**

The roller is a *change detector*, not a chain identity. A second server
replica would ingest events this process never sees, so this process's roller
would stop advancing, read "nothing changed", and serve stale state.

Prod runs `noetl-server-rust-embedded` as a **1-replica StatefulSet** (the
`noetl-server-rust` Deployment is scaled to 0). That is what makes the feature
sound today — it is a deployment fact, not an invariant the code can assume.

**A replica increase must unset `NOETL_CHAIN_CERT` first.**

`chain_cert::divergences()` is the backstop: `reconcile` compares the roller's
length against what a real fold actually read, and on a mismatch it drops the
execution's state and fails the skip closed **globally** — not just for the
execution that revealed it, because a process that missed one event is not a
reliable detector for any of them. It is a backstop, not a licence to scale.

## ⚠ Why a run of skips is bounded

`MAX_CONSECUTIVE_SKIPS = 16`.

`reconcile` only learns the chain's real length from a fold. So a process that
has stopped seeing an execution's events has a roller that stops advancing,
reads "nothing changed", skips forever — and therefore never folds and never
reconciles. The miss would go undetected indefinitely while the skip served
progressively staler state. **Detection required the very fold the skip was
removing.**

Forcing a real fold every 16 skips bounds that blind window to roughly two
minutes at the reconcile poller's 8 s cadence, while still eliminating 94% of
folds — above the spec's ≥90% gate. Raising it widens the blind window;
lowering it costs folds. Do not change it without re-deriving both numbers.

## Why every INSERT site observes, not the "chokepoint"

`event_write::emit_events` describes itself as "the one chokepoint every
authoritative event passes through". **It is not.** Two sites in
`handlers::events` write `noetl.event` directly, in-transaction, on the branch
`should_publish` takes when it returns false — the only branch a system-pool
execution can take. That assumption already shipped as
[noetl/ai-meta#263](https://github.com/noetl/ai-meta/issues/263): `system/*`
playbooks mirrored 11 of 13 events on every hourly run.

So the observer is wired at **all six** INSERT sites, and
`certified_fold::every_event_insert_site_observes_the_chain` counts INSERT
sites against observe calls so a seventh cannot be added without one.

The hook sits at the **INSERT**, not at `emit_events`, which is what avoids
[noetl/ai-meta#332](https://github.com/noetl/ai-meta/issues/332)'s
double-count: a published event passes `emit_events` and *then* reaches the
materializer, so an `emit_events`-level hook fires twice. Each event is
INSERTed exactly once, by exactly one site.

## Prerequisite: deterministic stored bytes

The digest is taken over what an event serialises to, so those bytes must be
deterministic across producers. `Event::serialize_timestamp_micros`
(noetl/server#483) truncates the timestamp to whole microseconds for exactly
this reason — without it, two producers rendering the same instant at different
sub-microsecond precision derive different digests (spec guardrail A8).

Truncation, not rounding, because that is already this platform's producer rule:
`ehdb_projection_fold::truncate_to_micros` applies it to the fold's input after
the same defect was measured on prod on 2026-08-31.

## It fails closed

Only an exact `(chain_len, digest)` match permits reuse. Absent certificate,
chain advanced, cached-ahead, same-length-different-digest, uncalibrated
roller, revalidation due, and any prior divergence **all** fall back to a real
fold. The same-length-different-digest case is the dangerous one: a length-only
check would call it valid and serve state for a chain that diverged.

## Rollback

```bash
kubectl set env statefulset/noetl-server-rust-embedded -n noetl NOETL_CHAIN_CERT-
```

Roll back on any of: `divergences() > 0`, a new refusal or mismatch verdict in
the cross-store comparator, `hotel-cards` p50 outside its ~10 s baseline band,
or any pod restart.
