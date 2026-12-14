# profile-data-security

## ADDED Requirements

### Requirement: SEC-01 許可対象と取得完全性
システム SHALL 個人所有で明示許可された非公開repository IDのみを分析し、業務・組織・共同開発・fork・archivedを除外する。許可IDとowner/visibilityを照合し、欠損・不明・不完全なbatchを成功としない。取得・公開判定は別状態とする。

#### Scenario: SEC-01-01 対象外IDを検出
- **WHEN** 対象外IDを検出
- **THEN** 対象外の内容を読まず、許可対象のみ分析する

#### Scenario: SEC-01-02 許可対象の照合が欠損
- **WHEN** 許可対象の照合が欠損
- **THEN** batchはFAILEDとなり新規snapshotを発行しない

#### Scenario: SEC-01-03 許可の取消を検出
- **WHEN** 許可の取消を検出
- **THEN** SEC-07により旧版を停止・撤回する

### Requirement: SEC-02 API境界とエラー分類
システム SHALL HTTPS api.github.comのみを使用し、App/PAT別の許可ID照合、ページング、redirect、schema、取得前後の観測head、tree完全性を検証する。Manifestは固定commit・許可種別/パス/サイズの構造化解析のみ。clone、任意本文、private活動ログ取得は禁止する。言語APIは観測byteでcommitとの原子的整合性を保証しない。過去値を新規成功と偽らない。

| 結果 | 分類と処置 |
|---|---|
| 200 正常空map/固定tree上の不存在 | 正常空/正常不存在、欠損と区別 |
| 401 | AUTH_FAILED、再試行せず秘密側診断 |
| 403/429で明示rate limit | TRANSIENT、Retry-After/reset内のbounded retry |
| その他403/404、権限・visibility不明 | ACCESS_UNKNOWN、空扱い不可 |
| 5xx/timeout | TRANSIENT、上限内retry |
| truncated tree、schema異常、途中欠損、head変化 | INCOMPLETE、再取得または停止 |

一時障害以外は旧版適格性をSEC-07で再評価する。API列挙で対象外metadataが返る場合は即時破棄し、内容取得・永続化を禁止する。

#### Scenario: SEC-02-01 401を受信
- **WHEN** 401を受信
- **THEN** 失敗として停止し公開側でTokenを再発行しない

#### Scenario: SEC-02-02 明示rate limitを受信
- **WHEN** 明示rate limitを受信
- **THEN** 上限内だけ待機し、超過時に停止

#### Scenario: SEC-02-03 403/404を受信
- **WHEN** 403/404を受信
- **THEN** 正常空と扱わない

#### Scenario: SEC-02-04 treeがtruncatedまたはhead変化
- **WHEN** treeがtruncatedまたはhead変化
- **THEN** 完全な取得を再試行または失敗

#### Scenario: SEC-02-05 正常空mapを受信
- **WHEN** 正常空mapを受信
- **THEN** 正常空として分母規則に従う

### Requirement: SEC-03 信頼境界とWriter
システム SHALL 非公開読取専用Collector/Gateway、公開書込専用Publication Coordinator、公開CIを隔離する。Gateway署名鍵はPublisher/公開CIに渡さない。公開CIは非公開資格情報・生データ・実allowlistを持たない。旧public inbox方式を廃止し、署名済み候補は非公開の隔離handoffに保持する。公開mainへの生成物更新は単一の認可済みWriterのみ。初期は所有者管理の手動Coordinatorを既定とし、自動化は隔離・全公開経路の実効権限を実証した場合のみ許可する。

公開のみモードでは公開CIがWriterになれる。private連携モードへ移行する際は旧Writer停止・実行取消・資格情報失効/権限除去・in-flight照合後、CoordinatorのみをWriterにする。兼用不可。公開CIは検証と公開データ生成に限定し、private由来成果物を独自に再公開しない。手動操作も同じ制御契約を遵守する。GitHub Contents writeをパス単位権限とは仮定しない。main/他branch/tag/Release/Git object/PR/dispatch/Workflow/Pages/バイパスを含む公開経路を確認し、権限境界が実証できなければ自動private公開禁止。管理者・Coordinator侵害は残存信頼リスクとする。

#### Scenario: SEC-03-01 Publisherからprivate APIまたはCollectorからpublic writeを試す
- **WHEN** Publisherからprivate APIまたはCollectorからpublic writeを試す
- **THEN** 拒否される

#### Scenario: SEC-03-02 Writer移行中に旧CIが書込を試す
- **WHEN** Writer移行中に旧CIが書込を試す
- **THEN** 旧権限で書込できないことを確認するまでprivate連携NO-GO

#### Scenario: SEC-03-03 自動Publisherの全公開経路の制約を証明できない
- **WHEN** 自動Publisherの全公開経路の制約を証明できない
- **THEN** 自動経路を無効にし、所有者管理の検査済み手動経路のみ許可

### Requirement: SEC-04 公開前のbyte検査
システム SHALL 秘密側で固定schemaから候補を再構築・検査・署名し、隔離handoffには検査済みcanonical envelopeの正確なbyte列だけを渡す。Coordinatorは署名、digest、最新承認・期限・撤回・schemaを再確認する。公開Git objectを含め、public ref/PR/log/Artifact/Pagesへの送信前に全候補byteを検査する。公開CIの検査は二次防御。生データのjob output/artifact/cache、共有checkout/runner、任意manifest実行、未承認外部通信を禁止する。

#### Scenario: SEC-04-01 検査後に候補byteを改変
- **WHEN** 検査後に候補byteを改変
- **THEN** 公開object作成前に拒否

#### Scenario: SEC-04-02 機密canaryが候補・生成物に混入
- **WHEN** 機密canaryが候補・生成物に混入
- **THEN** 公開前に拒否し原文を出力しない

#### Scenario: SEC-04-03 候補が署名済みだが最新承認を失っている
- **WHEN** 候補が署名済みだが最新承認を失っている
- **THEN** 転送・公開を拒否

### Requirement: SEC-05 集計公開アルゴリズム
システム SHALL byte比の公開を次の決定手順に従って行う。閾値はv1の初期規範値であり変更には新policy承認・旧版再審査が必要。

1. 完全取得済みの許可repo集合（正常空も含む）N>=5、総byte>0、全体最大repo寄与<=25%を要求。失敗なら言語ベクトル空。技術名はN>=5を独立に要求する。
2. 固定公開辞書の言語で支持repo>=3、生byte比>=5%、カテゴリ内最大repo寄与<=50%のみ個別候補。その他の全byteをOthersへ合算。Othersも支持>=3、寄与<=50%を満たすこと（byte=0なら不要）。不合格ならベクトル空。
3. 最大剰余法20単位、同率はASCII ID昇順、0単位除去。0単位のbyteはOthersに再統合して再検査。非空の表示ベクトルは合計100%。
4. 各repoを1件除外し、同じ辞書・同じ候補選択ルール・全体/カテゴリ寄与条件・丸めを再計算（最低N条件のみ除外）。表示集合変化、任意カテゴリ5ポイント超変化、または除外後の全体条件不合格を検出。影響する個別カテゴリを辞書順で一括抑制しOthersに移し、全手順を再実行。全体/Others不合格または抑制対象なしで不安定ならベクトル空。各反復は個別候補を減らし辞書サイズ+1回以内で終了。技術IDはManifestによる支持>=3、LOO後も公開可のもののみ（実質支持>=4）。
5. 旧READMEを含む取得可能な公開履歴、許可集合・辞書・policyの変更、指標間の組合せを秘密側で審査。判定不能・不適合は公開停止/SEC-07撤回。初回・対象/辞書/policy変更は所有者承認。その他は承認済みpolicyで審査、基準不明なら手動承認。匿名性保証ではない。公開値はbyte比であり均等加重/工数/能力と偽らない。

#### Scenario: SEC-05-01 1repoが80%を占める
- **WHEN** 1repoが80%を占める
- **THEN** 言語ベクトルを空にする

#### Scenario: SEC-05-02 Othersの支持/寄与が不合格
- **WHEN** Othersの支持/寄与が不合格
- **THEN** 言語ベクトルを空にする

#### Scenario: SEC-05-03 支持3件の技術をLOOする
- **WHEN** 支持3件の技術をLOOする
- **THEN** 技術IDを抑制する

#### Scenario: SEC-05-04 丸め同率または反復抑制が発生
- **WHEN** 丸め同率または反復抑制が発生
- **THEN** 辞書順で決定的に終了し非空合計100%

#### Scenario: SEC-05-05 過去公開履歴との照合が不能
- **WHEN** 過去公開履歴との照合が不能
- **THEN** 新規公開せず旧版適格性を再審査する

### Requirement: SEC-06 署名付きEnvelope v1
システム SHALL 以下を公開契約の正本とし、未知キー・重複JSONキー・不正UTF-8/BOM・非canonical encoding・範囲外・自由文を拒否する。envelope全体<=16384 byte。RFC 8785 JCSを使用し、UTF-8、末尾改行なし。整数はJSON整数1〜9007199254740991、schemaVersionのみ1固定。公開鍵は別の所有者承認済みtrust configで管理し、envelope内で指定された鍵を無条件に信頼しない。

| bodyキー（全て必須） | 型・制約 |
|---|---|
| schemaVersion | 1 |
| audience | 固定値 Lamy210/Lamy210（OSS版は承認済み対象別に設定） |
| purpose | 固定値 living-snow-world/private-summary |
| epoch / sequence | 正整数、公開制御専用、private件数と無関係 |
| kind | snapshot または withdraw |
| policyVersion | 正整数、承認済み公開policy |
| collectionWeek | snapshotはUTC月曜の日付YYYY-MM-DD、withdrawはnull |
| keyId | 承認済み公開鍵ID、ASCII [a-z0-9-]、1〜32文字 |
| payload | snapshotは下記object、withdrawはnull |

payloadはlanguageShares配列（各要素はid、percentの2キー、percent=5〜100の5刻み整数、固定辞書ID昇順、一意、Othersは固定ID others、非空時合計100、空は抑制）、technologyGroups配列（固定辞書ID昇順、一意）のみ。IDはASCII [a-z0-9-]、1〜32文字、承認辞書外禁止。辞書最大128言語/128技術。2配列とも空のsnapshotは発行せず撤回/停止を適用。

外側objectはbody、digest、signatureの3キーのみ。署名対象M = UTF-8の固定文字列 living-snow-world-envelope-v1 にNUL byte 0x00を連結し、さらにJCS(body)のUTF-8 byteを連結したもの。digest=SHA-256(M)の小文字hex64桁、signature=RFC8032 pure Ed25519でMに直接署名した64byteの小文字hex128桁（digest自体への署名ではない）。外側もJCSで正規化しbyte一致を確認。既存cryptoライブラリのみ使用し、公開合成test vectorを固定する。

snapshot鍵とowner control鍵を分離し、trust configで用途・audience・epoch・policyVersion・有効性を照合。withdrawはowner control鍵のみ（通常署名鍵が失効しても停止可能）。鍵設定の変更は所有者の別認証された制御操作でのみ承認。署名は匿名性・内容の無害性を保証しない。

#### Scenario: SEC-06-01 正規な合成vectorを検証
- **WHEN** 正規な合成vectorを検証
- **THEN** body/digest/署名/outer byteが一致する

#### Scenario: SEC-06-02 別audience、別purpose、未知鍵、用途違い、非canonical、重複キー、改変を入力
- **WHEN** 別audience、別purpose、未知鍵、用途違い、非canonical、重複キー、改変を入力
- **THEN** 公開前に拒否

#### Scenario: SEC-06-03 snapshot鍵を失効させowner controlでwithdraw
- **WHEN** snapshot鍵を失効させowner controlでwithdraw
- **THEN** 通常鍵を使わず停止できる

### Requirement: SEC-07 適格性・鮮度・撤回
システム SHALL UTC collectionWeekを完全取得した週の月曜とし、将来週・不正日・28日以上経過した候補を発行時/公開直前/受理時に拒否する。収集週は再署名・再送・再生成で更新不可。全epochを通じて収集週を逆行させない。通常snapshotはUTC週1回かつ同一収集週の新規公開は1回のみ（再送no-op、withdrawは例外）。14日以上28日未満はSTALE。ACTIVE/STALEの既存版保持は、承認済みpolicy・対象・鍵・期限が有効と確認できた一時通信障害のみ許容する。

| 理由 | 旧版処置 |
|---|---|
| TRANSIENTで旧適格性確認済み | 有効期限内の既存版保持、新規発行なし |
| AUTH_FAILED/ACCESS_UNKNOWN/INCOMPLETEで適格性不明 | BLOCKED、private表示停止、所有者確認 |
| 許可取消/対象変更/policy変更/寄与・差分審査不合格 | BLOCKEDまたはWITHDRAWN、旧版再公開禁止。再承認と必要な新epoch |
| 鍵失効/所有者撤回 | WITHDRAWN、同epoch不可逆 |
| 28日以上 | EXPIRED、次回処理または手動経路で現行private由来を除去 |

静的READMEはCI停止中自動削除不能。常に収集週と静的更新限界を明記。過去Git/第三者コピー/CDNの消去保証なし。厳密な期限や即時撤回が必須ならprivate由来データを静的配布しない。

#### Scenario: SEC-07-01 高sequenceだが収集週が逆行
- **WHEN** 高sequenceだが収集週が逆行
- **THEN** 拒否

#### Scenario: SEC-07-02 同一週の新規snapshotを送る
- **WHEN** 同一週の新規snapshotを送る
- **THEN** 拒否、同一byte再送のみno-op

#### Scenario: SEC-07-03 14日・28日境界を評価
- **WHEN** 14日・28日境界を評価
- **THEN** それぞれSTALE・EXPIRED

#### Scenario: SEC-07-04 一時通信障害と許可取消を別々に発生
- **WHEN** 一時通信障害と許可取消を別々に発生
- **THEN** 前者は適格版のみ保持可、後者は停止/撤回

#### Scenario: SEC-07-05 CI停止中に期限到達
- **WHEN** CI停止中に期限到達
- **THEN** 自動消去を保証せず手動経路で除去

### Requirement: SEC-08 移行と旧経路遮断
システム SHALL P0-Aの最初に旧Workflowを停止、queued/in-progressを取消し、旧Token失効・公開repo/environment/アクセス可能org Secretsからの削除・旧ref/PR #3による復活防止を管理者証跡で確認する。旧未再認証private集計を現行READMEから除去しmarker互換を維持する。既存3D graphがpublic-onlyと実証できないなら表示を除去して公開のみ代替にする。過去履歴/ログ/Artifactは別途監査し無断rewriteしない。

#### Scenario: SEC-08-01 旧Workflow/Token/未確認グラフが残る
- **WHEN** 旧Workflow/Token/未確認グラフが残る
- **THEN** P0-A GOを拒否

#### Scenario: SEC-08-02 旧PR/旧refの実行を試す
- **WHEN** 旧PR/旧refの実行を試す
- **THEN** 秘密付き旧経路が復活しない

### Requirement: SEC-09 公開制御・永続化・線形化
システム SHALL 単一の所有者管理Publication Authorityに、公開Gitから独立した耐久性のあるjournal/checkpoint（epoch、発行済sequence/digest、受理済sequence/digest、最終収集週、最終通常公開週、policyVersion、鍵状態、撤回latch、in-flight operation、ack）を保持する。所有者のみの別認証制御・保護された復旧checkpointを正とし、mainの状態は検証可能な投影とする。初回は明示BOOTSTRAP承認が必要、欠損/復元不整合を初回とみなさない。発行者も同じjournalでsequenceを予約し、同sequence異digestの再発行禁止、失敗sequenceの再利用禁止。withdraw latchは永続化し、同epochの発行・受理を停止、再公開は承認済み新epochのみ。旧epochの無効化は新epochの許可より先に確定する。最終収集週はepoch間で継承する。

| 操作 | 線形化点・義務 |
|---|---|
| 発行/承認 | Authorityの耐久transactionに候補digest/seqと承認を記録。公開前に承認を再照合 |
| 撤回受領 | Authorityにowner操作またはpolicy不適合を耐久記録しlatchを立てる。以降新規private publish開始禁止 |
| 公開開始 | 単一Writerが最新journal・main head・期限・権限を照合しin-flightを耐久記録した時点。mainへの送信前に全byte検査 |
| Git反映 | 1つのfast-forward commitに制御投影と生成物を含め、親head一致を確認。GitHub側Ref更新の成功をread-backで確認 |
| 撤回適用 | private-free commitの反映と現行対象surfaceの照合（Pages対象の場合は停止/置換）、未解決in-flightの解消 |
| 撤回完了ACK | 管理下の現行公開面の検証後のみ。第三者コピーを含まない |

Authorityの状態変更と外部送信は単一Writerで直列化するが、外部Git更新と内部transactionの原子性は保証しない。撤回受領と既開始I/Oの競合時は新規送信停止・取消可能な処理を取消・結果照合・private-free補償を優先し、撤回完了まで状態REVOKING。撤回がdurableになった後に新規private publishを開始してはならない。既開始I/Oの遅延成功は検出・補償対象であり即時撤回を保証しない。応答timeout/クラッシュ時は結果を不明扱いとしGit/公開面をread-backし、確定前にprivate再送・新epoch・failoverを禁止。旧Writerの停止/権限失効/in-flight解消を確認してから復旧する。公開candidateのGit object作成も送信開始に含む。main head変更時は再取得・再生成・検査。concurrency group/pending順序に依存しない。reconciliationは定期/手動で行い、撤回は通常予算・生成より優先。

#### Scenario: SEC-09-01 withdrawが公開開始より先に記録される
- **WHEN** withdrawが公開開始より先に記録される
- **THEN** private送信を開始しない

#### Scenario: SEC-09-02 withdrawがGit更新in-flight中に到着
- **WHEN** withdrawがGit更新in-flight中に到着
- **THEN** REVOKINGとなり遅延成功を照合しprivate-free補償、ACKを早出ししない

#### Scenario: SEC-09-03 Git応答がtimeoutまたはprocessがcrash
- **WHEN** Git応答がtimeoutまたはprocessがcrash
- **THEN** 不明として照合し、private再送を停止

#### Scenario: SEC-09-04 main/Authorityの状態を古いbackupに戻す
- **WHEN** main/Authorityの状態を古いbackupに戻す
- **THEN** checkpoint照合不能ならBLOCKED、古いepoch/seqを受理しない

#### Scenario: SEC-09-05 同seq同digest再送/同seq異digest再送
- **WHEN** 同seq同digest再送/同seq異digest再送
- **THEN** 前者no-op、後者拒否

#### Scenario: SEC-09-06 withdraw後に同epoch snapshotまたは新epoch未承認
- **WHEN** withdraw後に同epoch snapshotまたは新epoch未承認
- **THEN** 拒否

#### Scenario: SEC-09-07 旧Writerの資格情報が有効なままfailover
- **WHEN** 旧Writerの資格情報が有効なままfailover
- **THEN** 新Writerを起動しない

### Requirement: SEC-10 漏洩検査と運用
システム SHALL 公開前の全ファイルallowlist、strict schema、サイズ、secret/canary、SVG全要素/属性/コメント/metadata/不可視/参照、生成物・ログ・Artifactを検査する。実denylistは秘密側のみ。固定エラーコード以外の原文/識別子/自由stack traceをログへ出さない。Action full SHA、lockfile、固定runtime、actionlint/zizmor、秘密なしread-only PR、外部入力shell展開禁止。API timeout30秒、retry最大3回（401除く）、待機120秒/回超停止、private通常job deadline15分。月5回週次＋全件1回なら90分、再実行/監視は別枠、緊急撤回用の実行枠を確保。予算/無料枠は未確認で所有者承認が必要。RPO public24h/private週次、通常RTO24h目標（検知から）、撤回認知後即時開始、正常環境で1時間以内の現行面確認を初期目標とし、未達は通知・手動停止。GitHub障害時は保証不能。

#### Scenario: SEC-10-01 canary/未知ファイル/危険SVGが検出される
- **WHEN** canary/未知ファイル/危険SVGが検出される
- **THEN** 公開前停止し固定コードのみ出力

#### Scenario: SEC-10-02 5週月またはretryが予算を超過
- **WHEN** 5週月またはretryが予算を超過
- **THEN** 通常収集を抑制し撤回用枠を優先

#### Scenario: SEC-10-03 撤回確認が1時間未達
- **WHEN** 撤回確認が1時間未達
- **THEN** 所有者へ通知し手動停止経路を実行

### Requirement: SEC-11 状態機械
システム SHALL Collection、Publication、Deploymentを独立状態として管理し、以下の遷移以外を拒否する。省略されたeventは状態不変または明示拒否。Collection VERIFIEDは公開許可ではない。Deployment CONFIRMEDはPublicationの有効性を延長しない。

| Collection 現状態 | event/guard | 次状態 |
|---|---|---|
| IDLE/FAILED/BLOCKED/VERIFIED | 許可された新batch開始 | COLLECTING |
| COLLECTING | 全取得完了 | VALIDATING |
| COLLECTING/VALIDATING | 一時/取得失敗 | FAILED |
| COLLECTING/VALIDATING | 権限/policy不適合 | BLOCKED |
| VALIDATING | 完全性・集計検査PASS | VERIFIED |

| Publication 現状態 | event/guard | 次状態 |
|---|---|---|
| DISABLED | 明示bootstrap＋P0-B承認 | READY（private表示なし） |
| READY/ACTIVE/STALE/EXPIRED | 正規snapshot、未撤回、単調週/seq、承認済み、期限内、publish開始/結果照合 | ACTIVEまたはSTALE（収集週で判定、Git反映確認後） |
| ACTIVE | 14日到達 | STALE |
| ACTIVE/STALE | 28日到達 | EXPIRED、除去要求 |
| READY/ACTIVE/STALE/EXPIRED | 適格性不明/状態不整合 | BLOCKED、除去要求 |
| READY/ACTIVE/STALE/EXPIRED/BLOCKED | 撤回/鍵失効/明示取消 | REVOKING、latch不可逆 |
| REVOKING | in-flight解消＋現行面の除去確認 | WITHDRAWN |
| BLOCKED | 適格性再確認と所有者承認、latchなし | READY（旧版自動復活なし） |
| WITHDRAWN | 旧epoch無効化・新epochの明示承認 | READY |

EXPIREDからは新しい有効収集週のみ。FAILED/不明I/Oは別Deployment状態で管理し、新規private送信を停止。撤回latchは状態ラベルより優先し、WITHDRAWN以前でも同epoch snapshot禁止。

| Deployment 現状態 | event/guard | 次状態 |
|---|---|---|
| IDLE/FAILED/CONFIRMED/REVOKED | 最新許可入力でbuild | BUILT |
| BUILT | 全検査PASS | VERIFIED |
| VERIFIED | Authority開始許可（private-free撤回処理を含む） | IN_FLIGHT |
| IN_FLIGHT | 外部成功read-back | DEPLOYED |
| DEPLOYED | 現行公開面のdigest/URL確認 | CONFIRMED |
| BUILT/VERIFIED/IN_FLIGHT/DEPLOYED | エラー | FAILED（外部結果不明ならUNKNOWN） |
| UNKNOWN | 外部結果確定＋再照合 | DEPLOYEDまたはFAILED |
| 任意 | 撤回/期限/不適合、旧候補を破棄 | REVOKING（in-flight照合を含む） |
| REVOKING | 禁止情報除去確認 | REVOKED |

README/Git/PagesはsurfaceごとにDeploymentを記録する。UNKNOWN/REVOKING中に新規private公開を開始しない。Pages private由来配布はv1非対象、後続変更で別途承認。

#### Scenario: SEC-11-01 Collection VERIFIEDだがPublication DISABLED
- **WHEN** Collection VERIFIEDだがPublication DISABLED
- **THEN** private公開不可

#### Scenario: SEC-11-02 期限到達・撤回・通常更新が競合
- **WHEN** 期限到達・撤回・通常更新が競合
- **THEN** 撤回latch/期限優先、ACKは除去確認後

#### Scenario: SEC-11-03 Deployment CONFIRMEDのままPublication EXPIRED
- **WHEN** Deployment CONFIRMEDのままPublication EXPIRED
- **THEN** private-free除去を要求し鮮度を延長しない

#### Scenario: SEC-11-04 未定義遷移を実行
- **WHEN** 未定義遷移を実行
- **THEN** 拒否し安全状態を維持

### Requirement: SEC-12 セキュリティ不変条件とGO
システム SHALL 全フェーズで以下の不変条件を満たし、fixture/状態遷移/実権限の証跡を紐付ける。

| ID | 不変条件 |
|---|---|
| INV-01 | 公開CIは非公開読取資格情報を持たない |
| INV-02 | Publisherは非公開生データを読めずCollectorは公開書込不可 |
| INV-03 | 未検査byteは公開object/ref/PR/log/Artifactに送信不可 |
| INV-04 | Authorityの高水位・最終収集週は後退不可 |
| INV-05 | 撤回latch後に同epoch snapshot発行/開始不可 |
| INV-06 | 新sequenceや新epochで古い収集週を復活させない |
| INV-07 | 撤回/期限/policy不適合は旧版保持に優先 |
| INV-08 | 非公開個別repo/活動を施設・seed・道路・履歴へ対応させない |
| INV-09 | 公開物は許可済み入力と検査済みbyteからのみ生成 |
| INV-10 | 権限・状態・外部結果不明は成功としない |
| INV-11 | rollbackは最新のlatch/epoch/期限/visibilityを守る |
| INV-12 | 静的公開・第三者コピーの完全削除/即時停止を保証しない |

P0-A Foundation GOは旧経路停止/旧表示除去、schema/署名/Authority/最小public writer・private-free fallbackの合成fixture実CI、漏洩検査、緊急停止検証。P1公開のみMVPはP0-A以降、P0-Bに依存しない。P0-B readinessは秘密側隔離・許可リスト・実権限・署名鍵/復旧checkpoint・実集計の秘密側審査・所有者承認（公開せず実証）を必要とする。P0-B release authorization後に初回private公開を許可し、現行面の確認でrelease confirmed。P1-B private統合はP0-B confirmedとP1-A GO後。P2/P3は公開のみで進行可、private由来Pages/履歴はv1禁止。仕様PRのmerge前に固定版OpenSpec CLI strictと独立レビュー、実装GOとは分離。

#### Scenario: SEC-12-01 P0-A未達または旧経路がactive
- **WHEN** P0-A未達または旧経路がactive
- **THEN** private公開禁止

#### Scenario: SEC-12-02 P0-A GOでP0-B未承認
- **WHEN** P0-A GOでP0-B未承認
- **THEN** 公開のみMVPの開発/公開可

#### Scenario: SEC-12-03 P0-B readinessだけが完了
- **WHEN** P0-B readinessだけが完了
- **THEN** 実private公開は所有者release authorizationまで禁止

#### Scenario: SEC-12-04 不変条件違反を検出
- **WHEN** 不変条件違反を検出
- **THEN** 公開停止し必要な撤回を実行
