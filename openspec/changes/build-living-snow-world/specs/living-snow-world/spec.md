# living-snow-world

## ADDED Requirements

### Requirement: WORLD-01 多角的言語分析
システム SHALL public/privateを分離し、byte比・採用率・repo均等加重を別指標として計算する。正常空と欠損を区別し、private公開はP0契約に限る。

#### Scenario: WORLD-01 多角的言語分析の検証
- **WHEN** 巨大repo、正常空repo、欠損repoを含むfixtureを集計する
- **THEN** 定義通りの各指標を得て欠損時は公開しない

### Requirement: WORLD-02 技術採用と公開入力
システム SHALL 許可されたmanifestを構造化解析しrepo単位で重複排除する。公開visibility、metadataの長さ・escape・固定URL規則を検証する。

#### Scenario: WORLD-02 技術採用と公開入力の検証
- **WHEN** 同一技術が複数manifest/Topicに現れる、公開説明に不正HTML/SVG/shell文字列がある、またはrepoが非公開化する
- **THEN** 採用数は1、原文/内部パス非公開、任意実行・外部通信なし、該当repoを派生物から除去

### Requirement: WORLD-03 決定論的生成
システム SHALL 公開許可済み入力、versioned WorldState、固定public seed、UTC bucket、固定比較順/rendererを使用して再現可能な都市を生成する。

#### Scenario: WORLD-03 決定論的生成の検証
- **WHEN** 同一入力を順序変更し2回生成または全再構築する
- **THEN** 同一状態・画像digestとなりprivate識別子を含まない

### Requirement: WORLD-04 成長と撤回
システム SHALL 公開活動の恒久成長と可逆演出を分離し、公開event ledger、bot除外、重複排除、成長上限、撤回時再計算を行う。

#### Scenario: WORLD-04 成長と撤回の検証
- **WHEN** 公開イベント重複、bot、活動減少、repo非公開化またはprivate集計withdraw/期限切れが生じる
- **THEN** 重複/botで成長せず、照明のみ減衰し、撤回対象の派生状態を除去する

### Requirement: WORLD-05 READMEとアクセシビリティ
システム SHALL 安全なSVG、alt、静止fallback、ライト/ダーク用画像、点滅制限を提供し、reduce-motionが保証できなければ静止画像を既定にする。

#### Scenario: WORLD-05 READMEとアクセシビリティの検証
- **WHEN** GitHub実表示、アニメ非対応、reduce-motion環境を検証する
- **THEN** 都市が読め、静止版を利用でき、秘密や外部通信を含まない

### Requirement: WORLD-06 CIと公開原子性
システム SHALL P0の署名、高水位、期限、撤回契約を使用し、main/inboxの反映前再照合、検査済み生成物と制御状態の単一fast-forward commitを実施する。

#### Scenario: WORLD-06 CIと公開原子性の検証
- **WHEN** main/inbox更新、pending置換、withdraw、生成失敗、同一入力が発生する
- **THEN** 未検証候補を破棄し最新へ収束、同一内容はcommitせず、撤回はprivate-free fallbackまたは手動停止を優先する
