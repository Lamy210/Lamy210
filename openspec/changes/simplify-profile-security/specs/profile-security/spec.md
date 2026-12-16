# profile-security

## ADDED Requirements

### Requirement: SEC-01 旧経路停止
システム SHALL 旧公開Collectorの停止・資格情報失効/削除・古い表示除去と旧経路復活防止を管理者証跡で確認する。

#### Scenario: SEC-01 旧経路停止の検証
- **WHEN** 旧Workflowがactiveまたは旧Token撤去未確認
- **THEN** private公開を禁止し、旧経路停止をP0本番GOの条件とする

### Requirement: SEC-02 信頼境界
システム SHALL 秘密側で個人許可repoのみ収集し、Collectorの非公開読取と公開側の書込を分離する。

#### Scenario: SEC-02 信頼境界の検証
- **WHEN** 業務repoまたは未許可repoが候補、もしくは公開CIがprivate読取を試す
- **THEN** 対象外内容を取得せず、公開CIからprivate読取不可

### Requirement: SEC-03 公開データ契約
システム SHALL designのprivate summary v1の厳格schema・固定辞書・上限・正規順を適用し、公開前に秘密側で候補を再構築・検査する。

#### Scenario: SEC-03 公開データ契約の検証
- **WHEN** 未知キー、重複キー、private名、機密canary、検査後改変がある
- **THEN** 公開Git object/PR/Artifactへの送信前に拒否し原文をログに出さない

### Requirement: SEC-04 推測リスクと公開承認
システム SHALL designの母数・支持・寄与率・Others・丸め・差分審査を適用し、許可されたsurfaceだけに公開する。

#### Scenario: SEC-04 推測リスクと公開承認の検証
- **WHEN** 巨大repo支配、少数カテゴリ、対象変更、未承認Pages公開がある
- **THEN** 抑制または非公開とし、必要なら所有者審査を要求

### Requirement: SEC-05 鮮度・停止・復旧
システム SHALL 集計週の逆行/未来を拒否し、14日/28日境界、旧版の適格性、撤回フラグを適用する。

#### Scenario: SEC-05 鮮度・停止・復旧の検証
- **WHEN** 一時障害、許可取消、期限切れ、撤回後の旧版復元が起きる
- **THEN** 適格な旧版のみ保持し、停止/期限/取消を優先、旧版を復活させない

### Requirement: SEC-06 CI供給網と公開面
システム SHALL SHA固定、依存lock、秘密なしread-only PR、公開前全成果物検査、静的撤回制約を適用する。

#### Scenario: SEC-06 CI供給網と公開面の検証
- **WHEN** 危険SVG/未知asset/ログcanaryまたは不明権限を検出
- **THEN** 公開停止、固定エラーコード、所有者手動復旧。完全削除を保証しない
