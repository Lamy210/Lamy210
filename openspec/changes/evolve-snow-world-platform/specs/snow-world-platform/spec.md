# snow-world-platform

## ADDED Requirements

### Requirement: OSS-01 鉄道と歩行
システム SHALL 架空交通・歩行を提供し、private活動・依存関係を反映しない。

#### Scenario: OSS-01 鉄道と歩行の検証
- **WHEN** 列車に乗る、歩行する、位置をリセットする
- **THEN** 公開都市の架空施設で操作できprivate識別子が表示されない

### Requirement: OSS-02 ゲーム境界
システム SHALL 上限付き公開XP・任意ローカル進捗を提供し、外部追跡と未承認通信を禁止する。

#### Scenario: OSS-02 ゲーム境界の検証
- **WHEN** 保存拒否、進捗削除、または大量bot活動を検証する
- **THEN** 保存なしでも利用でき、削除でき、無制限成長を防ぐ

### Requirement: OSS-03 クリーン配布
システム SHALL 承認済み公開モジュール・合成fixtureのみから新規クリーン履歴を構成し、配布物・全履歴・ライセンス・帰属・SBOM・secret/canaryを検証する。

#### Scenario: OSS-03 クリーン配布の検証
- **WHEN** 実設定、秘密鍵、過去privateデータ、未許諾asset、未知配布物が混入する
- **THEN** リリースを拒否する

### Requirement: OSS-04 互換性とテーマ
システム SHALL versioned schema、CLI、互換移行を提供し、任意コードテーマと未承認外部通信を禁止する。

#### Scenario: OSS-04 互換性とテーマの検証
- **WHEN** 他ユーザーがoffline公開fixtureでCLIを実行、未知schemaや任意コードテーマを入力する
- **THEN** 秘密なしで再現可能、未知schema/任意コードを拒否する
