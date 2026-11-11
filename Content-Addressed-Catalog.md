# Content-addressed catalog and execution pinning

Tracks [noetl/ai-meta#548](https://github.com/noetl/ai-meta/issues/548). Design:
[RFC `distributed-playbook-catalog.md`](https://github.com/noetl/ai-meta/blob/main/docs/rfc/distributed-playbook-catalog.md).
Everything here is **off by default** behind `NOETL_CATALOG_CAS` and `NOETL_CATALOG_PINNING`.

**Status (2026-11-10):** all three phases are open and none is merged. Phase 1 is [server#572](https://github.com/noetl/server/pull/572), with kind 18/18 in [ops#371](https://github.com/noetl/ops/pull/371). Phase 2 is [server#573](https://github.com/noetl/server/pull/573), with kind 30/30 in [ops#372](https://github.com/noetl/ops/pull/372). Phase 3 is [server#574](https://github.com/noetl/server/pull/574), with kind 12/12 in [ops#373](https://github.com/noetl/ops/pull/373). The PRs are stacked. Source links resolve once they merge.

## What it changes

| Before | With the flags |
|---|---|
| A playbook's identity is `(path, version)`; registering the same file twice makes two versions | The body's `sha256:` digest is its identity; the same body as the path's latest version makes **no** new version (`deduplicated: true`) |
| A child `kind: playbook` call resolves the **latest** version at call time, so a version registered mid-flight changes a running execution | A child resolves inside its root's **pin**: the newest version with `catalog_id <= watermark`, where the watermark is `max(catalog_id)` when the root started |
| `version:` on a child call is silently dropped (`ExecuteRequest` had no such field) | `version` (number or `"latest"`), `digest`, or a reference in `path` (`a/b@3`, `a/b@latest`, `sha256:…`) are honoured |

## Code

- [`orchestrate-core/src/catalog.rs`](https://github.com/noetl/server/blob/main/orchestrate-core/src/catalog.rs): pure, wasm32-clean.
  - `playbook_digest`: `dsl::digest` over the YAML's JSON value, keys sorted. Comments and formatting don't change it.
  - `PlaybookRef::parse` / `from_request`: the reference grammar.
  - `plan` → one `Lookup`, then `finish`: the resolver, sans IO.
  - `MemoryCatalog`: the in-memory store the SQL mirrors case for case.
- [`src/services/catalog_cas.rs`](https://github.com/noetl/server/blob/main/src/services/catalog_cas.rs): the Postgres side.
  - The four side tables; `noetl.catalog` is never altered.
  - `ensure_schema` creates the tables best-effort and then detects them.
  - Lookups, dedup, sources, pins.
- [`src/handlers/catalog_cas.rs`](https://github.com/noetl/server/blob/main/src/handlers/catalog_cas.rs): the routes.
- `src/handlers/execute.rs`: `resolve_pinned`, plus the pin write before `playbook_started` (`context.catalog_pin`).

## Routes (mounted only when `NOETL_CATALOG_CAS` is on and the tables were found)

| Route | Body / reply |
|---|---|
| `POST /api/catalog/resolve` | `{ref, execution_id?}` → `{catalog_id, path, version, kind, digest, reason, sources[], pinned_by?}`. With `execution_id`, the reference resolves exactly as that execution's child would. |
| `GET /api/catalog/blob/{digest}` | The body. `ETag: "<digest>"`, immutable, `If-None-Match` → 304. |
| `POST /api/catalog/sources` | `{ref, uri}` → declare another source (`gs://`, `s3://`, `https://` …) for a body. Internal token. A `#sha256:` fragment must match. |
| `GET /api/catalog/pin/{execution_id}` | The execution's pin. Ids are strings. |

## Resolution rules (in order)

1. exact version → that version (`exact`)
2. digest → that body (`digest`)
3. `@latest` inside a pinned tree → newest. This needs `NOETL_CATALOG_HOT_RELOAD`, the root's `metadata.catalog.hot_reload` glob and the explicit `@latest`; otherwise the call is refused by name (`hot_reload`).
4. a plain path inside a pinned tree → newest at or below the watermark (`pinned`)
5. a plain path with no pin → newest now (`latest`), which becomes the new root's watermark

A version archived **after** the root started stays visible to that tree; one archived before is not.

## Guards and why they exist

- **Tables are detected, never assumed.** A predicate on a missing column once 500'd every execute-by-path in prod (`ensure_archived_column`). `catalog_cas::ready()` gates every CAS path.
- **The pin is written before `playbook_started`, and its failure fails the execute.** A child can only be dispatched after the start event, so it always finds the pin. A silently missing pin would quietly turn pinning off for that tree.
- **The pin is in `context.catalog_pin`, never `context.version`.** `WorkflowState` re-exposes a context `version` into templates.
- **A child copies its parent's hot-reload policy and can't widen it.**
- **`execute.rs` gains no `FROM noetl.catalog` line.** `tests/one_catalog_read_per_execute.rs` counts them; the pinned SQL lives in `catalog_cas.rs`.

## Tests

- `orchestrate-core` `catalog::tests` (15): digest stability, every reference form, malformed and credentialed URIs refused, pin, archive, exact/digest precedence, the three hot-reload controls, globs.
- `tests/catalog_cas_postgres.rs`: real Postgres. It covers dedup, a roll-back making a new version, one body per digest, sources, pinning across a mid-flight registration, grandchild inheritance, hot-reload refusal and permission, and archive. It runs only when `NOETL_TEST_DATABASE_URL` is set.
- ops `ci/kind/e2e_catalog_pinning.sh`: the cluster path. A parent sleeps while a new child version is registered. With pinning off, the new child runs (the control); with it on, the old one does.

## Cross-cluster discovery (Phase 2)

All of it is behind `NOETL_CATALOG_DISCOVERY`, which also needs `NOETL_CATALOG_CAS`, `NOETL_INSTANCE_REGISTRY` and `NOETL_CATALOG_PEER_KEY_FILE`. Code: [`src/services/catalog_peer.rs`](https://github.com/noetl/server/blob/main/src/services/catalog_peer.rs).

- **Identity is item 9's.** A server holds an ML-DSA-87 instance key, the same JSON file `noetl instance init` writes. In GKE it comes from GSM through the Secret Store CSI driver; in kind it's a k8s Secret.
- **Advertise.** Every `NOETL_CATALOG_ADVERT_SECS` (default 60) the server registers with each control plane in `NOETL_CATALOG_PEERS` (`url[#audience],…`) as `runtime_kind: distributed`.
  - The registration carries `endpoint`, which is `NOETL_CATALOG_SELF_URL` and defaults to `NOETL_PUBLIC_SERVER_URL`.
  - Its label `noetl.audience` tells peers which audience to sign for.
  - `Capabilities.catalog` holds the bloom: `{generation, entries, families, bloom}`, built over `p:<path>`, `v:<path>@<version>` and `d:<digest>` with `ehdb_l0::Bloom` in the **Mixed scheme**. The registry refuses a Legacy-scheme advert (the ai-meta#517 probe collapse), anything over 2^18 bits, and an advert with no endpoint.
  - Credential rows and `peer/…` imports are never advertised.
- **Answer.** `POST /api/catalog/peer/resolve` takes a signed envelope with purpose `catalog.resolve`. The instance gate admits it only for ids in `NOETL_INSTANCE_TRUSTED_IDS`. It answers `{instance_id, path, version, kind, digest, content}` and never returns a credential row or an import.
- **Locate.** `POST /api/catalog/locate {ref}` requires the internal token. It tries, cheapest first:
  - the local catalog;
  - the reference's own source: `noetl://<id>/…`, `minio+http(s)://`, `s3://`, `gs://`, `az://` (through the `object_store` crate) or `https://`;
  - live distributed peers whose bloom says *maybe*, freshest first, at most 8.

  The reply counts `peers_considered / peers_maybe / peers_queried`. Every remote body is verified against its digest, then imported under `peer/<id>/<path>` (a fetched URI goes under `peer/source/<path>`), so an import never shadows a local path. A provenance source row records where it came from.
- **Execute.** A root whose path misses locally, or any source reference, is located and imported automatically. A **pinned child never is**: importing for it would give it a row its root never saw.
- **URI fetch fails closed.** It needs `NOETL_CATALOG_URI_FETCH=true` and a `NOETL_CATALOG_URI_ALLOW` glob that matches. Object stores use only ambient platform identity: workload identity, or the `AWS_*` / `AZURE_*` env. Keychain-alias credentials for sources are TARGET. `db://` and `ehdb://` are refused by name as TARGET, and `file://` is never a server source.

## Hot reload (Phase 3)

There is no server code beyond Phase 1. A root opts in with:

```yaml
metadata:
  catalog: { hot_reload: ["ops/crawler/*"] }
```

and a call site asks with `path: ops/crawler/page_worker@latest`. With `NOETL_CATALOG_HOT_RELOAD=true` each call resolves afresh, and every child pin records `reason=hot_reload` plus the digest it got. If any of the three is missing, the call is refused by name and never silently pinned. A reload happens only at a `kind: playbook` boundary; a running child is never swapped.

## Compiled playbooks (Phase 3 prototype)

[`plugins/playbook-wasm`](https://github.com/noetl/server/tree/main/plugins/playbook-wasm), with `orchestrate-core::catalog::purity`:

- `build.rs` refuses an impure playbook at build time. Only `noop` steps are allowed, with templates; `rhai` is excluded because its engine registers HTTP, clock and random functions. It embeds the playbook's sorted-key JSON and its digest.
- The module drives orchestrate-core to completion in one call. It has zero imports and no clock, so it is deterministic.
- It exports `alloc`, `run` and `digest`, which is the worker plug-in ABI. Register it with `POST /api/internal/plugins/<path>?version=N`, run it as a `kind: wasm` step, and re-register the same version with new bytes to make the worker reload it by digest.
- `ci/hot_reload.sh` builds two versions, shows that an impure one does not compile, and runs a fuel-limited wasmtime host test.
