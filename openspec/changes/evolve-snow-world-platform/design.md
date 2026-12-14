# Design: evolve-snow-world-platform

## Context
都市をゲーム体験に発展させ、公開可能な生成エンジンをOSS化する。

## Goals / Non-Goals
- Goal: OSS-01 鉄道と歩行、OSS-02 ゲーム境界、OSS-03 クリーン配布、OSS-04 互換性とテーマ。
- Non-goal: 未承認private情報の公開・管理者承認の迂回。
- 依存: P2 GO、名称・ライセンス・配布範囲の所有者承認。

## Decisions
### OSS-01 鉄道と歩行
架空路線/時刻は公開データだけ、private依存・実活動時刻に対応させない。歩行/衝突/リセット/タッチ/軽量化/reduce-motion。

### OSS-02 ゲーム境界
XPは公開指標と上限のみ、客観的能力評価ではない。端末保存はopt-in、削除可、追跡なし。P0撤回/期限、P1公開成長、P2性能/履歴契約を継承。

### OSS-03 クリーン配布
SchneeProfileは公開schema/WorldState/renderer/CLI/データ駆動テーマのみ抽出。Private Collector実設定/allowlist/実履歴/生データ/署名鍵/Token禁止。既存repo全履歴コピー禁止。配布allowlist、package展開、全履歴、lockfile、SBOM、secret/canary、asset/font/modelライセンス/帰属検証。名称/ライセンス/配布先/範囲は所有者承認、release digestと独立レビュー。

### OSS-04 互換性とテーマ
CLIはoffline fixtureで再現、schema移行、未知schema拒否。明示許可public APIのみ通信。テーマはデータ駆動、任意コードpluginは別Change。

## Risks / Trade-offs
未検証の性能・費用・権限は仮説。撤回・期限・visibility不明時の停止は旧版維持に優先。公開済み情報の完全回収を保証しない。

## Verification / Rollout
要件IDとfixture/実CI証跡を紐付ける。仕様PRのready/merge前に固定版OpenSpec CLI strictと独立レビュー。依存GOと所有者承認が本番公開条件。