# Extension Setup

## Enabling extensions

Three things switch the mechanism on:

| Setting | Value |
|---------|-------|
| `NAVI_EXTENSIONS_ENABLED` | Truthy (`1` / `true` / `yes` / `on`) to load extensions. Unset, empty, or falsey leaves the mechanism inert. |
| `NAVI_EXTENSIONS_DIR` | Absolute container path Navi scans for extensions. Defaults to `/navi/extensions`. Mount your built folder here (or point this elsewhere). |
| `NAVI_MENU` (CLI `-m` / `--menu`) | Path to the menu file (`-m` / `--menu`). Defaults to `./config/menu.yml` (resolved against the image WORKDIR `/home/node/app`). Mount your own menu file there to control menu position or labels. |

A `docker-compose.yml` for the recommended pure bind-mount shape:

```yaml
services:
  navi:
    image: darthjee/navi-hey:latest
    environment:
      NAVI_EXTENSIONS_ENABLED: "true"
      # NAVI_EXTENSIONS_DIR defaults to /navi/extensions
      # NAVI_MENU defaults to ./config/menu.yml
    volumes:
      - ./dist:/navi/extensions:ro
      - ./config/menu.yml:/home/node/app/config/menu.yml:ro
    ports:
      - "3000:3000"
```

`:ro` — Navi only ever reads the folder. The whole workflow is: build `dist/`, mount it, set one env var.

## Folder layout

The mounted folder has exactly two reserved subtrees, both **flat and non-recursive**:

```
/navi/extensions/           (this is your build output, not your source tree)
  backend/
    orders.js               # every *.js here is a route module
  frontend/
    orders.js               # every *.js here is a page bundle
    orders.css              # optional same-basename sibling stylesheet
```

- Files are loaded in **lexicographic filename order** within each subtree.
- Either subtree may be **absent** — that is an info-level log line, not an error. A backend-only or frontend-only extension is fine.
- Only files **directly under** `backend/` and `frontend/` are considered; nested directories are ignored.

[← Back to Extending Navi](../extending-navi.md)
