# interactive-snow-world

## ADDED Requirements

### Requirement: 探索と情報表示
システム SHALL 公開repoの施設を探索・選択でき、情報は公開許可された内容のみ表示する。

#### Scenario: 探索と情報表示の検証
- **WHEN** ユーザーが施設をクリックまたはキーボードで選択する
- **THEN** 公開repoの概要・リンクが表示され、非公開repoの施設は識別できない

### Requirement: モバイルと代替表示
システム SHALL タッチ操作、低負荷モード、WebGL不可時のHTML/画像代替を提供する。

#### Scenario: モバイルと代替表示の検証
- **WHEN** WebGLが利用不可または描画性能が不足する
- **THEN** 操作不能な画面にせず代替表示へ切替える

### Requirement: 都市の歴史
システム SHALL 公開承認済み履歴だけを保存し、撤回された情報を現行管理下の履歴から除外する。

#### Scenario: 都市の歴史の検証
- **WHEN** 公開repoが非公開化される、または非公開集計履歴が未承認である
- **THEN** 当該履歴を公開しない

### Requirement: Pagesの安全なデプロイ
システム SHALL 検査済みdistのみ明示的にデプロイし、READMEとPagesの版整合性を検証する。

#### Scenario: Pagesの安全なデプロイの検証
- **WHEN** distにsource map、未知のファイル、機密canaryがある、またはdeployが失敗する
- **THEN** 公開を停止し、最後の互換版を保持して状態を通知する
