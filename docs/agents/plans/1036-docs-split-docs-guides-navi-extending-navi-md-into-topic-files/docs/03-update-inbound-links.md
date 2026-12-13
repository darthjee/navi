# Update inbound links in user docs

All inbound links target the file without an anchor, so they keep working. Retarget only the ones that read better pointing at a topic file:
- `docs/guides/navi/configuring-the-menu.md` (~l.187, "Pointing at an extension route"): keep `[extensions mechanism](extending-navi.md)`, and add a pointer to `extending-navi/frontend-pages.md#a-menu-entry` for the menu-entry specifics.
- `docs/guides/navi/option-e-development-image.md` (~l.47): this sentence lists topics ("enabling extensions, folder layout, backend routes, frontend pages, menu entries"). Keep the index link, and optionally link each listed topic to its file.
- Leave these unchanged; they introduce the whole feature, so the index is the right target: `README.md:106`, `DOCKERHUB_DESCRIPTION.md:65` (absolute GitHub URL), `docs/guides/how_to_use_navi.md:34`.

`examples/navi-orders-extension/README.md:10` (owned by `guide`) also stays pointed at the index, so no change is needed.

## Files to Change
- `docs/guides/navi/configuring-the-menu.md`: add a menu-entry deep link
- `docs/guides/navi/option-e-development-image.md`: optional per-topic links
