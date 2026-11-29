---
name: semantic-reference
description: Use when referring to earlier sections, steps, options, tasks, or decisions in a review, comparison, change summary, or multi-turn conversation. Name the referenced item alongside any identifier so readers can understand it without looking it up.
license: MIT
metadata:
  version: "0.1.0"
---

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