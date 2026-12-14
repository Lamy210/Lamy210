# Design: evolve-snow-world-platform

## Context
都市を継続的に訪れたくなる体験にし、他の開発者も再利用できる生成エンジンへ発展させる。

## Goals / Non-Goals
- Goal: 鉄道・歩行モード・ゲーム要素、SchneeProfile OSS化。
- Non-goal: 未承認の非公開情報の公開、既存秘密付き経路への回帰、管理者承認の迂回。
- 依存: P2 GO、OSS公開範囲・名称・ライセンスの所有者承認。

## Decisions
鉄道は公開情報から生成した架空路線・時刻を使用し、非公開システム依存関係や実活動時刻に結び付けない。歩行モード、カメラ、衝突・リセット、モバイル操作、reduce-motion、軽量モード。ゲーム進捗は端末内任意保存、個人追跡や外部通信なし、活動XPは公開指標と上限だけ、性能や能力を示す客観指標として表示しない。SchneeProfileは公開snapshot・WorldState・SVG renderer・3D rendererのCLIとテーマ契約、固定バージョン/互換性/移行。Private Collectorの実運用設定、実allowlist、履歴、認証・内部データは抽出しない。公開fixtureと汎用schemaのみ。依存・asset・フォント・モデルのライセンスと帰属確認、名称・ライセンス・公開repo作成は所有者決裁、SBOMとリリース証跡。pluginは初期データ駆動テーマのみ、任意コード実行は別Change。

## Risks / Trade-offs
- 公開済みGit/Pages情報は第三者に複製され得る。推測リスクをゼロとは主張しない。
- 未検証の性能・費用・認証設定は仮説であり、実測・承認をGO条件とする。
- 仕様の変更はレビューし、後続Changeの契約と照合する。

## Verification / Rollout
- 合成fixtureによる単体・統合・漏洩テスト、独立レビュー、実行証跡を要求する。
- 本番公開前に管理者設定、権限、生成物、公開URLを検証。失敗時は安全な既存版へ戻すか表示を停止する。
- タスク完了だけではGOとしない。検証結果と所有者承認を記録する。
