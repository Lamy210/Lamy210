# Tasks: secure-profile-data-pipeline

## 1. P0-A Foundation
- [ ] 1.1 SEC-08: 旧CI/Token停止・失効、旧表示除去、旧Graph確認、過去履歴監査
- [ ] 1.2 SEC-06: schema/JCS/digest/署名/用途別鍵と合成vector
- [ ] 1.3 SEC-09/11: Authority journal/checkpoint/状態機械・in-flight/撤回/復旧テスト
- [ ] 1.4 SEC-03/04/10: 最小public-only writer、private-free fallback、権限・全byte漏洩検査
- [ ] 1.5 SEC-07/12: 鮮度境界、緊急停止runbook、INV全件、合成fixture実CI、P0-A GO

## 2. P0-B Private readiness / release
- [ ] 2.1 SEC-01/02: 個人許可ID・App/PAT・API完全性、401診断
- [ ] 2.2 SEC-03/04: 隔離環境とhandoff、全公開経路negative test、Writer移行/fencing
- [ ] 2.3 SEC-05/07: LOO/丸め/Others/履歴差分、実集計の秘密側審査・policy承認
- [ ] 2.4 SEC-06/09/11: 実鍵・owner control・journal/checkpoint復旧、replay/in-flight/withdraw異常系
- [ ] 2.5 SEC-10: 実予算/監視/5週月・撤回枠・runbook
- [ ] 2.6 SEC-12: P0-B readiness証跡・所有者release authorization（未承認なら公開なし）
- [ ] 2.7 初回README/SVGのprivate集計公開とread-back、P0-B release confirmed（Pages/履歴対象外）

## 3. 共通ゲート
- [ ] 3.1 固定版OpenSpec CLI strictと独立レビュー（仕様merge前）
- [ ] 3.2 要件/Scenario/INVごとのfixture・実行証跡、漏洩検査
- [ ] 3.3 所有者承認と未解決ブロッカーを確認。全タスク完了だけでGOとしない
