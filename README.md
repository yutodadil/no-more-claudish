# no-more-claudish

AIの文章を、読み手が必要な情報をすぐ見つけられる形に整えるSkillです。定着した用語の不自然な言い換え（Claudish）と、重要な情報を埋もれさせる情報過多を扱います。

[English guide](README.en.md)

| Skill | 使いどころ |
| --- | --- |
| [`no-more-claudish`](.agents/skills/no-more-claudish/SKILL.md) | 常用。返答や報告を書くときに、読み手の言語で要点を先に伝える。 |
| [`fix-claudish`](.agents/skills/fix-claudish/SKILL.md) | 手動。指定された成果物だけを点検・修正する。 |

読み手が判断するのに必要な条件は本文に残し、参照用の詳細は必要な人がたどれる場所に置きます。たとえば、READMEには公開前に必要な設定を、運用ガイドには上限値の一覧を置きます。日本語専用ではなく、依頼や成果物の言語に合わせます。指定がなければ翻訳しません。

## 使い方

- **Codex:** このリポジトリでは `.agents/skills/` から読み込みます。他でも使うなら、Skillディレクトリをプロジェクトの `.agents/skills/` または `~/.agents/skills/` に置きます。手動で点検する例: `$fix-claudish README.md を点検。指摘のみ`。
- **Claude Code:** Skillディレクトリを `.claude/skills/` に置きます。手動用の `fix-claudish/SKILL.md` の先頭のYAMLに `disable-model-invocation: true` を加え、`/fix-claudish README.md` で呼び出します。

[日本語の用例](examples/ja.md)・[英語とスペイン語の用例](examples/multilingual.md)。追加するときは、原文、修正案、読み手と用途、直さない条件を記録します。実例に個人情報や非公開情報がある場合は、架空例に置き換えます。

[OpenAIの研究](https://openai.com/index/human-oversight-of-ai-research/)では、研究者でもAIがどんな判断をしたか把握しにくい場面がありました。AIの報告を読む人が、何をしたのかや判断の理由を見つけやすくするために、このSkillを作りました。

[Agent Skills形式](https://agentskills.io/specification) · [Codex](https://learn.chatgpt.com/docs/build-skills) · [Claude Code](https://code.claude.com/docs/en/skills) · [ライセンス](LICENSE)
