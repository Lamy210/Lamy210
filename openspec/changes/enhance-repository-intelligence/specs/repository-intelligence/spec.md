# repository-intelligence

## ADDED Requirements

### Requirement: INT-01 指標定義
システム SHALL byte比、採用率、均等加重を別々に定義・計算し、欠損と正常空を区別する。

#### Scenario: INT-01 指標定義の検証
- **WHEN** 巨大repoと小規模repo/空repoのfixture
- **THEN** 数値が式通りで採用率の合計100%を強制しない

### Requirement: INT-02 技術採用
システム SHALL 許可Manifestだけを構造化解析し、repo単位で同技術を重複計上しない。

#### Scenario: INT-02 技術採用の検証
- **WHEN** 複数manifestに同じ依存がある
- **THEN** 採用repoは1件、原文/内部パスは公開しない

### Requirement: INT-03 公開分離
システム SHALL public指標とprivate指標を混同せず、private公開はSEC-03/04のみとする。

#### Scenario: INT-03 公開分離の検証
- **WHEN** private採用率/均等加重を公開schemaへ渡す
- **THEN** 拒否する
