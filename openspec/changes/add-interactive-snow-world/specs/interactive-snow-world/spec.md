# interactive-snow-world

## ADDED Requirements

### Requirement: WEB-01 探索と公開情報
システム SHALL 公開repoの施設・リンクのみを探索可能にする。WorldStateのpublic-only baseのみ使用する。

#### Scenario: WEB-01-01 施設を選択する
- **WHEN** 施設を選択する
- **THEN** 公開情報だけが表示されprivate overlayを含まない

### Requirement: WEB-02 モバイルと代替表示
システム SHALL タッチ・キーボード・低負荷・WebGL不可/context loss時の静止/HTML代替を提供する。

#### Scenario: WEB-02-01 低性能/WebGL不可/context loss
- **WHEN** 低性能/WebGL不可/context loss
- **THEN** 操作不能にせず代替表示へ切替

### Requirement: WEB-03 履歴と撤回
システム SHALL 履歴・dist・asset・cacheにはpublic-only baseのみを含め、private由来payload/overlayを一切配布しない。公開repo非公開化/不明時は管理下の現行履歴・派生物を除去する。

#### Scenario: WEB-03-01 private overlay混入または公開repoが非公開化
- **WHEN** private overlay混入または公開repoが非公開化
- **THEN** ビルドを拒否または該当公開repoを除去して再構築

#### Scenario: WEB-03-02 WEB-03 private由来データの排除
- **WHEN** public-only buildにprivate overlayを混入
- **THEN** 配布前検査で拒否

### Requirement: WEB-04 Pages権限と同一性
システム SHALL trusted commitからpublic-only distをbuildし、検査済みmanifest digest・artifact ID・commitをdeploy前に照合する。deploy権限を別jobに限定する。

#### Scenario: WEB-04-01 artifact改変、古いcommit、source map、未知ファイル、canary、private overlay
- **WHEN** artifact改変、古いcommit、source map、未知ファイル、canary、private overlay
- **THEN** デプロイを拒否

### Requirement: WEB-05 版差異と部分失敗
システム SHALL READMEとPagesの独立deployment状態をSEC-11で管理する。版差異はpublic-only fallbackで処理し、禁止情報を旧版で復活させない。

#### Scenario: WEB-05-01 Pagesだけ失敗、公開repoの撤回がdeployと競合
- **WHEN** Pagesだけ失敗、公開repoの撤回がdeployと競合
- **THEN** 不明I/Oを照合、補償再deployまたは停止、除去確認後のみACK

#### Scenario: WEB-05-02 WEB-05 遅延deploy
- **WHEN** 古いdeployが撤回後に完了
- **THEN** 照合し補償/停止、除去確認までACK不可

### Requirement: WEB-06 性能基準
システム SHALL PC/mobileの平均FPSとp95 frame time、初回転送量を独立測定し、承認済み基準を満たさない場合は軽量化・代替表示を検証する。

#### Scenario: WEB-06-01 最大fixtureで3試行する
- **WHEN** 最大fixtureで3試行する
- **THEN** 各試行のFPS・p95・転送byteを記録し未達を成功扱いしない
