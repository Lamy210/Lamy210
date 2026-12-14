# PR #14 再レビュー指摘対応表

対象レビュー: https://github.com/Lamy210/Lamy210/pull/14#pullrequestreview-6330167143
旧head: f5614ec48b3347531a87716b59bc08bb0432ecc7。17件の指摘の仕様対策を反映。自己レビュー対応であり独立承認ではない。

| 指摘 | 規範要件・同IDの実装タスク | 受入試験 |
|---|---|---|
| P0-01 | SEC-04 / WORLD-06 | 公開書込前canary・検査後改変拒否 |
| P0-02 | SEC-06 / WORLD-06 | 古いepoch/seq・同seq異digest・署名・tombstone |
| P0-03 | SEC-05 | 単一repo支配・Others・LOO・履歴差分 |
| P0-04 | SEC-07 / WEB-03 / WEB-05 | 14/28日境界・CI停止・手動撤回・rollback |
| P0-05 | SEC-03 / SEC-04 / SEC-09 | 資格情報・runner・handoff・権限negative test |
| P1-01 | SEC-09 / WORLD-06 | CAS・pending置換・最新状態収束 |
| P1-02 | SEC-01 / SEC-02 | App/PAT・許可ID・欠損・host・head変化 |
| P1-03 | SEC-08 / WORLD-04 | 既存Graphのpublic-only検証・旧経路遮断 |
| P1-04 | WORLD-02 | 不正metadata・visibility・外部通信 |
| P1-05 | WORLD-03 / WORLD-04 | ledger・bot・順序・全再構築・撤回 |
| P1-06 | WORLD-01 / WORLD-02 / SEC-05 | 分母・正常空/欠損・丸め・公開境界 |
| P1-07 | WEB-04 / WEB-05 | artifact同一性・部分失敗・旧版拒否 |
| P1-08 | 全RequirementのID / 各Change 2.1–2.3 | CLI strict・独立レビュー・証跡 |
| P2-01 | WEB-06 | 3試行・p95・転送byte |
| P2-02 | WORLD-05 / WEB-02 | GitHub静止fallback・reduce-motion |
| P2-03 | SEC-10 | deadline・予算・監視・復旧 |
| P2-04 | OSS-03 / OSS-04 | クリーン履歴・配布検査・SBOM・通信 |

## 必須追加試験
- SEC-06: 同seq同digest再送no-op、同seq異digest拒否、旧世代拒否、鍵失効、状態欠損、撤回後新epoch承認、署名・canonical test vectorを個別検証。
- SEC-05: 丸め同率、Others抑制、5件未満、総byte0、LOOで変動、過去公開差分を個別検証。
- SEC-07: UTC週開始から14/28日ちょうど、未来ラベル、遅延再送、CI停止、手動撤回、rollbackを個別検証。
- SEC-03/04/09: Collectorの公開書込、Publisherのprivate読取、Publisherのmain/Workflow書込、公開前canary、検査後byte改変、競合をnegative test。
- SEC-08/10: 旧401原因切り分け、旧Secrets失効/削除、queued run停止、旧ref/PR、SVG・ログ・Artifact・履歴監査、費用/運用を確認。
- WORLD-01〜06: 正常空/欠損、指標数値fixture、bot/重複、全再構築、visibility変化、署名/撤回、GitHub実表示と手動編集保護。
- WEB-01〜06: 操作・fallback、全dist/asset、artifact digest、部分失敗・撤回、公開URL、実機3試行。
- OSS-01〜04: 架空交通、opt-in進捗、外部通信拒否、配布物・ライセンス・SBOM・クリーン履歴。

## 未決裁と残存リスク
- 隔離環境、許可対象、App/PAT、署名鍵保管、公開writer rulesetの実効性は管理者確認。不可なら手動経路またはprivate NO-GO。
- N/寄与閾値/LOO/週次/14日/28日/費用/性能目標は提案値。秘密側実測と所有者承認が必要。匿名性を保証しない。
- Git履歴・CI停止中の静的表示・CDN/第三者コピーの完全削除不可。厳密期限ならprivate由来の静的公開を行わない。
- 旧Token失効/削除、Workflow停止、履歴監査、Pages設定、OSSライセンスは未実施。秘密値・非公開リポジトリ情報をPRに含めない。
- CLI strict・独立レビュー・実CI/漏洩テスト未実施。全実装タスク未完了、P0実運用NO-GO、Draft維持。

## 参考
- https://github.com/Fission-AI/OpenSpec/blob/main/docs/writing-specs.md
- https://docs.github.com/en/rest/apps/installations
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets
- https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows
- https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency
