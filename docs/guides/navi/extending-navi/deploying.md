# Deploying Extensions

## Baking the extension into a derived image

Instead of a bind-mount you can build a derived image with the extension baked in (immutable deploy artefact, no volume to manage). This repo ships a working one at [`dockerfiles/navi_hey_extension_example/Dockerfile`](../../../../dockerfiles/navi_hey_extension_example/Dockerfile):

```dockerfile
ARG NAVI_TAG=latest
FROM darthjee/navi-hey:${NAVI_TAG}

COPY examples/navi-orders-extension/dist/ /navi/extensions/
COPY examples/navi-orders-extension/config/menu.yml /home/node/app/config/menu.yml

ENV NAVI_EXTENSIONS_ENABLED=true
```

- COPY the **built artefacts** to the default mount point (`/navi/extensions/`) — never the source tree.
- The menu file goes to `/home/node/app/config/menu.yml` (the `NAVI_MENU` default resolved against the image WORKDIR), **not** `/navi/menu.yml`.
- Build the extension's `dist/` first (`npm ci && npm run build` in the example project); the build context is the repo root.

The Navi SPA is still **not** rebuilt — the frontend bundle is the same pre-built ESM file the SPA discovers at boot. Pin `NAVI_TAG` to an exact Navi version and run the upgrade checklist below when you bump it. A `docker-compose.yml` for this shape just sets `image:` to the derived tag and drops the two `volumes:` lines.

**See it working.** `docker compose up navi_extensions_app` boots the stock dev image with this example mounted on port `3040`, and `make smoke-extensions` asserts the route, the frontend manifest, and the server-side menu entry end to end. See [Option E — Development image](../option-e-development-image.md) for how to run this image outside of the extensions workflow.

## Reload limitation

Extensions are **fixed for the process lifetime**. Changing them — new backend code, a new frontend bundle, or a new base image — requires a **container restart**. `PATCH /engine/reload` re-reads only the warm-up configuration; it does **not** re-scan `NAVI_EXTENSIONS_DIR` and does not affect loaded extensions.

## Upgrading the base image

Run this checklist when bumping `FROM darthjee/navi-hey:<tag>` or the pulled `image:` tag:

1. **React / React-Router version alignment.** Match your extension project's `react` / `react-dom` / `react-router-dom` devDependencies to the majors in the new image's [`frontend/package.json`](../../../../frontend/package.json) (currently React 19, React-Router 7) — or read them off the image's `index.html` import map — then rebuild the frontend bundle. A mismatch that changes the ESM export surface breaks the externalised imports at runtime. The matching `darthjee/navi-hey-test` tag pins those same majors, so item 4 catches a drift you missed here.
2. **Handler import specifier unchanged.** Confirm `import { RequestHandler } from 'navi-hey/extension'` still resolves in the new image. No `src/backend/**` change is expected between Navi versions.
3. **Route-name collisions.** Diff your extension's `method + path` set against the new image's stock routes. Stock always wins — a colliding extra is skipped with a warning and silently disappears. Rename the extra if a new stock route now shadows it.
4. **Re-run your extension's own tests** through [`darthjee/navi-hey-test`](testing.md#testing-your-extension) retagged to the new Navi version — `docker compose run --rm extension_tests`, ideally as the one CI job described in [Testing your extension](testing.md#testing-your-extension).
5. **Restart, don't reload.** Deploying new extension code — or a new base image — means a container restart, not `PATCH /engine/reload`.

[← Back to Extending Navi](../extending-navi.md)
