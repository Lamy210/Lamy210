# Design: add-world-history

## Context
公開活動による都市の変遷を振り返れるようにする。

## Goals / Non-Goals
依存: build-procedural-snow-city、build-interactive-3d-world、automate-profile-publication。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
月次のpublic-only baseと集計済み公開イベントから履歴を生成。初回収集より過去は取得可能な公開イベントだけを再構築し、欠損/再構築時点/coverageを明記。private overlay・private技術の履歴は保存/配布しない。private比率からderived stateを生成して履歴に入れない。履歴schemaVersion/generatorVersion/asOfMonth/public base digestを保持。古いgeneratorとの互換は移行または当時版の静止画像、未対応は明示。現行管理下で非公開化/撤回されたrepo・派生点・assetを全対象月から再計算、必要なら該当月を非表示。公開履歴を完全に回収できるとは主張しない。初期保持は最大24か月・1月1版、転送は選択月のみlazy load、Git肥大化と容量を測定し上限変更は承認。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
