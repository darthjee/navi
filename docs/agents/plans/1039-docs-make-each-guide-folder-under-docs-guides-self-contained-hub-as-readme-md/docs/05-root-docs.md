# Root docs and Docker Hub descriptions

Point the repo-level docs at the new paths (never at a stub).

- `README.md`: absolute `.../blob/main/docs/guides/how_to_use_navi.md` → `.../blob/main/docs/guides/navi/README.md`; relative `docs/guides/navi/extending-navi.md` → `docs/guides/navi/extending-navi/README.md` (the `configuring-the-menu.md` link is unchanged).
- `DOCKERHUB_DESCRIPTION.md`: absolute `.../docs/guides/navi/extending-navi.md` → `.../docs/guides/navi/extending-navi/README.md`; `.../docs/guides/how_to_use_navi.md` → `.../docs/guides/navi/README.md`.
- `DOCKERHUB_DESCRIPTION_CLIENT.md`: `.../docs/guides/HOW_TO_USE_NAVI-CLIENT.md` → `.../docs/guides/navi-client/README.md`.

## Files to Change
- `README.md` — two links
- `DOCKERHUB_DESCRIPTION.md` — two links
- `DOCKERHUB_DESCRIPTION_CLIENT.md` — one link
