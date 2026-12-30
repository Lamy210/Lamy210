# Living Snow World OpenSpec — Level 2

2026-12-15設計改訂。利用者の合意に基づき、個人プロフィールに適したLevel 2（非公開分離集計・公開前検査）へ変更。基準main: 81fd602f。旧4 Changeは未実装の提案でありarchiveしない。履歴は [旧仕様のcommit](https://github.com/Lamy210/Lamy210/tree/d6b07cef47a6828f73abfa2a16fb830ea493b014/openspec) に保存し、現行の開発対象は下記15件のみ。

## Change DAG

下表の依存は本番/統合GO条件。公開fixtureによる実装は並行可能。各capabilityの規範はspec.md、実装判断はdesign.md。セキュリティは simplify-profile-security のSEC-01〜06を全Changeに適用する。designで参照する公開契約/閾値はSEC-03/04の一部として扱う。

| Change | 優先度 | 必須依存 | 責務 |
|---|---|---|---|
| [simplify-profile-security](changes/simplify-profile-security) | P0 | なし | 旧401/Token・許可対象・漏洩・公開契約 |
| [establish-public-data-pipeline](changes/establish-public-data-pipeline) | P0 | simplify-profile-security | 公開API・schema・coverage |
| [enhance-repository-intelligence](changes/enhance-repository-intelligence) | P1 | establish-public-data-pipeline, simplify-profile-security | 言語/採用率/技術分析 |
| [build-procedural-snow-city](changes/build-procedural-snow-city) | P1 | establish-public-data-pipeline | WorldState・成長・地形・配置 |
| [render-living-profile-svg](changes/render-living-profile-svg) | P1 | build-procedural-snow-city, simplify-profile-security | README・静止/Animated SVG・昼夜・季節 |
| [automate-profile-publication](changes/automate-profile-publication) | P1 | simplify-profile-security, establish-public-data-pipeline, render-living-profile-svg | 単一Writer・CI/CD・停止/復旧 |
| [add-private-technology-summary](changes/add-private-technology-summary) | P1 | simplify-profile-security, enhance-repository-intelligence, automate-profile-publication | 分離Collector・手動転送・private集計 |
| [build-interactive-3d-world](changes/build-interactive-3d-world) | P2 | build-procedural-snow-city, automate-profile-publication, render-living-profile-svg | Three.js・Pages・探索 |
| [add-technology-museum](changes/add-technology-museum) | P2 | enhance-repository-intelligence, build-interactive-3d-world | 技術博物館 |
| [add-mission-control](changes/add-mission-control) | P2 | establish-public-data-pipeline, build-interactive-3d-world | 公開CI・Release・管制 |
| [add-world-history](changes/add-world-history) | P2 | build-procedural-snow-city, build-interactive-3d-world, automate-profile-publication | 公開都市履歴・タイムマシン |
| [optimize-mobile-experience](changes/optimize-mobile-experience) | P2 | build-interactive-3d-world | モバイル・軽量化・代替 |
| [add-railway-system](changes/add-railway-system) | P3 | build-interactive-3d-world, optimize-mobile-experience, build-procedural-snow-city | 架空鉄道・駅・乗降 |
| [add-walking-and-gameplay](changes/add-walking-and-gameplay) | P3 | build-interactive-3d-world, optimize-mobile-experience | 歩行・実績・フォト |
| [extract-schneeprofile-oss](changes/extract-schneeprofile-oss) | P3 | build-procedural-snow-city, render-living-profile-svg, build-interactive-3d-world | CLI・テーマ・OSS |

任意の連携（依存の循環を作らない）: private集計のPages表示は add-private-technology-summary GO＋所有者のPages個別承認。Museumのprivate表示も同条件。Walkingの乗車連携はRailway GO後。OSSは配布対象の各Change GO後。P1公開のみMVPとP2/P3の公開のみ機能はprivate集計に依存しない。

## フェーズとGO
- P0: 旧秘密付きCI停止、queued/in-progress取消、旧Token失効/削除、旧未再認証private表示除去、旧Graph public-only確認または除去。公開schema/漏洩検査/公開APIのfixture試験。旧経路停止前の本番公開は禁止、fixture開発可。
- P1-A: 公開データのみの雪国・静止SVG・自動反映。実GitHub表示と単一Writer、再現性、手動復旧、追加費用0円目標。既存READMEのmarker外保持。
- P1-B: 任意で非公開言語/技術集計、所有者の公開承認、private実権限と秘密側検査を実証。手動転送が初期既定。Animated SVG、季節/昼夜演出はP1-A後に独立追加可能でprivate集計に依存しない。
- P2: Pages承認、3D/博物館/管制/公開履歴/モバイル。public-only baseを共通とし、承認済み現行private JSONのPages表示は任意。private履歴・ゲーム入力は不可。
- P3: 鉄道、歩行、実績、フォトモード、OSS抽出。クリーンな履歴/ライセンス/配布審査。外部SaaS・複数ユーザー接続・任意コードpluginは対象外。

## モジュール構成（初期案）
packages/collector-public, intelligence, schema, world-engine, svg-renderer, three-renderer、apps/snow-world、assets、data/public、tests。TypeScript/Node.js、Zod、Vitest、Biome、Playwright、React/Vite/Three.js（R3FはPoC比較）。既存TypeScript集計の安全な解析部分のみ秘密側へ移植。常駐VPS/外部DBなし。依存versionは実装時に公式互換性とlockfileを検証。private実行環境/許可リスト/生データは公開repo外。

## 開発レーン
- 基盤: Security + Public Pipeline（共通schema確定を先行）
- 分析: Intelligence（fixtureで並行）
- 世界: City → SVG
- 運用: Publication（City/SVGの契約からfixture先行）
- 非公開: Private Summary（公開MVPに影響しない別レーン）
- 3D: Interactive → Mobile/Museum/Mission/History → Railway/Gameplay → OSS（配布範囲による）

## 検証
仕様PRのready/merge前に公式OpenSpec CLI固定版strictで全15 Changeを検証、独立レビュー。要件/Scenario/タスクの証跡を対応付け、実CI・所有者承認は実装GOに必要。旧レビューの保存先と変更理由は [Level 2移行レビュー](review-level2-rebaseline.md) を参照。仕様変更のみ、実装・設定・公開は未実施。
