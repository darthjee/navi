# Plan: Docs: make each guide folder under docs/guides self-contained (hub as README.md)

Issue: [1039-docs-make-each-guide-folder-under-docs-guides-self-contained-hub-as-readme-md.md](../../issues/1039-docs-make-each-guide-folder-under-docs-guides-self-contained-hub-as-readme-md.md)

## Overview

Move each guide hub into its own folder as `README.md` (`navi/`, `navi-client/`, `deku-swarm/`), and apply the same rule to the three sub-hubs (`navi/extending-navi/`, `navi/samples/`, `navi-client/samples/`). Then rewrite every link that pointed at the old paths, leave one-line "moved" stubs at the three old top-level hub paths (for already-published Docker Hub/npm links), and record the convention in the docs agent's instructions. Documentation-only: no code, no behavior change.

## Agents involved

- [docs](docs.md): the guides, `README.md`, `DOCKERHUB_DESCRIPTION.md`, `DOCKERHUB_DESCRIPTION_CLIENT.md`, redirect stubs
- [engine](engine.md): `source/README.md`
- [docker](docker.md): comments in `docker-compose.yml` and `dockerfiles/navi-hey-test/entrypoint.sh`
- [guide](guide.md): `examples/navi-orders-extension/README.md`

## Coordinator (architect) work

The specialist agents have no shell, so the architect does the file moves and the agent-file updates itself.

1. **Before dispatching anyone: move the files with `git mv`** (keeps history):

   ```bash
   git mv docs/guides/how_to_use_navi.md          docs/guides/navi/README.md
   git mv docs/guides/HOW_TO_USE_NAVI-CLIENT.md   docs/guides/navi-client/README.md
   git mv docs/guides/HOW_TO_USE_DEKU_SWARM.md    docs/guides/deku-swarm/README.md
   git mv docs/guides/navi/extending-navi.md      docs/guides/navi/extending-navi/README.md
   git mv docs/guides/navi/samples.md             docs/guides/navi/samples/README.md
   git mv docs/guides/navi-client/samples.md      docs/guides/navi-client/samples/README.md
   ```

   Commit the moves on their own (content unchanged), so the rename is detected cleanly, then dispatch `docs`, `engine`, `docker` and `guide` in parallel: their files are disjoint.

2. **Agent files** (owned by architect):
   - `.claude/agents/docs.md`: frontmatter `description` and the "Your scope" list use the new paths (`docs/guides/navi/README.md` and `docs/guides/navi/**`, `docs/guides/navi-client/README.md` and `docs/guides/navi-client/**`, `docs/guides/deku-swarm/README.md` and `docs/guides/deku-swarm/**`); add `DOCKERHUB_DESCRIPTION_CLIENT.md`; mention the three redirect stubs at the `docs/guides/` root. Update the "keep examples consistent" convention (`docs/guides/how_to_use_navi.md` → `docs/guides/navi/README.md`). Add a convention bullet: *"Each guide is a self-contained folder under `docs/guides/<guide>/`; every folder's hub (guide or sub-guide) is its `README.md`. Links between pages of the same guide stay relative. The `docs/guides/*.md` files at the root are redirect stubs only: never link to them."*
   - `.claude/agents/architect.md`: the `docs` row of the ownership table, same path updates.
   - `.claude/agents/guide.md`: verify only. It points at `extending-navi/worked-example.md` and `testing.md`, which do not move.

3. **Verification** (after all agents finish), see [Verification](#verification).

## Shared contracts

### Path mapping

| Old path | New path |
|---|---|
| `docs/guides/how_to_use_navi.md` | `docs/guides/navi/README.md` |
| `docs/guides/HOW_TO_USE_NAVI-CLIENT.md` | `docs/guides/navi-client/README.md` |
| `docs/guides/HOW_TO_USE_DEKU_SWARM.md` | `docs/guides/deku-swarm/README.md` |
| `docs/guides/navi/extending-navi.md` | `docs/guides/navi/extending-navi/README.md` |
| `docs/guides/navi/samples.md` | `docs/guides/navi/samples/README.md` |
| `docs/guides/navi-client/samples.md` | `docs/guides/navi-client/samples/README.md` |

Every other file under `docs/guides/` keeps its path.

### Link rules

- Relative links keep being relative; anchors (`#...`) are preserved; link **text** is unchanged.
- Absolute links use the base `https://github.com/darthjee/navi/blob/main/` + the new path (e.g. `https://github.com/darthjee/navi/blob/main/docs/guides/navi/README.md`).
- No live file may link to a redirect stub.
- The 11 links that leave a guide's folder (to another guide, to `docs/agents/*`, to repo files) stay relative and are only repaired to resolve from the new location. Copying in or removing them is out of scope (follow-up issue).

### Redirect stubs (created by `docs`)

Exactly three, at the old top-level hub paths, outside the guide folders. Shape (example for Navi):

```markdown
# How to Use Navi in Your Project

This guide moved to [navi/README.md](navi/README.md).
```

Titles: reuse each old hub's H1. No stubs inside guide folders.

## Verification

Done by the architect once every agent has finished:

1. One-off link check (not committed): a short script that parses every markdown link in `docs/guides/**`, `README.md`, `DOCKERHUB_DESCRIPTION*.md`, `source/README.md`, `examples/navi-orders-extension/README.md` and `.claude/agents/*.md`, resolves each relative target from the file's directory, and fails on a missing file or missing `#anchor` (GitHub slug rules).
2. `grep -rnE "how_to_use_navi\.md|HOW_TO_USE_NAVI-CLIENT\.md|HOW_TO_USE_DEKU_SWARM\.md|extending-navi\.md|samples\.md"` outside `docs/agents/plans/`, `docs/agents/issues/` and the three stubs must return nothing.
3. Copy test: copy each of `docs/guides/navi`, `docs/guides/navi-client`, `docs/guides/deku-swarm` into an empty scratch directory and re-run the link check there; only the 11 known out-of-folder links may fail.

## Notes

- Historical files (`docs/agents/plans/**`, `docs/agents/issues/**`) are not touched.
- `docs/agents/external/HOW_TO_USE_DARTHJEE-TENT.md` + `tent/` follow the same pattern but are an upstream copy: out of scope.
- `deku-swarm/README.md` links to `docs/guides/deku-swarm/running-the-engine.md`, which does not move: no change.
- Accepted: the Docker Hub description's absolute link to `navi/extending-navi.md` returns 404 from the merge until the next release refreshes it (no stub inside guide folders by decision).
- No CI job checks markdown links; CI checks below are not affected by this change.
