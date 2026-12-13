# Redirect stubs

Create the three redirect stubs at the old top-level hub paths, so absolute links already published (Docker Hub descriptions, npm READMEs of released versions) keep working. Use the shape from [plan.md](../plan.md#redirect-stubs-created-by-docs); the H1 is the old hub's H1.

- `docs/guides/how_to_use_navi.md` → "This guide moved to [navi/README.md](navi/README.md)."
- `docs/guides/HOW_TO_USE_NAVI-CLIENT.md` → "This guide moved to [navi-client/README.md](navi-client/README.md)."
- `docs/guides/HOW_TO_USE_DEKU_SWARM.md` → "This guide moved to [deku-swarm/README.md](deku-swarm/README.md)."

No stubs for the sub-hubs (`navi/extending-navi.md`, `navi/samples.md`, `navi-client/samples.md`).

## Files to Change
- `docs/guides/how_to_use_navi.md` — new stub
- `docs/guides/HOW_TO_USE_NAVI-CLIENT.md` — new stub
- `docs/guides/HOW_TO_USE_DEKU_SWARM.md` — new stub
