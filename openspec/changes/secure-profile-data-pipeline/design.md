# Design: secure-profile-data-pipeline

## Context
旧公開CIの401・秘密付き経路を解消する。第2回レビューのTOCTOU、rollback、再送、権限の反例を受け、公開inboxを廃止する。

## Goals / Non-Goals
- Goal: 署名付き公開契約と単一Authority、3状態機械、検証可能な不変条件。
- Non-goal: 非公開コード・個別情報の公開、即時/完全撤回の保証、管理者承認迂回。

## Decisions
規範の正本は [profile-data-security spec](specs/profile-data-security/spec.md) SEC-01〜12。矛盾時はspecを優先し、変更は新規レビュー。旧inbox ref方式は採用しない。

### D1 実行境界
初期は所有者管理の手動Coordinatorと独立したprivate Gateway。自動化は別の隔離環境で権限を実証した後。App installation tokenは GET /installation/repositories、fine-grained PATは GET /user/repos または許可ID照合。Metadata read、Manifest必要時Contents read（ファイル単位制限ではない）。API URL固定、tree/commit・正常空・欠損をSEC-02に従う。生データは秘密側で期限管理、実行終了時一時データ削除。Collector/Gateway署名鍵と公開Writer資格情報を別環境へ。handoffは非公開でACL付き、検査済みenvelopeのみ。秘密側署名鍵とowner control鍵を別保管。公開側にprivate read権限を持たせない。

### D2 Authorityと公開操作
所有者管理の永続journal（例: 単一ホストSQLite transactionと保護された独立checkpoint、実装方式はPoCで決裁）を正本とする。checkpoint更新・復旧照合をPoCで実証するまでprivate公開不可。公開Gitは投影、失われたjournalを過去の公開commitだけから自動復元しない。単一Writerのロックと耐久in-flight記録、別認証のowner撤回latchを使う。停止/失効で鍵をフェンスし、外部送信不明のまま新Writerを起動しない。通常のGit更新は非forceのfast-forward、親head一致をread-back。別ref CASやActions concurrencyに依存しない。公開object送信を含む外部I/Oの競合は完全に排除できないためSEC-09の照合・補償・ACK。所有者による旧版復元も同じ制御を要求。公開時刻・欠落・過去公開履歴からの推測は残る。

### D3 公開データと署名
SEC-05/06/07を正とする。RFC 8785 JCS、RFC 8032 pure Ed25519、SHA-256の既存実装、合成vector固定。owner trust configで対象/用途/epoch/policy/鍵を管理。集計はbyte比のみ、技術IDはManifest証拠必須、採用率等は内部のみ。閾値は安全側の初期規範であり実データの評価後変更するなら新policyと所有者承認。許可対象・policy変更や審査不適合は単なるAPI障害と異なり既存版も停止。公開回数制限はjournalで永続化。

### D4 フェーズ
P0-Aで旧Token失効/旧CI停止/旧表示除去、public-only fallbackと最小validator/Authority/Writer、合成データの実CI・漏洩/撤回テストを完了。P0-Bは非公開環境の実権限・実集計・署名鍵と復旧・所有者release authorizationの順。P0-B readinessの検証に実データの公開を要求しない。P1-A公開のみはP0-A後、private統合P1-BはP0-B confirmedとP1-A後。公開のみモードの自動CIからprivate連携モードへはWriterを切替・旧資格情報を失効させる。初期private由来の公開surfaceはREADME/SVGのみ、Pages/履歴には配布しない（別Changeが必要）。

## Risks / Trade-offs
GitHub権限/Ruleset/ネットワークの実効性、署名鍵・所有者端末・Gateway侵害、公開履歴の差分推測、外部サービス停止は残存リスク。運用負荷低減よりfail-closedを優先。静的公開は絶対的な期限保証・完全削除ができない。

## Verification / Rollout
SEC-01〜12の個別ScenarioとINV-01〜12の対応テスト、CLI strict、独立レビュー、実権限negative test、障害注入・手動復旧。仕様PRの検証と実運用GOを区別する。

## References
- https://www.rfc-editor.org/rfc/rfc8785
- https://www.rfc-editor.org/rfc/rfc8032
- https://docs.github.com/en/rest/git/refs
- https://docs.github.com/en/actions/concepts/workflows-and-actions/concurrency
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
