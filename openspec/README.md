# Living Snow World OpenSpec

基準main: 81fd602f。4 ChangeのADDED deltaから開始。既存規範specなし。実装完了後のみarchiveする。

## 規範の正本
[profile-data-security/spec.md](changes/secure-profile-data-pipeline/specs/profile-data-security/spec.md) のSEC-01〜12が公開プロトコル、状態機械、セキュリティ不変条件INV-01〜12の正本。P1〜P3はこれを継承する。旧public inbox方式は廃止し、非公開handoffと所有者管理の単一Publication Authorityへ変更。過去レビュー文書は履歴であり現行仕様ではない。

| Phase | GO条件 |
|---|---|
| P0-A Foundation | 旧資格情報失効/削除、旧CI停止、旧表示除去、最小public writer・private-free fallback、署名/状態機械/漏洩/緊急停止の合成fixture実CI |
| P0-B Readiness | P0-A GO、隔離・実権限、許可対象・実集計の秘密側審査、署名鍵/復旧checkpoint |
| P0-B Release | 所有者の明示release authorization後に初回README/SVGの実公開、read-backでconfirmed |
| P1-A Public-only | P0-A GO、公開データのみの都市・README・CI実反映 |
| P1-B Private overlay | P1-A GOかつP0-B confirmed、単一Writer移行、署名済み粗粒度集計だけをREADME/SVGに統合 |
| P2 Interactive | P1-A GO・Pages承認。public-only base、private由来Pages/履歴は禁止（別Change） |
| P3 OSS | P2 GO・名称/ライセンス/配布範囲承認。クリーン履歴、合成fixture |

P0-B未承認でもP1-A/P2/P3の公開のみ開発は可能。P0-A/P1-Aの実装は公開fixtureで並列開発可。秘密データの新規公開はP0-B release authorizationまで禁止。公開Git/静的配布の完全削除・絶対即時撤回は保証しない。

## 検証
[初回整合性レビュー](review-living-snow-world.md)、[第1回対応表](review-remediation-14.md)、[第2回対応表](review-remediation-round2.md)を参照。Requirement・Scenario・INVと試験証跡を紐付ける。仕様PRのready/merge前に公式CLIの対応runtimeと固定versionを確認し、各Changeを `openspec validate <change-id> --strict` で検証、独立レビューを通過させる。仕様の更新は実装・CI・設定変更・実運用GOを意味しない。
