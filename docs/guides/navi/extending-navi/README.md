# Extending Navi with Your Own Routes and Pages

Extensions let you add your own **backend routes** and **frontend pages** on top of the stock `darthjee/navi-hey` image without forking it or rebuilding the Navi SPA. You write a small, standalone project, build it into a `dist/` folder, mount that folder into the container, and flip one environment variable. The mechanism is fully opt-in and off by default: an image with `NAVI_EXTENSIONS_ENABLED` unset serves exactly the stock dashboard and API.

> **Security warning.** Loading an extension runs **arbitrary JavaScript, mounted into the container, in the same process as Navi with no isolation** — full Node privileges, no sandbox, no permission model. The opt-in flag and the operator-controlled volume are the entire trust model. Only mount code you wrote or audited, from a volume you control.

This page is the operator-facing walkthrough. For the container-side loader mechanics (what Navi scans, how descriptors are validated, collision handling), see [`docs/agents/web-server/extensions.md`'s Route extensions section](../../agents/web-server/extensions.md#route-extensions) (backend) and [`docs/agents/frontend.md`'s Extensions section](../../agents/frontend.md#extensions) (frontend). To run your extension's own test suite, see [Testing your extension](extending-navi/testing.md#testing-your-extension).

## When to use extensions

Reach for an extension when you want the stock Navi image plus a little of your own surface — a JSON endpoint that reports on your system, a dashboard page that renders it, a menu link to reach it — and you don't want to maintain a fork or a full rebuild pipeline just for that. Anything larger (custom auth, bundled npm dependencies the image doesn't ship, a rebuilt SPA) is out of scope; extensions deliberately stay small.

## Contents

1. [Extension Setup](extending-navi/enabling-extensions.md) — Enabling extensions (environment variables and `docker-compose.yml`) and Folder layout.
2. [Backend Routes](extending-navi/backend-routes.md) — A backend route: the `{ method, path, handler }` descriptors and the `RequestHandler` base class.
3. [Frontend Pages and Menu Entries](extending-navi/frontend-pages.md) — A frontend page (descriptors, externalised React, Vite config) and A menu entry.
4. [Worked Example](extending-navi/worked-example.md) — Worked example: one backend route, one frontend page and one menu entry, end to end.
5. [Testing](extending-navi/testing.md) — Testing your extension with the `darthjee/navi-hey-test` image.
6. [Deploying](extending-navi/deploying.md) — Baking the extension into a derived image, Reload limitation and Upgrading the base image.

[← Back to How to Use Navi](../how_to_use_navi.md)
