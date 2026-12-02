# UiPathで作る 保険金請求・一次審査エージェント

[English](https://github.com/meganworks/uipath-claims-agent-case-study/blob/main/README.md)

**UiPath Agent Builder**（Studio Web）で構築した、傷害保険の保険金請求を架空の約款10条に照らして一次判定し、判断が必要な案件を人間の審査担当者に回すAIエージェントです。

> 本リポジトリのデータはすべて架空です。保険会社・約款・人物・請求はデモ用に作成したものです。

## 解決したい課題

損保の保険金審査では、書類はそろっているか、事故日は保険期間内か、支払額はいくらか、といった定型的な確認に多くの時間がかかります。一方で、免責の可能性、高額請求、重複請求など本当に判断が必要な案件も、同じ担当者の時間を取り合っています。

## エージェントの機能

請求書と診断書の内容を読み取り、一次判定を構造化して返します。

| 判定 | 意味 | 次の工程 |
|---|---|---|
| **支払対象** | すべての要件を満たす | 担当者が支払額を確認 |
| **要確認** | 免責・疾病・高額・重複の可能性、または情報が曖昧 | 担当者が判断 |
| **書類不備** | 診断書の必須項目が未記載 | 請求者へ差し戻し |

すべての判定に**支払見込額・根拠条文・判定理由**を付けるため、担当者はすぐに検証できます。

**Human-in-the-loopを前提とした設計**：エージェントは不支払を決めません。支払対象外の可能性がある案件は、理由を添えて人間に回します。

## テスト結果

2026年12月2日、架空の請求4件でテスト。**4件すべてで期待どおりの判定**でした。

| ID | シナリオ | エージェントの判定 |
|---|---|---|
| C001 | 通院8日 | 支払対象・24,000円 |
| C004 | 飲酒運転中の負傷 | 要確認（第6条：免責） |
| C005 | インフルエンザ（疾病） | 要確認（第10条：疾病） |
| C006 | 診断書の記入漏れ | 書類不備（未記載4項目を特定） |

出力の原文と既知の課題：[results/test_results.md](https://github.com/meganworks/uipath-claims-agent-case-study/blob/main/results/test_results.md)

## 構成

- **プラットフォーム**：UiPath Automation Cloud（Community版）、Studio Web、自律型エージェント
- **判定ルール**：架空の傷害保険約款10条をシステムプロンプトに定義（[agent/system_prompt.md](https://github.com/meganworks/uipath-claims-agent-case-study/blob/main/agent/system_prompt.md)）
- **入出力**：[agent/io_schema.md](https://github.com/meganworks/uipath-claims-agent-case-study/blob/main/agent/io_schema.md)
- **テストデータ**：[data/](https://github.com/meganworks/uipath-claims-agent-case-study/tree/main/data)（請求書PDF、テキスト版、期待結果）

## 学んだこと

- **確認の順序が重要**：書類の完全性→免責・支払対象→支払額の計算の順に確認させ、審査担当者の思考の流れに合わせました。詳細は[docs/decision_log.md](https://github.com/meganworks/uipath-claims-agent-case-study/blob/main/docs/decision_log.md)。
- **証拠から切り分け、時間を区切る**：プロンプト内の参照の問題でPDF入力が機能しなかったため、1つずつ変数を変えて原因を特定し、期限を守るためテキスト入力に切り替えました。詳細は[docs/troubleshooting.md](https://github.com/meganworks/uipath-claims-agent-case-study/blob/main/docs/troubleshooting.md)。

## 今後の拡張

- [ ] PDF入力の再有効化（Analyze Files／IXP）
- [ ] 判定名の固定（出力の列挙型化）
- [ ] 「要確認」案件のAction Centerタスク化
- [ ] Maestroで受付→判定→人間の承認→通知を連結
- [ ] Cartographerで現行の審査業務を文書化
- [ ] 6件すべてを網羅する評価セットの作成

## 作成者

meganworks（ポートフォリオ用・非商用）
