# Navi guide links

Rewrite every link in the Navi guide (`docs/guides/navi/**`) so it resolves from the new layout.

- **Hub `navi/README.md`** (was `docs/guides/how_to_use_navi.md`): `./navi/<page>.md` → `./<page>.md` (anchors kept); `./navi/extending-navi.md` → `./extending-navi/README.md`; `./navi/samples.md` → `./samples/README.md`.
- **Topic pages in `navi/`**: back-links `../how_to_use_navi.md` → `README.md` (prerequisites, configuration-schema, option-a…e, warming-html-assets, paginated-actions, extraction/emit/splitting-configuration, configuring-the-menu, reference).
  - `configuring-the-menu.md`: `extending-navi.md` → `extending-navi/README.md`.
  - `option-e-development-image.md`: `./extending-navi.md` → `./extending-navi/README.md`; the `./extending-navi/<page>.md#...` links are unchanged; `../../../README.md#development` is unchanged (depth does not change).
  - `option-d-hosted-server.md`: cross-guide `../HOW_TO_USE_NAVI-CLIENT.md` → `../navi-client/README.md`.
  - `reference.md`: `../../agents/web-server.md` unchanged.
- **Sub-hub `navi/samples/README.md`** (was `navi/samples.md`, now one level deeper): `samples/<recipe>.md` → `<recipe>.md`; `../how_to_use_navi.md` → `../README.md`.
- **Recipes in `navi/samples/`**: `../samples.md` → `README.md`; links to `../<page>.md` (e.g. `../prerequisites.md`, `../reference.md`) are unchanged.
- **Sub-hub `navi/extending-navi/README.md`** (was `navi/extending-navi.md`, now one level deeper): `extending-navi/<page>.md[#…]` → `<page>.md[#…]`; `../how_to_use_navi.md` → `../README.md`; `../../agents/web-server/extensions.md#route-extensions` → `../../../agents/web-server/extensions.md#route-extensions`; `../../agents/frontend.md#extensions` → `../../../agents/frontend.md#extensions`.
- **Pages in `navi/extending-navi/`**: `../extending-navi.md` → `README.md`; repo-file links (`../../../../frontend/package.json`, `../../../../dockerfiles/...`, `../../../../examples/...`) unchanged.

## Files to Change
- `docs/guides/navi/README.md` — hub links
- `docs/guides/navi/*.md` — back-links, cross-guide link, sub-hub links
- `docs/guides/navi/samples/README.md`, `docs/guides/navi/samples/*.md` — sub-hub and back-links
- `docs/guides/navi/extending-navi/README.md`, `docs/guides/navi/extending-navi/*.md` — sub-hub, back-links, depth fixes
