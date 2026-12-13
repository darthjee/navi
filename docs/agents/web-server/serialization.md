# Serialization

**`LogSerializer`** flattens `Log` entries for `GET /logs.json`; **`EmissionSerializer`**
does the same for `EmissionRecord` entries in the `emissions` array of `GET /emissions.json`
(`id`, `extractionId`, `status`, `url`, `method`, `httpStatus`, `error`, `itemRef`, `timestamp`);
**`ExtractionSerializer`** does the same for `ExtractionRecord` entries in the `extractions`
array of `GET /extractions.json` (`id`, `parserType`, `originUrl`, `itemCount`, `timestamp`).
**`MenuSerializer`** flattens `MenuEntry` instances (`route`, `text`) for the `entries` array
of `GET /menu.json`.

**`JobIndexSerializer`** (list view):

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Job identifier. |
| `status` | string | Current status name. |
| `attempts` | number | Number of retry attempts made. |
| `jobClass` | string | Constructor name (e.g. `ResourceRequestJob`). |
| `endedAt` | string \| null | ISO 8601 time the job reached a terminal state (finished/dead); `null` otherwise. |
| `url` | string (optional) | Present for `ResourceRequestJob` or jobs with an `originUrl` argument. |

**`JobShowSerializer`** (detail view):

| Field | Type | Statuses | Description |
|-------|------|----------|-------------|
| `id` | string | all | Job identifier. |
| `status` | string | all | Current status name. |
| `attempts` | number | all | Retry attempts. |
| `jobClass` | string | all | Constructor name. |
| `arguments` | object | all | Job-specific parameters. |
| `endedAt` | string \| null | all | ISO 8601 end time; `null` unless the job has ended (cleared again when a dead job is retried). |
| `remainingAttempts` | number | `enqueued`, `processing`, `failed` | `maxRetries − attempts`. |
| `readyInMs` | number | `failed` | Milliseconds until eligible for retry. |
| `lastError` | string | `failed`, `dead` | Exception message from the last failure (when present). |
| `backtrace` | string | `failed`, `dead` | Stack trace; present whenever `lastError` is present. |

## Error handling

`RouteRegister` maps domain errors to HTTP status codes: `ForbiddenError` → 403, `NotFoundError` → 404, anything else → 500.
