# Engine Plan: Docs: make each guide folder under docs/guides self-contained (hub as README.md)

Main plan: [plan.md](plan.md)

## Shared contracts

- Path mapping and absolute-URL base: [plan.md](plan.md#shared-contracts). Never link to a redirect stub.

## Implementation Steps

### Step 1 — Update the guide link in source/README.md
`source/README.md` (the npm-facing README of `navi-hey`) links to `https://github.com/darthjee/navi/blob/main/docs/guides/how_to_use_navi.md`. Change it to `https://github.com/darthjee/navi/blob/main/docs/guides/navi/README.md`. The `configuration-schema.md` link does not move and stays as is.

## Files to Change
- `source/README.md` — one link

## Notes
- Documentation-only; no code or specs change.
