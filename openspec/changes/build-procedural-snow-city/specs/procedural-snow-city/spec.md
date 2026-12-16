# procedural-snow-city

## ADDED Requirements

### Requirement: CITY-01 共通世界モデル
システム SHALL public baseとprivate overlayを分離し、固定seedとplacement ledgerで再現可能な都市を生成する。

#### Scenario: CITY-01 共通世界モデルの検証
- **WHEN** 同じ完全入力で再生成または別repoを追加
- **THEN** 同一入力は同一digest、既存施設は不必要に移動しない

### Requirement: CITY-02 成長
システム SHALL 公開イベントの重複排除・bot除外・上限と活動演出分離を適用する。

#### Scenario: CITY-02 成長の検証
- **WHEN** 大量bot/重複/活動減少
- **THEN** 不正成長せず、通常活動減少では照明のみ減衰

### Requirement: CITY-03 撤回
システム SHALL 非公開化/取消時に施設・ledger・派生点を除去し、private overlayをbaseへ混入させない。

#### Scenario: CITY-03 撤回の検証
- **WHEN** repo撤回またはoverlay無効化
- **THEN** 該当情報が現行世界から除去される
