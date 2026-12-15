# Design: establish-public-data-pipeline

## Context
安全で安定した公開GitHubデータを都市と分析に供給する。

## Goals / Non-Goals
依存: simplify-profile-securityの公開契約。開発はfixtureで並行可、本番は旧経路停止後。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
GitHub REST APIを第一候補。個人所有で明示公開対象としたrepoの公開visibilityを匿名アクセス相当で確認。fork/archiveは初期除外、個別承認で公開のみ追加可。プロフィールrepoのbot更新を除外。取得するのは公開repo ID/正規URL/許可表示名/言語byte/必要な公開イベント・公開CIの粗い状態。自由文、内部リンク、コミット本文、未承認assetは取り込まない。公開repo内にもprivate参照があり得るため許可項目のみ構造化。イベント本人帰属/公開性を確認、判定不能は成長から除外。ID重複排除、commitとmergeの二重評価防止（merge優先、対応不明の重複候補を除外）。履歴取得範囲/coverageを明示、完全履歴と偽らない。固定UTC日bucket、固定辞書・version、正規順、欠損は0と区別。
APIは固定HTTPS api.github.com、ページング/redirect検証、30秒timeout・最大3 retry、401即停止、403/429 rate limitはRetry-After/resetと予算内、404/権限不明は公開対象外。公開前visibilityを再確認。失敗時は適格な以前の公開データのみ、visibility不明の個別repoは除外。data/publicの公開契約はschemaVersion、asOfDay、coverage、repos、events、publicMetricsを基本とし、実schemaと上限を実装前固定。公開のみfixtureから開始。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
