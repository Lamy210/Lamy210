# PR #14 第2回再レビュー対応表

対象: https://github.com/Lamy210/Lamy210/pull/14#pullrequestreview-6341401027
旧head: b779b4e57c971dfc411a342885a0053205d521e9。14件の仕様修正を反映する。独立承認ではない。

## 指摘と規範の対応

| 指摘 | 規範ID・同IDのタスク | 必須検証 |
|---|---|---|
| N0-01 | SEC-09/11, WORLD-06, WEB-05 | 受領→開始→in-flight→適用→ACK、未知結果の照合・補償 |
| N0-02 | SEC-06/09/11 | 独立checkpoint、bootstrap、backup復元、鍵失効・owner control |
| N0-03 | SEC-07/09 | 収集週逆行・未来/期限・同週再発行・epoch境界 |
| N0-04 | SEC-01/05/07/11 | 一時障害と対象取消/policy不適合の区別 |
| N0-05 | SEC-03/04/09 | 全公開経路、旧writer fencing、公開前検査 |
| N1-01 | SEC-06 | JCS、M/digest/signature、audience/purpose、鍵用途、合成vector |
| N1-02 | SEC-09/11 | 非公開journal、発行seq予約、永続latch、再送 |
| N1-03 | SEC-05 | Others、LOO、丸め、停止条件、履歴審査 |
| N1-04 | SEC-01/02 | 列挙metadata、rate limit、欠損、tree、正常空 |
| N1-05 | SEC-08/12, WORLD-06 | P0-A/B readiness/release、公開のみMVP、旧表示除去 |
| N1-06 | WORLD-03/04, WEB-03, OSS-02 | 公開イベント帰属・重複・coverage・digest・XP再計算 |
| N2-01 | SEC-11/12, 全Change tasks | 個別Scenario・3状態機械・INV・CLI/独立レビュー |
| N2-02 | WEB-06 | 平均FPSとp95、最大fixture、3試行 |
| N2-03 | SEC-10 | 5週月90分、緊急撤回枠、通知/RTO |

## 不変条件と検証追跡

| 不変条件 | 要件 | 必須検証 |
|---|---|---|
| INV-01 | SEC-03/08 | 公開CIからprivate access不可 |
| INV-02 | SEC-03/04 | 相互資格情報・生データ・公開書込negative test |
| INV-03 | SEC-04/10 | 公開前改変/canary/未知ファイル拒否 |
| INV-04 | SEC-07/09 | checkpoint巻戻し・古いseq/週拒否 |
| INV-05 | SEC-09/11 | 撤回後の同epoch発行/開始拒否 |
| INV-06 | SEC-07/09 | 新seq/epochで古い収集週を拒否 |
| INV-07 | SEC-07/09/11 | 期限/撤回/policy不適合優先 |
| INV-08 | WORLD-03/04, WEB-03, OSS-01 | private overlayのbase/個別施設/履歴/XP混入拒否 |
| INV-09 | SEC-04/10, WEB-04 | 検査済みbyte同一性 |
| INV-10 | SEC-02/09/11 | 欠損/UNKNOWN/権限不明の停止 |
| INV-11 | SEC-07/09, WEB-05 | rollbackで復活不可 |
| INV-12 | SEC-07/09, WEB-03/05 | 静的制約明示、ACKの現行面限定 |

## 採用した安全側の変更
- public inboxを廃止。非公開handoffと単一Authority/Writer、初期の所有者管理手動Coordinator、実権限を証明できた場合のみ自動化。
- v1のprivate由来公開はREADME/SVGのみ。Pages/履歴/ゲームはpublic-only base。private由来Pagesは別Change。
- 外部Gitと内部journalの原子性は保証しない。撤回受領・適用・ACKを区別し、遅延成功を補償する。厳密な即時撤回/期限保証が必須ならprivate静的公開をしない。
- P0-AとP0-B、readiness/release authorization/confirmedを分離し、公開のみのMVPをprivate承認から独立させる。
- 閾値・性能・費用・撤回1時間目標は初期提案規範。実測と所有者承認、変更時の新policyレビューが必要。

## 残存リスクと未実施
現在の旧CI停止・Token失効/削除・ruleset/権限/隔離・鍵・独立checkpoint・実データ審査・実CI・Pages設定は未確認または未実施。Gateway/Coordinator/所有者権限の侵害、公開履歴や更新時刻からの推測、静的公開の不可逆性は残る。CLI strictと独立レビューは別途必須。P0実運用NO-GO、Draft維持。
