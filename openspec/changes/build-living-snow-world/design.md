# Design: build-living-snow-world

## Context
公開許可された技術・活動データから雪国を生成し、READMEに安全に反映する。

## Goals / Non-Goals
- Goal: WORLD-01 多角的言語分析、WORLD-02 技術採用と公開入力、WORLD-03 決定論的生成、WORLD-04 成長と撤回、WORLD-05 READMEとアクセシビリティ、WORLD-06 CIと公開原子性。
- Non-goal: 未承認private情報の公開・管理者承認の迂回。
- 依存: P0の実運用GOがprivate由来公開の前提。公開データ・合成fixtureによる開発は並行可。

## Decisions
### WORLD-01 多角的言語分析
byte比=言語byte合計/全byte、採用率=非ゼロ使用repo/正常取得済み対象repo（正常空含む）、均等加重=非空repoの言語比率平均（未使用0）。分母0はN/A、欠損は0扱い不可、非負整数・安全加算・ID重複排除。GitHub報告byteは工数/能力ではない。private採用率/均等加重は秘密側のみ。公開はP0の粗粒度byte比と承認技術ID。追加指標は別schema/承認。

### WORLD-02 技術採用と公開入力
ManifestはP0の許可種別・深さ/サイズ上限、monorepo、構造化parser、Topic単独はprivate公開根拠にしない。公開metadataは原則非表示または固定長plain textとしてescape。URLは検証済みhttps://github.com正規repo URLのみ、任意HTML/SVG/Markdown/shell展開・外部asset禁止。取得時/公開直前にvisibility確認、不明をpublic扱いしない。

### WORLD-03 決定論的生成
WorldStateはworldVersion/generatorVersion/publicSeed/UTC日bucket/公開repo/event ledger/GrowthState/VisualState/accepted publication参照/digest。固定PRNG、stable sort、locale/UTC/数値精度、renderer version。差分と全再構築digest一致、欠損/schema変更は再構築。private比率は粗い地区色/面積のみ、個別施設・道路・座標・seedに対応させない。

### WORLD-04 成長と撤回
認証なしで閲覧可能なpublic repoの許可commit/merge/releaseのみ。event IDは種別＋公開repo ID＋公開commit SHA/PR/release ID、同一活動の二重評価防止ルールをfixture化。プロフィール自動更新/bot除外、判定不明は成長入力にしない。対数/上限付き成長の具体式を実装前固定。public-onlyを実証できないContributionは使用しない。既存GraphはP0 SEC-08に従い検査/置換。撤回・削除・不明・期限は恒久成長維持に優先し再計算。

### WORLD-05 READMEとアクセシビリティ
固定SVGテンプレートと要素/属性allowlist、script/foreignObject/外部参照/埋込データ禁止、コメント/metadata/不可視も検査。雪・オーロラ・照明、テーマ別picture、alt/テキスト代替。急速点滅禁止。静止既定＋任意アニメリンク。各SVG500KB以下目標（生byte）。README marker外保護、旧3D graphはP0で安全確認時のみ維持。

### WORLD-06 CIと公開原子性
P0 SEC-03/04/06/07/09を唯一の正とする。trusted mainからinboxをdataとして読む、毎日/手動reconciliation、GITHUB_TOKEN push暗黙発火に依存しない。PR fixture/read-only/秘密なし、botのみのpush loop禁止。main/inbox digestとhead再照合・CAS、制御と成果物は同一commit。旧2 Workflowを単一writerへ移行、手動編集保護。未検証成果物はpublic branch/PRへ置かない。P0 GO前private新規表示禁止、撤回/期限時は生成失敗でも安全fallback/手動除去。

## Risks / Trade-offs
未検証の性能・費用・権限は仮説。撤回・期限・visibility不明時の停止は旧版維持に優先。公開済み情報の完全回収を保証しない。

## Verification / Rollout
要件IDとfixture/実CI証跡を紐付ける。仕様PRのready/merge前に固定版OpenSpec CLI strictと独立レビュー。依存GOと所有者承認が本番公開条件。