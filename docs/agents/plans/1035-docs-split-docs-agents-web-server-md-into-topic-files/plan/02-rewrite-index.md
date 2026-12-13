# Turn web-server.md into an index

Replace the body of `docs/agents/web-server.md` with the existing `# Web Server` title and intro paragraph, followed by a topic table in the same shape as `docs/agents/flow.md`:

| Topic | Description |
|---|---|
| [Source Layout](web-server/source-layout.md) | `source/lib/server/` layout: controller, router, handlers, serializers. |
| [Routes](web-server/routes.md) | The full UI-facing route table and the request/response shape of each JSON endpoint. |
| [Route Extensions](web-server/extensions.md) | Loading operator backend routes and frontend pages from `/navi/extensions`: contract, errors, collisions, security, lifetime. |
| [`/api` Namespace](web-server/api-namespace.md) | The token-secured `POST /api/config`, `/api/engine/start` and `/api/engine/stop` routes. |
| [Serialization and Errors](web-server/serialization.md) | Response serializers and the server's error handling. |
| [Configuration](web-server/configuration.md) | `web.*` config: port, autostart, idle timeout, API token, memory sampling, menu, `emit.size`, `extraction.size`. |

Reword descriptions as needed so they match the content that actually moved. The index stays well under 300 lines.

## Files to Change
- `docs/agents/web-server.md`: trimmed down to the intro and the topic table
