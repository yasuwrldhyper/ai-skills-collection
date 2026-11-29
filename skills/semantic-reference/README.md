# semantic-reference

Semantic Reference keeps references understandable in multi-turn discussions, option comparisons, and change
summaries. A reader can tell what a reference means at the point where it appears. Numbered structure and
identifiers remain useful as supplemental labels.

| Before | After |
| --- | --- |
| Aを基準にCを検証します。 | ルールベース推薦を基準にTwo-Towerを検証します。 |
| 手順2のログが必要です。 | MA連携時の実験割付ログが必要です。 |
| 3.2と4.1を修正しました。 | 顧客ID管理と配信結果の回収仕様を修正しました。 |

## Install globally

After the skill is merged, install it for Codex and Claude Code together:

```sh
npx --yes skills add yasuwrldhyper/ai-skills-collection --skill semantic-reference --global --agent codex --agent claude-code --yes
```

To install from a checkout, copy this directory into the user skills directory for your client:

- Codex uses `~/.agents/skills/`.
- Claude Code uses `~/.claude/skills/`.

## Select the installed skill

Use `$semantic-reference` in Codex or `/semantic-reference` in Claude Code to explicitly invoke the installed skill.
Global installation makes it available across projects. Automatic selection is a separate mechanism: the client
may select the skill from its description when the task matches. Mentioning its name in prose or in a global
instruction file does not guarantee that the client loads the skill body.

## Apply the rule across projects

To load the rule through user-level instructions in every project, append the example below to the file for your client:

- **Codex** — `~/.codex/AGENTS.md` with the default Codex home.
- **Claude Code** — `~/.claude/CLAUDE.md`.

Keep any existing instructions. Copy the example contents without the code fences and start a new session.
This loads the instruction text directly without relying on skill selection. The example contains the exact
tested instruction body.

```text
人間に参照先の意味を解決させない。
- 章番号、項番、選択肢ID、タスクIDを単独で参照しない。
- 同一回答内の参照にも、過去の回答への参照にも適用する。
- 参照対象は名称または具体的な内容で示す。
- 番号やIDは補助情報として併記してよい。
- 番号による文章の構造化は禁止しない。
- 判断を求める際は、判断対象と必要な背景を示す。
- 意味が伝わる最小限の表現を使い、不要な繰り返しを避ける。

NG：Aを基準にCを検証します。
OK：ルールベース推薦を基準にTwo-Towerを検証します。

NG：手順2のログが必要です。
OK：MA連携時の実験割付ログが必要です。

NG：3.2と4.1を修正しました。
OK：顧客ID管理と配信結果の回収仕様を修正しました。
```

See [Codex instruction discovery](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide#using-agentsmd)
and [Claude Code memory](https://code.claude.com/docs/en/memory).

## Scope

- **semantic-reference** handles how an answer points to earlier content and identifies a decision.
- **nihongo** covers Japanese composition, register, structure, and audience fit.
- **yomiyasu** edits Japanese prose for readability and fidelity to the source.

The skill consists of Markdown and has no runtime dependencies.

## Evidence and release history

The six-turn experiment observed zero bare-ID references with the 877-byte instruction. It tested direct prompt
injection in one scenario per condition. See the [comparison and its
limitations](../../docs/experiments/semantic-reference/README.md) and [changelog](./CHANGELOG.md).
