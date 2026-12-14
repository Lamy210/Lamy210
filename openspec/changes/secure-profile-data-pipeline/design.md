# Design: secure-profile-data-pipeline

## Context
既存の公開CIが非公開リポジトリへアクセスし、認証失敗時に集計が更新されない。分析と公開を分離し、私有データの非露出を最優先にする。

## Goals / Non-Goals
- Goal: 401診断・鮮度、個人所有許可リスト、Private Collector分離、旧Token撤去、公開スキーマ、漏洩検査、Actions強化。
- Non-goal: 未承認の非公開情報の公開、既存秘密付き経路への回帰、管理者承認の迂回。
- 依存: なし。非公開データを利用する後続Changeの本番公開をブロックする。

## Decisions
### D1 信頼境界
Private Collectorは専用非公開リポジトリまたは信頼できるローカル環境で実行する。実体の作成・許可対象・認証方式は所有者承認が必要。公開側に非公開読取権限を持つ資格情報を置かない。取得用認証は選択リポジトリのMetadata read、Manifest分析時のみContents read。GitHub App短寿命Token優先、fine-grained PATは代替。公開転送は対象公開repoのみへの書込権限を持つ別主体を使い、取得用Tokenを渡さない。公開側のGITHUB_TOKENはjob単位最小権限。fork PR・pull_request_target・外部入力から秘密付き処理を起動しない。秘密付き実行は承認済みref・保護された実行環境のみ。
### D2 取得と公開契約
対象は個人所有かつ明示許可されたrepository ID、非fork、非archived（履歴集計は別承認）、業務・組織・共同開発は除外。所有者ID・visibility・許可リストを毎回照合し、404/403は欠損であり空repoと扱わない。APIホストをapi.github.comに固定、redirect・pagination URLも検査。応答を構造検証、bounded retryとdeadline、401は再試行せず停止。429/secondary rate limitはRetry-After等に従う。manifestは許可されたファイル種別を上限付きで読み、実行しない。コードclone、任意本文、コミットメッセージは取得しない初期構成。
公開snapshot v1は schemaVersion、公開週（UTC週の固定ラベル）、languageShares（固定辞書の言語IDと5%刻み整数）、technologyGroups（固定辞書の承認済みID）だけ。未知キー、自由文、URL、正確な量・件数、リポジトリ識別子、非公開活動量を禁止。値の上限、重複、並び順、合計100、サイズを検証。内部の採用件数>=3かつ構成比>=5%の言語のみ候補、その他をOthersへ。最小母集団5件未満は集計自体を非公開。最大剰余法（20単位、同率は固定辞書順）で丸め、抑制カテゴリを再表示しない。技術名も最低3件、固定辞書＋公開承認必須。これらは推測リスク緩和であり匿名性保証ではない。前回との差分・対象変更・少数母集団・公開履歴をprivate側で審査し、危険なら公開しない。初回と公開範囲変更は所有者承認。週次以上の頻度で公開しない。非公開の活動履歴、正確な更新時刻、障害詳細を公開しない。
### D3 移行・鮮度・障害時
先に旧Workflowの秘密付き実行を停止し、旧Tokenを失効/公開repoから削除（管理者証跡）。古い集計は最終変更日を検証し、「過去の集計・現在の状態ではない」と明記するか非表示。新しい経路の本番確認前は非公開データを描画しない。初回安全snapshotを審査後に切替。公開側には粗い公開週と、14日超でstale表示、28日超で非表示（提案値）。401、取得不完全、公開拒否では成功週を進めない。直近の安全な公開済み版のみ保持し、明示的な公開撤回はstale維持より優先し公開側から除去。rollbackで旧Tokenや旧収集経路を復活させない。既存Git履歴は公開済みであり、削除で第三者コピーを回収できない。インシデント時は停止・失効・影響調査・必要な履歴/ログ/Artifact削除と通知を行う。
### D4 漏洩防止
秘密側で正規化後の厳格スキーマから再生成し、公開側は同じ契約を独立検証。実データのdenylistは秘密側のみ保持。公開側のテストは合成canaryのみ。ログは固定エラーコード、秘密や応答、パス、識別子をprintしない。秘密側の生データ・キャッシュ・Artifact・source mapを公開経路へ渡さない。公開前に全候補ファイルをallowlist、サイズ、構造、secret scannerで検査し、SVGの全要素/属性・コメント・不可視文字・URL・エンコードも検査。ログ検査は予防に代わらない。権限違反、検査失敗、不明な状態はfail closed。
### D5 Actions
Actionはレビュー済みfull commit SHA固定、依存lockfile・固定runtime、actionlint/zizmor/secret scanを導入。CIのPR検証はfixtureのみ、書込・秘密なし。公開writerは明示許可された生成パスのみを単一concurrency groupで更新し、古いheadへのforce push禁止。bot生成物だけのpushを再トリガーしない設計。公開Token削除・Workflow無効化・実際の権限は管理者操作で確認、秘密値は報告しない。

## Risks / Trade-offs
- 公開済みGit/Pages情報は第三者に複製され得る。推測リスクをゼロとは主張しない。
- 未検証の性能・費用・認証設定は仮説であり、実測・承認をGO条件とする。
- 仕様の変更はレビューし、後続Changeの契約と照合する。

## Verification / Rollout
- 合成fixtureによる単体・統合・漏洩テスト、独立レビュー、実行証跡を要求する。
- 本番公開前に管理者設定、権限、生成物、公開URLを検証。失敗時は安全な既存版へ戻すか表示を停止する。
- タスク完了だけではGOとしない。検証結果と所有者承認を記録する。
