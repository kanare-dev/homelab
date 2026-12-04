# IP カメラと Frigate

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

IP カメラ + Frigate の導入。**2026-11-28 に、運用者がカメラ（Tapo C200。[資料](../../../architecture/lld/hardware/tapo-c200.md)）を購入した。** C200 は 2.4GHz の Wi-Fi にしか繋がらないので、AP（EAP653）の段階 4（[Omada・VLAN 化](../vision/omada-vlan.md#段階-4-apeap)）で `Onda-IoT` を出してから、IoT に置く。

- 録画の方針（2026-11-28、運用者の希望）: **ストレージの基盤ができるまでは、録画を最小限にする。** 案（**検討中**）は、常時録画をせず、人などを検知したときのクリップとスナップショットだけを、数日（例: 3〜7 日）残す形。録画は、Frigate 専用の小さな仮想ディスク（例: 20GB）に置き、Frigate が容量を使い切っても、ほかの VM に響かないようにする（thin pool が枯れた [INC-2026-10-22](../../incidents/2026-10-22-lvm-thin-exhaustion.md) があるため）。今の thin pool（約 155GiB）は、割り当てがほぼ埋まっているので、ディスクを足すと `LvmThinPoolOverprovisioned`（1.5 倍）までの余裕がどれだけ残るかを確かめる。ストレージの基盤（2.5 インチのベイに SSD か HDD を足す、NAS など）ができたら、常時録画と保存期間を見直す。
- 決めること（未決）: Frigate を置く VM（`vm-apps` に同居か、専用の VM か）。物体検知を CPU だけで動かすか、ホストの Intel UHD 630 を VM に渡して OpenVINO を使うか。Servers → IoT の許可（Frigate からカメラの RTSP `554` だけ。ACL の変更なので文書が先）。カメラのインターネットへの通信を、初期設定のあとに止めるか。RTSP 用のカメラのアカウントを SOPS に置くか。Home Assistant との連携。
- 監視との統合（2026-11-30、運用者の希望。**検討中**）: カメラの映像を Grafana のダッシュボードで見られるようにしたい。また、カメラで検知した異常（人の検知など）を、ほかのアラートと同じく Alertmanager から Slack に通知したい。決めること（未決）: Grafana で映像を見る方法（Frigate の画面やスナップショットを埋め込むか、Grafana には Frigate へのリンクだけを置くか）。検知を Alertmanager に送る経路（Frigate の MQTT のイベントを Home Assistant や exporter で受けて Prometheus のメトリクスにするか、Frigate や Home Assistant から Slack に直接送るか）。検知の通知を、homelab の障害とは別のチャンネルに送るか（湿度の通知と同じ考え。[ADR-0037](../../../adr/0037-room-sensors-via-home-assistant-prometheus.md)）。
  - 見直しの案（2026-12-05、運用者の考え。**検討中**）: Grafana には、カメラの映像を出さず、Frigate の**メトリクス**（CPU とメモリ、カメラごとの FPS、検知の性能、ストレージ、サービスの状態）を載せる。映像とイベントの確認は、**Frigate の画面**に寄せる。Frigate は、Prometheus の形式のメトリクスを `/api/metrics` で出す（公式の資料による。版による違いは、実機で確かめる）。Grafana のダッシュボードは [24165](https://grafana.com/grafana/dashboards/24165-frigate-monitoring-dashboard/) が、このエンドポイントを使う。コミュニティ製の exporter（`prometheus-frigate-exporter`。`/api/stats` を読む）とダッシュボード [18226](https://grafana.com/grafana/dashboards/18226-frigate) もある。この案なら、上の「Grafana で映像を見る方法」は決めずに済む。検知の通知は、上の経路の案のまま残る。
