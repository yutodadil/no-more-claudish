# no-more-claudish

Two skills for clear AI writing in the reader's language. They address awkward paraphrases of familiar terms and details that bury what the reader needs.

[日本語](README.md)

- [`no-more-claudish`](.agents/skills/no-more-claudish/SKILL.md): Use while drafting replies, reports, and documents.
- [`fix-claudish`](.agents/skills/fix-claudish/SKILL.md): Invoke manually to review or revise specified text. It does not translate by default.

Keep decisions, required steps, and meaningful caveats in the main text. Put reference-only details where readers can find them when needed. See [examples](examples/multilingual.md).

**Codex:** Place the skill directories in the project's `.agents/skills/` or your `~/.agents/skills/`. For a read-only pass, use `$fix-claudish README.md; flag issues without editing`.

**Claude Code:** Place the directories in `.claude/skills/`. Add `disable-model-invocation: true` to the frontmatter of the copied `fix-claudish/SKILL.md`, then invoke `/fix-claudish README.md`.
