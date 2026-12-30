# walking-gameplay

## ADDED Requirements

### Requirement: GAME-01 歩行
システム SHALL カメラ切替・衝突・範囲制約・リセットを提供する。

#### Scenario: GAME-01 歩行の検証
- **WHEN** 落下、範囲外または施設撤回
- **THEN** 安全なspawnに戻る

### Requirement: GAME-02 実績と保存
システム SHALL 公開指標のみの実績と任意local進捗を提供し、外部追跡を禁止する。

#### Scenario: GAME-02 実績と保存の検証
- **WHEN** 保存拒否/削除または公開repo撤回
- **THEN** 保存なしで利用、削除・XP再計算

### Requirement: GAME-03 フォトモード
システム SHALL public-only sceneの画像を端末内で生成する。

#### Scenario: GAME-03 フォトモードの検証
- **WHEN** private overlayが有効
- **THEN** 撮影には含めず外部送信しない
