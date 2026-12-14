# profile-data-security

## ADDED Requirements

### Requirement: SEC-01 収集範囲と完全性
システム SHALL 個人所有・明示許可IDのみを読み取り、全対象の所有者・visibility・権限・ページング・取得完全性を検証する。

#### Scenario: SEC-01 収集範囲と完全性の検証
- **WHEN** 未許可、業務、組織、共同開発、fork、archivedまたは欠損が存在する
- **THEN** 対象外を取得せず、許可対象の欠損時は公開しない

### Requirement: SEC-02 認証とAPI境界
システム SHALL 認証方式別のAPI、固定HTTPS host、正常空と欠損、取得中変更、timeout・retry上限を検証する。

#### Scenario: SEC-02 認証とAPI境界の検証
- **WHEN** 401/403/404/429、不正redirect、途中欠損、head変更が発生する
- **THEN** 規定の再試行または停止とし部分集計を公開しない

### Requirement: SEC-03 隔離と最小権限
システム SHALL Collector/Gateway、Publisher、Public Rendererの資格情報・実行環境を分離し、相互アクセスと生データ転送を禁止する。

#### Scenario: SEC-03 隔離と最小権限の検証
- **WHEN** Publisherがprivate APIへ、Collectorがpublic書込へアクセスする
- **THEN** 権限を拒否し、隔離不能なら手動承認またはNO-GOとする

### Requirement: SEC-04 公開前のバイト同一性
システム SHALL 秘密側で厳格検査・署名したenvelopeの正確なバイト列のみを転送する。公開Git/PR/Artifactへの書込前に検査を完了する。

#### Scenario: SEC-04 公開前のバイト同一性の検証
- **WHEN** 機密canaryまたは検査後に改変された候補がある
- **THEN** 公開前に拒否し原文をログに出さない

### Requirement: SEC-05 寄与制限と推測リスク
システム SHALL 最低N=5、支持repo数3、言語生比率5%、全体最大repo寄与25%、カテゴリ最大寄与50%、5%単位丸め、LOOと公開履歴差分審査を適用する。Othersも検査する。

#### Scenario: SEC-05 寄与制限と推測リスクの検証
- **WHEN** 巨大repoが80%を占める、Othersが少数由来、LOOで表示集合または丸め値が5ポイント超変化する
- **THEN** 安全でない指標を抑制し再審査、不能なら非公開

### Requirement: SEC-06 署名付き公開契約
システム SHALL 固定schema、canonical JSON、SHA-256 digest、Ed25519署名、承認済みepoch、単調sequence、高水位、撤回tombstoneを検証する。

#### Scenario: SEC-06 署名付き公開契約の検証
- **WHEN** 古いepoch/sequence、同sequence異digest、署名不正、撤回後の再送または状態欠損が発生する
- **THEN** 拒否し、同sequence同digestのみno-op、欠損時はprivate表示を停止する

### Requirement: SEC-07 鮮度と撤回
システム SHALL UTC collectionWeekから14日以上でstale、28日以上で次回正常処理時に現行private由来表示を除去する。CI停止中の静的消去は保証しない。撤回・期限・鍵失効をrollbackより優先する。

#### Scenario: SEC-07 鮮度と撤回の検証
- **WHEN** CIが長期停止する、withdraw後にrollbackする、または鍵失効が発生する
- **THEN** 静的表示の限界を明示し手動撤回経路を用い、旧データを復活させない

### Requirement: SEC-08 旧経路遮断
システム SHALL 旧Workflow停止・実行取消、旧Token失効/公開Secrets削除、旧ref/PRからの復活防止を確認し、未再認証のprivate集計とprivate混入不明のグラフを現行表示から除去する。

#### Scenario: SEC-08 旧経路遮断の検証
- **WHEN** 旧PR #3、旧手動経路、秘密付き実行または未確認のグラフが残る
- **THEN** private機能をNO-GOとし安全な公開のみの代替表示にする

### Requirement: SEC-09 Writerと競合
システム SHALL inbox/mainのwriter権限を分離し、最新状態の再照合とfast-forward CASを使用する。権限境界を実証できなければ手動承認またはNO-GOとする。

#### Scenario: SEC-09 Writerと競合の検証
- **WHEN** 並行更新、pending置換、main変更、withdrawが競合する
- **THEN** 古い候補を破棄し撤回優先で収束する

### Requirement: SEC-10 漏洩検査と運用
システム SHALL 非公開コード・識別子・秘密・正確な量・内部ログを公開しない。固定SHA Action、秘密なしPR、公開前全候補検査、API予算・監視・復旧を検証する。

#### Scenario: SEC-10 漏洩検査と運用の検証
- **WHEN** JSON/SVG/ログ/Artifactにcanaryが混入、または予算を超過する
- **THEN** 安全停止し、公開ログに原文を出力しない
