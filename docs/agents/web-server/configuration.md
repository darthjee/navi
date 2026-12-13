# Configuration

```yaml
web:
  port: 3000
  enable_shutdown: true  # optional, defaults to true
  autostart: true        # optional, defaults to true
  idle_timeout: 900       # optional, seconds; 0/unset disables auto-shutdown (default)
  api:
    token: $NAVI_API_TOKEN  # optional; env-resolved like any other config value
  memory:
    maximum: 2147483648  # optional, in bytes; falls back to cgroup v2 → cgroup v1 → OS total memory when unset
    thresholds:           # optional; defaults shown below
      low: 25.0
      medium: 50.0
      high: 75.0
      over: 100.0
    data_store:
      size: 100            # optional; maximum number of memory readings retained in-memory
      interval: 5          # optional; seconds between RSS samples
      page_size: 20        # optional; max entries /memory/history.json returns per request
```

When `enable_shutdown` is `false`, `GET /settings.json` returns 403 and the frontend hides the shutdown button.

When `autostart` is `false`, the application boots with the web server running but the engine `stopped` (no jobs enqueued, no allocation happening) until `PATCH /engine/start` is called. This only takes effect when `web.port` is configured — without a web server there's no way to trigger a manual start.

When `idle_timeout` is set to a positive number of seconds, the application auto-shuts-down (web server included, same as `PATCH /engine/shutdown`) once it has gone that long with no busy workers and no jobs in any queue. The countdown starts as soon as the application goes idle and resets any time a job exists or a worker becomes busy again — it is re-evaluated on every `Engine` loop tick rather than tracked by a separate timer. This applies independently of `enable_shutdown`: disabling the manual shutdown button/endpoint does not disable `idle_timeout`. Leaving `idle_timeout` unset (or `0`) preserves the default behavior — the web server lingers indefinitely.

`web.api.token` is the shared bearer token required by every `/api/*` endpoint (see [`/api` namespace](api-namespace.md)). It is loaded the same way every other config value is — including via the env-variable resolver (e.g. `$NAVI_API_TOKEN`). Leaving it unset means every `/api/*` request is rejected with 403, since no provided token can ever match — this is the intended safe default, not a bug.

`web.memory.thresholds` must be in strictly ascending order (`low < medium < high < over`); boot fails fast with `InvalidMemoryThresholds` when this doesn't hold. `web.memory` (like the rest of `web:`) is only ever parsed when `web.port` is set — without a running web server there's no route to serve it from.

`web.memory.data_store.size` (default `100`) configures the retention limit of an in-memory ring buffer of memory readings, mirroring the log buffer's `size`. `web.memory.data_store.interval` (default `5`) is the number of seconds between RSS samples. `web.memory.data_store.page_size` (default `20`, matching `web.logs_page_size`) bounds how many entries `GET /memory/history.json` returns per request. Together, `size` and `interval` determine the retained window: roughly `size × interval` seconds — ~8 minutes at the defaults (`100 × 5s`).

A `MemorySampler`, started by `ServerController` alongside the web server, fills this buffer: it takes one immediate sample on boot, then samples `process.memoryUsage().rss` every `interval` seconds for as long as the web server runs, writing into the process-wide `MemoryRegistry`. The read endpoint, [`GET /memory/history.json`](routes.md#get-memoryhistoryjson), serves this buffer over HTTP.

`interval` is validated at config load: a non-finite or `<= 0` value throws `InvalidMemoryDataStore` and boot fails fast (a bad interval would otherwise busy-loop the sampler's timer). `size` and `page_size` are taken raw, unvalidated, matching the sibling `log.size` / `emit.size` / `extraction.size` keys.

`data_store.*` is **boot-time only**: reloading configuration (`PATCH /engine/reload`) re-merges namespace config into the running instance but does not rebuild registries or restart `ServerController`, so a live reload never re-cadences the sampler or resizes the buffer — same as `log.size` / `emit.size`. Changing these values requires a full restart.

## Menu configuration (`-m` / `--menu`)

The internal navigation menu served by [`GET /menu.json`](routes.md#get-menujson) is
driven by a dedicated file, separate from the main config and **not** part of the
`Config` model. `bin/navi.js` accepts `-m <path>` / `--menu=<path>` (mirroring
`-c` / `--config` in every respect, including "flag supplied without a value
throws"), defaulting to `config/menu.yml` (exported as `DEFAULT_MENU_FILE` from
`ArgumentsParser`). The production Docker image sets `ENV NAVI_MENU=./config/menu.yml`
and invokes `navi-hey -c $NAVI_CONFIG -m $NAVI_MENU`.

```yaml
# Top-level sibling of `entries`. `defaults: false` drops both shipped
# defaults; omit it (or set `true`) to keep them.
defaults: true
entries:
  - route: /dashboard
    text: Dashboard
  - route: https://status.example.com
    text: Status page
```

`${VAR}` / `$VAR` interpolation works inside the file (same `EnvStringResolver`
used for the main config). The file is parsed once at startup
(`MenuConfig.fromFile`) and the resulting `MenuEntry[]` is threaded to `Router`
as a plain value alongside `webConfig`. A missing or blank file — or one that is
fully commented out (the shipped `config/menu.yml` is exactly that) — falls back
to the built-in Logs + Memory menu, so a deployment that deletes the shipped
`config/menu.yml` still gets a working menu.

`MenuConfig` resolves the whole render list at load time; `GET /menu.json` only
ever sees the final, ordered result. The operator levers:

- **Merge with defaults.** Operator `entries` are appended *after* the shipped
  Logs + Memory defaults: defaults first (shipped order), then custom entries in
  file order.
- **`defaults: false`.** A top-level boolean sibling of `entries`. `false` drops
  **both** shipped defaults, so only operator entries render — this is the only
  way to reach an empty menu. A non-boolean value is ignored with a
  `Logger.warn` and treated as `true`.
- **`entries: []`.** With `defaults` absent or `true`, an explicit empty list
  still renders Logs + Memory (an empty custom list, not a wipe). This reverses
  the earlier behaviour where `entries: []` produced an empty menu.
- **`hidden: true`.** On an entry whose `route` matches a shipped default
  (`/logs`, `/memory/status`) it removes just that default; the `hidden` entry
  itself never renders and is not listed anywhere. On any other `route` the entry
  still never renders in `entries`, but its `route` is collected (file order,
  de-duplicated) into `GET /menu.json`'s `hidden` array for the SPA to filter
  frontend-extension routes against.
- **Repositioning a default.** A non-hidden custom entry whose `route` matches a
  shipped default pulls that default out of the default block and renders it at
  the custom entry's file position — never duplicated. A supplied `text`
  overrides the default label; an omitted `text` keeps the shipped label
  (`Logs` / `Memory`), not the route.
- **First-wins de-duplication by `route`.** Evaluated over the merged
  render-order list: the first occurrence of a `route` wins and every later
  entry with the same `route` is dropped with a `Logger.warn` whose indices
  count positions in the merged list. Reusing a default's *text* on a different
  `route` is allowed and silent — only `route` is an identity.

Individual malformed entries are dropped with a `Logger.warn` (keyed by their raw
`entries` index). Unparseable YAML, or an `entries` value that is present but not
a list, still fails fast at startup with `MenuConfigurationInvalid`.

## `emit.size`

```yaml
emit:
  size: 100   # optional; retention of the in-memory emission ring buffer
```

`emit.size` (default `100`) is a **top-level** config key — a sibling of `resources`,
`web` and `log`, mirroring how top-level `log.size` relates to per-context logging. It is
**separate from** the per-resource `resources.*.emit` block (which declares where a
crawler sends extracted items): `emit.size` only bounds how many per-emission records
`GET /emissions.json` keeps in memory. The emission counters themselves are unbounded and
stay exact for the whole run; both the ring buffer and the counters reset on engine stop.

## `extraction.size`

```yaml
extraction:
  size: 100   # optional; retention of the in-memory extraction ring buffer
```

`extraction.size` (default `100`) is a **top-level** config key — a sibling of `resources`,
`web`, `log` and `emit`, and it works exactly like `emit.size` but for the per-extraction
store behind `GET /extractions.json`: it only bounds how many per-extraction-run records are
retained. `counts.extracted` is unbounded and stays exact for the whole run; both the ring
buffer and the counter reset on engine stop.
