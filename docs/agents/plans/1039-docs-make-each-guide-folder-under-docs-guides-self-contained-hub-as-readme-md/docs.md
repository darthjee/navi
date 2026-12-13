# Docs Plan: Docs: make each guide folder under docs/guides self-contained (hub as README.md)

Main plan: [plan.md](plan.md)

## Shared contracts

- The six files are **already moved** by the architect (`git mv`) before this agent starts: edit them at their new paths. See the path mapping in [plan.md](plan.md#path-mapping).
- Link rules and the redirect-stub shape: [plan.md](plan.md#link-rules), [plan.md](plan.md#redirect-stubs-created-by-docs).

## Steps

- [01 — Navi guide links](docs/01-navi-guide-links.md)
- [02 — navi-client guide links](docs/02-navi-client-guide-links.md)
- [03 — deku-swarm guide links](docs/03-deku-swarm-guide-links.md)
- [04 — Redirect stubs](docs/04-redirect-stubs.md)
- [05 — Root docs and Docker Hub descriptions](docs/05-root-docs.md)

## Notes

- Do not touch `docs/agents/*`, `.claude/agents/*` (architect), `source/README.md` (engine), `examples/` (guide), `docker-compose.yml` / `dockerfiles/` (docker).
- Only link targets change. Keep link text, wording and structure as they are.
