# Tasks: secure-profile-data-pipeline

## 1. 実装・検証（P0）
- [ ] 1.1 既存401の原因を管理者側で切り分け、鮮度と旧CI停止を確認
- [ ] 1.2 旧Token失効・公開Secretsから削除、旧Workflow停止証跡を取得
- [ ] 1.3 個人所有の許可リストを秘密側で承認・作成
- [ ] 1.4 Private Collector環境と読取/転送主体を分離し最小権限を検証
- [ ] 1.5 公開snapshot v1と固定辞書、集計抑制・丸め・差分審査を実装
- [ ] 1.6 401/403/404/429/欠損・撤回・鮮度を実装
- [ ] 1.7 漏洩scanner、合成canary、JSON/SVG/ログ/Artifact検査を実装
- [ ] 1.8 Actions SHA固定、actionlint/zizmor、PR権限テスト、単一writerを整備
- [ ] 1.9 旧PR #3とREADME markerの移行を確認、旧ルート復活不可を検証
- [ ] 1.10 管理者証跡と独立レビュー、実CI成功・漏洩なしの検証、P0 GOを記録

## 2. 完了ゲート
- [ ] 2.1 OpenSpec strict validationと独立レビューを通過
- [ ] 2.2 必須テスト・公開前検査を通過し、証跡を記録
- [ ] 2.3 依存ChangeのGO・所有者承認を確認し、未解決ブロッカーを解消
