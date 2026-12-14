# Design: add-interactive-snow-world

## Context
公開都市を探索する静的3Dサイトを提供する。

## Goals / Non-Goals
- 依存: P1-A公開のみMVP GO、P0-A GO、Pages設定の所有者承認。P0-B不要。v1ではprivate由来Pages/履歴は禁止。
- SEC-01〜12とINV-01〜12を共通規範とする。公開制御の矛盾時はP0 specを優先、旧public inbox方式は廃止。

## Decisions
### WEB-01 探索と公開情報
React/Vite+Three.js第一候補、R3FはPoC比較。base path、正規公開GitHubリンク、外部asset/追跡/未承認通信禁止。

### WEB-02 モバイルと代替表示
instancing/LOD、粒子/解像度調整、操作reset、読み上げ代替、reduce-motion。

### WEB-03 履歴と撤回
v1はprivate由来Pages/履歴を禁止（配信済みbyteの不可逆性のため）。別Changeと所有者承認が必要。公開のみの履歴もvisibility再確認、現行dist/索引/asset再生成、旧URL/cache/過去deploymentへの対処runbook、第三者コピー完全回収不可。

### WEB-04 Pages権限と同一性
Pagesは未設定。所有者承認、Actions deployment。build read-only/秘密なし、public-only WorldStateとversion/digest一致。全dist allowlist/構造/サイズ/secret/canary/source map禁止/通信検査。相対パスとbyteからmanifest digest、artifact ID/commit/digest照合、deployのみpages:write/id-token:write、環境保護。deploy直前にvisibility/最新承認を再確認。

### WEB-05 版差異と部分失敗
READMEはprivate overlayを持ち得るがPagesに同一overlayを要求しない。比較はpublic base version/digest、静止fallback。外部I/O原子性なし。SEC-09/11のin-flight/UNKNOWN/REVOKINGと手動停止を適用。公開URLのmanifest/asset確認。

### WEB-06 性能基準
初期提案: PC平均60fps/p95<=20ms、mobile平均30fps/p95<=40ms、初回転送<=5MiB。最大fixtureは200施設/500樹木/1000雪粒子/50車両（P3時再評価）、端末PC M4相当/mobile Pixel 7a相当、1280×720 DPR<=2/390×844 DPR<=1.5、30秒warmup＋60秒固定経路、3試行全て。キャッシュなし圧縮有効、10Mbps/100ms RTT。端末/ブラウザ実測記録、未達はLOD/粒子/解像度削減またはfallback、基準変更は所有者承認。

## Risks / Trade-offs
外部サービスの即時/完全撤回は保証しない。未確認の費用/性能/権限は実測と所有者承認。旧版維持より撤回を優先。

## Verification / Rollout
要件ID・Scenario・INVの証跡を対応付ける。固定版OpenSpec CLI strictと独立レビューを仕様merge前に実施。依存GOと所有者承認が本番条件。
