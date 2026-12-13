# Update agent configs and contributor docs (architect)

These files are outside the `docs` agent's scope. The architect applies them.

- `.claude/agents/docs.md`: in the frontmatter `description` and in the `## Your scope` bullet `docs/guides/navi/*.md`, add the new subfolder, for example `docs/guides/navi/*.md (including docs/guides/navi/extending-navi/*.md)`.
- `.claude/agents/guide.md` (~l.44–46): the convention "Keep the worked example byte-aligned with `docs/guides/navi/extending-navi.md`" becomes `docs/guides/navi/extending-navi/worked-example.md` and `docs/guides/navi/extending-navi/testing.md`.
- `docs/agents/spec-support.md:61`: the link `[extending Navi](../guides/navi/extending-navi.md)` is about the `navi-hey/testing` contract. Retarget it to `../guides/navi/extending-navi/testing.md`.

## Files to Change
- `.claude/agents/docs.md`: scope covers the new subfolder
- `.claude/agents/guide.md`: byte-alignment target files
- `docs/agents/spec-support.md`: deep link to testing.md
