# Extension Backend Routes

## A backend route

Each `backend/*.js` module is an ESM file that default-exports (or named-exports `routes`) an array of `{ method, path, handler }` descriptors:

| Field | Constraint |
|-------|------------|
| `method` | `GET`, `PATCH`, or `POST` (case-insensitive). No other verbs. |
| `path` | Non-empty, starts with `/`, no whitespace. Express path syntax (`:param`, `*splat`) is allowed. |
| `handler` | A `RequestHandler` **subclass** — the class itself, not an instance. Navi instantiates it per request as `new handler(req, res)`, exactly like every stock handler. |

The handler base class is imported from the `navi-hey/extension` subpath — use this specifier verbatim; it is version-stable and survives internal reorganisation of the package:

```js
// src/backend/orders.js  →  mounted at /navi/extensions/backend/orders.js
import { RequestHandler } from 'navi-hey/extension';

class OrdersSummaryHandler extends RequestHandler {
  constructor (_request, response) {
    super();
    this.response = response;
  }

  handle () {
    this.response.json({ pending: 3, service: 'orders-extension' });
  }
}

export default [
  { method: 'GET', path: '/ext/orders/summary.json', handler: OrdersSummaryHandler },
];
```

What the handler inherits, identical to every stock handler:

- `GET` `handle()` runs **synchronously**; `PATCH` / `POST` `handle()` is **`await`ed**, so it may be `async`.
- Throwing `ConflictError` → 409, `ForbiddenError` → 403, `NotFoundError` → 404; any other throw → 500 with `{ error: 'Internal Server Error' }`.
- The handler owns the response — it calls `res.json(...)` / `res.status(...)` / `res.send(...)` itself.
- `express.json()` body parsing is already applied, so `req.body` is populated for `PATCH` / `POST`.
- Extension routes are **public** — there is no token wiring for them.

**No build step for the backend.** `backend/*.js` runs as-is in Navi's Node process: plain ESM, `.js` extension, `import` only. It may import anything the Navi image ships plus its own bundled `.js` siblings — it may **not** pull in npm packages the image does not already carry. The "build" for `backend/` is a straight copy of your source files into `dist/backend/`.

[← Back to Extending Navi](../extending-navi.md)
