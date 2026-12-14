# interactive-snow-world

## ADDED Requirements

### Requirement: WEB-01 探索と公開情報
システム SHALL 公開repoの施設を探索・選択し、公開許可情報だけを表示する。

#### Scenario: WEB-01 探索と公開情報の検証
- **WHEN** 施設をクリック/キーボードで選択する
- **THEN** 公開repo概要・正規リンクが表示されprivate施設を識別できない

### Requirement: WEB-02 モバイルと代替表示
システム SHALL タッチ・キーボード、低負荷モード、WebGL不可/context loss時のHTML/静止画像代替を提供する。

#### Scenario: WEB-02 モバイルと代替表示の検証
- **WHEN** 低性能端末またはWebGL利用不可・context lossが生じる
- **THEN** 操作不能にせず代替表示へ切替える

### Requirement: WEB-03 履歴と撤回
システム SHALL 公開承認済みの公開repo由来履歴だけを保存し、private集計を含む過去版を初期公開しない。withdraw/期限/非公開化を現行管理下の履歴・assetに反映する。

#### Scenario: WEB-03 履歴と撤回の検証
- **WHEN** 公開repoが非公開化/不明、private集計が期限切れまたは撤回される
- **THEN** 該当履歴・現行private表示を除去し、既配布データ消去を主張しない

### Requirement: WEB-04 Pages権限と成果物同一性
システム SHALL trusted commitでbuildし、検査済みdistのmanifest digest・artifact ID・commitをdeploy前に照合する。deploy権限を別jobに限定する。

#### Scenario: WEB-04 Pages権限と成果物同一性の検証
- **WHEN** artifact改変、古いcommit、source map、未知ファイル、canaryがある
- **THEN** デプロイを拒否する

### Requirement: WEB-05 部分公開・復旧
システム SHALL README/Pagesの版差異を検出し互換fallbackを提供する。withdraw/期限/非公開化を優先し、旧版で禁止情報を復活させない。

#### Scenario: WEB-05 部分公開・復旧の検証
- **WHEN** Pagesだけ失敗、期限切れ、または撤回とdeployが競合する
- **THEN** 通常はfallbackと再試行、撤回時は現行公開物除去またはPages停止を優先する

### Requirement: WEB-06 性能測定
システム SHALL 指定端末・fixture・DPR・固定カメラ経路で3試行し、PC p95 frame time 20ms以下、mobile 40ms以下、初回転送5MiB以下の提案基準を評価する。基準変更には承認を要する。

#### Scenario: WEB-06 性能測定の検証
- **WHEN** 最大規模fixtureで未達またはWebGL不可となる
- **THEN** LOD/粒子/解像度削減またはHTML/静止fallbackを検証し未達を成功扱いしない
