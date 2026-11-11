# Content-addressed catalog and execution pinning

Tracks [noetl/ai-meta#548](https://github.com/noetl/ai-meta/issues/548). Design:
[RFC `distributed-playbook-catalog.md`](https://github.com/noetl/ai-meta/blob/main/docs/rfc/distributed-playbook-catalog.md).
Everything here is **off by default** behind `NOETL_CATALOG_CAS` and `NOETL_CATALOG_PINNING`.

**Status (2026-11-10):** [noetl/server#572](https://github.com/noetl/server/pull/572) is open and not merged. It passes the kind e2e 18/18 ([noetl/ops#371](https://github.com/noetl/ops/pull/371)). The source links below resolve once it merges.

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
