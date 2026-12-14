# Design: add-interactive-snow-world

## Context
READMEの静的画像だけでは都市探索、技術分析、時間軸の体験が制限される。

## Goals / Non-Goals
- Goal: GitHub Pages、3D都市、モバイル最適化、公開履歴。
- Non-goal: 未承認の非公開情報の公開、既存秘密付き経路への回帰、管理者承認の迂回。
- 依存: P1の公開MVPとP0の公開契約がGO。Pagesの有効化と公開設定は管理者承認。

## Decisions
React/Vite + Three.js（React Three FiberはPoC比較）を第一候補。静的サイト、base path対応、同じWorldStateを利用。建物・道路・木・雪をinstancing/LOD、フレームレート・描画負荷に応じて段階的に軽量化。WebGL不可・低性能端末は静止画とHTMLの一覧へ。キーボード・タッチ・画面読み上げ用の情報代替、reduce-motion。都市履歴は公開承認済みWorldStateだけを保存、非公開データの履歴は保持しない公開設計。非公開集計が含まれる過去版は初期無効、別途履歴・差分リスクの承認が必要。公開repoの削除・非公開化を検知したら管理下の現行公開履歴から対象を撤回し、既存外部コピーは回収不能と明示。公開用の履歴JSON・assetに生データやsource mapを混ぜない。GitHub Pagesは現在無効、Actions deploymentを明示的に設定し、検証済みdistのみupload。buildは書込/秘密なし、deploy jobのみpages:write/id-token:write、環境保護。README commitからの暗黙push発火に依存しない。READMEとPagesの完全な原子公開は保証できないため、version/digest照合、互換版維持、失敗時再試行と明示的な復旧。性能目標はPC 60fps・mobile 30fps・初期転送5MB以下（指定端末、測定条件を決めPoC）。

## Risks / Trade-offs
- 公開済みGit/Pages情報は第三者に複製され得る。推測リスクをゼロとは主張しない。
- 未検証の性能・費用・認証設定は仮説であり、実測・承認をGO条件とする。
- 仕様の変更はレビューし、後続Changeの契約と照合する。

## Verification / Rollout
- 合成fixtureによる単体・統合・漏洩テスト、独立レビュー、実行証跡を要求する。
- 本番公開前に管理者設定、権限、生成物、公開URLを検証。失敗時は安全な既存版へ戻すか表示を停止する。
- タスク完了だけではGOとしない。検証結果と所有者承認を記録する。
