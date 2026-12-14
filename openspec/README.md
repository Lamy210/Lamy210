# Living Snow World OpenSpec

基準main: 81fd602f（2026-12-14確認）。既存規範specがないため4 ChangeのADDED deltaから開始。標準schema: spec-driven。各Changeはproposal/design/tasks/specsを含む。実装完了後のみarchiveする。

| Change | Priority | Production dependency |
|---|---|---|
| secure-profile-data-pipeline | P0 | なし。旧秘密付き経路の停止・安全な公開契約・権限境界を実証 |
| build-living-snow-world | P1 | P0 GOがprivate由来公開の前提。公開データ・合成fixtureによる開発は並行可 |
| add-interactive-snow-world | P2 | P1公開MVP、P0公開契約GO、Pages承認 |
| evolve-snow-world-platform | P3 | P2 GO、OSS公開範囲・名称・ライセンス承認 |

## 共通規範とGO
- P0の署名付きenvelope・epoch/sequence・高水位・撤回・期限契約をP1–P3で共有。
- 撤回/期限/権限不明の停止は旧版保持より優先。静的README/Pages、公開履歴、第三者コピーの完全削除は保証不可。
- 未検証候補の公開ref/PR/Artifactへの書込は禁止。公開側の検査は二次防御。
- 開発GO（公開fixture）と本番GOを分離。P0 GO前はprivate由来の新規公開/描画を禁止。
- P0: 旧資格情報失効/削除、旧CI停止、許可リスト、隔離/権限、実CI、漏洩検査。
- P1: README実反映、単一writer、再現性、公開制御。
- P2: Pages設定、公開URL、性能/履歴/全dist検査。
- P3: 配布範囲・名称・ライセンス・SBOM・クリーン履歴。

## 検証
[既存実装の整合性レビュー](review-living-snow-world.md)と[再レビュー指摘対応表](review-remediation-14.md)を参照。各RequirementのIDをtasks/受入試験/実行証跡と紐付ける。仕様PRのready/merge前に公式CLIの対応runtime・固定versionを確認し、各Changeを `openspec validate <change-id> --strict` で検証し独立レビューを通過させる。今回は仕様変更のみであり、実装・実CI・本番GOではない。
