# private-technology-summary

## ADDED Requirements

### Requirement: PRI-01 選択対象・取得
システム SHALL 個人所有の明示許可IDのみを取得し、正常空と取得失敗を区別する。

#### Scenario: PRI-01 選択対象・取得の検証
- **WHEN** 401/403/404/429、tree欠損、許可取消
- **THEN** 部分集計を公開せず、適格性に応じて旧版停止

### Requirement: PRI-02 秘密側の公開前審査
システム SHALL SEC-03/04の検査・丸め・抑制・差分審査を秘密側で完了する。

#### Scenario: PRI-02 秘密側の公開前審査の検証
- **WHEN** 機密canary、支配的カテゴリまたは審査不能
- **THEN** 公開PR作成前に拒否または抑制

### Requirement: PRI-03 手動転送と公開範囲
システム SHALL 初期は所有者が承認済みbyteのみを手動転送し、公開側にprivate読取Tokenを置かない。

#### Scenario: PRI-03 手動転送と公開範囲の検証
- **WHEN** 未承認surface、古い候補、停止中の再転送
- **THEN** 拒否し、停止解除は所有者再承認と新収集を要求する
