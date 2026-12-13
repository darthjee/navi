# Testing Extensions

## Testing your extension

`darthjee/navi-hey-test` is a prebuilt image that bundles Navi's Jasmine toolchain (backend **and** frontend), the jsdom / esbuild frontend setup, and a set of reusable Navi test doubles. An extension project runs its own suite by mounting `src/` and `tests/` into it — **no local test toolchain, no `npm ci` for tests**.

**Image & tags.** `darthjee/navi-hey-test`, published with two tags: `:<git-tag>` — the `darthjee/navi-hey` (Navi) version tag your extension image deploys `FROM` — and `:latest`. Pin the tag your extension deploys `FROM`: the image bakes the same `RequestHandler`, the same React / React-Router majors, and the same doubles that Navi version ships, so what you test is what runs.

**Project layout.** Specs live in the extension project, next to the source they exercise — never in the built `dist/`:

```
navi-orders-extension/
  src/
    backend/orders.js
    frontend/OrdersPage.jsx
    frontend/OrdersPage.css
    frontend/entry.js
  tests/
    backend/orders_spec.js          # tests/backend/**/*_[sS]pec.js
    frontend/orders_page_spec.jsx   # tests/frontend/**/*_[sS]pec.@(js|jsx)
  docker-compose.yml
```

- Specs import straight from `src/` — **no build step runs first**.
- The default `all` run expects specs in both `tests/backend/` and `tests/frontend/`; a backend-only or frontend-only extension uses the `backend` / `frontend` subcommand instead.
- The image `WORKDIR` is `/work`; `src/` mounts at `/work/src`, `tests/` at `/work/tests` (both read-only).

**`tests/backend/orders_spec.js`** — drive the handler directly with a fake `req` / `res`, exactly as Navi's own handler specs do:

```js
import routes from '../../src/backend/orders.js';

describe('orders backend extension', () => {
  it('declares GET /ext/orders/summary.json', () => {
    const [route] = routes;
    expect(route.method).toBe('GET');
    expect(route.path).toBe('/ext/orders/summary.json');
  });

  it('writes a JSON summary', () => {
    let body;
    const response = { json: (payload) => { body = payload; } };
    new routes[0].handler({}, response).handle();
    expect(body.service).toBe('orders-extension');
    expect(typeof body.pending).toBe('number');
  });
});
```

**`tests/frontend/orders_page_spec.jsx`** — render the page with `useContainer` + a mocked `fetch`:

```jsx
import { act } from 'react';
import { useContainer } from 'navi-hey/testing/dom.js';
import { mockFetchSuccess } from 'navi-hey/testing/fetch.js';
import descriptors from '../../src/frontend/entry.js';

describe('OrdersPage', () => {
  const state = useContainer();
  mockFetchSuccess({ pending: 3, service: 'orders-extension' });

  it('exposes the /ext/orders descriptor', () => {
    expect(descriptors[0].path).toBe('/ext/orders');
    expect(descriptors[0].text).toBe('Orders');
  });

  it('renders the pending-order count', async () => {
    const OrdersPage = descriptors[0].component;

    await act(async () => {
      state.root.render(<OrdersPage />);
    });

    expect(state.container.textContent).toContain('3 pending order(s)');
  });
});
```

`useContainer()` installs the jsdom globals and hands back a fresh React root per example; `mockFetchSuccess` / `mockFetchFailure` each register a `beforeEach` that stubs `globalThis.fetch` — call them at `describe` level, as the spec above does.

**Test doubles.** These specifiers resolve **inside the image only**. Treat them as quasi-public API — they are pinned to the image tag and may change between Navi versions (re-run the suite on every bump):

| Import | What it gives |
|--------|---------------|
| `import { RequestHandler } from 'navi-hey/extension'` | The exact base class the runtime resolves (byte-identical), same specifier as production |
| `import { useContainer } from 'navi-hey/testing/dom.js'` | `useContainer()` — installs the jsdom globals, hands back a per-example React root |
| `import { mockFetchSuccess, mockFetchFailure } from 'navi-hey/testing/fetch.js'` | `mockFetchSuccess(data)` / `mockFetchFailure(status)` — register a `describe`-level `beforeEach` that spies `globalThis.fetch` |
| `import { AxiosUtils } from 'navi-hey/testing/axios.js'` | `AxiosUtils.stubGet` / `.stubPost` / `.stubPut` / `.stubPatch` (+ `.stub*Rejection`) static helpers — stub outbound `axios` calls a handler makes |
| `import { LoggerUtils } from 'navi-hey/testing/logger.js'` | `LoggerUtils.stubLoggerMethods()` / `.stubConsoleMethods()` static helpers — silence, or assert on, `Logger` / `console` output |

**Running it.** The extension project's `docker-compose.yml`:

```yaml
# Runs this extension's Jasmine suite inside the shipped darthjee/navi-hey-test
# image. `npm test` is `docker compose run --rm extension_tests`; only src/ and
# tests/ are mounted in, so no local test toolchain is needed.
services:
  extension_tests:
    image: darthjee/navi-hey-test:latest   # pin to the darthjee/navi-hey tag your extension deploys FROM
    volumes:
      - ./src:/work/src:ro
      - ./tests:/work/tests:ro
      # - ./dist:/navi/extensions:ro   # optional built-output parity check
```

and the `package.json` script:

```json
"scripts": {
  "test": "docker compose run --rm extension_tests"
}
```

`docker compose run --rm extension_tests` (or `npm test`) runs the **default `all`** subcommand. Pass another as the service command to override it:

| Command | Behaviour |
|---------|-----------|
| `all` _(default)_ | backend suite, then frontend suite, as **two separate `node` processes**; non-zero exit if either fails |
| `backend` | backend suite only |
| `frontend` | frontend suite only |
| `lint` | `eslint` over the mounted `src/` + `tests/` |
| `sh` | interactive shell in the image |

Add `--coverage` to `all` / `backend` / `frontend` to wrap the run in `c8`, with coverage scoped to your `src/**` only — e.g. `docker compose run --rm extension_tests backend --coverage`.

Without compose: `docker run --rm -v "$PWD/src:/work/src:ro" -v "$PWD/tests:/work/tests:ro" darthjee/navi-hey-test:<navi-tag>`.

**Isolation.** Navi's own `source/spec/` and `frontend/spec/` are **never** enumerated. The backend and frontend suites run as separate `node` processes, so neither suite's globals, helpers, or jsdom window can reach the other. `--coverage` reports only on the author's `src/**`.

**CI hook.** A downstream project wires this as **one job**: build or pull `darthjee/navi-hey-test:<navi-tag>` pinned to the Navi tag its deployment image runs `FROM`, then `docker compose run --rm extension_tests`, on every PR. That job is also where [Upgrading the base image](deploying.md#upgrading-the-base-image) item 4 is exercised on a Navi bump.

[← Back to Extending Navi](../extending-navi.md)
