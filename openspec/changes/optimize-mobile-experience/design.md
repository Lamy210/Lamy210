# Design: optimize-mobile-experience

## Context
低性能端末を含む幅広い利用者に軽快な雪国を提供する。

## Goals / Non-Goals
依存: build-interactive-3d-world。博物館・管制・履歴・ゲームの追加時にも再測定。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
Three.jsのinstancing、LOD、frustum culling、共有material、glTF/圧縮assetをPoC比較、DPR上限、粒子/影/反射の段階調整、visibilitychangeで停止。タッチ/キーボード/フォーカス、ピンチと施設選択、reduce-motion、WebGL不可/context loss時はHTMLと静止画へ。初期提案基準: PC平均60fps/p95 frame time<=20ms、mobile平均30fps/p95<=40ms、初回実転送5MiB以下。PC M4相当/mobile Pixel 7a相当、別途4core/3GB級端末の軽量fallback試験。1280×720 DPR<=2 / 390×844 DPR<=1.5、30秒warmup＋60秒固定経路、3試行全て、200施設/500樹木/1000雪粒子（P3車両追加時再評価）。キャッシュなし圧縮有効10Mbps/100ms RTT、OS/ブラウザ/version記録。端末未確保時は代替環境を明記し実機PASSとはしない。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
