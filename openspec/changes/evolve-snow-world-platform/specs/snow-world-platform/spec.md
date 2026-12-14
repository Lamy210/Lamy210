# snow-world-platform

## ADDED Requirements

### Requirement: OSS-01 鉄道と歩行
システム SHALL 架空の交通・歩行をpublic-only baseから生成しprivate活動/依存関係を反映しない。

#### Scenario: OSS-01-01 列車・歩行・位置リセット
- **WHEN** 列車・歩行・位置リセット
- **THEN** 公開都市で操作できprivate識別子を含まない

### Requirement: OSS-02 ゲーム境界
システム SHALL 上限付き公開XP・任意local進捗、削除可能性、外部追跡禁止を規定し、撤回時に派生XPを再計算する。

#### Scenario: OSS-02-01 公開repoが撤回または保存を拒否
- **WHEN** 公開repoが撤回または保存を拒否
- **THEN** 該当イベント由来XPを除去し保存なしでも操作可能

### Requirement: OSS-03 クリーン配布
システム SHALL 承認済み公開モジュールと合成fixtureのみから新規クリーン履歴を構成し、配布物・全履歴・ライセンス・帰属・SBOM・secret/canaryを検査する。

#### Scenario: OSS-03-01 秘密鍵、実設定、private overlay/履歴、未許諾asset、未知ファイルが混入
- **WHEN** 秘密鍵、実設定、private overlay/履歴、未許諾asset、未知ファイルが混入
- **THEN** リリース拒否

### Requirement: OSS-04 互換性とテーマ
システム SHALL versioned schema/CLI/移行を提供し、任意コードテーマと未承認通信を禁止する。

#### Scenario: OSS-04-01 offline合成fixtureまたは未知schema/任意コードテーマ
- **WHEN** offline合成fixtureまたは未知schema/任意コードテーマ
- **THEN** 秘密なしで再現、未知schema/任意コードを拒否
