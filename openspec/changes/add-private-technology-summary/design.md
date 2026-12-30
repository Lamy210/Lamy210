# Design: add-private-technology-summary

## Context
個人所有privateリポジトリの技術を必要十分な粒度で公開する。

## Goals / Non-Goals
依存: simplify-profile-security、enhance-repository-intelligence、automate-profile-publication。公開のみMVPは本Changeに依存しない。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
専用非公開repoのCIまたは信頼済みlocalを所有者が選択。選択repo限定Metadata readでLanguages APIを取得、Manifestは別承認後Contents read。App installation token / fine-grained PATの適合API（/installation/repositories / /user/reposまたは許可ID個別照合）を使う。列挙で対象外metadataが返れば即時破棄、内容取得禁止。全許可ID/owner/visibility/ページング確認、正常空・403/404権限不明・429 rate limit・401・5xxを区別。Manifestは固定commit・tree完全性・head観測を確認、Languages APIは観測byteでcommit原子性を保証しない。取得中変更/欠損は再取得または失敗。cloneや任意本文/活動ログの取得禁止。秘密側でSEC-03/04/05のschema・抑制・丸め・差分審査、実識別子/secret/canary検査。所有者は検査済みJSONの正確なbyteだけを通常PRで手動転送し、公開前に最新許可・停止状態と収集週を確認。JSON digestは整合性照合用、署名不要。公開PRを検査の最初の場所にしない。実allowlist/生データを公開側に置かない。初期は言語のみ、技術IDを後から承認。採用率/均等加重は内部のみ。更新は週1回目標、同週の通常更新を避ける。14日/28日、許可取消・権限不明時の旧版適格性をSEC-05に従う。公開停止の反映はCI-03。非公開CIは1回8分×最大5週=40分目標、月次/再試行別枠、実枠確認。自動転送は別Changeとし、現時点では自動でprivate由来公開しない。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
