# IP カメラと Frigate

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

IP カメラ + Frigate の導入。**2026-11-28 に、運用者がカメラ（Tapo C200。[資料](../../../architecture/lld/hardware/tapo-c200.md)）を購入した。** C200 は 2.4GHz の Wi-Fi にしか繋がらないので、AP（EAP653）の `Onda-IoT` に繋ぐ。段階 4（[Omada・VLAN 化](../vision/omada-vlan.md#段階-4-apeap)）は 2026-11-30 に終わり、C200 は同じ日に `Onda-IoT`（IoT）に移した（[資料](../../../architecture/lld/hardware/tapo-c200.md)）。

## 進め方（2026-12-18、運用者の考え。**検討中**）

**2026-12-18 の追記: Frigate は、後回しにする**（運用者。今は関心が小さい）。先に、カメラの映像を、VLC と Home Assistant で見る。この節の段階は、Frigate をやるときの案として残す。

運用者の今の望みは、まず**カメラの映像を、Mac やブラウザから見られるようにする**ことで、録画はあまり要らない。人が映ったときに Grafana に記録できれば面白いが、それは後でよい。そこで、段階に分ける。

1. **見るだけ。** 物体検知と録画を切る。カメラ 1 台。Frigate は、物体検知を切って、映像の中継と画面（ブラウザ）だけで使える。Frigate が大きすぎるなら、中身の映像の中継（go2rtc）だけを使う手もある。
2. **人の検知を足す。** 「人」を見分けるのが物体検知である（「何かが動いた」だけを見る動体検知とは違う。動体検知は軽いが、風や影、虫にも反応する）。まず CPU で試し、重ければ、ホストの内蔵 GPU（OpenVINO）を使う。検知の回数を Prometheus に出して、Grafana に載せる。
3. **録画を見直す。** NAS ができたあと（[NAS](nas.md)）。

置き場所は、**まず `vm-apps` に同居**させる案（検討中）。理由は、ホスト（`pve01`）の空きメモリが約 5GB しかなく、専用の VM を足しにくいため（2026-12-18 時点）。`vm-apps` は 4GB のうち約 2.3GB が空いていて、CPU は 2 つである。Frigate は Docker で動くので、重ければ、あとで専用の VM に移せる。段階 1 は、決めることのうち「置き場所」と「物体検知の方式」を決めなくても始められる。

### Mac から見る方法（調べた範囲）

- **Frigate の画面:** Frigate が自分で出すウェブの画面で、Mac のブラウザから見る。Mac 専用のアプリは、見つけていない（未確認）。自分のサーバーで動かすので、有料版の案内は、ソフト本体には無い（Frigate+ という、検知モデルの有料サービスが別にあるが、使わなくてよい）。
- **VLC などの動画プレーヤー:** カメラに直接つなぐ。Tapo アプリで「カメラのアカウント」（Tapo のログインとは別のもの）を作り、`rtsp://<ユーザー>:<パスワード>@<カメラの IP>:554/stream1`（標準画質は `stream2`）を開く（[TP-Link FAQ 2680](https://www.tp-link.com/us/support/faq/2680/)）。Mac は Trusted、カメラは IoT だが、Trusted から IoT の新規接続は許可済みなので、届く見込み（未確認）。つながらない例も報告されている（アカウントの作り直しや、カメラの再起動で直る例がある）。
- **Tapo の公式のウェブ版:** 運用者がログインしたら、有料版の案内が出た。何が無料で見られるかは、確かめていない（Tapo Care というクラウドの有料プランの案内の可能性がある。未確認）。
- **カメラを束ねるほかの選択肢:** Home Assistant（`vm-apps` に既にある。カメラの映像を画面に出せる）、Scrypted、Shinobi、ZoneMinder など。見るだけなら、Home Assistant か VLC で足りる可能性がある。Frigate の強みは、物体検知と、その結果を使った録画と通知である。

- 録画の方針（2026-11-28、運用者の希望）: **ストレージの基盤ができるまでは、録画を最小限にする。** 案（**検討中**）は、常時録画をせず、人などを検知したときのクリップとスナップショットだけを、数日（例: 3〜7 日）残す形。録画は、Frigate 専用の小さな仮想ディスク（例: 20GB）に置き、Frigate が容量を使い切っても、ほかの VM に響かないようにする（thin pool が枯れた [INC-2026-10-22](../../incidents/2026-10-22-lvm-thin-exhaustion.md) があるため）。今の thin pool（約 155GiB）は、割り当てがほぼ埋まっているので、ディスクを足すと `LvmThinPoolOverprovisioned`（1.5 倍）までの余裕がどれだけ残るかを確かめる。ストレージの基盤（2.5 インチのベイに SSD か HDD を足す、NAS など）ができたら、常時録画と保存期間を見直す。
- 決めること（未決）: Frigate を置く VM（`vm-apps` に同居か、専用の VM か）。物体検知を CPU だけで動かすか、ホストの Intel UHD 630 を VM に渡して OpenVINO を使うか。Servers → IoT の許可（Frigate からカメラの RTSP `554` だけ。ACL の変更なので文書が先）。カメラのインターネットへの通信を、初期設定のあとに止めるか。RTSP 用のカメラのアカウントを SOPS に置くか。Home Assistant との連携。
- 監視との統合（2026-11-30、運用者の希望。**検討中**）: カメラの映像を Grafana のダッシュボードで見られるようにしたい。また、カメラで検知した異常（人の検知など）を、ほかのアラートと同じく Alertmanager から Slack に通知したい。決めること（未決）: Grafana で映像を見る方法（Frigate の画面やスナップショットを埋め込むか、Grafana には Frigate へのリンクだけを置くか）。検知を Alertmanager に送る経路（Frigate の MQTT のイベントを Home Assistant や exporter で受けて Prometheus のメトリクスにするか、Frigate や Home Assistant から Slack に直接送るか）。検知の通知を、homelab の障害とは別のチャンネルに送るか（湿度の通知と同じ考え。[ADR-0037](../../../adr/0037-room-sensors-via-home-assistant-prometheus.md)）。
  - 見直しの案（2026-12-05、運用者の考え。**検討中**）: Grafana には、カメラの映像を出さず、Frigate の**メトリクス**（CPU とメモリ、カメラごとの FPS、検知の性能、ストレージ、サービスの状態）を載せる。映像とイベントの確認は、**Frigate の画面**に寄せる。Frigate は、Prometheus の形式のメトリクスを `/api/metrics` で出す（公式の資料による。版による違いは、実機で確かめる）。Grafana のダッシュボードは [24165](https://grafana.com/grafana/dashboards/24165-frigate-monitoring-dashboard/) が、このエンドポイントを使う。コミュニティ製の exporter（`prometheus-frigate-exporter`。`/api/stats` を読む）とダッシュボード [18226](https://grafana.com/grafana/dashboards/18226-frigate) もある。この案なら、上の「Grafana で映像を見る方法」は決めずに済む。検知の通知は、上の経路の案のまま残る。
