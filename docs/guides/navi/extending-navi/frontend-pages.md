# Extension Frontend Pages and Menu Entries

## A frontend page

Each `frontend/*.js` bundle default-exports an array of `{ path, text, component }` descriptors:

| Field | Constraint |
|-------|------------|
| `path` | Non-empty, starts with `/`, no whitespace. Becomes a `<Route path>` under the dashboard's existing `HashRouter`; the user-visible URL is `#<path>`. |
| `text` | Non-empty. The menu label (auto-appended to the menu — see below). |
| `component` | A React component (function or class). May be `React.lazy(...)`. |

The page component and the entry module (source):

```jsx
// src/frontend/OrdersPage.jsx
import { useEffect, useState } from 'react';
import './OrdersPage.css';

export default function OrdersPage () {
  const [summary, setSummary] = useState(null);

  useEffect(() => {
    fetch('/ext/orders/summary.json')
      .then((r) => r.json())
      .then(setSummary)
      .catch(() => setSummary({ error: true }));
  }, []);

  if (!summary) return <p className="orders-loading">Loading…</p>;
  if (summary.error) return <p className="orders-error">Unavailable</p>;
  return <p className="orders-summary">{summary.pending} pending order(s)</p>;
}
```

```js
// src/frontend/entry.js
import OrdersPage from './OrdersPage.jsx';

export default [
  { path: '/ext/orders', text: 'Orders', component: OrdersPage },
];
```

**Build the bundle with React externalised.** The running Navi image carries **no frontend toolchain** and its SPA is **never rebuilt** — you ship a pre-built ESM bundle that the dashboard discovers at boot via `GET /extensions/frontend.json` and loads from `GET /extensions/frontend/*path` (both return an empty manifest / 404 when extensions are disabled).

React, React-DOM, and React-Router **must be externals**. The host `index.html` already loaded exactly one copy of each and exposes them through its import map; bundling your own would create a second React instance and break hooks, context, and `<Routes>` matching the moment your component mounts.

Externalise the **full set of React specifiers**, including the JSX runtimes:

```
react, react-dom, react-dom/client, react-router-dom, react/jsx-runtime, react/jsx-dev-runtime
```

`@vitejs/plugin-react` rewrites your JSX to `import { jsx } from "react/jsx-runtime"` (and `react/jsx-dev-runtime` in dev builds), so those two specifiers must be externals too. The host SPA's import map provides both — if you bundle your own copy instead, the browser loads a second React and the page silently fails to mount.

The complete, copy-pasteable `vite build --lib` config:

```js
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  build: {
    // Emit a library bundle, not an app with its own index.html.
    lib: {
      entry: 'src/frontend/entry.js',
      formats: ['es'],           // Navi loads extension bundles as ESM
      fileName: () => 'orders.js',
      cssFileName: 'orders',     // emit orders.css, not <pkg-name>.css
    },
    outDir: 'dist/frontend',
    emptyOutDir: true,
    rollupOptions: {
      // Never bundle React / React-Router — the host SPA already loaded exactly
      // one copy and exposes it through the index.html import map.
      external: [
        'react',
        'react-dom',
        'react-dom/client',
        'react-router-dom',
        'react/jsx-runtime',
        'react/jsx-dev-runtime',
      ],
    },
  },
});
```

The build produces a single ESM file, `dist/frontend/orders.js`. If your component imports CSS, Vite's library mode would name the stylesheet after the package (`<pkg-name>.css`) by default — `cssFileName: 'orders'` forces it to `dist/frontend/orders.css`, the **same basename** as the bundle. Navi then injects `<link rel="stylesheet" href="/extensions/frontend/orders.css">` when it loads the bundle. The sibling `.css` file is a convenience — the bundle may inline its styles instead.

## A menu entry

Your route is reachable by URL (`#/ext/orders`) as soon as its bundle loads. A menu entry makes it **discoverable**.

**You get one for free.** The SPA merges every extension `{ path, text }` pair into the menu **client-side**, appended after the menu-file entries. The stock menu ships with **Logs** and **Memory**, so doing nothing renders **Logs, Memory, Orders**. The operator edits nothing.

To control position or label, add an explicit entry to `config/menu.yml`:

```yaml
# config/menu.yml  — mounted over /home/node/app/config/menu.yml, NOT inside /navi/extensions
entries:
  - route: /ext/orders
    text: Orders
```

- Entry shape is `{ route, text[, hidden] }`. `route` starts with `/` (internal) or is an absolute `http(s)://` URL; `text` defaults to `route`.
- Operator entries are **appended** to the stock Logs + Memory defaults.
- **Reposition** — list `/ext/orders` in `menu.yml` at the position you want. A duplicate `route` keeps its first occurrence, so the file entry wins and the auto-appended copy is skipped.
- **Hide** — `{ route: /ext/orders, hidden: true }` drops the auto-appended entry; the route stays reachable by URL.
- The menu file and the extensions volume are **separate schemas** — neither validates the other. A menu entry pointing at a route no extension registers renders as an ordinary link that 404s when clicked.

[← Back to Extending Navi](../extending-navi.md)
