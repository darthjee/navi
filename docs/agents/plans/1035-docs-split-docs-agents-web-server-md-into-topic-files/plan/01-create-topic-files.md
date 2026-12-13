# Create the topic files

Create `docs/agents/web-server/` and move each section of `docs/agents/web-server.md` word for word into its topic file. Promote headings one level: the `##` section becomes the `#` title and `###` becomes `##`. Inside YAML or code fences, do not change any `#` line (comments, not headings).

| File | Source section(s) |
|---|---|
| `source-layout.md` | `## Source layout` |
| `routes.md` | `## Routes` with its subsections `/engine/start` request and response, `GET /menu.json`, `GET /memory/status.json`, `GET /memory/history.json`, `GET /emissions.json`, `GET /extractions.json` |
| `extensions.md` | `## Route extensions` (mounted layout, module contract, error handling, collisions, security posture, lifetime, compose example, frontend extensions) |
| `api-namespace.md` | `` ## `/api` namespace `` with `POST /api/config`, `POST /api/engine/start`, `POST /api/engine/stop` |
| `serialization.md` | `## Serialization`, plus `## Error handling` as a `##` subsection |
| `configuration.md` | `## Configuration` with menu configuration, `emit.size`, `extraction.size` |

Rewrite in-page anchors that now point to another file (current line numbers in `web-server.md`):
- line 66 `#route-extensions` → `extensions.md`
- line 84 `#enginestart-request-and-response` → stays in `routes.md` as an in-page anchor (still `#enginestart-request-and-response` after the heading moves up a level)
- lines 90–91 `#api-namespace` → `api-namespace.md`
- lines 125, 179, 384 `#configuration` → `configuration.md`
- line 530 `#api-namespace` → `api-namespace.md`
- line 536 `#get-memoryhistoryjson` → `routes.md#get-memoryhistoryjson`
- line 544 `#get-menujson` → `routes.md#get-menujson`

Do not add a back-link to the index. `docs/agents/flow/*.md` and `docs/agents/architecture/*.md` start straight at their `#` title.

## Files to Change
- `docs/agents/web-server/source-layout.md`: new
- `docs/agents/web-server/routes.md`: new
- `docs/agents/web-server/extensions.md`: new
- `docs/agents/web-server/api-namespace.md`: new
- `docs/agents/web-server/serialization.md`: new
- `docs/agents/web-server/configuration.md`: new
