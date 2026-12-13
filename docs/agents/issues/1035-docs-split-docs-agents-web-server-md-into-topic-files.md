# Issue: Split docs/agents/web-server.md

## Description
Split `docs/agents/web-server.md` (630 lines) into a slim index plus topic files under `docs/agents/web-server/`, following the same layout as `docs/agents/architecture.md` + `docs/agents/architecture/` and `docs/agents/flow.md` + `docs/agents/flow/`. Docs over 300 lines cost a lot of tokens to load, and agents usually need only one topic.

## Problem
The file covers several mostly separate topics: source layout, the full route catalogue (with request/response details for each JSON endpoint), route/frontend extensions, the token-secured `/api` namespace, serialization, error handling and server configuration (menu, `emit.size`, `extraction.size`). An agent that only needs, say, the `/api` contract has to load all 630 lines.

## Expected Behavior
- `docs/agents/web-server.md` becomes an index: a short intro plus a `| Topic | Description |` table linking into `docs/agents/web-server/`, the same shape as `docs/agents/architecture.md`.
- No resulting file is over 300 lines.
- Content moves without being rewritten. Only links and headings change as needed.
- Every relative link in the index and in the new files points to a file that exists.

## Solution

### Proposed split
Current section sizes: Source layout 53, Routes 212, Route extensions 112, `/api` namespace 79, Serialization 36, Error handling 4, Configuration 130 lines. Every topic file stays under 300 lines without splitting further.

- `web-server/source-layout.md`: `## Source layout`
- `web-server/routes.md`: `## Routes` and its `###` endpoint subsections (`/engine/start`, `/menu.json`, `/memory/*.json`, `/emissions.json`, `/extractions.json`)
- `web-server/extensions.md`: `## Route extensions` (mounted layout, module contract, error handling, collisions, security posture, lifetime, compose example, frontend extensions)
- `web-server/api-namespace.md`: `## /api namespace` (`POST /api/config`, `/api/engine/start`, `/api/engine/stop`)
- `web-server/serialization.md`: `## Serialization` and `## Error handling`
- `web-server/configuration.md`: `## Configuration`, menu configuration, `emit.size`, `extraction.size`

### Inbound links to update
Links to the whole file can stay as they are, since they will land on the index. Links with anchors must point to the new files:
- `#api-namespace`: `.claude/agents/navi-client.md`, `docs/agents/client-node.md`, `docs/guides/navi-client/library-usage.md`, `docs/guides/navi-client/reference.md` (absolute GitHub URL), `clients/node/README.md` (absolute GitHub URL, 2 occurrences)
- `#configuration`, `#enginestart-request-and-response`: `docs/agents/flow/lifecycle.md`
- `#route-extensions`: `docs/guides/navi/extending-navi.md`
- Check the links without anchors too (`docs/agents/architecture/source-layout.md`, `docs/agents/deku-swarm.md`, `docs/agents/frontend.md`, `docs/guides/navi/reference.md`) and point them at a specific topic file where that reads better.
- The `AGENTS.md` and `.claude/agents/architect.md` doc tables keep linking to the index. No agent scope list needs to change.

### Ownership
`docs/agents/` is agent-facing architecture docs, so the `architect` agent owns this work (the `docs` agent covers only user-facing guides).

## Benefits
- Agents load less text when they need only one part of the web server docs.
- The layout matches the other split agent docs (`architecture/`, `flow/`).

