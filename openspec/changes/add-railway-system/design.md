# Design: add-railway-system

## Context
都市内の施設を架空の鉄道でつなぎ、探索の楽しさを増やす。

## Goals / Non-Goals
依存: build-interactive-3d-world、optimize-mobile-experience、build-procedural-snow-city。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
public-only baseの公開区画を駅候補とし、固定seedと固定順の路線graphを生成。最初は環状線・固定駅・固定運行間隔、Three.js Curve/Splineの距離ベース移動、車両向きと停車、乗車/降車/駅選択。実際のprivate依存関係・活動時刻とは無関係な架空演出。時間はsimulation clock、タブ非表示で停止、delta上限、同じ入力で路線再現、速度/車両数上限（初期最大8編成、測定後変更）。衝突を避ける固定区間予約または間隔制御、フル鉄道運行シムは対象外。repo撤回時は駅ラベル/施設リンク除去・経路再計算、乗車中の安全なリセット。モバイル静止fallbackで駅リストを提供。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
