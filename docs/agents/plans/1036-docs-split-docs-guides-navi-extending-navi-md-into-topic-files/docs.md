# Docs Plan: Docs: split docs/guides/navi/extending-navi.md into topic files

Main plan: [plan.md](plan.md)

## Overview
Turn `docs/guides/navi/extending-navi.md` into an index and move its sections into six topic files under `docs/guides/navi/extending-navi/`. Rewrite every link the move breaks, and update the agent configs and contributor docs that point at the old single file.

## Context
- The guide is 479 lines. Headings: `## When to use extensions` (l.9), `## Enabling extensions` (l.13), `## Folder layout` (l.42), `## A backend route` (l.59), `## A frontend page` (l.101), `## A menu entry` (l.192), `## Worked example` (l.213), `## Testing your extension` (l.314), `## Baking the extension into a derived image` (l.443), `## Reload limitation` (l.465), `## Upgrading the base image` (l.469).
- The `extension_tests` `docker-compose.yml` snippet appears twice, at about lines 289–302 (worked example) and 402–415 (testing). The full copy stays in `testing.md`.
- The user agreed that each topic file ends with `[← Back to Extending Navi](../extending-navi.md)` and that the index keeps `[← Back to How to Use Navi](../how_to_use_navi.md)`.
- Issue #1035 (splitting `docs/agents/web-server.md`) is still open. Point the `#route-extensions` link at whichever file holds that section at merge time.

## Steps

- [01 — Create the topic files](docs/01-create-topic-files.md)
- [02 — Slim the index](docs/02-slim-the-index.md)
- [03 — Update inbound links in user docs](docs/03-update-inbound-links.md)
- [04 — Update agent configs and contributor docs (architect)](docs/04-update-agent-configs.md)

## Notes
- Step 04 edits `.claude/agents/docs.md`, `.claude/agents/guide.md` and `docs/agents/spec-support.md`. The `docs` agent's scope excludes these files, so the architect applies that step itself.
- Two code comments point at the guide: `docker-compose.yml:26` and `dockerfiles/navi-hey-test/entrypoint.sh:4`. Both still resolve to the index, so they are left unchanged to keep this a docs-only change.
- No CI job checks markdown or links. Check links by hand: for each new or changed file, resolve every relative link and confirm the target file exists, and that the heading for each anchor exists.
- Move the content verbatim apart from link fixes and the snippet dedup. `.claude/agents/guide.md` requires the guide's snippets to stay byte-aligned with `examples/navi-orders-extension/`.
