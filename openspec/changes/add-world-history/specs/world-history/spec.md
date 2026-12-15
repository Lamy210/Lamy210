# world-history

## ADDED Requirements

### Requirement: HIS-01 公開履歴
システム SHALL public-only baseの月次履歴とcoverageを表示し、private overlayを履歴に含めない。

#### Scenario: HIS-01 公開履歴の検証
- **WHEN** 履歴欠損またはprivate混入
- **THEN** 欠損を明記しprivate混入は拒否

### Requirement: HIS-02 復元と撤回
システム SHALL 履歴のversion/digestを検証し、非公開化されたrepoを現行履歴から除去する。

#### Scenario: HIS-02 復元と撤回の検証
- **WHEN** 旧versionまたはrepo撤回
- **THEN** 互換移行または安全な非表示、該当履歴再計算

### Requirement: HIS-03 保持と転送
システム SHALL 履歴を有界に保持し選択した月のみロードする。

#### Scenario: HIS-03 保持と転送の検証
- **WHEN** 24か月超または通信制限
- **THEN** 保持上限と軽量fallbackを適用
