# schneeprofile-oss

## ADDED Requirements

### Requirement: OSS-01 再利用契約
システム SHALL 公開schema・CLI・renderer・データ駆動テーマで再現可能な生成を提供する。

#### Scenario: OSS-01 再利用契約の検証
- **WHEN** offline合成fixtureまたは未知schema
- **THEN** 秘密なしで生成、未知schema拒否

### Requirement: OSS-02 配布境界
システム SHALL 承認済み公開モジュールのみからクリーン履歴を構成し配布物・履歴・ライセンスを検査する。

#### Scenario: OSS-02 配布境界の検証
- **WHEN** 実private設定/データ/未許諾asset混入
- **THEN** release拒否

### Requirement: OSS-03 拡張と公開承認
システム SHALL 任意コードplugin/未承認通信を禁止し、名称・ライセンス・配布先を承認後に公開する。

#### Scenario: OSS-03 拡張と公開承認の検証
- **WHEN** 未承認のplugin/配布設定
- **THEN** 実行・公開拒否
