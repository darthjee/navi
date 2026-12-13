# Issue: Split docs/guides/navi/extending-navi.md

## Description
Split `docs/guides/navi/extending-navi.md` (479 lines) into a slim index plus topic files, so no file is over 300 lines. Use the index + subfolder layout already used for other docs (for example `docs/guides/how_to_use_navi.md` → `docs/guides/navi/`).

## Problem
This one user-facing guide covers enabling extensions, folder layout, backend routes, frontend pages, menu entries, a long worked example, testing, baking extensions into a derived image, and upgrade/reload notes. Readers (people and AI agents) who need only one of these, such as testing, still have to load the whole file. The worked example and the testing section also both include the same `docker-compose.yml` snippet for `extension_tests`.

## Expected Behavior
- `docs/guides/navi/extending-navi.md` stays at its current path as the index: the intro, `## When to use extensions`, and a table of contents linking to the topic files. Keeping the path means the many external links to it keep working.
- Topic files live under `docs/guides/navi/extending-navi/`.
- No resulting file is over 300 lines.
- The duplicated `extension_tests` `docker-compose.yml` snippet appears in full only in `testing.md`. `worked-example.md` says the checked-in file reads identically to that snippet and links to it.
- Every same-file anchor link in the current guide (`#a-backend-route`, `#a-frontend-page`, `#enabling-extensions`, `#testing-your-extension`, `#upgrading-the-base-image`, …) is rewritten to point to the topic file that now holds the section (for example `testing.md`, `deploying.md#upgrading-the-base-image`).
- Every relative link in the index and the new files points to a file that exists, including links that are now one directory deeper (for example `../../agents/web-server.md#route-extensions` becomes `../../../agents/...`, and `../../../frontend/package.json` becomes `../../../../frontend/package.json`). Issue #1035 (splitting `docs/agents/web-server.md`) is still open. Point the route-extensions link at whichever file holds that section when this change is merged.
- Each topic file ends with a `[← Back to Extending Navi](../extending-navi.md)` footer. The index keeps its existing `[← Back to How to Use Navi](../how_to_use_navi.md)` footer.

## Solution

### Proposed split (adjust at planning time)
Approximate sizes are in parentheses.
- `extending-navi/enabling-extensions.md`: `## Enabling extensions` and `## Folder layout` (~46 lines)
- `extending-navi/backend-routes.md`: `## A backend route` (~42 lines)
- `extending-navi/frontend-pages.md`: `## A frontend page` and `## A menu entry` (~112 lines)
- `extending-navi/worked-example.md`: `## Worked example`, with the compose snippet replaced by a link to `testing.md` (~85 lines)
- `extending-navi/testing.md`: `## Testing your extension`, the single full copy of the compose snippet (~129 lines)
- `extending-navi/deploying.md`: `## Baking the extension into a derived image`, `## Reload limitation`, `## Upgrading the base image` (~36 lines)

### Inbound links
Links to the file itself keep resolving to the index: `README.md`, `DOCKERHUB_DESCRIPTION.md` (absolute URL), `docs/guides/how_to_use_navi.md`, `docs/guides/navi/configuring-the-menu.md`, `docs/guides/navi/option-e-development-image.md`, `docs/agents/spec-support.md` and `examples/navi-orders-extension/README.md`. Check each one for links with anchors, or for spots where linking straight to a topic file reads better. For example, `docs/agents/spec-support.md` is about the `navi-hey/testing` contract and fits `testing.md` better.

### Agent configuration
- `.claude/agents/docs.md` lists `docs/guides/navi/*.md` in its description and in its scope list. Extend both so they also cover `docs/guides/navi/extending-navi/*.md`.
- `.claude/agents/guide.md` (around line 45) names `docs/guides/navi/extending-navi.md` as the place that holds the guide's snippets. Update it to point to the topic files, mainly `extending-navi/worked-example.md` and `extending-navi/testing.md`.

## Benefits
- Readers load less text when they need only one part of the extension guide.
- The duplicated compose snippet is gone.
- The guide follows the project's under-300-lines convention for docs.
