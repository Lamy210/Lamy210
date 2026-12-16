# Design: extract-schneeprofile-oss

## Context
他の開発者も利用できる公開生成エンジンとして抽出する。

## Goals / Non-Goals
依存: build-procedural-snow-city、render-living-profile-svg、build-interactive-3d-world。配布機能に応じ各Change GO、所有者の名称・ライセンス承認。
Level 2の共通規範SEC-01〜06を遵守。常駐サーバー/外部DBなし、未承認private情報公開なし。

## Decisions
TypeScript CLI/共通schema/World Engine/SVG/3D renderer/データ駆動テーマを公開可能モジュールとして分離。ローカル合成fixtureで秘密なし・offline再現、schemaVersionと移行、未知version拒否。外部通信は明示許可public APIのみ、任意コードplugin/外部ホスティング/複数ユーザー接続は将来Change。private実設定、実allowlist、実snapshot、内部履歴、Token、生データ、内部assetを除外。既存repo全履歴のコピー禁止、クリーンな新規履歴、配布allowlist、展開内容/全履歴/secret scan/canary/SBOM/依存/ライセンス・asset/font/modelの帰属と再配布権を確認。名称・ライセンス・配布先は所有者承認後。公開CI用templateは最小権限/固定Action。第三者の秘密を収集するSaaSは別設計。

## Risks / Trade-offs
費用・性能・権限・外部サービスの挙動は実測確認。静的公開物の完全削除を保証しない。

## Verification / Rollout
各要件の合成fixture・異常系・実環境証跡を記録し、依存GOと所有者承認を確認する。
