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

Use `$semantic-reference` in Codex or `/semantic-reference` in Claude Code to explicitly invoke the installed
skill. Global installation makes the skill available across projects. Clients can also select it based on its
description. For a rule that must apply to every response, place the instruction in the client's always-loaded
instructions (Codex `AGENTS.md` or Claude Code `CLAUDE.md`).

## Scope

- **semantic-reference** handles how an answer points to earlier content and identifies a decision.
- **nihongo** covers Japanese composition, register, structure, and audience fit.
- **yomiyasu** edits Japanese prose for readability and fidelity to the source.

The skill consists of Markdown and has no runtime dependencies.

## Evidence and release history

The six-turn experiment observed zero bare-ID references with the 877-byte instruction. It tested direct prompt
injection in one scenario per condition. See the [comparison and its
limitations](../../docs/experiments/semantic-reference/README.md) and [changelog](./CHANGELOG.md).
