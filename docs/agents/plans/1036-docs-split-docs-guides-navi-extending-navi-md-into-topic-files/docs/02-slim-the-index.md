# Slim the index

Reduce `docs/guides/navi/extending-navi.md` to:
- The H1, the intro paragraph and the **Security warning** blockquote, unchanged.
- The "operator-facing walkthrough" paragraph. Keep its `../../agents/web-server.md#route-extensions` and `../../agents/frontend.md#extensions` links, because the index does not move. If #1035 has merged, retarget the web-server link to the file that now holds `Route extensions`. Change `[Testing your extension](#testing-your-extension)` to `extending-navi/testing.md`.
- `## When to use extensions`, unchanged.
- A new `## Contents` section: an ordered list linking each topic file in reading order (enabling-extensions, backend-routes, frontend-pages, worked-example, testing, deploying), each with a one-line summary that names the sections it holds. Readers who follow an old deep link such as `extending-navi.md#testing-your-extension` land on the index and find the target here.
- The existing `[← Back to How to Use Navi](../how_to_use_navi.md)` footer.

## Files to Change
- `docs/guides/navi/extending-navi.md`: cut to the index
