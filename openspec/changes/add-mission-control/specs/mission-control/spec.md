# mission-control

## ADDED Requirements

### Requirement: MIS-01 公開活動表示
システム SHALL 公開確認済みのRelease/PR/CIなどと観測時点を表示する。

#### Scenario: MIS-01 公開活動表示の検証
- **WHEN** 公開CI失敗または未設定
- **THEN** CI状態を区別し実サービス停止と断定しない

### Requirement: MIS-02 不明状態
システム SHALL API欠損、非公開化、古い情報を安全に処理する。

#### Scenario: MIS-02 不明状態の検証
- **WHEN** repo非公開化または観測失敗
- **THEN** 対象除去またはunknown、private情報を持ち込まない

### Requirement: MIS-03 代替UI
システム SHALL 管制室の情報をHTMLでも提供する。

#### Scenario: MIS-03 代替UIの検証
- **WHEN** 3D描画不可
- **THEN** 同じ公開情報を閲覧できる
