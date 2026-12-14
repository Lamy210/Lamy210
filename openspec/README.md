# Living Snow World OpenSpec

基準main: 81fd602f（2026-12-14確認）。既存の規範specがないため、4 ChangeのADDED deltaから開始。標準schema: spec-driven。各Changeはproposal/design/tasks/specsを含む。実装完了後のみarchiveし、依存Changeの仕様が確定するまで後続公開は不可。

| Change | Priority | Production dependency |
|---|---|---|
| secure-profile-data-pipeline | P0 | なし。非公開データを利用する後続Changeの本番公開をブロックする。 |
| build-living-snow-world | P1 | secure-profile-data-pipeline のP0実運用GOが非公開データ公開の前提。公開データと合成fixtureによる開発は並行可能。 |
| add-interactive-snow-world | P2 | P1の公開MVPとP0の公開契約がGO。Pagesの有効化と公開設定は管理者承認。 |
| evolve-snow-world-platform | P3 | P2 GO、OSS公開範囲・名称・ライセンスの所有者承認。 |

## 共通GO条件
- P0: 旧秘密付き公開CI停止、資格情報失効/削除、許可リスト・最小権限・実CI・漏洩検査を管理者証跡で確認。
- P1: README/画像の実反映、単一writer、公開スキーマ準拠、再現性。
- P2: Pages設定承認、公開URL・モバイル・履歴・dist検査。
- P3: OSS公開範囲、名称、ライセンスの決裁と配布検査。

CLI導入時は公式OpenSpecの対応runtimeと固定バージョンを確認し、各Changeを `openspec validate <change-id> --strict` で検証する。今回のPRは仕様のみであり、実装・本番GOではない。
