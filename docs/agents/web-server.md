# Web Server

The main application includes an optional Express-based web server that exposes a REST API and serves the React SPA for real-time monitoring. It only starts when `web.port` is present in the YAML configuration.

| Topic | Description |
|---|---|
| [Source Layout](web-server/source-layout.md) | The server source tree: base handler classes, web server, router, extension loading and request handlers. |
| [Routes](web-server/routes.md) | The route table and the request/response shape of the JSON endpoints. |
| [Route Extensions](web-server/extensions.md) | Loading operator backend routes and frontend pages: mounted layout, module contract, errors, collisions, security, lifetime. |
| [`/api` Namespace](web-server/api-namespace.md) | The token-secured `POST /api/config`, `/api/engine/start` and `/api/engine/stop` routes. |
| [Serialization and Error Handling](web-server/serialization.md) | Response serializers and the mapping of errors to HTTP status codes. |
| [Configuration](web-server/configuration.md) | `web.*` settings (autostart, idle timeout, API token, memory sampling), the menu file, `emit.size` and `extraction.size`. |
