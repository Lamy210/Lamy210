# Tasks: add-interactive-snow-world

## 1. 実装・検証
- [ ] 1.1 WEB-01 探索と公開情報: 施設を選択する → 公開情報だけが表示されprivate overlayを含まない（全Scenario・証跡）
- [ ] 1.2 WEB-02 モバイルと代替表示: 低性能/WebGL不可/context loss → 操作不能にせず代替表示へ切替（全Scenario・証跡）
- [ ] 1.3 WEB-03 履歴と撤回: private overlay混入または公開repoが非公開化 → ビルドを拒否または該当公開repoを除去して再構築（全Scenario・証跡）
- [ ] 1.4 WEB-04 Pages権限と同一性: artifact改変、古いcommit、source map、未知ファイル、canary、private overlay → デプロイを拒否（全Scenario・証跡）
- [ ] 1.5 WEB-05 版差異と部分失敗: Pagesだけ失敗、公開repoの撤回がdeployと競合 → 不明I/Oを照合、補償再deployまたは停止、除去確認後のみACK（全Scenario・証跡）
- [ ] 1.6 WEB-06 性能基準: 最大fixtureで3試行する → 各試行のFPS・p95・転送byteを記録し未達を成功扱いしない（全Scenario・証跡）

## 2. 完了ゲート
- [ ] 2.1 固定版OpenSpec CLI strictと独立レビュー
- [ ] 2.2 P0規範・不変条件、全要件の受入試験と公開前検査
- [ ] 2.3 P1-A公開のみMVP GO、P0-A GO、Pages設定の所有者承認。P0-B不要。v1ではprivate由来Pages/履歴は禁止。 所有者承認・未解決ブロッカー解消
