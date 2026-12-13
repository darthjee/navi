# Issue: Docs: make each guide folder under docs/guides self-contained (hub as README.md)

## Description

Today each guide in `docs/guides/` is split across two places: a hub file sitting at the `docs/guides/` root (`how_to_use_navi.md`, `HOW_TO_USE_NAVI-CLIENT.md`, `HOW_TO_USE_DEKU_SWARM.md`) and a sibling topic folder (`navi/`, `navi-client/`, `deku-swarm/`). The hub links down into the folder (`./navi/prerequisites.md`), and every topic file links back up to the hub (`../how_to_use_navi.md`).

This means that copying a guide into another project requires copying both the folder and the hub file, and keeping their relative positions intact.

## Expected Behavior

Make each guide folder self-contained, so that copying `docs/guides/<guide_folder>/` alone into any project yields a complete, working guide:

- Every guide lives entirely in `docs/guides/<guide_folder>/*.md`.
- The hub file becomes `docs/guides/<guide_folder>/README.md`.

Mapping:

| Current hub | New hub |
|---|---|
| `docs/guides/how_to_use_navi.md` | `docs/guides/navi/README.md` |
| `docs/guides/HOW_TO_USE_NAVI-CLIENT.md` | `docs/guides/navi-client/README.md` |
| `docs/guides/HOW_TO_USE_DEKU_SWARM.md` | `docs/guides/deku-swarm/README.md` |

Links inside each guide are updated accordingly: the hub links to `./<topic>.md`, and topic files link back to `README.md` instead of `../<HUB>.md`.

## Solution

### Sub-hubs

The same rule applies one level down, so the whole tree follows a single convention: **a folder's hub is its `README.md`**.

| Current sub-hub | New sub-hub |
|---|---|
| `docs/guides/navi/extending-navi.md` | `docs/guides/navi/extending-navi/README.md` |
| `docs/guides/navi/samples.md` | `docs/guides/navi/samples/README.md` |
| `docs/guides/navi-client/samples.md` | `docs/guides/navi-client/samples/README.md` |

Links are rewritten to match:

- inside each sub-hub (`./<page>.md` instead of `./<subfolder>/<page>.md`, and its back-link to the parent hub becomes `../README.md`);
- in its child pages (`../extending-navi.md` / `../samples.md` → `README.md`);
- in the parent hub and any topic file pointing at the sub-hub (`extending-navi.md` → `extending-navi/README.md`, `samples.md` → `samples/README.md`).

### Links that leave a guide's folder

Eleven links in the guides point outside their own guide folder:

| Kind | Links |
|---|---|
| Cross-guide (2) | `navi/option-d-hosted-server.md` → navi-client hub; `navi-client/reference.md` → navi hub |
| Internal docs (4) | `navi/reference.md` → `docs/agents/web-server.md`; `navi-client/library-usage.md` → `docs/agents/web-server/api-namespace.md`; `navi/extending-navi.md` → `docs/agents/web-server/extensions.md#route-extensions` and `docs/agents/frontend.md#extensions` |
| Repo files (5) | `navi/option-e-development-image.md` → `README.md#development`; `navi/extending-navi/worked-example.md` → `examples/navi-orders-extension/package.json` and `frontend/package.json`; `navi/extending-navi/deploying.md` → `dockerfiles/navi_hey_extension_example/Dockerfile` and `frontend/package.json` |

**In this issue:** these links are kept as relative links and are only repaired so they still resolve after the move:

- cross-guide links point at the new hubs (`../navi-client/README.md`, `../navi/README.md`);
- links in files whose depth changes (the sub-hub `navi/extending-navi.md` → `navi/extending-navi/README.md`) gain one extra `../`.

**Out of scope, follow-up issue:** making the guides fully independent of the rest of the repository. For each of these links, either copy the relevant content into the guide (when the reader really needs it) or remove the link (when it is not relevant to guide readers). That issue is also where a rule for the docs agent can be set ("no guide link may go above its guide's root folder").

### Scope

**In scope**

- Moving the three hubs and three sub-hubs (`git mv`, to keep history) and rewriting every link inside `docs/guides/` to match.
- Updating every live reference to the old paths outside `docs/guides/`:
  - `README.md` (relative links to `extending-navi.md`, absolute link to `how_to_use_navi.md`);
  - `source/README.md`, `DOCKERHUB_DESCRIPTION.md`, `DOCKERHUB_DESCRIPTION_CLIENT.md` (absolute `https://github.com/darthjee/navi/blob/main/...` links → new paths);
  - `examples/navi-orders-extension/README.md`;
  - comments in `docker-compose.yml` and `dockerfiles/navi-hey-test/entrypoint.sh`;
  - agent files: `.claude/agents/docs.md` (description and owned-file list, including the "keep examples consistent" rule), `.claude/agents/architect.md` (ownership table), `.claude/agents/guide.md` (verify only: it points at pages that do not move).
- Documenting the convention in `.claude/agents/docs.md`: each guide is a self-contained folder under `docs/guides/<guide>/`, and every folder's hub is its `README.md`.

**Out of scope**

- Historical files: `docs/agents/plans/**` and `docs/issues/**` keep the old paths as written at the time.
- `docs/agents/external/HOW_TO_USE_DARTHJEE-TENT.md` + `docs/agents/external/tent/`: same hub-plus-folder pattern, but it is a copy of the upstream Tent guide, not a Navi guide.
- `deku-swarm/README.md` links to `docs/guides/deku-swarm/running-the-engine.md`, which does not move, so no change is needed.
- Copying in or removing the links that leave a guide's folder (follow-up issue, see above).

### Alternative solutions

- **Keep the layout and copy hub + folder together:** this is the status quo the issue is trying to fix.
- **Hub named `index.md` or `<guide>.md` inside the folder:** rejected. `README.md` is what GitHub, npm and most markdown viewers render automatically when you open a folder, so it is the most portable choice.
- **Symlinks at the old paths:** rejected. Not followed by GitHub web links in a useful way, and they break when a folder is copied.

### Edge cases

- **Links with anchors** to a hub or sub-hub (e.g. `extending-navi.md#...`) keep their anchor and only change the path.
- **Link text** such as "← Back to How to Use Navi" stays the same; only the target changes.
- **Relative depth:** files moved one level deeper (the three sub-hubs becoming `<subfolder>/README.md`) need one more `../` on every link that leaves their folder.
- **Links in published artifacts** (Docker Hub descriptions, npm READMEs of already released versions) point at `blob/main/...` and only get refreshed on the next release. See Backward compatibility.

### Backward compatibility

Docker Hub descriptions and npm READMEs link to the old paths as absolute `https://github.com/darthjee/navi/blob/main/...` URLs. CI refreshes them only on release, and npm versions already published keep their README forever. To keep the main entry points alive, leave a short stub at each old **top-level** hub path. Each stub contains only a title and a line like *"This guide moved to [navi/README.md](navi/README.md)."*:

| Stub (old path) | Points to |
|---|---|
| `docs/guides/how_to_use_navi.md` | `docs/guides/navi/README.md` |
| `docs/guides/HOW_TO_USE_NAVI-CLIENT.md` | `docs/guides/navi-client/README.md` |
| `docs/guides/HOW_TO_USE_DEKU_SWARM.md` | `docs/guides/deku-swarm/README.md` |

Notes:

- These stubs sit at the `docs/guides/` root, outside the guide folders, so copying a guide folder never brings a stub along.
- **No stubs inside the guide folders** (`navi/extending-navi.md`, `navi/samples.md`, `navi-client/samples.md`), so the folders stay clean. Accepted consequence: the Docker Hub description's link to `navi/extending-navi.md` returns 404 from the merge until the next release refreshes the description.
- No live file in the repo may link to a stub. Stubs exist only for external, already-published links. The link check and the `grep` in the testing strategy must ignore the stubs themselves but fail on any link to them.

### Testing strategy

There is no link checker in CI today. During implementation:

- Run a one-off script (not committed) that resolves every relative markdown link in `docs/guides/`, the touched READMEs and the agent files, and fails if a target file or `#anchor` is missing.
- `grep` for the old names (`how_to_use_navi.md`, `HOW_TO_USE_NAVI-CLIENT.md`, `HOW_TO_USE_DEKU_SWARM.md`, `extending-navi.md`, `samples.md`) outside the historical folders must return nothing.
- Copy-test: copy each guide folder into an empty directory and confirm the hub and every internal link resolves (only the known out-of-folder links may fail).

Adding a permanent link check to CI is left for a possible follow-up.

### Performance & security

Not applicable: documentation-only change.

## Context found during exploration

- Topic files link back to the hub with `../<hub>.md` (about 40 occurrences across the three guides).
- Nested sub-hubs follow the same pattern one level down: `navi/extending-navi.md` + `navi/extending-navi/`, `navi/samples.md` + `navi/samples/`, `navi-client/samples.md` + `navi-client/samples/`.
- Some guide files link outside their own guide folder: to another guide (`navi/option-d-hosted-server.md` → `../HOW_TO_USE_NAVI-CLIENT.md`, `navi-client/reference.md` → `../how_to_use_navi.md`), to internal agent docs (`../../agents/web-server.md`, `../../agents/frontend.md`), and to repository files (`../../../README.md`, `../../../../frontend/package.json`, `../../../../dockerfiles/...`, `../../../../examples/...`).
- Files outside `docs/guides` that reference the moved hubs or sub-hubs: `README.md`, `DOCKERHUB_DESCRIPTION.md`, `DOCKERHUB_DESCRIPTION_CLIENT.md`, `source/README.md`, `examples/navi-orders-extension/README.md`, `docker-compose.yml` (comment), `dockerfiles/navi-hey-test/entrypoint.sh` (comment), `.claude/agents/docs.md`, `.claude/agents/architect.md`. `.claude/agents/guide.md` and `deku-swarm/README.md` reference guide pages that do not move (checked, no change expected).

## Benefits

- A guide can be reused in another project by copying a single folder.
- One convention across the tree: a folder's hub is its `README.md`, rendered automatically by GitHub and npm when browsing the folder.
- The main published entry points (old top-level hub URLs) keep working through redirect stubs.
