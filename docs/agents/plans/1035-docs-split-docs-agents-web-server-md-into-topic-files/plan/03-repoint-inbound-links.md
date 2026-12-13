# Repoint inbound anchored links

Links to the whole of `web-server.md` (no anchor) stay as they are: they land on the index. Repoint every link that has an anchor:

- `#api-namespace` → `web-server/api-namespace.md`
  - `.claude/agents/navi-client.md:23`: `../../docs/agents/web-server/api-namespace.md`
  - `docs/agents/client-node.md:3`: `web-server/api-namespace.md`
  - `docs/guides/navi-client/library-usage.md:40`: `../../agents/web-server/api-namespace.md`
  - `docs/guides/navi-client/reference.md:13`: `https://github.com/darthjee/navi/blob/main/docs/agents/web-server/api-namespace.md`
  - `clients/node/README.md:63` and `:86`: same absolute URL as above
- `docs/agents/flow/lifecycle.md:23`: `../web-server.md#enginestart-request-and-response` → `../web-server/routes.md#enginestart-request-and-response`
- `docs/agents/flow/lifecycle.md:25`: `../web-server.md#configuration` → `../web-server/configuration.md`
- `docs/guides/navi/extending-navi.md:7`: `../../agents/web-server.md#route-extensions` → `../../agents/web-server/extensions.md`

Absolute GitHub URLs (`clients/node/README.md`, `docs/guides/navi-client/reference.md`) only resolve once this lands on `main`. That is expected.

After editing, check that `grep -rn "web-server.md#" --include=*.md . | grep -v 'docs/agents/issues/\|docs/agents/plans/'` returns nothing.

## Files to Change
- `.claude/agents/navi-client.md`: `/api` link
- `docs/agents/client-node.md`: `/api` link
- `docs/agents/flow/lifecycle.md`: two links
- `docs/guides/navi-client/library-usage.md`: `/api` link
- `docs/guides/navi-client/reference.md`: `/api` link (absolute URL)
- `docs/guides/navi/extending-navi.md`: route-extensions link
- `clients/node/README.md`: two `/api` links (absolute URLs)
