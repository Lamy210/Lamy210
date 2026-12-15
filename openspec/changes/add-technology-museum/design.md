# Design: add-technology-museum

## Context
技術割合と技術採用を見て理解できる展示を作る。

## Goals / Non-Goals
依存: enhance-repository-intelligence、build-interactive-3d-world。private指標表示はadd-private-technology-summaryとPages承認。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
3D内の博物館とHTML情報パネルを同時に提供。公開byte比/採用率/均等加重を別表示、分母と正常空/欠損/coverage/集計期間を明示、技術分類・言語別色・公開repoリンク。privateは承認済み現行粗粒度byte比/技術IDのみ、public指標と混合せず別ラベル。非公開採用率・件数・正確byte・private施設リンク・技術履歴は禁止。SVG/HTML/chartの固定ラベル・アクセシビリティ、色以外の識別方法。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
