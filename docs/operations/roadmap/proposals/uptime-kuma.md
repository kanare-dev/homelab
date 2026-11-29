# uptime-kuma

[ロードマップ](../README.md)の提案。

**状態:** 見送り（2026-10-27 時点では導入しない）。

- 現状: HTTPS と DNS の外形監視は blackbox-exporter と Alertmanager で行っている。停止の検知は、外部 Heartbeat（Healthchecks.io）が担当する（[monitoring.md](../../../architecture/lld/platform/monitoring.md)）。
- 見送る理由: 死活監視と通知の役割が blackbox-exporter と重なり、二重に管理することになる。Alertmanager の `inhibit_rules`（VM の停止や DNS の障害のときに、通知を抑える仕組み）が使えないので、障害のたびに通知が増える。また、vm-apps に置くと、監視される側と同じホストで動くことになり、ホストが停止しても検知できない。
- 再検討する条件:
  - 家族など Grafana を見ない人向けに、ステータスページが必要になった
  - 外形監視のターゲット追加（`prometheus.yml` の編集とデプロイ）が負担になった
  - 回線断・停電を家の外から検知したくなり、外部の VPS を用意できた（[monitoring.md](../../../architecture/lld/platform/monitoring.md) の案 C）
