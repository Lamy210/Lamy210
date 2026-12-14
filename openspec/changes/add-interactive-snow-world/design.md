# Design: add-interactive-snow-world

## Context
READMEを入口として公開都市を探索し、履歴とモバイル体験を提供する。

## Goals / Non-Goals
- Goal: WEB-01 探索と公開情報、WEB-02 モバイルと代替表示、WEB-03 履歴と撤回、WEB-04 Pages権限と成果物同一性、WEB-05 部分公開・復旧、WEB-06 性能測定。
- Non-goal: 未承認private情報の公開・管理者承認の迂回。
- 依存: P1公開MVPとP0公開契約のGO、Pages有効化の所有者承認。

## Decisions
### WEB-01 探索と公開情報
React/Vite + Three.jsを第一候補、React Three FiberはPoC比較。静的配信、base path、P1 versioned WorldStateを使用。public施設・正規GitHubリンクのみ、外部asset/追跡/未承認通信禁止。

### WEB-02 モバイルと代替表示
instancing/LOD、粒子/描画解像度削減、軽量化、操作reset、読み上げ用情報、reduce-motion、タッチ/キーボードを検証。

### WEB-03 履歴と撤回
履歴はpublic repo由来のみ、private payload/地区の過去版初期禁止。現行privateはP0有効envelopeのみ、ブラウザUTC期限判定は表示抑制でありbyte消去ではない。現行dist/索引/asset/履歴再構築、旧URL/cache/過去deploy対処runbook、第三者コピー回収不能。

### WEB-04 Pages権限と成果物同一性
Pagesは未設定、所有者承認とActions deployment設定。trusted main固定commitでbuild(contents read、秘密なし)、WorldState/dist version/digest一致。全ファイルallowlist/構造/サイズ/secret/canary/source map禁止/通信検査。相対パス順とbyteからmanifest digest、検査済みdistのみartifact化。deploy jobはartifact ID/commit/digest照合、pages:write/id-token:write、environment保護、再ビルド禁止。deploy直前にmainの最新公開制御を再確認。暗黙push発火に依存しない。

### WEB-05 部分公開・復旧
状態BUILT/VERIFIED/DEPLOYED/CONFIRMED/FAILED/REVOKED。公開URLでversion/digest/asset確認。README/Pages原子的公開は保証不可、通常版差異は互換入口・静止fallback、再試行。rollbackは最新tombstone/epoch/期限/visibility優先。必要時独立手動runbookでPages停止。

### WEB-06 性能測定
PC MacBook Air M4相当、mobile Pixel 7a相当を候補、OS/browser記録。1280x720 DPR上限2、390x844 DPR上限1.5、30秒warmup後60秒固定経路、3試行すべて、最大規模fixture。PC60fps/mobile30fps目標、p95 20/40ms以下。初回転送5MiB以下はcacheなし・圧縮有効の実転送byte、10Mbps/100ms RTT。未実測提案値、所有者承認。

## Risks / Trade-offs
未検証の性能・費用・権限は仮説。撤回・期限・visibility不明時の停止は旧版維持に優先。公開済み情報の完全回収を保証しない。

## Verification / Rollout
要件IDとfixture/実CI証跡を紐付ける。仕様PRのready/merge前に固定版OpenSpec CLI strictと独立レビュー。依存GOと所有者承認が本番公開条件。