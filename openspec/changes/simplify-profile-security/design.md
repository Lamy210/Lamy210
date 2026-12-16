# Design: simplify-profile-security

## Context
個人プロフィールに見合うLevel 2へ簡素化し、秘密の漏洩を防ぐ。

## Goals / Non-Goals
依存: なし。旧経路停止は他の本番公開の前提。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
- 旧公開CIの停止、queued/in-progress取消、旧Tokenの失効・公開repo/environment/アクセス可能org Secretsから削除、旧PR #3/旧refの復活防止、古いprivate集計除去を最初に実施する。管理者証跡を要求。401は秘密側で原因を確認し公開側で再発行しない。既存3D graphはpublic-onlyを実証できなければ現行表示から除去。旧履歴/ログ/Artifactは別途監査、無断rewrite禁止。
- Private Collectorは専用非公開環境または信頼済みlocal、個人所有で明示許可したrepo IDのみ。業務/組織/共同開発/fork/archiveは除外。Metadata readを初期権限、Manifest必要時のみ選択repoのContents read（ファイル単位制限とは仮定しない）。公開CIに非公開読取資格情報を渡さない。Collectorは公開書込権限なし。初期転送は別の所有者操作で検査済みJSONだけを公開PRに入れる。秘密付き処理で公開PRコードを実行しない。自動転送は別Changeで実効権限を検証してから。
- 公開契約の正本は本spec。private summary v1は schemaVersion=1、collectionWeek=UTC月曜 YYYY-MM-DD、languageShares（id/percentのみ、固定辞書、ASCII順、一意、5%刻み、非空なら100%、空は抑制）、technologyGroups（固定承認ID、ASCII順、一意）のみ。最大16KiB、未知/重複キー、自由文、URL、repo名/ID/件数/byte、原文/パス/バージョン/活動時刻禁止。固定辞書は公開コードに置くが実allowlistは秘密側のみ。公開設定 privateEnabled=false を既定、許可surfaceはREADME/SVG、Pagesは個別承認で現行値のみ、履歴/ゲームへのprivate由来入力は禁止。公開JSONに実データ以外の隠し情報を入れない。
- N>=5、カテゴリ支持repo>=3、言語生比率>=5%、全体の単一repo寄与<=50%、カテゴリ単一repo寄与<=70%を初期提案基準とする。Othersも支持/寄与を審査し、不適合なら全言語ベクトル非表示。最大剰余法20単位・同率辞書順・0単位除外。過去公開値との著しい差分、許可集合変更、推測リスクは秘密側で所有者審査。不明なら公開しない。閾値は実データを秘密側で評価・承認する。匿名性の保証ではない。LOOは任意追加検査。
- 公開前に秘密側で固定schemaから再構築・厳格検査、実識別子/秘密/canary検査。検査した同一byteだけを転送。公開CIは二次検査（公開辞書/schema/canary/secret scanner）、全出力allowlist、SVG/HTML/JS/asset/ログ/Artifact検査。実denylistは公開しない。生データ・応答・原文・自由stack traceはログ禁止。Action full SHA、lockfile、read-only/秘密なしPR、Gitleaks/zizmor/actionlint/型検査。
- 収集週を偽装せず、未来/不正/逆行は拒否、14日以上はstale、28日以上は次回正常処理で除去。再送で鮮度を延長しない。通信障害のみ既存適格版保持、401/権限不明は新規公開停止し旧版の適格性を確認できなければ除去。許可取消/不適合/撤回は停止フラグを優先し、現行JSON/画像/Pagesから除去、旧生成run取消と再照合。静的Git/Pages/第三者コピーの即時・完全消去不可、緊急時は手動停止。停止解除は所有者の明示承認と再収集/再審査が必要。署名/epoch/sequence/Authority/独立Journalは本v1では不採用（外部SaaS化時に再検討）。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
