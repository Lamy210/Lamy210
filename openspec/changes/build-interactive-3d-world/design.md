# Design: build-interactive-3d-world

## Context
READMEと同じ都市をブラウザで探索できるようにする。

## Goals / Non-Goals
依存: build-procedural-snow-city、automate-profile-publication、render-living-profile-svg。Pages承認。private連携は不要。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
React/Vite+Three.jsを第一候補、React Three FiberとのPoC比較。静的配信、base pathは実際のPages公開URLに合わせる。共通public baseから地形/建物/道路を描画、Orbit/ズーム/施設選択と正規GitHubリンク、昼夜/雪/オーロラ。初期public-only、同一承認済み現行private JSON/overlayはsurface個別承認後のみ追加可能。private履歴・個別施設・ゲーム入力は禁止。外部asset/追跡なし。画像/HTML代替は必須。buildはtrusted commit・read-only・秘密なし、全distをallowlist/schema/secret/canary/通信検査、source map禁止。相対パス・byteのmanifest digestとartifact ID/commitをdeployで照合。deployのみpages:write/id-token:write、environment保護、最新head/停止状態照合、明示Job連携。公開URLのversion/assetを確認。READMEとPagesの完全原子性なし、public baseの版差異時は静止fallback、撤回時は旧版保持より停止/補償優先。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
