# no-more-claudish

AIの返答や成果物を、読み手が「何をしたか」「どう確かめたか」まで追える日本語にするためのSkillです。ここでの *Claudish* は、AIが定着した用語を不自然に言い換えたり、抽象的な言葉で具体的な作業を見えにくくしたりする書き方を指します。特定のモデルだけを対象にしません。

| Skill | 使いどころ |
| --- | --- |
| [`no-more-claudish`](.agents/skills/no-more-claudish/SKILL.md) | 常用。返答、日次報告、README、PR説明、UI文言などを書くときに、不自然な言い換えを防ぐ。 |
| [`fix-claudish`](.agents/skills/fix-claudish/SKILL.md) | 手動呼び出し。指定した既存の成果物だけを見直し、意味と挙動を変えずに直す。 |

たとえば、リリースを指す「番 2.4.1」は「バージョン 2.4.1」か「v2.4.1」にします。一方、「第3番」「受付番号 42」など、本当に番号を示す表現はそのままです。用語を平たくするために、識別子や実際のUIラベルまで言い換える必要はありません。

## 使い方

- **Codex:** このリポジトリでは `.agents/skills/` から読み込みます。別のリポジトリでも使うなら、使いたいSkillのディレクトリをそのリポジトリの `.agents/skills/`、またはユーザーの `~/.agents/skills/` に配置します。常用を明示したい場合は、対象リポジトリの `AGENTS.md` で「日本語を書く・直すときは no-more-claudish を使う」と指定します。
- **修正の例:** Codexでは `$fix-claudish README.md の日本語を校正。まず指摘だけ`、編集まで頼むなら `$fix-claudish README.md を修正`。対象を指定せずに全ファイルを置換するSkillではありません。
- **Claude Code:** Skillディレクトリをプロジェクトの `.claude/skills/` に配置します。手動用を自動選択させないため、コピーした `fix-claudish/SKILL.md` の先頭のYAMLに `disable-model-invocation: true` を加え、`/fix-claudish README.md` で呼び出します。Codex用の自動呼び出し設定はClaude Codeには適用されません。

## 見つけた表現を追加する

[用例集](examples/ja.md) に「原文 → 修正案」「どこで使われたか」「なぜ直すか」「直さない例」を残します。置換辞書としてではなく、文脈ごとの判断例として育てます。繰り返し出る型だけをSkill本文に反映します。引用・個人情報を含む実例は転載せず、必要最小限の架空例に置き換えます。

## 背景

[OpenAIの研究](https://openai.com/index/human-oversight-of-ai-research/)は、研究者でもエージェントが下した判断を把握しにくい場面があると報告しています。文章の癖が原因だと示した研究ではありません。このプロジェクトでは、表記を自然にすることに加え、結果に影響した判断と未確認事項を読み手が見つけられる書き方を扱います。

参考: [Agent Skills形式](https://agentskills.io/specification) · [Codex](https://learn.chatgpt.com/docs/build-skills) · [Claude Code](https://code.claude.com/docs/en/skills) · [ライセンス](LICENSE)
