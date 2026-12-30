# Design: automate-profile-publication

## Context
GitHub Actionsだけで収集・生成・検査・更新を運用する。

## Goals / Non-Goals
依存: simplify-profile-security、establish-public-data-pipeline、render-living-profile-svg。private連携とPagesは任意拡張。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
信頼済みmainの定期（毎日）/手動Workflowを唯一の生成Writerとする。PRはfixture・read-only・秘密なし。公開データ収集→schema→WorldState→SVG→全候補検査→fast-forward commit。GITHUB_TOKEN pushによる次Workflow起動に依存しない。private JSON/設定は所有者が別の通常PRで更新し、生成パスはWriterのみ更新。レビュー済み入力のheadと生成物の親headを反映直前に照合、競合時はforceせず候補を捨て最新入力で再生成。concurrencyは補助、毎回reconciliation、同一生成物はno-op。bot生成物だけのpushでループしない。Pagesは後続Changeで同一Workflowの明示job連携、版差異はpublic fallback。旧2 WorkflowはP0停止・安全確認後置換しWriterを一本化する。
privateEnabled=false/期限/許可surface変更を最優先。撤回時は進行中run取消、最新headの停止状態を確認、private-free生成・旧候補の再利用禁止。外部I/O中の取消は完全保証できないため、read-back、遅延更新の照合・補償、手動削除/Pages停止をrunbook化。静的コピーの完全回収不可。失敗時は適格な旧版のみ維持。ログは固定コード。通常公開CI1回5分・月30回目標、privateは別枠、追加課金0円目標（実測/利用枠確認）。GitHub Actions停止時に静的更新保証なし、所有者通知と手動再実行。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
