# AdGuard Home の exporter の他の候補

[ロードマップ](../README.md)の提案。

**状態:** 見送り（2026-11-27）。AdGuard Home の統計には、`henrywhitaker3/adguard-exporter` を採用した（[ADR-0038](../../../adr/0038-adguard-stats-via-adguard-exporter.md)）。

- `JonanekDev/AdGuardHome-Exporter`（ダッシュボード 24520）: 開発は続いているが、リリースが無く、利用者も少ない（スター 14、2026-11-27）。管理者の認証情報を渡すので、版を固定して読める、実績のある方を選んだ。
- `ebrianne/adguard-exporter`（ダッシュボード 13330、14038）: 元のプロジェクトが無くなっている。
- 再検討する条件:
  - 採用した exporter の保守が止まった（1 年以上リリースが無く、AdGuard の新しい版で動かなくなった）
  - 採用した exporter で取れない値（GeoIP など）が必要になった
