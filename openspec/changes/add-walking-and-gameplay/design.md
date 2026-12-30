# Design: add-walking-and-gameplay

## Context
雪国を歩き、実績・フォトモードで遊べるようにする。

## Goals / Non-Goals
依存: build-interactive-3d-world、optimize-mobile-experience。add-railway-systemは乗車連携時のみ。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
Orbitと一人称歩行を切替、WASD/タッチ、速度上限、簡易AABB衝突、地形高さ制約、範囲外/落下/施設変更時のspawnリセット。物理エンジンは必要時だけPoC。実績はpublic-onlyイベントの固定条件（公開release/施設訪問など）とCITY-02の上限付き演出XP、能力評価ではない。private overlayはゲーム入力不可。端末内進捗はopt-in・schema/version・削除/リセット、追跡/外部送信なし。base変更/撤回時は公開イベント由来XPを再計算、古い個別参照を除去。フォトモードはpublic-only sceneをCanvasからローカル画像出力、private overlay/非公開識別子/外部送信なし。reduce-motion/タッチ/静止fallback、性能再測定。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
