# 回線速度の定期測定（Speedtest）

[ロードマップ](../README.md)の提案。

**状態:** 見送り（2026-11-01 時点では導入しない）。

- 現状: 回線の断絶と遅延は、blackbox-exporter の ICMP（30 秒ごと）で見ている（[monitoring.md](../../../architecture/lld/platform/monitoring.md#回線の疎通遅延の監視)、[ADR 0018](../../../adr/0018-internet-speed-monitoring.md)）。
- 見送る理由: Speedtest は、測定のたびに 30〜60 秒、回線を使い切る。仕事中のビデオ会議などに影響が出るうえ、建物の共用回線にも負荷をかける。建物側の混雑は、遅延とパケットロスを見るだけでも、多くの場合に検知できる。
- 再検討する条件:
  - 「遅いのに ping の遅延・ロスに出ていない」状況が起きた
  - 建物の管理会社や ISP に、速度（Mbps）の数字を示す必要が出た
  - 従量課金や上限のない回線になり、通信量を気にしなくてよくなった
- 導入するときの方針（案）: 平日の 9〜18 時を避けて、systemd timer で 1 日に数回だけ測り、結果を `node_exporter` の textfile に書き出す（PVE の `pve-storage-metrics` と同じ方式）。Prometheus の scrape で測る方式（`speedtest-exporter`）は、時間帯を指定できないので使わない。通知は、7 日間の中央値の 60% を下回ったときに出す。
