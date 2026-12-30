# public-data-pipeline

## ADDED Requirements

### Requirement: PUB-01 収集範囲
システム SHALL 許可された公開repoと公開イベントだけを固定APIから取得し、未確認の公開性/帰属を成長に使用しない。

#### Scenario: PUB-01 収集範囲の検証
- **WHEN** repoが非公開化またはAPI権限不明になる
- **THEN** 対象を派生入力から除去する

### Requirement: PUB-02 完全性と予算
システム SHALL ページング、エラー分類、retry/deadline、coverageを検証し、不完全な結果を全件成功と扱わない。

#### Scenario: PUB-02 完全性と予算の検証
- **WHEN** 途中ページ欠損・429・正常空が発生
- **THEN** 欠損/空を区別し、安全な更新または停止

### Requirement: PUB-03 公開schema
システム SHALL versionedな固定項目だけを正規化し、自由文/内部URLを排除する。

#### Scenario: PUB-03 公開schemaの検証
- **WHEN** 説明文にHTMLやprivate参照がある
- **THEN** 任意コード・内部参照を公開しない
