# railway-system

## ADDED Requirements

### Requirement: RAIL-01 路線と駅
システム SHALL 公開区画から決定論的な架空路線と駅を生成する。

#### Scenario: RAIL-01 路線と駅の検証
- **WHEN** 同じbaseを再生成
- **THEN** 同一路線、private依存を含まない

### Requirement: RAIL-02 運行と乗車
システム SHALL 上限付き運行、停車、乗車/降車とリセットを実装する。

#### Scenario: RAIL-02 運行と乗車の検証
- **WHEN** タブ復帰、駅削除または車両競合
- **THEN** 安全な再開/リセット、無制限な車両増加なし

### Requirement: RAIL-03 代替と性能
システム SHALL 軽量モードと駅リストを提供し性能基準を再測定する。

#### Scenario: RAIL-03 代替と性能の検証
- **WHEN** 描画が重い/利用不可
- **THEN** 列車演出を縮退し駅情報を維持
