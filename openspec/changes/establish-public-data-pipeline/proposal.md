# establish-public-data-pipeline

## Why
安全で安定した公開GitHubデータを都市と分析に供給する。

## What Changes
- P0。simplify-profile-securityの公開契約。開発はfixtureで並行可、本番は旧経路停止後。
- PUB-01 収集範囲、PUB-02 完全性と予算、PUB-03 公開schema。

## Capabilities
### New Capabilities
- `public-data-pipeline`: 安全で安定した公開GitHubデータを都市と分析に供給する。
### Modified Capabilities
- なし（mainに既存規範specなし）。

## Impact
公開プロフィールの関連モジュール・CI。実装と本番承認は別。
