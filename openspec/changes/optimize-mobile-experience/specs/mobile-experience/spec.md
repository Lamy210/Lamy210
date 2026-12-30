# mobile-experience

## ADDED Requirements

### Requirement: MOB-01 低負荷と代替
システム SHALL 描画負荷を段階調整し、WebGL不可/context loss時に代替表示を提供する。

#### Scenario: MOB-01 低負荷と代替の検証
- **WHEN** 低性能端末やcontext loss
- **THEN** 操作不能にせず情報表示へ切替

### Requirement: MOB-02 操作とアクセシビリティ
システム SHALL タッチ/キーボード/読み上げ代替/reduce-motionを検証する。

#### Scenario: MOB-02 操作とアクセシビリティの検証
- **WHEN** タッチのみまたは動き軽減設定
- **THEN** 主要操作と情報閲覧が可能

### Requirement: MOB-03 測定基準
システム SHALL 固定fixtureと指定条件でFPS/p95/転送byteを測定し未達を成功扱いしない。

#### Scenario: MOB-03 測定基準の検証
- **WHEN** 3試行の一部が未達
- **THEN** 品質段階を調整し再測定、基準変更は承認
