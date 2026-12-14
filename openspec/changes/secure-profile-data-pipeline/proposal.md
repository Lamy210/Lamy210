# secure-profile-data-pipeline

## Why
既存の公開CIが非公開リポジトリへアクセスし、認証失敗時に集計が更新されない。分析と公開を分離し、私有データの非露出を最優先にする。

## What Changes
- 401診断・鮮度、個人所有許可リスト、Private Collector分離、旧Token撤去、公開スキーマ、漏洩検査、Actions強化。
- 優先度: P0
- 依存関係: なし。非公開データを利用する後続Changeの本番公開をブロックする。

## Capabilities
### New Capabilities
- `profile-data-security`: 401診断・鮮度、個人所有許可リスト、Private Collector分離、旧Token撤去、公開スキーマ、漏洩検査、Actions強化。
### Modified Capabilities
- なし（既存の規範仕様が存在しないため。実装の移行はdesignに記載）。

## Impact
- Lamy210/Lamy210のREADME、生成処理、CI、公開成果物に影響する。
- 本Changeは提案であり、実装・管理者設定・本番公開の承認ではない。
