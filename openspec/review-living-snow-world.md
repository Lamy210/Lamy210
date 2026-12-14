# 既存実装との整合性レビュー

対象: main 81fd602f、README、scripts/update-private-tech-summary.ts、2 Workflow、PR #3、Actions実行結果、repo metadata。2026-12-14時点。

| ID | Severity | 現状・矛盾 | 仕様での解決 | 実装状態 |
|---|---|---|---|---|
| R01 | P0 | 非公開集計の401、成功週不明 | P0認証診断、鮮度、旧経路停止 | 未実施 |
| R02 | P0 | owner/collaborator/organization_memberまで収集 | 個人所有ID許可リスト・完全性確認 | 未実施 |
| R03 | P0 | 公開Workflowに非公開読取Token | 非公開実行環境と転送資格情報分離、旧Token撤去 | 未実施 |
| R04 | P0 | Manifest取得で403/404や例外を無視 | 欠損を区別しfail closed | 未実施 |
| R05 | P0 | 既存READMEの0.1%単位・Git履歴 | 粗粒度、少数抑制、差分審査、過去公開の不可逆性 | 未実施 |
| R06 | P0 | @latest Action・広い書込権限 | SHA固定、最小権限、秘密なしPR | 未実施 |
| R07 | P1 | 2 Workflowがmainへ書込 | 単一writerと競合検証 | 未実施 |
| R08 | P1 | PR #3は旧JS版で分離方針と競合 | そのままマージせず、必要なら閉じる/置換を所有者判断 | 未実施 |
| R09 | P1 | Topicとmanifest証拠数が混在 | repo単位重複排除、指標定義 | 未実施 |
| R10 | P1 | 既存READMEのマーカー・3D graph | marker限定更新、互換確認後に切替 | 未実施 |
| R11 | P1 | GITHUB_TOKEN pushで後続実行を期待すると欠落 | 明示的な生成/反映/deploy | 未実施 |
| R12 | P2 | has_pages=false | 管理者承認と明示的Actions deploy | 未実施 |
| R13 | P2 | 私有履歴・都市形状から逆推定 | 公開入力だけを描画、私有履歴の公開は初期禁止 | 未実施 |
| R14 | P0 | ログ、Artifact、画像の全履歴は監査未完了 | 合成canary、公開前scan、管理者による履歴監査・事故対応 | 未実施 |

## 確認済み証跡
- 3D生成成功: https://github.com/Lamy210/Lamy210/actions/runs/49234621619
- 私有集計失敗: https://github.com/Lamy210/Lamy210/actions/runs/49244204309 （401）
- README最終変更: https://github.com/Lamy210/Lamy210/commit/b4f1591fc2506481a2cceabefca58ec49cefe9ac （最終成功実行日とは限らない）
- 現行mainの公開ファイル一覧とREADME参照SVG2種を確認、当時のArtifact一覧は0件。全履歴の無漏洩を保証しない。

## 未決裁・ブロッカー
- 非公開Collectorの実行場所・許可対象・GitHub App/PAT方式、公開転送主体、旧Tokenの失効/削除は所有者確認。
- Pages有効化、OSS名称・ライセンス、公開範囲、実機性能目標は各フェーズで確定。
- 過去の全Git履歴・ログの検査、Token実権限、実CI、OpenSpec CLI strict validationは未実施。仕様レビューは実運用承認ではない。

## 参考
- https://github.com/Fission-AI/OpenSpec
- https://docs.github.com/en/rest/repos/repos
- https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions
- https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/triggering-a-workflow
- https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages

## 再レビュー対応
PR #14 review 6330167143 の17件は [対応表](review-remediation-14.md) で管理。仕様対策を反映したが実装・実CI・独立承認は未完了。旧README最終変更日は収集成功日時ではない。
