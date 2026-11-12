# DSL artifacts (`orchestrate-core/schema/`)

The server generates three static files that describe the playbook DSL to tools and AI agents. They are committed in the repo and published at <https://noetl.ai>. Separately, `src/handlers/dsl.rs` serves `GET /api/dsl/{version,schema,tools}` and `POST /api/dsl/validate`. Those answers are computed live under the running process's gates, so they reflect what is deployed rather than the committed files. The resource model has no live route; it exists only as the static file.

| file | generated from | published at |
| :-- | :-- | :-- |
| `playbook.schema.json` | the DSL types (`schemars`) | `noetl.ai/schema/v2/playbook.schema.json` |
| `dsl-manifest.json` | the tool-kind registry and the hand-written manifest sections | `noetl.ai/dsl/manifest.json` |
| `resource-model.json` | `src/resource_model.rs` | `noetl.ai/dsl/resource-model.json` |

## Regenerating

```bash
cargo run -p noetl-orchestrate-core --example emit_dsl --features json-schema
```

`examples/emit_dsl.rs` writes all three files and prints a sha256 digest for each. noetl.ai copies the digests into `source.json`, so the site can show which server commit its files came from.

## Guard: the drift test

`tests/dsl_artifacts.rs` regenerates each file and compares it byte for byte with the committed copy:
- `committed_schema_is_what_the_types_generate`
- `committed_manifest_is_what_the_registry_generates`
- `committed_resource_model_is_what_the_code_generates`

`the_freshness_check_can_fail` is the negative control. It shows that opening a tool-kind gate changes the generated schema, so the comparison can tell two schemas apart.

**What the guard prevents:** a hand edit to a published file, or a code change merged without regenerating. Both would make noetl.ai describe a DSL the server does not run. The fix is always to regenerate, never to edit the JSON.

## Manifest sections added 2026-11-11 ([server#578](https://github.com/noetl/server/pull/578))

| key | read from |
| :-- | :-- |
| `catalog_features.source_scheme_forms` (`db://`, `ehdb://`) | `src/services/catalog_sources.rs` |
| `worker_runtime.wasm_limits` | noetl/worker `src/plugin.rs` (worker#399) |
| `worker_runtime.agent` | noetl/worker `src/executor/agent_host.rs` (worker#400) |

`worker_runtime.wasm_limits` and `worker_runtime.agent` describe the worker, not the server. They live here because the manifest is the one file agents read. Re-check them whenever the worker pin moves.

## The resource model ([server#580](https://github.com/noetl/server/pull/580))

`src/resource_model.rs` builds `model()`: a planning reference for an agent that is writing a playbook or budgeting a run.

**Top-level keys:**
- `step_kinds`: 17 kinds. Each gives its slot use and default timeout.
- `limits`: each limit with its env var and default.
- `concurrency`: worker slots, routing, pools, KEDA.
- `orchestration_overhead`
- `heuristics`
- `metrics`: events, Prometheus series, APIs.
- `not_yet_measured`

### Labels

Every figure carries one label:

| label | meaning |
| :-- | :-- |
| `MEASURED` | observed in a named environment on a named date. It must cite a public `source`. |
| `DEFAULT` | the value in code when nothing overrides it, with the env var that overrides it. |
| `DEPLOYED` | what prod is configured to, read from the cluster. |
| `GUIDANCE` | a planning rule derived from the above. |
| `TARGET` | a goal, not current behaviour. |
| `NOT_YET_MEASURED` | a known gap. It must not carry a number. |

A measured figure names its environment under the key `environment`. The key `env` holds only env-var names.

### Guards in `resource_model.rs`

- **`every_figure_is_labelled_and_measured_ones_are_sourced`** fails on any of:
  - a value without a label;
  - a MEASURED value without a source;
  - a NOT_YET_MEASURED item that carries a number;
  - an `env` value that is not an env-var name.

  It keeps the model from turning an estimate into a fact.
- **`the_label_check_can_fail`** is the negative control: it injects four violations and expects four failures.
- **`wasm_and_agent_limits_match_the_worker_runtime_section`** keeps the model and the manifest from disagreeing on WASM and agent limits.
- **`step_kinds_are_known_tool_kinds`** rejects a kind the parser does not accept. It caught `provider` in the first draft.

### Updating it

- Bump `RESOURCE_MODEL_AS_OF` whenever a figure changes.
- Replace a `NOT_YET_MEASURED` item only with a sourced measurement.
- Re-read the `DEPLOYED` figures from the cluster (`--context noetl-prod`); they go stale when pools or KEDA change.

### Code facts it records

- `loop.spec.max_in_flight` is parsed but nothing reads it, so a parallel loop dispatches every item at once.
- The worker has no per-command timeout.
- `python`, `shell`, `postgres`, `duckdb` and `rhai` steps have no default timeout.

## Related

- `src/handlers/dsl.rs`: the live `/api/dsl/*` routes.
- noetl/noetl.ai `scripts/sync-artifacts.sh`: copies these files into the site. Its nightly `sync-dsl` job opens a PR when they change.
- [noetl/ai-meta#552](https://github.com/noetl/ai-meta/issues/552)
