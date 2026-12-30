# Design: enhance-repository-intelligence

## Context
コード量以外も分析し、技術博物館に使える指標を得る。

## Goals / Non-Goals
依存: establish-public-data-pipeline、simplify-profile-security。private実データはadd-private-technology-summaryに従う。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
公開/非公開の計算を分離。byte比=言語byte合計/総byte、採用率=非ゼロrepo/正常取得済み対象repo（正常空含む）、均等加重=非空repo内比率の平均（未使用0）。分母0はN/A、欠損は0扱い禁止。安全な整数集計、重複排除。GitHub報告byteは工数・習熟度ではない。Manifestは構造化parse、rootと限定monorepoパス、サイズ/深さ/取得数上限。package.json/go.mod/Cargo.toml/pubspec.yaml/pyproject等の許可種別、Topicは補助、repo単位で重複除去。分類辞書: frontend/backend/mobile/db/ORM/infra/AI/security/test/CI/OpenSpec/ADR。実行・clone・任意本文取得禁止。公開技術とprivate集計は別ラベル、private採用率/均等加重は内部のみ、公開追加は別schema/承認。技術名は個別プロジェクトに結びつけない。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
