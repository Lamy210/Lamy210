# Design: secure-profile-data-pipeline

## Context
既存公開CIで401が発生。旧経路を停止し、分析と公開を分離する。

## Goals / Non-Goals
- Goal: 認証、鮮度、許可リスト、隔離、公開契約、漏洩防止、CI。
- Non-goal: 非公開コード・個別repo情報・活動履歴の公開、管理者承認の迂回。

## Decisions
### D1 信頼境界（SEC-01/03/04）
個人所有の明示許可IDのみ。業務/組織/共同開発/fork/archive除外。Collector/Gatewayは秘密側、非公開読取専用、Publisherは別隔離runnerで公開書込専用、Public Rendererは非公開資格情報なし。署名秘密鍵はGatewayのみ。相互資格情報・共有checkout/cache・生データのjob output/artifactは禁止。隔離されたprivate handoffに検査済みenvelopeのみ置く。Publisherは署名・digest・schemaを再検証し同一byteのみ送る。公開ブランチ/PR/Artifactに書いた時点で公開であり後続CIは二次防御。隔離を実証できないなら信頼済みローカル手動転送、不能ならNO-GO。承認済みrefと固定依存のみ実行、一時データ終了時削除、必要API以外の外部通信禁止。

### D2 取得契約（SEC-01/02）
GitHub App installation tokenはGET /installation/repositories、fine-grained PATはGET /user/reposまたは許可ID個別照合。選択repo限定Metadata read、Manifest必要時のみContents read（ファイル単位制限とは仮定しない）。全許可ID・owner・visibility・ページング・重複を確認。APIはHTTPS api.github.com固定、redirect/paginationを検証。401即停止・秘密側で失効/期限/installation/権限診断、公開側で再発行禁止。403/404を空扱いしない。Manifest不存在は固定commit treeで確認できた場合のみ正常。言語API byteは観測値でありcommitとの原子的固定を保証しない。Manifestは固定commit、許可パス・深さ・サイズの構造化解析のみ。取得前後のhead変化は再取得または停止。正常空mapと欠損を区別。429等はRetry-After/resetを尊重。clone、任意本文、コミットメッセージ、private活動ログ取得禁止。

### D3 集計公開条件（SEC-05）
payloadは固定辞書languageShares（ID、5%刻み整数、正規順）、technologyGroups（承認ID）だけ。未知キー・重複・自由文・URL・repo名/ID/件数・byte・version・活動時刻禁止。提案閾値: N>=5、支持repo>=3、言語生比率>=5%、全体単一repo寄与<=25%、公開カテゴリ単一repo寄与<=50%。超過カテゴリはOthersへ統合して再検査、Others不合格なら言語ベクトル全体非公開。最大剰余法20単位、同率固定辞書順、0単位非表示、表示するベクトルは合計100、非表示は空配列。総byte0は非公開。LOOで各repo除外後の支持・支配・表示集合・丸め値を再評価（最低N判定のみ除外）、集合変化/5ポイント超変化は抑制、技術名の公開可否変化も抑制。過去の取得可能全公開世代（旧README含む）と対象変更を秘密側で審査、判定不能なら公開しない。初回・対象/辞書/公開範囲変更は所有者承認。閾値は秘密側実測・承認が必要、匿名性の保証ではない。均等加重をbyte比と偽らない。

### D4 公開プロトコル（SEC-04/06/09）
署名対象v1: schemaVersion、epoch、sequence、kind(snapshot/withdraw)、collectionWeek(UTC週開始、withdrawはnull)、payload(withdrawはnull)、keyId(固定辞書)。JCS等の固定canonical実装と署名test vectorを実装前に確定。SHA-256 digestは64桁hex、Ed25519署名は固定長hex、envelope<=16KiB、未知キー・重複JSONキー・自由文字列禁止。署名済み全byteを秘密側で再検査しPublisherが再照合。独自暗号禁止。署名は真正性のみ、匿名性は保証しない。epoch/sequenceは公開制御用でrepo数/活動量と無関係。
mainの保護された状態にaccepted epoch/sequence/digest/kind/keyIdを永続化。承認済みepochのみ、同epoch大sequenceのみ進行、飛び番可、同seq同digestはno-op、異digest/過去世代拒否。withdrawは新sequence/null payload、以後同epoch snapshot禁止。再公開は所有者承認済み新epoch、鍵失効時は緊急停止・世代更新。制御状態欠損は信頼済み高水位を復旧するまで停止、rollbackで戻さない。
転送先は専用public inbox refの固定ファイル（公開物）。Publisherはpublic repo限定・workflow書込なし、mainへの更新をrulesetで拒否できることを検証。Contents writeのパス単位制限を仮定しない。inbox全差分allowlist、権限negative test。自動化が実証できなければ所有者による検査済みenvelopeの手動転送。Public writerはtrusted mainからinboxをdataとして読む（checkout/実行禁止）。main制御状態と生成物を単一fast-forward commit、main head/inbox digest再照合、競合時再生成。concurrencyは補助、定期/手動reconciliationで収束、push暗黙発火に依存しない。通常固定週次公開、withdraw/期限/鍵失効は例外優先。公開commit時刻・欠落・履歴の推測リスクを承認時に説明。

### D5 移行と鮮度（SEC-07/08）
最初に旧秘密付きWorkflow停止、queued/in-progress取消、repository/environment/アクセス可能なorg secret確認、旧Token失効/削除。旧script/手動起動/旧ref/PR #3復活を防止。古いprivate表示を現行READMEから除去、marker互換保持。旧3D ActionのGraphQL出力に匿名private contributionが混じるか検証、不明なら現行表示から除去。過去履歴監査は別途、無断rewrite禁止。
collectionWeekは完全収集したUTC週開始日、未来/不正拒否、遅延/再送/再生成で変更不可。DISABLED/ACTIVE/STALE/EXPIRED/WITHDRAWNを管理。週ラベル常時表示、14日以上警告、28日以上で次回正常処理時にprivate payload/地区/表示を現行公開物から除去。失敗時保持は有効・未撤回安全版のみ。README/SVGはCI停止中自動消去不可、Pages表示抑制も配布byte削除ではない。独立手動runbookで現行main/Pages/assetを除去、必要時Pages停止。rollbackでも最新tombstone/期限/visibility評価。第三者コピー・Git履歴・CDN完全削除不可、厳密期限ならprivate由来静的配布禁止。

### D6 運用・漏洩検査（SEC-10）
秘密側ログは固定コードのみ、外部応答・原文・パス・識別子・秘密・自由stack trace禁止。公開前全候補allowlist、構造/サイズ/secret scan、実denylistは秘密側のみ、公開側合成canary。SVG全要素/属性/コメント/metadata/不可視/外部参照/埋込検査。検査不能はfail closed。Action full SHA、lockfile、固定runtime、actionlint/zizmor、PRはfixture/read-only/秘密なし、外部入力shell展開禁止。API timeout30秒、retry最大3回（401除く）、待機120秒/回超なら停止、private job deadline15分、月75分目標（週次4回＋月次1回、超過月/再実行は予算確認）、public job10分目標。RPO public24h/private週次、RTO24h目標、緊急撤回は認知後即時開始。失敗/期限/未実行を所有者へ通知。費用・quotaは実測承認。

## Risks / Trade-offs
閾値、鍵保管、権限設定、実行環境と予算は所有者承認が必要。公開履歴から推測され得る。静的公開は厳密な撤回期限を保証できない。

## Verification / Rollout
全Requirement IDに合成fixture・異常系・実CI証跡を紐付ける。旧資格情報撤去、隔離権限、実CI、公開物、漏洩検査を確認するまでP0 NO-GO。仕様PRのready/merge前に固定版OpenSpec CLI strictと独立レビュー。