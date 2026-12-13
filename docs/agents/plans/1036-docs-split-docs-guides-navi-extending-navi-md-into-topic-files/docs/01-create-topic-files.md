# Create the topic files

Create `docs/guides/navi/extending-navi/` and move the sections into it. Each file opens with an H1 title, then the moved sections, keeping their `##` headings so the anchors stay stable. Each file ends with `[← Back to Extending Navi](../extending-navi.md)`.

| File | Sections moved | ~Lines |
| --- | --- | --- |
| `enabling-extensions.md` | `## Enabling extensions`, `## Folder layout` | 46 |
| `backend-routes.md` | `## A backend route` | 42 |
| `frontend-pages.md` | `## A frontend page`, `## A menu entry` | 112 |
| `worked-example.md` | `## Worked example` | 85 |
| `testing.md` | `## Testing your extension` | 129 |
| `deploying.md` | `## Baking the extension into a derived image`, `## Reload limitation`, `## Upgrading the base image` | 36 |

Link rewrites inside the moved text:
- Repo-relative paths gain one `../`. For example, `../../../examples/navi-orders-extension/package.json` becomes `../../../../examples/...`, and `../../../frontend/package.json` and `../../../dockerfiles/navi_hey_extension_example/Dockerfile` change the same way.
- Same-file anchors become cross-file links: `#enabling-extensions` → `enabling-extensions.md#enabling-extensions`, `#a-backend-route` → `backend-routes.md#a-backend-route`, `#a-frontend-page` → `frontend-pages.md#a-frontend-page`, `#testing-your-extension` → `testing.md#testing-your-extension`, `#upgrading-the-base-image` → `deploying.md#upgrading-the-base-image`. Keep the bare anchor when the target section is in the same topic file, for example the testing and upgrading links inside `deploying.md`.

Snippet dedup in `worked-example.md`: replace the fenced `docker-compose.yml` block and its "reads identically to:" lead-in with one sentence. It should say the checked-in file runs the test suite, not a server, and is the `extension_tests` service shown in full in [Testing your extension](testing.md#testing-your-extension). Keep the `docker-compose.yml` snippet in `testing.md` exactly as it is.

## Files to Change
- `docs/guides/navi/extending-navi/enabling-extensions.md`: new
- `docs/guides/navi/extending-navi/backend-routes.md`: new
- `docs/guides/navi/extending-navi/frontend-pages.md`: new
- `docs/guides/navi/extending-navi/worked-example.md`: new; the compose snippet is replaced by a link
- `docs/guides/navi/extending-navi/testing.md`: new; the only full copy of the compose snippet
- `docs/guides/navi/extending-navi/deploying.md`: new
