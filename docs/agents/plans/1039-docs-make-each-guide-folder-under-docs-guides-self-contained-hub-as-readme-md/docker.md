# Docker Plan: Docs: make each guide folder under docs/guides self-contained (hub as README.md)

Main plan: [plan.md](plan.md)

## Shared contracts

- Path mapping: [plan.md](plan.md#path-mapping).

## Implementation Steps

### Step 1 — Update path mentions in comments
Two comments reference the moved extending-navi sub-hub:

- `docker-compose.yml` (comment near the `navi_extensions_app` services): `docs/guides/navi/extending-navi.md` → `docs/guides/navi/extending-navi/README.md`.
- `dockerfiles/navi-hey-test/entrypoint.sh` (header comment): same change.

## Files to Change
- `docker-compose.yml` — comment only
- `dockerfiles/navi-hey-test/entrypoint.sh` — comment only

## Notes
- Comment-only changes: no image rebuild or behavior change.
