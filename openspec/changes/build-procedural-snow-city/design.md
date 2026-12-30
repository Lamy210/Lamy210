# Design: build-procedural-snow-city

## Context
READMEと3Dが共有する決定論的な雪国のモデルを作る。

## Goals / Non-Goals
依存: establish-public-data-pipeline。enhance-repository-intelligenceの公開指標は任意入力。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
WorldStateをpublic baseとoptional current overlayに分離。baseはworldVersion/generatorVersion/publicSeed/asOfDay/coverage/terrain/districts/buildings/roads/environment/publicGrowth。repo IDから固定区画を割当、既存施設の位置を保持する公開placement ledger、衝突時は決定的な空き区画選択。配置ledgerは公開repo由来だけ。地形・湖・山・雪原・地区・道路を固定PRNG/ASCII順/整数座標/UTCで生成。private overlayは承認済み技術割合から地区の色/粗い面積だけ、建物個数/配置/道路/seed/XP/履歴に影響禁止。
成長の初期式は floor(10 log2(1+C)+15 sqrt(P)+25 sqrt(R))、上限800、Lv=min(20,1+floor(XP/40))。C/P/Rは重複排除済み公開イベント、bot除外。数値丸め・math実装versionを固定。活動量は別の直近bucketで照明/オーロラのみ。撤回・非公開化でledger/施設/派生点を除去して再計算、恒久成長維持より優先。世界の時刻は入力値、演出は実時間と混同しない。stateDigestはdigest自身を除いたcanonical stateのSHA-256（整合性用、署名不要）。同じ完全入力/ledger/生成versionで同じ出力。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
