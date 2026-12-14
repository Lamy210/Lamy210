# Tasks: build-living-snow-world

## 1. 実装・検証
- [ ] 1.1 WORLD-01 多角的言語分析: 正常空repoと欠損repoを含むfixture → 正常空と欠損を区別し、欠損時は新規集計を公開しない（全Scenario・証跡）
- [ ] 1.2 WORLD-02 技術採用と非信頼入力: 重複Manifestや悪意ある公開metadataを取得 → 採用数は1、原文/内部パス/任意実行/外部通信なし（全Scenario・証跡）
- [ ] 1.3 WORLD-03 決定論的状態: 同じイベント集合を異なる順序で入力または全再構築 → 同一canonical state/digestとなる（全Scenario・証跡）
- [ ] 1.4 WORLD-04 公開成長と撤回: merge/commitの重複やbot、visibility不明が発生 → 重複加算せず、撤回対象のledger・派生物を除去し再計算する（全Scenario・証跡）
- [ ] 1.5 WORLD-05 READMEと安全なSVG: GitHub実表示、アニメーション非対応、危険SVGを検査 → 静止でも閲覧可能、未検査/危険な画像は公開しない（全Scenario・証跡）
- [ ] 1.6 WORLD-06 CIと公開Writer: 旧CIとCoordinatorが競合または外部更新結果不明 → 旧Writerをフェンスし、最新Authority照合まで新規private公開を停止する（全Scenario・証跡）

## 2. 完了ゲート
- [ ] 2.1 固定版OpenSpec CLI strictと独立レビュー
- [ ] 2.2 P0規範・不変条件、全要件の受入試験と公開前検査
- [ ] 2.3 P1-A public-onlyはP0-A Foundation GO後。P1-B private統合はP1-A GOかつP0-B release confirmed後。 所有者承認・未解決ブロッカー解消
