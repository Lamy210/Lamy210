# Design: evolve-snow-world-platform

## Context
公開都市にゲーム要素と再利用可能なOSSエンジンを追加する。

## Goals / Non-Goals
- 依存: P2 public-only GO、名称・ライセンス・配布範囲の所有者承認。P0-Bは不要。
- SEC-01〜12とINV-01〜12を共通規範とする。公開制御の矛盾時はP0 specを優先、旧public inbox方式は廃止。

## Decisions
### OSS-01 鉄道と歩行
架空路線、時刻、衝突、タッチ/軽量化/reduce-motion。private overlayはゲーム入力不可。

### OSS-02 ゲーム境界
WORLD-04の公開event ledgerのみからXPを計算、能力評価ではない。local進捗はopt-in、schema/version付き。旧base digestを検出したらXP再計算、削除対象のキャッシュ/ローカル参照を除去、古い保存データを再公開しない。

### OSS-03 クリーン配布
SchneeProfileは公開schema/WorldState/renderer/CLI/データ駆動テーマのみ。実allowlist/実履歴/署名鍵/Token/生データ/実envelope禁止。既存repo全履歴コピー禁止、配布allowlist、package展開、履歴、lockfile、SBOM、資産ライセンス、release digest、独立レビュー。

### OSS-04 互換性とテーマ
offline再現、データ駆動テーマのみ、明示許可公開API、任意コードpluginは別Change。

## Risks / Trade-offs
外部サービスの即時/完全撤回は保証しない。未確認の費用/性能/権限は実測と所有者承認。旧版維持より撤回を優先。

## Verification / Rollout
要件ID・Scenario・INVの証跡を対応付ける。固定版OpenSpec CLI strictと独立レビューを仕様merge前に実施。依存GOと所有者承認が本番条件。
