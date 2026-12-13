# navi-client guide links

Rewrite every link in the navi-client guide (`docs/guides/navi-client/**`).

- **Hub `navi-client/README.md`** (was `docs/guides/HOW_TO_USE_NAVI-CLIENT.md`): `./navi-client/<page>.md` → `./<page>.md`; `./navi-client/samples.md` → `./samples/README.md`.
- **Topic pages** (installation, library-usage, cli-usage, reference): `../HOW_TO_USE_NAVI-CLIENT.md` → `README.md`.
  - `reference.md`: cross-guide `../how_to_use_navi.md` → `../navi/README.md`.
  - `library-usage.md`: `../../agents/web-server/api-namespace.md` unchanged.
- **Sub-hub `navi-client/samples/README.md`** (was `navi-client/samples.md`): `samples/<recipe>.md` → `<recipe>.md`; `../HOW_TO_USE_NAVI-CLIENT.md` → `../README.md`.
- **Recipes in `navi-client/samples/`**: `../samples.md` → `README.md`; other `../<page>.md` links unchanged.

## Files to Change
- `docs/guides/navi-client/README.md` — hub links
- `docs/guides/navi-client/*.md` — back-links, cross-guide link
- `docs/guides/navi-client/samples/README.md`, `docs/guides/navi-client/samples/*.md` — sub-hub and back-links
