# profile-publication

## ADDED Requirements

### Requirement: CI-01 単一Writer
システム SHALL 検査済み生成物のみを信頼済みWorkflowで反映し、親headと入力を確認する。

#### Scenario: CI-01 単一Writerの検証
- **WHEN** main変更または同一入力
- **THEN** 競合時は再生成、同一内容はno-op、force pushしない

### Requirement: CI-02 自動反映
システム SHALL 定期/手動実行と明示Job連携で更新し、暗黙のpush発火に依存しない。

#### Scenario: CI-02 自動反映の検証
- **WHEN** 生成commitまたはPages拡張を処理
- **THEN** 再帰loopなし、明示的に検査済み成果物を渡す

### Requirement: CI-03 障害と撤回
システム SHALL 適格旧版のみ保持し、停止/期限/取消時の古い生成物を復活させない。

#### Scenario: CI-03 障害と撤回の検証
- **WHEN** 撤回と遅延更新またはCI障害が競合
- **THEN** 新規処理を停止、反映結果照合と補償/手動除去を行う

### Requirement: CI-04 予算と監視
システム SHALL 実行時間・API予算・失敗/未実行を測定し、緊急除去を通常更新より優先する。

#### Scenario: CI-04 予算と監視の検証
- **WHEN** 予算超過または定期runが停止
- **THEN** 通常更新を停止し通知、手動復旧経路を維持する
