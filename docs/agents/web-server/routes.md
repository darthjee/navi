# Routes

Routes are declared declaratively in `Router.js` as a map of path → `HandlerConfig` instance.
`HandlerConfig` holds the executor class and any extra constructor parameters, and lazily
constructs the executor as `(req, res, ...parameters)` only when a matching request arrives.

When `NAVI_EXTENSIONS_ENABLED` is truthy, additional `GET` / `PATCH` / `POST` routes are
loaded from `<NAVI_EXTENSIONS_DIR>/backend/*.js` at boot and registered *after* the stock
routes — stock routes always win on collision. See [Route extensions](extensions.md).

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/settings.json` | Returns `{ "enable_shutdown": true }` when shutdown is enabled; 403 when disabled. |
| `GET` | `/stats.json` | Aggregated worker and job-queue counts (including `jobs.pruned: { finished, dead }`, cumulative evictions by `workers.retention`, reset on engine stop), plus crawler `emissions` counters. |
| `GET` | `/emissions.json` | Crawler emission tracking: aggregate counters plus a paginated ring buffer of per-emission records. |
| `GET` | `/extractions.json` | Crawler extraction tracking: `counts.extracted` plus a paginated ring buffer of per-extraction records. |
| `GET` | `/links.json` | Configured `web.links` plus one link per client (`base_url` and `linkText`/client name). |
| `GET` | `/menu.json` | Internal navigation menu entries from the menu config file (`{ route, text }` list) plus an always-present `hidden` array of non-default routes flagged `hidden: true`; defaults to Logs + Memory. |
| `GET` | `/jobs/:status.json` | Array of jobs in the given status (`enqueued`, `processing`, `failed`, `retryQueue`, `finished`, `dead`). |
| `GET` | `/job/:id.json` | Full detail for a single job; 404 if not found (including jobs evicted by `workers.retention`; the retry route likewise 404s on evicted ids). |
| `GET` | `/engine/status` | Returns `{ status }` with the current engine status. |
| `GET` | `/memory/status.json` | Current process RSS against the resolved `web.memory` maximum, plus a derived `status`. |
| `GET` | `/memory/history.json` | Paginated, oldest-first buffer of recent RSS memory readings (cursor pagination via last_id, same as /logs.json). |
| `PATCH` | `/engine/pause` | Sets status → `pausing`. Returns 409 if not `running`. |
| `PATCH` | `/engine/stop` | Sets status → `stopping`, clears queues when workers idle. Returns 409 if not `running`. |
| `PATCH` | `/engine/continue` | Resumes from `paused`. Returns 409 if not `paused`. |
| `PATCH` | `/engine/start` | Starts from `stopped`, or pushes resources into an already-`running` engine. Returns 409 if `paused`/`pausing`/`stopping`. See [below](#enginestart-request-and-response) for the body/response shape. |
| `PATCH` | `/engine/restart` | Stops then restarts (async). Returns 409 if not `running`. |
| `GET` | `/assets/*path` | Serves built frontend assets; rejects path-traversal with 403. |
| `GET` | `/extensions/frontend.json` | Discovery manifest for mounted frontend extension bundles; `{ "bundles": [] }` when extensions are disabled or no `frontend/` folder is mounted (never 404). |
| `GET` | `/extensions/frontend/*path` | Serves a mounted frontend bundle (`*.js`) or stylesheet (`*.css`) straight from `<NAVI_EXTENSIONS_DIR>/frontend/`; 403 on path-traversal, 404 when the feature is disabled or the file is missing. |
| `GET` | `/` and `*` | Serves `source/static/index.html` (SPA entry + catch-all). |
| `POST` | `/api/config` | Token-secured. Merges a payload namespace's `resources`/`clients` into the running instance. See [`/api` namespace](api-namespace.md). |
| `POST` | `/api/engine/start` | Token-secured. Same semantics as `PATCH /engine/start`, scoped per namespace via `targets`. See [`/api` namespace](api-namespace.md). |
| `POST` | `/api/engine/stop` | Token-secured. Identical to `PATCH /engine/stop` (no body). |

The PATCH lifecycle endpoints return immediately with the transitional status and do not wait for workers to finish. Poll `GET /engine/status` to detect when the transition completes.

## `/engine/start` request and response

The request body may name which resources to enqueue:

```json
{
  "resources": ["home_page", "categories"]
}
```

Names refer to entries in the config's top-level `resources:` map. If the body is empty/omitted, all parameter-free resources are enqueued (today's default behavior). Whether the engine was `stopped` (and is now started) or already `running` (resources pushed into the existing queue), the response is:

```json
{
  "status": "running",
  "enqueued": ["home_page"],
  "skippedResources": [
    { "name": "products", "reason": "needs_params" },
    { "name": "unknown_resource", "reason": "not_found" },
    { "name": "legacy_search", "reason": "disabled" }
  ]
}
```

A resource is skipped (never partially enqueued) when its name isn't found in the registry (`not_found`), when any of its requests needs parameters that weren't supplied (`needs_params`), or when any of its requests is marked `disabled: true` / `enabled: false` (`disabled`). When the body is empty/omitted, `enqueued` and `skippedResources` are always empty — the default bulk enqueue works at the request level, not by resource name.

## `GET /menu.json`

Returns the internal navigation menu, loaded from the menu config file (see
[Configuration](configuration.md)):

```json
{
  "entries": [
    { "route": "/logs", "text": "Logs" },
    { "route": "/memory/status", "text": "Memory" }
  ],
  "hidden": []
}
```

`entries` is always present and is emitted in file (render) order. Each entry has
exactly `route` (a non-empty, whitespace-free string that either starts with `/`
or matches `^https?://`) and `text` (the server always populates it, defaulting
to `route` when the file omits it, mirroring how `Link` defaults `text` to
`url`). `hidden` is accepted and type-checked in the file but is never serialized
as an entry.

`hidden` is an always-present array (empty when unused) of the non-default
`route` strings that carried `hidden: true` in the menu file. `hidden: true` on a
shipped-default route still just suppresses that default (it is *not* listed
here); on any other route the route is now retained and reported in this array so
the SPA can drop the matching auto-appended frontend-extension menu entry.

An absent, empty, or whitespace-only menu file — or a document with no `entries`
key — yields the two defaults above (`/logs` "Logs", `/memory/status` "Memory")
from an in-code fallback constant. An explicit `entries: []` yields
`{ "entries": [] }`. Malformed individual entries are dropped server-side with a
`Logger.warn` and never reach the response. A file-level parse failure (invalid
YAML, or an `entries` value that is present but not a list) is fail-fast: startup
aborts with `MenuConfigurationInvalid`, matching the `ConfigIncluder` posture on
a broken main config.

## `GET /memory/status.json`

Returns the current process's RSS memory usage against the resolved maximum:

```json
{
  "current": 104857600,
  "maximum": 2147483648,
  "percentage": 4.88,
  "status": "low"
}
```

`current` is the process's current RSS, in bytes. `maximum` is the resolved `web.memory.maximum` (see [Configuration](configuration.md)). `percentage` is `current / maximum * 100`. `status` is derived from `percentage` against `web.memory.thresholds` (`low`, `medium`, `high`, `over`) using **inclusive** (`>=`) boundaries checked from the top down — e.g. `percentage == 50.0` with `medium: 50.0` is already `"medium"`; percentages below `low` still resolve to `"low"`, since it's the floor status and there is no band beneath it.

`maximum` is resolved via a fallback chain, the first source that yields a value wins: **`web.memory.maximum` (config) → cgroup v2 limit (`memory.max`) → cgroup v1 limit (`memory.limit_in_bytes`) → OS total memory (`os.totalmem()`)**. Cgroup v2 reports the literal string `"max"`, and cgroup v1 reports a very large sentinel number, when unbounded — both are treated as "no limit" and fall through to the next source in the chain. `os.totalmem()` never fails, so the chain always resolves to some maximum.

## `GET /memory/history.json`

Returns a paginated, oldest-first slice of the in-memory RSS reading buffer sampled by
`MemorySampler` (see [Configuration](configuration.md)):

```json
[
  {
    "id": 1,
    "value": 104857600,
    "percentage": 4.88,
    "timestamp": "2026-08-30T12:00:00.000Z"
  }
]
```

Pass `?last_id=<id>` to page forward from a known record id (cursor pagination, the same
semantics as `/logs.json` / `/emissions.json`); an unknown id yields an empty array. `value`
is the process's RSS, in bytes, at sample time. `percentage` is `value / maximum * 100`,
relative to the same resolved `web.memory.maximum` used by `/memory/status.json`. `timestamp`
is an ISO 8601 string. The response is capped at `web.memory.data_store.page_size` entries
per request.

## `GET /emissions.json`

Reports the crawler's EmitJob emission tracking — the aggregate counters and a paginated,
newest-truncated ring buffer of per-emission records:

```json
{
  "counts": { "extracted": 128, "emitted": 120, "failed": 5, "dead": 3 },
  "emissions": [
    {
      "id": 1,
      "extractionId": 7,
      "status": "success",
      "url": "https://hooks.example.com/items/42",
      "method": "POST",
      "httpStatus": 200,
      "error": null,
      "itemRef": 42,
      "timestamp": "2026-08-30T12:00:00.000Z"
    }
  ]
}
```

`counts.extracted` is every item produced by an `ExtractionJob` (whether or not it had an
`emit` config); `emitted` / `failed` / `dead` count emission outcomes. `status` on a record
is `success` (accepted response), `failed` (a retryable error — the job will be retried) or
`dead` (retries exhausted, or a non-retryable 4xx). `itemRef` is a compact reference to the
emitted item (its `id` field when present, otherwise `null`) — never the full payload.
`error` is the stringified failure (or `null`). `extractionId` is the `id` of the
`GET /extractions.json` record whose items produced this emission, or `null` when it cannot
be traced (e.g. the extraction was evicted from its ring buffer, or the registry was not built).

`emissions` is ordered oldest-first, capped at `web.logs_page_size` records (default 20,
shared with `/logs.json`). Pass `?last_id=<id>` to page forward from a known record id;
an unknown id yields an empty `emissions` list. The counters are exact for the whole run
even after old records are evicted from the ring buffer. Both the ring buffer and the
counters reset when the engine stops.

## `GET /extractions.json`

Reports the crawler's `ExtractionJob` run tracking — one record per extraction run (not per
item) plus a monotonic extracted-item counter:

```json
{
  "counts": { "extracted": 128 },
  "extractions": [
    {
      "id": 1,
      "parserType": "json_path",
      "originUrl": "https://example.com/list?page=1",
      "itemCount": 20,
      "timestamp": "2026-08-30T12:00:00.000Z"
    }
  ]
}
```

`counts.extracted` is the monotonic sum of every record's `itemCount` for the run (exact
past ring-buffer eviction), mirroring the meaning of `emissions.counts.extracted` on
`GET /emissions.json`. `parserType` is the resolved parser (`regex`, `json_path`, `css`).
`originUrl` is the URL of the `ResourceRequestJob` that triggered the extraction, or `null`
when none was threaded through. `itemCount` is the number of items the parser produced.

`extractions` is ordered oldest-first, capped at `web.logs_page_size` records (default 20,
shared with `/logs.json` and `/emissions.json`). Pass `?last_id=<id>` to page forward from a
known record id; an unknown id yields an empty `extractions` list. The store is sized by the
top-level `extraction.size` config key (default 100). Both the ring buffer and the counter
reset when the engine stops.
