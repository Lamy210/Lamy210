# interactive-3d-world

## ADDED Requirements

### Requirement: 3D-01 共有世界の探索
システム SHALL 同じWorldStateのpublic baseを描画し、施設選択と正規公開リンクを提供する。

#### Scenario: 3D-01 共有世界の探索の検証
- **WHEN** READMEからPagesに移動
- **THEN** 同じbaseの都市を探索できる

### Requirement: 3D-02 公開範囲
システム SHALL private由来データは個別surface承認された同じ現行JSONに限定し、履歴・個別施設に混入させない。

#### Scenario: 3D-02 公開範囲の検証
- **WHEN** 未承認overlayまたはprivate識別子が混入
- **THEN** buildを拒否する

### Requirement: 3D-03 安全なPages公開
システム SHALL 検査済みdistとartifact/commit/digest同一性、deploy権限分離、公開面確認を行う。

#### Scenario: 3D-03 安全なPages公開の検証
- **WHEN** 未知ファイル、古いcommit、部分失敗、撤回競合
- **THEN** 公開前拒否または補償/停止し、禁止情報を含む旧版を復活させない
