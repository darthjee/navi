# Plan: Docs: split docs/agents/web-server.md into topic files

Issue: [1035-docs-split-docs-agents-web-server-md-into-topic-files.md](../../issues/1035-docs-split-docs-agents-web-server-md-into-topic-files.md)

## Overview
Move the seven `##` sections of `docs/agents/web-server.md` (630 lines) into six topic files under `docs/agents/web-server/`. Turn `web-server.md` into a short index (intro plus a `| Topic | Description |` table) shaped like `docs/agents/architecture.md` and `docs/agents/flow.md`. Repoint every inbound and in-file link that uses an anchor, so no link breaks.

## Context
- Current section sizes: Source layout 53, Routes 212, Route extensions 112, `/api` namespace 79, Serialization 36, Error handling 4, Configuration 130 lines. Every topic file stays under 300 lines.
- Content moves without being rewritten. Each moved `##` section becomes the file's `#` title and its `###` subsections become `##`, the same as `docs/agents/flow/*.md`.
- `web-server.md` has no outbound relative links (only in-page `#anchor` links and absolute URLs), so moving it one directory deeper changes no outbound paths.
- Ownership: the `docs/agents/` agent docs belong to the `architect`. The few inbound-link edits in the `docs` and `navi-client` agents' files are single-line URL changes, so the architect makes them too. No specialist split is needed.

## Steps

- [01 — Create the topic files](plan/01-create-topic-files.md)
- [02 — Turn web-server.md into an index](plan/02-rewrite-index.md)
- [03 — Repoint inbound anchored links](plan/03-repoint-inbound-links.md)

## Notes
- No CI job lints Markdown or checks links (`.circleci/config.yml` has none). Check by hand: after the change, `grep -rn "web-server.md#" --include=*.md . | grep -v 'docs/agents/issues/\|docs/agents/plans/'` must return nothing, and every relative link in `docs/agents/web-server.md` and `docs/agents/web-server/*.md` must resolve to an existing file and heading.
- Heading anchors change level but keep their text, so `#api-namespace` keeps its slug: `api-namespace.md` has `# \`/api\` namespace`, which still produces the `api-namespace` slug.
- Issue #1036 (splitting `extending-navi.md`) also touches the `#route-extensions` link. Whichever issue lands second must re-check that link.
- Leave `docs/agents/issues/` and `docs/agents/plans/` untouched, even though they mention `web-server.md` anchors (historical records).
