# technology-museum

## ADDED Requirements

### Requirement: MUS-01 指標展示
システム SHALL 3指標と技術分類を定義/coverage付きで表示する。

#### Scenario: MUS-01 指標展示の検証
- **WHEN** 採用率合計が100%超または分母0
- **THEN** 正常な指標として説明し、N/Aを表示する

### Requirement: MUS-02 private境界
システム SHALL 承認済み現行private指標のみ別表示し、内部指標や個別repoに結びつけない。

#### Scenario: MUS-02 private境界の検証
- **WHEN** 未承認private指標または期限切れ
- **THEN** 表示しない

### Requirement: MUS-03 代替表示
システム SHALL 3Dなしでも技術情報を閲覧可能にする。

#### Scenario: MUS-03 代替表示の検証
- **WHEN** WebGL不可またはキーボード操作
- **THEN** HTML/テキストで閲覧できる
