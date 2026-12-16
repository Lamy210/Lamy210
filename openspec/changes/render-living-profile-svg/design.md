# Design: render-living-profile-svg

## Context
GitHubプロフィールに独自性のある軽量な雪国を表示する。

## Goals / Non-Goals
依存: build-procedural-snow-city、simplify-profile-security。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
共通WorldStateからisometric SVGを生成。昼/夜、雪、オーロラ、照明、季節を独立レイヤー化。静止画像を必須、Animated SVG/SMILを実際のGitHub表示でPoC。reduce-motion保証不能なら静止既定・アニメ任意リンク、急速点滅禁止。ライト/ダークpicture、altと文字情報。各SVG生byte500KB以下を初期目標。固定XMLテンプレート・要素/属性allowlist、script/foreignObject/外部参照/自由HTML/埋込データ禁止、コメント/metadata/不可視検査。README marker外変更禁止、マーカー欠損/重複時停止。既存Graphは安全確認後に切替。private overlayはSEC-03/04/05承認済みの現行値・収集週のみ、停止時private-free fallback。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
