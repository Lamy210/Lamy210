# secure-profile-data-pipeline

## Why
既存の公開CIの401・秘密付き経路・撤回競合を是正する。

## What Changes
- P0-A: 旧経路停止、署名付きenvelope、単一Publication Authority、状態遷移、不変条件、最小public writerとprivate-free fallback。
- P0-B: Private Collector・許可対象・隔離・実集計審査・release authorization/confirmed。
- public inboxを廃止、公開Gitに依存しないjournalと非公開handoffへ変更。
- private由来のv1公開はREADME/SVGに限定。Pages/履歴のprivate配布は別Change。
- P1-A公開のみはP0-A後に進行可、P1-B private統合はP0-B confirmed後。

## Capabilities
### New Capabilities
- `profile-data-security`: SEC-01〜12、INV-01〜12。
### Modified Capabilities
- なし（既存規範specなし）。

## Impact
公開README/既存CI、秘密側隔離、所有者管理Authority。仕様承認と実際の資格情報・設定・本番承認を分離。
