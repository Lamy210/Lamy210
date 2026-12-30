# Level 2再設計・整合性レビュー

対象: PR #14、旧規範commit d6b07cef47a6828f73abfa2a16fb830ea493b014。2026-12-15、個人プロフィール向けLevel 2採用の合意に基づく再編。旧4 Changeの実装・archive・マージは未実施。旧レビューは歴史的証跡であり現行要求と混在させない。

## 旧レビューからの移行
| 対象 | 新要件 | 維持・変更 |
|---|---|---|
| 旧401・広い対象・Token・欠損 | SEC-01/02, PUB-02, PRI-01 | 維持・旧公開Collector停止、個人許可ID、API失敗区別 |
| 公開前検査・byte同一性・隔離 | SEC-02/03/06, PRI-02/03 | 維持・秘密側で最初に検査、別の所有者操作で手動転送 |
| 公開契約・署名・audience・epoch/sequence | SEC-03/05, PRI-03 | 簡素化・固定schema、週逆行拒否、承認済みGit変更。署名等は将来 |
| 高水位・Journal・checkpoint・rollback | SEC-05, CI-01/03 | 簡素化・単一生成Writer、停止フラグ、親head照合、古い候補破棄、所有者runbook |
| 撤回とI/O競合・静的期限 | SEC-05, CI-03, 3D-03 | 維持・取消、read-back/補償、次回正常処理、即時/完全削除は保証しない |
| 少数抑制・支配・LOO・差分 | SEC-04, PRI-02 | 簡素化・N/支持/寄与/Others/丸め/所有者差分審査を維持。LOOは任意 |
| 最小権限・全公開経路・自動Publisher | SEC-02/06, PRI-03 | 手動既定・公開書込資格情報はCollectorに置かない。自動転送は別Change |
| 旧PR #3/既存3D Graph・README | SEC-01, SVG-03, CI-01 | 旧経路復活禁止、Graph検証/置換、marker保護 |
| 公開非信頼入力・指標・coverage | PUB-01/03, INT-01/02/03 | 維持・構造化/escape・欠損・公開/private分離 |
| 成長・決定論・帰属・復元 | CITY-01/02/03, HIS-01/02, GAME-02 | 維持・共通base/placement ledger、公開イベント限定、撤回再計算 |
| Pages成果物・部分失敗・private履歴 | 3D-02/03, HIS-01, CI-03 | 同一承認済み現行JSONのみ任意Pages、履歴/ゲームはpublic-only、deploy同一性 |
| 性能・アクセシビリティ・予算 | MOB-01/02/03, SVG-01/02, CI-04 | 維持・実測条件・静止fallback・5週月/費用監視 |
| OSS配布・ライセンス・通信 | OSS-01/02/03 | 維持・クリーン履歴、合成fixture、SBOM |
| 規範・試験・フェーズ循環 | 全15 Change、README DAG | 仕様分割、各要件/Scenario/タスク、public-only独立GO |

過去のレビュー本文:
- https://github.com/Lamy210/Lamy210/pull/14#pullrequestreview-6330167143
- https://github.com/Lamy210/Lamy210/pull/14#pullrequestreview-6341401027
- https://github.com/Lamy210/Lamy210/tree/d6b07cef47a6828f73abfa2a16fb830ea493b014/openspec

## 重要な設計判断
- Ed25519、epoch/sequence、永続Authority/Journal、独立checkpointはv1の必須要件から削除。外部利用者向けSaaS・自動publisherなど信頼境界拡大時に再評価。データ完全性はschema・digest照合・信頼済みGit履歴・所有者レビュー。
- private由来データの個別repo識別/原文/正確量は公開禁止。Pagesのprivate集計は同一公開承認済みJSONの現行値だけを個別承認後に使用、初期はoff。履歴、ゲーム、フォトはpublic-only。
- 最低母数5、支持3、5%丸め、全体支配50%/カテゴリ70%は初期提案閾値。以前の25%/50%と必須LOOから緩和したため推測リスクが増え得る。秘密側実測・所有者承認前はprivate公開不可。匿名性は保証しない。
- 複数refの厳密な原子性や即時撤回は採用しない。通常更新と停止の競合は取消・read-back・補償・手動除去で扱う。厳密期限が必要ならprivate静的配布なし。
- 成長式、配置ledger、24か月履歴、性能fixtureなどは初期設計値。ユーザー承認済みの方針内で採用した提案であり実測前。必要な変更はレビュー。

## 現行リポジトリとの照合
- main 81fd602f、PR #14はDraft。2026-12-15確認時点で旧 update-private-tech.yml と profile-3d.yml はactive、Pagesは未有効。旧401の具体原因・Token失効/削除・Ruleset実効性は未確認。旧CI停止・安全表示の移行がP0の先頭。
- scripts/update-private-tech-summary.ts は広いaffiliationとManifest分析を実施していたため、そのまま公開CIで再稼働しない。解析部のみ秘密側へ移植。旧PR #3は旧経路のためマージ対象外。
- 初期の公開のみMVPはprivate認証に依存しない。ただし旧秘密付きCI停止と未再認証表示の除去は本番切替前に必要。
- 未実施: 実コード・実CI・管理者設定・実データ収集・CLI strict・独立レビュー・費用性能測定。仕様反映のみ、実運用GOではない。
