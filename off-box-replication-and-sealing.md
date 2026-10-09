# Off-box replication and the unsealed tail

How the embedded event log stops being a single point of failure, what that does **not**
cover, and the gauges that say which state it is in.

Tracked by [noetl/ai-meta#460](https://github.com/noetl/ai-meta/issues/460) (A2, B2).
Landed in server#518, #519, #520.

## ⚠⚠ The durability statement, stated precisely

The imprecise version of this is dangerous, so here it is in full:

| | |
| :-- | :-- |
| **sealed parts** | uploaded to every configured replica ⇒ recoverable after node loss |
| **the unsealed tail** | **RF=1.** Records appended since the last seal exist only in the local writer. Losing the node loses exactly them. |
| **timing** | **asynchronous.** `register_and_upload` hands an `UploadJob` to a background channel and the append returns, so even a sealed part has a window where the only copy is local. |

**Recovery from node loss therefore yields a bounded-loss *consistent prefix* of the log.**
It is **not** "no data loss". Do not write that anywhere.

B2 is what *bounds* the loss; B3 (a streaming tail replica, not built) is what would remove
it.

The asynchrony is not laziness. Measured in-region GCS put latency is **p50 77 ms, p99
234 ms** against a ~4 ms local fsync — roughly 19x. A synchronous remote write on the append
path would dominate it, which is what [#460](https://github.com/noetl/ai-meta/issues/460)
decision (i) turned on.

## A2 — `GcsSubstrate`

`src/services/gcs_substrate.rs` implements ehdb's `DurableSubstrate` over the server's GCS
client. Configured, the engine opens N-way (`L0Engine::open_replicated`) with
`replica-0` = the local PVC and `replica-1-gcs` = the bucket.

### Why it is in the server and not in `ehdb-l0`

`ehdb-l0` has **no HTTP client** and a deliberately lean dependency set (serde, ehdb-core,
twox-hash). Adding `reqwest` to the storage core to reach one backend is weight on every
consumer. `DurableSubstrate` is the extension point for precisely this.

⚠ Consequence: **`ehdb-core` is now a third direct pin that must move with `ehdb-l0`.** The
trait's signatures are written in its `Result`/`EhdbError`, and `ehdb-l0` does not re-export
them. A different tag puts two `EhdbError` types in the graph and the impl silently stops
satisfying the trait.

### The failure domain is the whole point

`failure_domain()` returns `Remote { provider: "gcs", bucket }`. That declaration is what
makes `survives_node_loss` true and what lets `validate_replica_domains` accept the set.

- ⚠ Declaring it **wrongly** is worse than not declaring it. `Undeclared` is *refused* by the
  replica-domain check; a false `Remote` is *accepted* and makes the single-point-of-failure
  gauge read 0 on a store that still has one copy.
- ⚠⚠ **Two GCS buckets are ONE domain.** `label()` collapses `Remote` to its provider, so a
  provider outage takes both. They do still `survives_node_loss` (both are off-node), and
  `is_single_point_of_failure()` is defined as `!survives_node_loss` — so the gauge that
  would catch a "spread across two buckets" plan is **`domains_distinct`**, not the
  single-point-of-failure one. Reading redundancy off the wrong gauge is how a correlated
  replica set reads as safe.

### Two primitives with load-bearing contracts

- **`put_if_absent`** — `ifGenerationMatch=0`, so the existence check and the write are **one
  atomic operation**. An `exists()`-then-`put()` pair is a race, and this contract is what
  makes a part's bytes immutable once written. HTTP 412 is the "already there" signal, not an
  error, and carries its own pinned metric outcome `already_present`.
- **`get_range`** — **refuses a short read** rather than returning it. The manifest states
  every part's length, so fewer bytes means the store and the manifest disagree, and
  returning them would let a **truncated object read as intact**. A 200 instead of 206 (the
  server ignored the Range header) fails the same check. `len == 0` is answered without a
  request, since `bytes=o-(o-1)` is malformed.

### Degradation is measured, not assumed

If the replica is configured and cannot be opened, **the engine still opens at RF=1**.
Refusing would take the shadow down on a storage problem, which the embedded-shadow design
forbids outright. That is acceptable *only* because the A1 evaluation runs over the replica
set that actually exists (`replica_reality::evaluate_and_publish_set`), so the gauges report
the single point of failure **including when redundancy was asked for and failed**. A silent
fallback with the gauges still reading "redundant" is the drift A1 was built to catch.

### How it is proved

Unit tests cover the domain algebra — which a substrate that declared `Remote` while
dropping every upload would also pass. The real proof is
`tests/gcs_substrate_roundtrip.rs` (`#[ignore]`, needs a `fake-gcs-server`): it
**cold-loads the log from the GCS replica alone**, fresh local root, original local substrate
not passed in.

Verified 2026-10-09, and confirmed by listing the bucket from outside the test: 6 sealed part
objects spanning sequences 1-48, the `FORMAT_VERSION` guard, and the manifest chain — 14
objects / 26,159 bytes, with the control bucket at 0.

⚠ Controls matter here because the positive result has innocent explanations that look
identical to success: a cold-load that read a local directory, or an `assert_eq!` between two
empty vectors. The fixture asserts 48 records before any comparison, and
`with_seal_max_records(8)` makes sealing actually happen — a test that never seals proves
nothing while passing.

## B2 — the age-based seal trigger

`seal_max_age` and `seal_aged_parts()` have existed in `ehdb-l0` for some time. Until
server#520 **the server configured neither and called the sealer from nowhere**: it had no
caller outside ehdb's own tests. The mechanism existed and was unreachable.

⚠⚠ ehdb's own doc comment names the trap, and it is worth quoting because it is the reason
both halves must ship together:

> `PartWriter::should_seal` is only consulted on append, and the shard the age trigger
> protects is by definition the one taking no appends. Setting `seal_max_age` without driving
> this on a timer leaves the trigger **inert on exactly the shard it was added for** — the
> flag would be present, the config would look correct, and nothing would ever fire.

So `tests/age_seal_wiring.rs::the_trigger_has_both_halves` asserts four things in one build:
the config call, the sealer call, the task, and **the spawn in `main.rs`**.

### The gauges publish unconditionally

⚠ Including when the trigger is **off**. The unsealed tail is an RF=1 exposure whether or not
anything is configured to bound it, and a gauge that appeared only once the fix was enabled
would be invisible in exactly the configuration that has it.

```
noetl_ehdb_oldest_unsealed_age_seconds   the size of the RF=1 window
noetl_ehdb_age_sealed_total              age-caused seals; 0 while the age gauge climbs
                                         is the INERT-TRIGGER signature
noetl_ehdb_manifest_parts                the COUNTERWEIGHT
```

⭐ The counterweight is deliberate. B2 makes parts **smaller and more numerous**, and
manifest cost grows with part count — the shape that filled the cmdbus PVC, where snapshot
size tracked part count while snapshot count tracked write count. Shipping the trigger
without a parts gauge would trade an invisible durability risk for an invisible capacity one,
which is not an improvement.

`NOETL_EHDB_SEAL_MAX_AGE_SECS=0` is **refused**, not clamped: it would seal on every tick and
grow the manifest without bound, and clamping would hide the misconfiguration.

## Environment variables

The deployment-spec page is the source of truth; see
[deployment-specification](deployment-specification) for the full catalogue. In brief:

```
NOETL_EHDB_REPLICA_GCS_BUCKET     unset => RF=1 (prod today)
NOETL_EHDB_REPLICA_GCS_PREFIX     key prefix, normalised to one trailing /
NOETL_EHDB_REPLICA_GCS_ENDPOINT   real GCS or an emulator
NOETL_EHDB_SEAL_MAX_AGE_SECS      unset => trigger off; 0 refused
NOETL_EHDB_SEAL_TICK_SECS         60
```

## Rolling it out

1. Create the replica bucket and grant the server SA `roles/storage.objectAdmin` on it. ⚠ It
   has no binding there; the replica fails to open until granted, and the gauges will say
   RF=1.
2. Deploy. With the vars unset this is byte-for-byte the current path, and the **B2 gauges
   start reporting prod's existing unsealed-tail exposure** before anything is enabled —
   measure that first.
3. Set `NOETL_EHDB_SEAL_MAX_AGE_SECS` and watch `age_sealed_total` move while
   `manifest_parts` stays sane. ⚠ If `age_sealed_total` stays 0 while
   `oldest_unsealed_age_seconds` climbs, the trigger is inert — do not interpret the quiet as
   health.
4. Only then set `NOETL_EHDB_REPLICA_GCS_BUCKET` and confirm `survives_node_loss` flips to 1
   and `domains_distinct` to 1. ⚠ Confirm on the **gauges read off the running pod**, not
   from the configuration.

## Related

- [Embedded-EHDB-Shadow](Embedded-EHDB-Shadow) — the engine this replicates.
- [event-log-retention-archival](event-log-retention-archival) — the archive tier is a
  different thing: a *copy for retrieval after pruning*, not a replica for durability.
- [deployment-specification](deployment-specification) — env-var source of truth.
