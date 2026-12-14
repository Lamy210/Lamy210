# secure-profile-data-pipeline

## Why
公開CIの401と非公開アクセス資格情報、集計の差分推測リスクを是正する。

## What Changes
- P0: 認証診断・鮮度、許可リスト、Private Collector隔離、旧Token撤去、署名付き公開envelope、寄与制限、撤回、漏洩検査、writer分離。
- 後続のprivate由来公開をP0実運用GOまで禁止。公開fixtureでの開発は可。

## Capabilities
### New Capabilities
- `profile-data-security`: SEC-01〜10の公開制御・信頼境界。
### Modified Capabilities
- なし（既存規範specなし）。

## Impact
公開README、既存2 Workflow、旧PR #3、秘密側実行環境。管理者設定・実装・本番承認は別。