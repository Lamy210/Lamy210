# living-snow-world

## ADDED Requirements

### Requirement: 多角的な言語分析
システム SHALL byte比率、採用率、repo均等加重を別指標として計算し、空・欠損・重複を区別する。

#### Scenario: 多角的な言語分析の検証
- **WHEN** 巨大repoと複数の小規模repoを含むfixtureを集計する
- **THEN** 各指標が定義通り異なる値を示し、未承認の指標を公開しない

### Requirement: 技術採用分析
システム SHALL 許可されたmanifestを構造化解析し、repo単位で重複排除する。

#### Scenario: 技術採用分析の検証
- **WHEN** 同一repoの複数manifestとTopicに同一技術がある
- **THEN** 採用数は1とし、原文と内部パスを公開しない

### Requirement: 決定論的な都市生成
システム SHALL 公開許可済み入力のみから再現可能な都市を生成する。

#### Scenario: 決定論的な都市生成の検証
- **WHEN** 同じ公開snapshotとseedで2回生成する
- **THEN** 同一のWorldStateと生成画像を得て、非公開識別子を含まない

### Requirement: 成長と撤回
システム SHALL 公開活動による恒久成長と可逆的な演出を分離する。

#### Scenario: 成長と撤回の検証
- **WHEN** 活動が減る、bot更新が増える、またはrepoが非公開化される
- **THEN** botで成長せず、照明のみ減衰し、撤回対象の情報を除去する

### Requirement: README表示
システム SHALL 安全なSVG、alt、静止画fallback、ライト・ダーク用画像を提供する。

#### Scenario: README表示の検証
- **WHEN** GitHub上で画像表示またはアニメーション非対応環境を検証する
- **THEN** 都市が読め、秘密や外部通信を含まず、既存プロフィールを破壊しない

### Requirement: 自動反映と原子性
システム SHALL 単一writerで検査済み生成物を反映し、後続push Workflowへの暗黙依存を避ける。

#### Scenario: 自動反映と原子性の検証
- **WHEN** 並行更新、生成エラー、同一入力が発生する
- **THEN** 未検証成果物を公開せず、同一内容のcommitを作らず、競合時再検証する
