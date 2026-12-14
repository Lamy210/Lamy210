# Design: build-living-snow-world

## Context
公開データだけで都市を生成し、任意で承認済みprivate集計をREADMEへ統合する。

## Goals / Non-Goals
- 依存: P1-A public-onlyはP0-A Foundation GO後。P1-B private統合はP1-A GOかつP0-B release confirmed後。
- SEC-01〜12とINV-01〜12を共通規範とする。公開制御の矛盾時はP0 specを優先、旧public inbox方式は廃止。

## Decisions
### WORLD-01 多角的言語分析
byte比=言語byte合計/全byte、採用率=非ゼロ使用repo/正常取得済み対象repo数（正常空含む）、均等加重=非空repoの言語比率算術平均（未使用0）。分母0はN/A。非負整数・安全加算・ID重複排除。工数/習熟度ではない。

### WORLD-02 技術採用と非信頼入力
SEC-01/02/04/05に従いManifest許可種別・深さ/サイズ上限、monorepo、Topic単独をprivate公開根拠にしない。公開metadataも不信、自由記述は原則非表示、必要なら固定長plain text escape。正規https://github.comの公開repo URLのみ。公開repo内のprivate参照や内部リンクを抽出しない。取得時と公開前にvisibility確認、不明は公開対象外。

### WORLD-03 決定論的状態
WorldStateをpublic-only baseとoptional private overlayに分ける。baseはworldVersion/generatorVersion/publicSeed/UTC日bucket/公開repo/event ledger/GrowthState/VisualState/coverageを含む。overlayはSEC-06承認envelopeから地区色・粗い面積のみを導出し、base/seed/建物個数/道路/XP/履歴に影響させない。stateDigest=SHA-256(JCS(stateからstateDigest自身を除外))、出力digestは別manifestで管理。固定PRNG/ASCII比較/locale/UTC/数値丸め/renderer version、実装前に合成vector固定。差分更新と全再構築の一致。

### WORLD-04 公開成長と撤回
対象は明示許可public repoの本人帰属を公開情報から確認できるイベント。event IDは種別＋公開repo ID＋commit SHA/PR/release ID。mergeとそのcommitは1成長単位として優先merge、関連付け不明は重複候補を除外。本人帰属・bot判定不明は除外、profile repo自動更新除外。初期履歴範囲と欠損/coverageを明示し完全履歴と偽らない。初期規範式: public成長点=min(10000, 2×独立commit数+8×merge済PR数+20×release数)、建築レベル=min(20,floor(log2(1+点)))、上限は演出のみ。公開履歴からの再構築・撤回で低下可。日/週bucketの照明は可逆、private活動に依存しない。P0 SEC-08に従い既存Graphを検証/置換。

### WORLD-05 READMEと安全なSVG
script/foreignObject/外部参照/埋込データ/コメント/metadata/不可視データを禁止または固定allowlist検査。雪・オーロラ・照明、急速点滅禁止、静止既定＋任意アニメリンク。各SVG500KB以下目標、生byte測定。既存marker外保護。private overlayはSEC-07週ラベル・静的限界を表示し、P0-B confirmed後のみ。

### WORLD-06 CIと公開Writer
public-onlyモードは信頼済みmainの公開CIが生成・検査・反映、PRはfixture/read-only/秘密なし。private連携時は公開CIはread-only検証、Coordinatorが公開データと署名済みoverlayから生成・検査・単一commitを反映。公開inbox廃止、GITHUB_TOKEN push暗黙発火・別ref CAS・pending順序に依存しない。定期/手動reconciliation、同一内容no-op、手動編集保護。SEC-09の撤回受領/適用/ACK、不明I/O、private-free補償を適用。旧2 WorkflowはP0-Aで安全な最小Writerへ統合。

## Risks / Trade-offs
外部サービスの即時/完全撤回は保証しない。未確認の費用/性能/権限は実測と所有者承認。旧版維持より撤回を優先。

## Verification / Rollout
要件ID・Scenario・INVの証跡を対応付ける。固定版OpenSpec CLI strictと独立レビューを仕様merge前に実施。依存GOと所有者承認が本番条件。
