# Design: add-mission-control

## Context
公開プロジェクトの開発・稼働状況を都市内で把握できるようにする。

## Goals / Non-Goals
依存: establish-public-data-pipeline、build-interactive-3d-world。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
公開repoの公開Release/公開PR/Star/Fork/公開CIの粗い状態と集計時点のみ。CIはsuccess/failure/pending/unknown/not-configured、最新公開runに限定。ログ・secret・内部URL・private issue/branch/commit本文なし。失敗は実サービス障害と誤解させない（CI状態と明記）。未取得/古い状態はunknown/stale。公開プロジェクトの概要/正規GitHubリンク、3D管制室とHTMLパネル。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
