# living-snow-world

## ADDED Requirements

### Requirement: WORLD-01 多角的言語分析
システム SHALL public/privateを分離し、byte比・採用率・repo均等加重を定義通り計算する。private採用率・均等加重は秘密側のみ、公開はSEC-05/06契約に従う。

#### Scenario: WORLD-01-01 正常空repoと欠損repoを含むfixture
- **WHEN** 正常空repoと欠損repoを含むfixture
- **THEN** 正常空と欠損を区別し、欠損時は新規集計を公開しない

### Requirement: WORLD-02 技術採用と非信頼入力
システム SHALL 許可Manifestを構造化解析しrepo単位で重複排除する。公開visibilityと出力のescape、正規URLを検証する。

#### Scenario: WORLD-02-01 重複Manifestや悪意ある公開metadataを取得
- **WHEN** 重複Manifestや悪意ある公開metadataを取得
- **THEN** 採用数は1、原文/内部パス/任意実行/外部通信なし

### Requirement: WORLD-03 決定論的状態
システム SHALL 固定schema/version/seed/UTC bucket/PRNG/比較順とcanonical stateを使い、同じ完全入力から同じ状態・生成物を得る。

#### Scenario: WORLD-03-01 同じイベント集合を異なる順序で入力または全再構築
- **WHEN** 同じイベント集合を異なる順序で入力または全再構築
- **THEN** 同一canonical state/digestとなる

#### Scenario: WORLD-03-02 WORLD-03 同一入力の検証
- **WHEN** 同一入力と固定versionで再生成
- **THEN** byte/digestが同一

### Requirement: WORLD-04 公開成長と撤回
システム SHALL 認証なしで確認可能な公開イベントだけを成長入力にし、帰属・重複・coverage・上限を管理する。撤回時は派生状態を再計算する。

#### Scenario: WORLD-04-01 merge/commitの重複やbot、visibility不明が発生
- **WHEN** merge/commitの重複やbot、visibility不明が発生
- **THEN** 重複加算せず、撤回対象のledger・派生物を除去し再計算する

#### Scenario: WORLD-04-02 WORLD-04 収集履歴の不足
- **WHEN** 履歴の途中欠損を検出
- **THEN** coverage不明/部分履歴を明示し完全と表示しない

### Requirement: WORLD-05 READMEと安全なSVG
システム SHALL 許可要素/属性だけのSVG、テーマ別picture、alt、静止fallbackを提供する。reduce-motionを保証できなければ静止を既定とする。

#### Scenario: WORLD-05-01 GitHub実表示、アニメーション非対応、危険SVGを検査
- **WHEN** GitHub実表示、アニメーション非対応、危険SVGを検査
- **THEN** 静止でも閲覧可能、未検査/危険な画像は公開しない

### Requirement: WORLD-06 CIと公開Writer
システム SHALL SEC-03/04/06/07/09/11/12を唯一の公開制御として用い、公開のみ/ private連携モードでWriterを排他にする。

#### Scenario: WORLD-06-01 旧CIとCoordinatorが競合または外部更新結果不明
- **WHEN** 旧CIとCoordinatorが競合または外部更新結果不明
- **THEN** 旧Writerをフェンスし、最新Authority照合まで新規private公開を停止する

#### Scenario: WORLD-06-02 WORLD-06 撤回優先
- **WHEN** withdrawと通常生成が競合
- **THEN** SEC-09に従い新規private送信停止、除去確認までACKしない
