# living-profile-svg

## ADDED Requirements

### Requirement: SVG-01 描画
システム SHALL WorldStateから静止/テーマ別SVGと任意アニメーションを生成する。

#### Scenario: SVG-01 描画の検証
- **WHEN** GitHubでアニメ非対応またはreduce-motion環境
- **THEN** 静止版とaltで閲覧可能

### Requirement: SVG-02 安全性
システム SHALL 固定XMLと許可要素/属性、容量・外部通信・漏洩検査を適用する。

#### Scenario: SVG-02 安全性の検証
- **WHEN** 危険属性/外部参照/canary混入
- **THEN** 公開前拒否

### Requirement: SVG-03 README互換
システム SHALL marker外を保持し、停止時はprivate-free表示にする。

#### Scenario: SVG-03 README互換の検証
- **WHEN** marker不正またはprivate公開停止
- **THEN** 通常更新を拒否または安全な緊急除去経路を使用
