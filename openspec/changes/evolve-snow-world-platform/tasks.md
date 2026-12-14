# Tasks: evolve-snow-world-platform

## 1. 実装・検証
- [ ] 1.1 OSS-01 鉄道と歩行: 列車・歩行・位置リセット → 公開都市で操作できprivate識別子を含まない（全Scenario・証跡）
- [ ] 1.2 OSS-02 ゲーム境界: 公開repoが撤回または保存を拒否 → 該当イベント由来XPを除去し保存なしでも操作可能（全Scenario・証跡）
- [ ] 1.3 OSS-03 クリーン配布: 秘密鍵、実設定、private overlay/履歴、未許諾asset、未知ファイルが混入 → リリース拒否（全Scenario・証跡）
- [ ] 1.4 OSS-04 互換性とテーマ: offline合成fixtureまたは未知schema/任意コードテーマ → 秘密なしで再現、未知schema/任意コードを拒否（全Scenario・証跡）

## 2. 完了ゲート
- [ ] 2.1 固定版OpenSpec CLI strictと独立レビュー
- [ ] 2.2 P0規範・不変条件、全要件の受入試験と公開前検査
- [ ] 2.3 P2 public-only GO、名称・ライセンス・配布範囲の所有者承認。P0-Bは不要。 所有者承認・未解決ブロッカー解消
