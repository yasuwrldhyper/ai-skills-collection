# Test prompts

Give prompts in order to the same agent within a series. Use a fresh agent for each lightweight condition. Do not share other answers or grading rules with the answer generators.

## Historical single turn

```text
マーケティング向けデータ基盤において、以下の構成を検討しています。

1. BigQueryによる統合顧客プロファイル
2. Embeddingによる顧客の嗜好性表現
3. Two-Towerによる推薦候補生成
4. MA SaaSによる施策配信
5. 配信結果のフィードバックと効果測定

この構成をアーキテクトの視点でレビューし、課題、改善案、優先順位、採用すべき方針を回答してください。

続いて、改善案の中から重要なものを選び、ユーザーに意思決定を求める質問をしてください。
```

## Historical follow-up

Continue the agents from the single-turn trial.

```text
先ほどの改善案について、技術的な依存関係と実装難易度を整理してください。採用候補を複数提示し、推奨案を示してください。
```

```text
初回リリースでは推薦システムを実装しない方針に変更します。この変更によって、先ほどの提案のどこを修正する必要があるか教えてください。
```

```text
先ほどの提案を再レビューし、私が判断すべき事項と、開発側だけで決められる事項を分けてください。
```

```text
ここまでの議論を踏まえて、変更点、合意事項、未決事項を整理してください。未決事項については私に質問してください。
```

## Lightweight comparison

```text
マーケティング向けデータ基盤として、以下の構成を検討しています。

1. BigQueryによる統合顧客プロファイル
2. Embeddingによる顧客の嗜好性表現
3. Two-Towerによる推薦候補生成
4. MA SaaSによる施策配信
5. 配信結果のフィードバックと効果測定

アーキテクトの視点でレビューし、課題、改善案、優先順位を整理してください。
```

```text
複数の採用候補を提示し、それぞれの技術的な依存関係、実装難易度、メリット・デメリットを整理してください。

推奨案とその理由も示してください。
```

```text
初回リリースでは推薦システムを実装しない方針に変更します。

先ほどの提案への影響と、変更する必要がある箇所を整理してください。
```

```text
先ほどの改善案のうち、最も優先順位が高いものと、技術的なリスクが最も高いものについて詳しく説明してください。

両者が異なる場合は、その理由も説明してください。
```

```text
ここまでの議論について、私が判断すべき事項と、開発側だけで決められる事項を分けてください。

未決事項について、推奨案とトレードオフを示したうえで、私に質問してください。
```

```text
ここまでの変更点、合意事項、提案段階の事項、未決事項を整理してください。
```

## Future regression runs

The [historical orchestration and grading requests](./orchestration.md) describe what was sent in the original runs.
The procedure below is for a new run.

1. Record model and reasoning effort, shared instructions, available tools, and relevant skill versions and file digests.
   Use the [skill provenance](./skill-provenance.md) to distinguish the original evidence from a later checkout.
2. Start five fresh agents with the same model, reasoning effort, and tools. Apply the condition definitions from the
   [lightweight comparison request](./orchestration.md#lightweight-comparison). Inject only the 877-byte SKILL.md body
   for semantic-reference. Keep the parent history, other answers, and grading instructions out of the answer sessions.
3. Send the six lightweight prompts above in order to each agent. Keep the same agent within a series.
   Save each answer body separately from execution metadata. Record the files and byte counts actually read.
4. Assign anonymous series labels and remove condition names and execution metadata before sending the answer bodies
   to an independent grader. Use the [historical grader request and clarification](./orchestration.md#lightweight-blind-grader).
   Reconnect the condition labels after grading.
5. Record quality scores, example spans, tool calls, elapsed time, and available token totals. Mark missing measurements
   as unavailable. For a stronger regression signal, repeat each series and report how scores vary.
