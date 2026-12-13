# Extension Worked Example

## Worked example

One backend route, one frontend page, one menu entry — the complete deliverable.

**`src/backend/orders.js`** — the `OrdersSummaryHandler` serving `GET /ext/orders/summary.json`, exactly as shown in [A backend route](backend-routes.md#a-backend-route).

**`src/frontend/OrdersPage.jsx`** and **`src/frontend/entry.js`** — the `OrdersPage` component and its descriptor (route `/ext/orders`, label `Orders`), exactly as shown in [A frontend page](frontend-pages.md#a-frontend-page).

**`src/frontend/OrdersPage.css`:**

```css
.orders-summary { font-weight: 600; }
.orders-error   { color: var(--bs-danger, #dc3545); }
```

**`config/menu.yml`:**

```yaml
entries:
  - route: /ext/orders
    text: Orders
```

**`vite.config.js`** — the complete file from [A frontend page](frontend-pages.md#a-frontend-page).

**`package.json`** (extension project) — mirrors
[`examples/navi-orders-extension/package.json`](../../../../examples/navi-orders-extension/package.json):

```json
{
  "name": "navi-orders-extension",
  "private": true,
  "type": "module",
  "description": "SPEC-5 worked example: an Orders extension for the stock darthjee/navi-hey image (backend route + frontend page + menu entry).",
  "scripts": {
    "build": "vite build && mkdir -p dist/backend && cp src/backend/*.js dist/backend/",
    "test": "docker compose run --rm extension_tests"
  },
  "author": "darthjee",
  "license": "MIT",
  "devDependencies": {
    "@vitejs/plugin-react": "^5.1.1",
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "react-router-dom": "7.14.2",
    "vite": "^7.2.4"
  }
}
```

The `react` / `react-dom` / `react-router-dom` pins mirror the majors in
[`frontend/package.json`](../../../../frontend/package.json) (React 19, React-Router 7) —
the copy the stock image's SPA already loads. Re-check them whenever you bump the
base image (see [Upgrading the base image](deploying.md#upgrading-the-base-image)).

The extension's Jasmine suite does **not** run from `node_modules`: `npm test` is
just `docker compose run --rm extension_tests`, which runs the specs inside the
prebuilt `darthjee/navi-hey-test` image. That image provides `navi-hey/extension`
(the `RequestHandler` base class, byte-identical to what the runtime resolves)
and the `navi-hey/testing/*` doubles, so the project carries **no** test
toolchain in `devDependencies` — only what `npm run build` (Vite) needs. See
[Testing your extension](testing.md#testing-your-extension).

The `build` script is `vite build` (the frontend bundle) **plus** a plain copy of `src/backend/*.js` into `dist/backend/` — no transform on the backend files. `npm test` runs the Jasmine suite (backend handler + frontend page) inside the `darthjee/navi-hey-test` container. This example project uses **npm, not Yarn** — it simulates a downstream consumer, which is not bound by Navi's own toolchain choice.

**Built / mounted tree** after `npm run build`:

```
dist/
  backend/
    orders.js          # copied verbatim from src/backend/
  frontend/
    orders.js          # bundled ESM, React external
    orders.css         # emitted from the OrdersPage.css import
```

**`docker-compose.yml`** — the checked-in file runs the test suite, not a server; it reads identically to the `extension_tests` service shown in full in [Testing your extension](testing.md#testing-your-extension).

To run the *built* extension against a live Navi, use the bind-mount shape from [Enabling extensions](enabling-extensions.md#enabling-extensions); the in-repo example is wired as the repo-root `navi_extensions_app` service (`docker compose up navi_extensions_app`), which mounts `dist/` at `/navi/extensions` and `config/menu.yml` over the image menu with `NAVI_EXTENSIONS_ENABLED=true`.

**At runtime (deployed against Navi):**

1. On server start Navi reads `/navi/extensions/backend/`, imports `orders.js`, registers `GET /ext/orders/summary.json`, and logs the boot audit line.
2. On SPA boot the dashboard fetches `/extensions/frontend.json`, lazy-loads `/extensions/frontend/orders.js`, mounts `#/ext/orders` inside the stock layout, injects `orders.css`, and appends **Orders** to the menu.
3. With `NAVI_EXTENSIONS_ENABLED` unset the same image serves the same SPA with no `/ext/orders` route, no `/ext/orders/summary.json`, and no menu entry.

For testing your extension in isolation — one backend spec exercising the handler, one frontend spec rendering the page — see [Testing your extension](testing.md#testing-your-extension).

[← Back to Extending Navi](../extending-navi.md)
