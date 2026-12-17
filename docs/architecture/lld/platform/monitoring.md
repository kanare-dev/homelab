# 監視・アラート

homelab の監視とアラート通知の仕組み。2026-10-22 の障害（[INC-2026-10-22](../../../operations/incidents/2026-10-22-lvm-thin-exhaustion.md)）を受けて、容量枯渇と VM 停止を検知して Slack に通知する構成にした。

## 全体像

```text
 pve01 (10.77.10.10)
  ├─ node_exporter :9100 ─────────────┐
  └─ pve-storage-metrics.timer (1分毎)│  thin pool Data%/Meta%, VM 稼働状態, io-error
       -> /var/lib/node_exporter/textfile/pve_storage.prom
                                      │
 vm-infra / vm-apps / vm-dev / vm-code / vm-monitoring / vm-omada
  └─ node_exporter :9100 ─────────────┤
 vm-apps の Home Assistant :8123      │
  └─ /api/prometheus (60秒毎) ────────┤  SwitchBot Hub 2 の温度・湿度
                                      v
                       vm-monitoring (10.77.20.11)
                        Prometheus :9090  (15秒毎に scrape, alerts.yml を評価)
                              │ /probe (30秒毎)
                              v
                        blackbox-exporter :9115 (コンテナ内のみ)
                          ├─ HTTPS: *.lab.kanare.dev (Caddy 経由、証明書の期限も取得)
                          ├─ DNS: vm-infra AdGuard :53 (内部ゾーン / 外部の名前)
                          └─ ICMP: ルーター / 建物の共用ルーター / 1.1.1.1 / 8.8.8.8 (30秒毎。回線断・遅延)
                              │ /metrics (30秒毎)
                              v
                        adguard-exporter :9618 (コンテナ内のみ)
                          └─ HTTPS: adguard.lab.kanare.dev (Caddy 経由で AdGuard の API。クエリ数・ブロック率・応答時間)
                              │ /metrics (60秒毎)
                              v
                        omada-exporter :9202 (コンテナ内のみ)
                          └─ HTTPS: omada.lab.kanare.dev (Caddy 経由で Omada の API。機器・ポート・クライアント・WAN)
                              │ 発報
                              v
                        Alertmanager :9093 ──> Slack Incoming Webhook (#homelab-alerts)
                              │ Watchdog (5分毎)
                              └──────────────> Healthchecks.io ──(途絶えたら)──> メール / スマホ通知
                              ^
                        Grafana :3000 (可視化。通知には関与しない)
```

## 構成要素と置き場所

| 要素 | 役割 | ファイル |
| --- | --- | --- |
| node_exporter | ホストのメトリクス公開（全ホスト）。textfile collector 有効 | `ansible/roles/node_exporter/` |
| pve-storage-metrics | PVE 専用。thin pool と VM 状態を textfile に出力 | `ansible/roles/proxmox/files/pve-storage-metrics.sh`、`ansible/roles/proxmox/tasks/main.yml` |
| unbound-metrics | vm-infra 専用。未キャッシュの名前を Unbound に直接引いて、再帰解決できているかを textfile に出力（1 分毎） | `ansible/roles/dns_metrics/` |
| blackbox-exporter | 外形監視。HTTPS と DNS のプローブを実行する。ポートは公開しない（Prometheus からだけ使う） | `docker/compose/monitoring/blackbox/blackbox.yml`、`docker-compose.yml` |
| adguard-exporter | AdGuard Home の統計（クエリ数、ブロック率、上流の応答時間、上位のクライアント・ドメイン）を出す。ポートは公開しない（[ADR-0038](../../../adr/0038-adguard-stats-via-adguard-exporter.md)） | `docker/compose/monitoring/docker-compose.yml`、`prometheus.yml`（`adguard` ジョブ） |
| AdGuard の exporter 用パスワード | 秘密情報。AdGuard の `exporter` ユーザー | `ansible/inventory/group_vars/all/secrets.sops.yml`（`adguard_exporter_password`、SOPS 暗号化。`vm-infra` と `vm-monitoring` の両方が使う） |
| Grafana ダッシュボード「AdGuard Home」 | 状態、ブロック率、処理時間、クエリ数の推移、上流ごとの応答時間、上位のクライアント・ドメイン | `docker/compose/monitoring/grafana/dashboards/adguard.json`（`/d/homelab-adguard`） |
| omada-exporter | Omada が管理する機器（ER605・SG2210P）、ポート、クライアント、WAN の状態を出す。ポートは公開しない（[ADR-0039](../../../adr/0039-omada-metrics-via-omada-exporter.md)） | `docker/compose/monitoring/docker-compose.yml`、`prometheus.yml`（`omada` ジョブ） |
| Omada の exporter 用の認証情報 | 秘密情報。Omada の `exporter` ユーザー（Viewer）のパスワードと、Open API のアプリ `exporter` の Client ID・シークレット。Viewer でも機器のデバイスアカウントのパスワードが読めるので、扱いに注意する（[Omada コントローラー](../network/omada-controller.md#viewer-の権限で機器のパスワードが読める危険)）。`tools/omada-export.py` も、同じ Client ID・シークレットを使う | `ansible/inventory/group_vars/monitoring/secrets.sops.yml`（`omada_exporter_password`、`omada_exporter_client_id`、`omada_exporter_client_secret`、SOPS 暗号化） |
| Grafana ダッシュボード「Omada Overview」「Omada Device Details」 | 機器のオンライン・オフライン、CPU・メモリ・温度、ポートのリンクと送受信量、PoE、クライアント数と上位のクライアント、WAN の状態と遅延。Overview の機器の行から Device Details に移れる | `docker/compose/monitoring/grafana/dashboards/omada-overview.json`（`/d/omada-overview`）、`omada-device-details.json`（`/d/omada-device-details`） |
| Prometheus | 収集・ルール評価。`retention.time=30d`、`retention.size=5GB` | `docker/compose/monitoring/prometheus/prometheus.yml`、`docker-compose.yml` |
| アラートルール | 発報条件 | `docker/compose/monitoring/prometheus/alerts.yml` |
| Alertmanager | 通知のグルーピング・送信 | `docker/compose/monitoring/alertmanager/alertmanager.yml` |
| 外部 Heartbeat | `Watchdog` を Healthchecks.io へ 5 分毎に送る。途絶えたら外部から通知（[ADR-0010](../../../adr/0010-external-heartbeat.md)） | `alertmanager.yml`（`heartbeat` receiver）、`ansible/playbooks/monitoring.yml` |
| Heartbeat ping URL | 秘密情報 | `ansible/inventory/group_vars/monitoring/secrets.sops.yml`（`heartbeat_ping_url`、SOPS 暗号化） |
| Slack Webhook URL（critical 用 / warning 用 / 室内環境用） | 秘密情報 | `ansible/inventory/group_vars/monitoring/secrets.sops.yml`（`slack_webhook_url` / `slack_webhook_url_warning` / `slack_webhook_url_environment`、SOPS 暗号化） |
| mtr-exporter | 外部宛先（`1.1.1.1`・`8.8.8.8`・`9.9.9.9`）までの経路を、ホップごとの RTT とロス率として出す。全 capability を外した非 root で動かし、ポートは公開しない（[ADR-0054](../../../adr/0054-path-probe-with-mtr-exporter.md)） | `docker/compose/monitoring/docker-compose.yml`、`docker/compose/monitoring/mtr-exporter/jobs.txt`、`ansible/playbooks/monitoring.yml` |
| Grafana ダッシュボード「Internet Path」 | ホップごとの RTT の折れ線、ロス率と RTT のヒートマップ、経路の変化の回数。宛先は変数で選ぶ。Internet Connectivity から移れる | `docker/compose/monitoring/grafana/dashboards/internet-path.json`（`/d/homelab-internet-path`） |
| Grafana ダッシュボード「Internet Connectivity」 | ping の遅延（ルーター・建物の共用ルーター・インターネット）、疎通、通知しきい値 | `docker/compose/monitoring/grafana/dashboards/internet-connectivity.json`（`/d/homelab-internet-connectivity`） |
| Home Assistant の Prometheus 連携 | SwitchBot Hub 2 の温度・湿度を `/api/prometheus` で出す（2 エンティティだけ）。Prometheus の `homeassistant` ジョブが 60 秒毎に取る（[ADR-0037](../../../adr/0037-room-sensors-via-home-assistant-prometheus.md)） | `docker/compose/homeassistant/config/configuration.yaml`、`prometheus.yml` |
| Home Assistant のトークン | 秘密情報。HA の長期アクセストークン `prometheus` | `ansible/inventory/group_vars/monitoring/secrets.sops.yml`（`prometheus_ha_token`、SOPS 暗号化） |
| Grafana ダッシュボード「Room Environment」 | 室内の温度・湿度・不快指数のゲージ、24 時間の最小・最大、湿度と不快指数の区分（乾燥・適正・高湿、寒い〜暑い）の推移、温度・湿度のグラフ。ゲージの色は湿度の通知しきい値（35%・70%）と揃えている | `docker/compose/monitoring/grafana/dashboards/room-environment.json`（`/d/homelab-room-environment`） |
| Grafana ダッシュボード「Storage / Thin Pool」 | pool とVM ディスク別の割当、増加ペース、VM 稼働状態 | `docker/compose/monitoring/grafana/dashboards/storage.json`（`/d/homelab-storage`） |
| デプロイ | | `ansible/playbooks/monitoring.yml`（vm-monitoring）、`ansible/playbooks/proxmox.yml`（pve） |

> `vm-omada` の Omada コントローラーの画面（HTTPS）は、`https://omada.lab.kanare.dev` として `blackbox_http` で外形監視している（2026-11-06 から。それまでの `router.lab.kanare.dev` を置き換えた）。`vm-omada` の OS の死活は、`node_exporter` の scrape と `TargetDown` で見ている（2026-11-03 から）。

### ダッシュボードどうしのリンク

関連するダッシュボードに、画面の上部のリンクで移れる（2026-12-18）。時間の範囲は、移った先に引き継ぐ。

| 関連 | 書き方 |
| --- | --- |
| ネットワーク: Internet Connectivity、Internet Path、Omada Overview、Omada Device Details | タグ `network` を持つダッシュボードを、自動で並べる（タグのリンク「ネットワーク」）。ダッシュボードを足すときは、`network` のタグを付ければ、リンクを書かなくて済む |
| Internet Connectivity と AdGuard Home | 互いに、手書きのリンク（DNS の疎通と、AdGuard の状態をつなぐ） |
| Storage / Thin Pool から Node Exporter Full | 手書きのリンク（VM ごとのディスクを見る） |

Omada Overview の機器の表から Omada Device Details へは、付属のダッシュボードのデータリンクで、すでに移れる（機器を選んだ状態で開く）。

## 監視している項目

| アラート | 条件 | 待ち時間 | 重大度 | 検知できる障害 |
| --- | --- | --- | --- | --- |
| LvmThinPoolDataHigh | thin pool Data% > 75% | 5m | warning | ストレージ枯渇の予兆 |
| LvmThinPoolDataCritical | thin pool Data% > 90% | 2m | critical | 枯渇間近（今回の障害の原因） |
| LvmThinPoolMetadataHigh / Critical | thin pool Meta% > 75% / 90% | 5m / 2m | warning / critical | メタデータ枯渇 |
| LvmThinPoolOverprovisioned | 仮想ディスク合計 ÷ pool サイズ > 1.5 | 1h | warning | 過剰割当（障害時は約 1.6、現在 約 1.05）。全 VM が使い切れば枯渇する |
| AlertmanagerNotificationsFailing | Alertmanager → Slack の送信失敗が 10 分間に増加 | 5m | warning | Webhook 失効や Slack 障害。**Slack には届かない**ため、Alertmanager / Prometheus の画面でのみ確認できる |
| PveVmIoError | VM が `io-error` | 1m | critical | ストレージ枯渇による VM 一時停止 |
| PveVmStopped | `onboot=1` の VM が running でない | 3m | critical | VM のシャットダウン・クラッシュ・手動停止（vm-infra / vm-apps / vm-monitoring / vm-code が対象） |
| TargetDown | scrape 先が応答しない（vm-dev と、`homeassistant`・`adguard`・`omada` ジョブを除く） | 3m | critical | VM 内 OS の停止・node_exporter 停止・ネットワーク断 |
| HostDiskUsageHigh / Critical | ファイルシステム > 80% / 90% | 10m / 5m | warning / critical | ゲスト・ホストのディスク逼迫 |
| HostMemoryLow / Critical | 利用可能メモリ < 10% / 5%（`MemAvailable`） | 5m / 2m | warning / critical | OOM によるハングの予兆（vm-code で発生）。ホストと全 VM が対象 |
| HostOomKilled | 10 分間に OOM killer が発動 | 0 | critical | OOM kill の発生。対象は `dmesg \| grep -i oom` で確認 |
| HostCpuHigh / Critical | CPU 使用率（全コア平均、idle 以外）> 85% / 95% | 15m / 10m | warning / critical | 暴走プロセス・ビルド等の高負荷、vCPU 不足。ホストと全 VM が対象 |
| PveStorageMetricsStale | thin pool メトリクスが 5 分以上更新されない | 5m | warning | 収集タイマーの停止（監視の盲点） |
| PveStorageMetricsMissing | thin pool メトリクスが存在しない | 10m | warning | 収集の欠落 |
| UnboundProbeFailing | Unbound が未キャッシュの名前を再帰解決できない（SERVFAIL・タイムアウト） | 3m | warning | Unbound の停止・上流断。AdGuard の fallback DNS で名前解決は続くため、**利用者は気づけない**障害 |
| UnboundProbeStale / Missing | プローブが 5 分以上更新されない / メトリクスが存在しない | 5m / 10m | warning | `unbound-metrics.timer` の停止（監視の盲点） |
| ServiceProbeFailed | HTTPS 外形監視が失敗（接続・TLS・5xx。200 系・リダイレクト・401/403 は成功扱い） | 3m | warning | Caddy 経由でサービスが使えない障害。node_exporter が生きていても検知できる |
| DnsProbeFailed | AdGuard への名前解決が失敗（`dns-lab`: 内部ゾーン、`dns-external`: 外部の名前） | 2m | critical | AdGuard / CoreDNS / Unbound の停止。発報中は `ServiceProbeFailed` を抑制する |
| TlsCertExpiringSoon / Critical | 証明書の残り日数 < 14 / < 3 | 1h / 10m | warning / critical | Let's Encrypt の自動更新の失敗（Cloudflare トークン失効など） |
| BlackboxProbeMissing | 外形監視のメトリクスが存在しない | 10m | warning | blackbox-exporter の停止（監視の盲点） |
| InternetDown | ルーターには ping が通るが、直近 3 分の ping の成功率が `1.1.1.1` と `8.8.8.8` の両方で 50% 未満 | — | critical | **回線断**（建物側・ISP・ルーターの WAN 側）。回線が落ちている間は Slack に届かないので、外部 Heartbeat の DOWN が先に届く。Slack は回線復旧後に届く |
| GatewayUnreachable | ルーター（`10.77.20.1`。Servers のゲートウェイ）に ping が通らない | 2m | critical | ルーターの停止、LAN の断、PVE の NIC 停止 |
| InternetPacketLoss | `1.1.1.1` と `8.8.8.8` の**両方**で、パケットロスが 10 分間で 10% 超（ルーター自身に届かない間は評価しない）。解消は 30 分待つ（`keep_firing_for`） | 5m | warning | 回線の不安定（建物側の混雑など） |
| InternetLatencyHigh | `1.1.1.1` への RTT（10 分平均）が 100ms 超 | 15m | warning | 回線・建物側のネットワークの遅延増加 |
| MtrProbeStalled | 経路の計測（mtr-exporter）が、宛先ごとに合計して 15 分間進んでいない（`mtr_runs_total` が増えない。系列ごと消えたときも含む） | 5m | warning | mtr-exporter の停止やクラッシュ、権限の誤り、ジョブのファイルの誤り（監視の盲点）。接続できないときは `TargetDown` が先に鳴る |
| RoomHumidityLow / High | 室内の湿度（SwitchBot Hub 2）が 35% 未満 / 70% 超。解消は 30 分待つ（`keep_firing_for`） | 1h | warning | 冬の乾燥 / 夏の結露・カビ。**室内環境用チャンネル**に送る |
| RoomSensorUnavailable | HA で温度・湿度のエンティティが利用できない（`homeassistant_entity_available == 0`） | 30m | warning | SwitchBot Cloud の障害、統合のトークン失効、Hub 2 の電源断。この間、湿度のアラートは鳴らない |
| RoomSensorMissing | 湿度のメトリクスが Prometheus に無い | 30m | warning | HA の停止、`/api/prometheus` のトークン失効、UFW。この間、湿度のアラートは鳴らない |
| AdGuardExporterFailing | adguard-exporter が応答しない、または AdGuard の API を読めない（`adguard_scrape_errors_total` が増えている） | 15m | warning | exporter の停止、`exporter` ユーザーの認証の失敗、Caddy・AdGuard の停止。この間、AdGuard Home のダッシュボードは更新されない。`DnsProbeFailed` の発報中は抑制する |
| OmadaExporterFailing | omada-exporter が応答しない、または Omada の API を読めない collector がある（`omada_collector_last_scrape_completed` が 0） | 15m | warning | exporter の停止、`exporter` ユーザーか Open API の認証の失敗、Caddy・コントローラーの停止。この間、Omada のダッシュボードは更新されない。`DnsProbeFailed` と、Omada の画面の `ServiceProbeFailed` の発報中は抑制する |
| Watchdog | 常に firing | - | none | 通知経路の死活確認。Slack には送らず、Healthchecks.io へ 5 分毎に送る（途絶えたら外部から通知） |

### 外形監視（blackbox）

内部のメトリクス（node_exporter）ではなく、利用者と同じ経路で「使えるか」を確認する。

| ジョブ | 対象 | 確認すること |
| --- | --- | --- |
| `blackbox_http` | `https://{grafana,prometheus,alertmanager,pve,home,ha,n8n,rss,adguard,code,cloudcli,omada}.lab.kanare.dev` | DNS -> Caddy -> バックエンドの全経路。証明書の検証と期限（`probe_ssl_earliest_cert_expiry`） |
| `blackbox_icmp` | `10.77.20.1`（ルーター）、`172.22.0.1`（建物の共用ルーター）、`1.1.1.1`、`8.8.8.8` | 5 秒毎の ping。どこまで届くか（疎通）と遅延（RTT）、パケットロス。回線断・建物側の遅延の切り分けに使う |
| `blackbox_dns` | `10.77.20.10:53`（AdGuard） | `dns-lab`: `grafana.lab.kanare.dev` の A レコード（CoreDNS まで）。`dns-external`: `cloudflare.com`（Unbound まで） |

- blackbox-exporter のコンテナは DNS に AdGuard（`10.77.20.10`）を使う。vm-monitoring 自体の DNS はルーターで `*.lab.kanare.dev` を引けないため（[ADR 0007](../../../adr/0007-vm-host-dns-is-router.md)）、`docker-compose.yml` の `dns:` で指定している。AdGuard が止まると HTTPS のプローブも全部失敗する（`DnsProbeFailed` で抑制）。
- `http_service` は 200 系・リダイレクト・401/403 を成功とみなす（認証付きサービスやログイン画面への転送を「応答している」とする）。500 系・接続失敗・TLS エラーは失敗。
- 各ターゲットの `host` ラベルは背後の VM。VM が落ちて `TargetDown` が出ている間は、同じ `host` の `ServiceProbeFailed` を抑制する（`alertmanager.yml` の `inhibit_rules`）。
- `DnsProbeFailed` の発報中は、名前解決に依存する `ServiceProbeFailed` も抑制する。通知が大量に出るのを防ぐ。
- ターゲットを増やすときは、`prometheus.yml` の `blackbox_http` に URL と `host` / `service` ラベルを追加する。
- プローブ元は vm-monitoring なので、**vm-monitoring や PVE ホストの停止は検知できない**（下記「限界」と同じ）。

### 室内の温度・湿度

SwitchBot Hub 2 の温度と湿度を、Home Assistant 経由で Prometheus に集め、湿度の異常を Slack に通知する。判断は [ADR-0037](../../../adr/0037-room-sensors-via-home-assistant-prometheus.md)。

```text
SwitchBot Hub 2 ─> SwitchBot Cloud <─(ポーリング)─ Home Assistant（vm-apps :8123）
                                                    │ /api/prometheus（トークン prometheus）
                                                    v
                                     Prometheus（vm-monitoring。60 秒毎）─> Alertmanager ─> Slack（室内環境用）
                                                    │
                                                    └─> Grafana「Room Environment」
```

- **値の取り方**: Home Assistant の Prometheus 連携（`configuration.yaml` の `prometheus:`）が、`include_entities` に書いた 2 つのエンティティだけを出す。メトリクスは `homeassistant_sensor_humidity_percent` と `homeassistant_sensor_temperature_celsius` で、`entity` ラベルにエンティティ ID が入る。
- **接続**: Prometheus は、Caddy を通さずに `10.77.20.20:8123` を直接 scrape する。`vm-infra` が止まっても、値は途絶えない。`vm-apps` の UFW で、8123 を `vm-monitoring`（`10.77.20.11`）にも許可している。
- **認証**: `/api/prometheus` には、Home Assistant の長期アクセストークン（`prometheus`）が要る。Ansible が SOPS の `prometheus_ha_token` を `/opt/monitoring/prometheus/ha_token` に置き、Prometheus が `credentials_file` で読む。トークンは、HA のプロフィール画面（セキュリティ）で作る。HA のユーザーを作り直すと失われるので、そのときは作り直して `sops` で差し替える。
- **通知**: 湿度が 35% 未満（乾燥）、または 70% 超（結露・カビ）の状態が 1 時間続くと、warning として通知する。換気や入浴による一時的な変化では鳴らない。しきい値の前後を値が行き来しても、発報と解消が何度も届かないよう、解消の判定を 30 分待つ（`keep_firing_for: 30m`）。温度は通知しない。しきい値は `alerts.yml` の `room-environment` グループで変える。
- **通知先**: 湿度の通知は、homelab の障害ではなく、加湿・除湿をするための生活の通知である。homelab の warning に混ぜると、冬は毎日届いてインフラの通知が埋もれるので、ラベル `channel: environment` を付けて、室内環境用のチャンネル（receiver `slack-environment`）に送る。一方、センサーの欠測（`RoomSensorUnavailable` / `RoomSensorMissing`）は、HA やトークン、UFW など homelab の側で直すものなので、warning 用のチャンネルに送る。
- **欠測**: 値が途絶えた間は、湿度のアラートが鳴らない。そこで、HA でエンティティが利用できない状態（`RoomSensorUnavailable`）と、Prometheus に値が無い状態（`RoomSensorMissing`）も、30 分続いたら通知する。
- **`TargetDown` からの除外**: `homeassistant` ジョブは `TargetDown` の対象から外している。HA の scrape の失敗は VM の停止ではなく、critical にすると、同じ `host`（`vm-apps`）の外形監視（`ServiceProbeFailed`）まで抑制してしまうためである。失敗は `RoomSensorMissing` で通知される。
- **限界**: HA は SwitchBot Cloud をポーリングして値を更新するので、値は数分おきにしか変わらない。SwitchBot Cloud が止まると値が取れない（`RoomSensorUnavailable`）。
- **不快指数**: ダッシュボードでは、温度 T と湿度 H から `0.81T + 0.01H(0.99T − 14.3) + 46.3` を PromQL で計算して表示する。60〜75 を快適とし、日本で一般に使う区分を 6 段階（寒い・肌寒い・快適・やや暑い・暑い・非常に暑い）にまとめた。見るためだけの値で、通知はしない。
- **センサーを足すとき**: `configuration.yaml` の `include_entities` にエンティティを足し、必要なら `alerts.yml` とダッシュボードにも足す（将来の CO2 など）。
- **ESP32 のダッシュボード**: 以前は、別のリポジトリ（`iot-env-monitor`）の ESP32 用ダッシュボードを置いていたが、ESP32 を止めて表示するものが無かったので、2026-11-27 に「Room Environment」に置き換えた。`monitoring.yml` が `esp32-environment.json` を消し、Grafana のプロビジョニングがダッシュボードを消す。

### AdGuard Home の統計

AdGuard Home のクエリ数、ブロックの件数と率、上流の応答時間、上位のクライアントとドメインを、Prometheus に集めて Grafana で見る。判断は [ADR-0038](../../../adr/0038-adguard-stats-via-adguard-exporter.md)。

```text
AdGuard Home（vm-infra :3000）<── Caddy（https://adguard.lab.kanare.dev）
                                        ^ Basic 認証（exporter ユーザー）、30 秒毎
                                        │
                   adguard-exporter（vm-monitoring。コンテナ内のみ :9618）
                                        ^ 30 秒毎
                                        │
                   Prometheus（job adguard）─> Grafana「AdGuard Home」
```

- **exporter**: コミュニティ製の `henrywhitaker3/adguard-exporter` を使う。コードを読んで確かめた v1.2.3 に、ダイジェストで固定している。更新するときは、新しい版のコードの差分を読み、通信先が AdGuard だけであることを確かめてから、`docker-compose.yml` のダイジェストを書き換える。
- **接続**: exporter は、AdGuard の API を Caddy 経由の HTTPS で読む。平文の `:3000` を使わないのは、Basic 認証の情報を暗号化して送るためである。コンテナの DNS は、blackbox-exporter と同じく AdGuard（`10.77.20.10`）を指定している（ホストの DNS では `*.lab.kanare.dev` を引けない）。
- **認証**: AdGuard には読み取り専用の権限が無いので、exporter 専用の管理者ユーザー（`exporter`）を作っている。パスワードは SOPS の `adguard_exporter_password`（`group_vars/all`）で、`vm-infra` の playbook が AdGuard の設定ファイルに bcrypt のハッシュを書き、`vm-monitoring` の playbook が exporter のコンテナにファイルとして渡す（UID 65532 だけが読める）。パスワードを変えるときは、`sops` で値を差し替え、`make setup-infra` と `make setup-monitoring` を実行する。
- **公開しない**: `/metrics` には、どの端末がどのドメインを引いたかが出る。exporter のエンドポイントには認証が無いので、ホストにポートを公開せず、Prometheus と同じ Docker ネットワークの中だけで使う。`DEBUG` は有効にしない（pprof のデバッグ用の画面が開く）。
- **取る値**: exporter は、30 秒ごとに AdGuard の統計（`/control/stats`）と、クエリログの直近 1,000 件を読む。ブロック率と上位のクライアント・ドメインは、AdGuard の統計の期間（AdGuard の設定）の累計である。応答時間は、クエリログから、クライアントと上流ごとのヒストグラムにしている。
- **通知**: 統計の値（ブロック率や応答時間）には、まだ通知を付けていない。実測を見てから決める。統計が取れないことだけを `AdGuardExporterFailing` で知らせる。exporter の停止は VM の停止ではないので、`TargetDown` の対象から外している（critical にすると、同じ `host`（`vm-monitoring`）の外形監視を抑制してしまう）。
- **DHCP のパネル**: ダッシュボードには DHCP の状態とリースの表があるが、DHCP は Omada が配っているので、AdGuard の DHCP は無効で（`adguard_dhcp_enabled` が 0。2026-11-27 に確認）、表は空になる。
- **ダッシュボード**: exporter に付属のダッシュボード（v1.2.3）を、データソースの変数（`ds`）と `uid` だけ直して置いている。

### Omada の機器・クライアントの状態

Omada コントローラーが管理する機器（ER605・SG2210P）、スイッチのポート、クライアント、WAN の状態を、Prometheus に集めて Grafana で見る。判断は [ADR-0039](../../../adr/0039-omada-metrics-via-omada-exporter.md)。

```text
Omada コントローラー（vm-omada :8043）<── Caddy（https://omada.lab.kanare.dev）
                                        ^ Web API（exporter ユーザー）と Open API（Client Credentials）
                                        │ scrape のたびに読む
                   omada-exporter（vm-monitoring。コンテナ内のみ :9202）
                                        ^ 60 秒毎
                                        │
                   Prometheus（job omada）─> Grafana「Omada Overview」「Omada Device Details」
```

- **exporter**: コミュニティ製の `RCooLeR/omada_exporter`（OmadaBridge）を使う。元の `charlie-haley/omada_exporter` は 2024 年 8 月から更新が止まっているので、続けて保守されている派生を選んだ。コードを読んで確かめた v2.4.5 に、ダイジェストで固定している。更新するときは、新しい版のコードの差分を読み、通信先が Omada コントローラーだけであることを確かめてから、`docker-compose.yml` のダイジェストを書き換える。
- **接続**: exporter は、Omada の API を Caddy 経由の HTTPS で読む。証明書は検証する（`OMADA_INSECURE` は使わない）。`vm-omada` の UFW は、`:8043` を Caddy（`10.77.20.10`）にだけ開いているので、`vm-monitoring` から直接は読めず、変える必要も無い。コンテナの DNS は、blackbox-exporter と同じく AdGuard（`10.77.20.10`）を指定している。
- **認証**: 2 種類の認証情報を使う。(1) Omada のユーザー `exporter`（Viewer ロール、サイト `kanare-homelab`）で Web API にログインし、機器・ポート・アラート・コントローラーの状態を読む。(2) Open API のアプリ `exporter`（Client Credentials モード、Viewer ロール）でトークンを取り、クライアント・WAN・ISP を読む。値は SOPS（`group_vars/monitoring`）の `omada_exporter_password`、`omada_exporter_client_id`、`omada_exporter_client_secret` で管理する。exporter は環境変数でしか受け取れないので、`vm-monitoring` の playbook が `/opt/monitoring/omada-exporter/secrets.env`（root だけが読める 0600）に書き、compose の `env_file` で渡す。値を変えるときは、`sops` で差し替えて `make setup-monitoring` を実行する。
- **操作しない**: exporter には、MQTT 経由で機器を再起動したり PoE を入れ直したりする機能がある。この機能は、MQTT と `OMADA_ALLOW_DEVICE_CONTROL` の両方を有効にしないと動かない。どちらも無効にしており、ユーザーとアプリも Viewer なので、設定は変えられない。
- **公開しない**: `/metrics` には、端末の MAC アドレス、ホスト名、IP がラベルとして出る。exporter のエンドポイントには認証が無いので、ホストにポートを公開せず、Prometheus と同じ Docker ネットワークの中だけで使う。
- **取る値**: 機器の状態（CPU、メモリ、稼働時間、送受信、ファームウェアの更新の有無、ER605 の温度）、ポート（リンクの状態、速度、送受信量、PoE の電力）、クライアント（接続数と、端末ごとの送受信量）、WAN と ISP（状態、遅延、速さ）、コントローラー（稼働時間、更新の有無、アラートの件数）である。端末ごとのメトリクスは残しているが、系列の数や、ラベルに載る端末の情報を見て、あとで止める（`OMADA_TRACK_CLIENT_METRICS=false`）ことがある。
- **コントローラーへの負荷**: exporter は、Prometheus に読まれるたびにコントローラーの API を呼ぶ（結果を 5 秒だけ覚える）。コントローラーはメモリに余裕が無い（[INC-2026-11-09](../../../operations/incidents/2026-11-09-omada-memory-exhaustion.md)）ので、scrape は 60 秒毎にしている。動作確認では、Omada のコンテナのメモリと CPU に、目に見える変化は無かった（下の「動作確認の記録」）。
- **通知**: 機器のオフラインや使用量には、まだ通知を付けていない。実測を見てから決める。状態が取れないことだけを `OmadaExporterFailing` で知らせる。exporter の停止は VM の停止ではないので、`TargetDown` の対象から外している（`adguard` と同じ理由）。
- **ダッシュボード**: exporter に付属のダッシュボード（v2.4.5 の `bridge/docs/dashboards/dashboard.json` と `omada-device-details.json`）に、次の点だけ手を加えて置いている。Overview から Device Details へのリンクが `uid` を使うので、`uid` は元のまま（`omada-overview`、`omada-device-details`）にした。データソースは、ダッシュボードの変数で既定のもの（Prometheus）を選ぶ。
  - 凡例の先頭の `${job} / ${instance}`（ジョブ名とインスタンス名）と区切りの「·」を外した。端末と機器の MAC アドレスも、凡例から外した（名前だけで足り、長いと名前が切れるため。2026-12-09）。exporter が 1 つだけなので区別の役に立たず、スマホでは、バーの左の名前がこの部分で埋まって、端末名が切れた（2026-12-09）。
  - 今の機器と設定では表示するものが無いパネルを消した。VPN の行と DPI の行、LAG のパネル、AP の 5GHz-2 と 6GHz の使用率、コントローラーの容量、サイト間 VPN のピアである。消したパネルが残りの配置に穴を空けないよう、同じ行に残ったパネルの幅と、行の縦の位置を詰めた。
  - 「Ports and link aggregation」の行の名前を「Ports」に直した。

  - ポートと機器のバー（Port link state、Port link speed、PoE by port、Device uptime など）の並び順を、`sort_by_label` で、機器名と、ポート番号の小さい順（1、2、…、9、10。文字として並べると 10 が 2 より前に来てしまうが、`sort_by_label` は数字の大きさで並べる）にした。バーの並び順は、Prometheus が返した順（ほぼランダム）で決まるためである。`sort_by_label` は Prometheus の実験的な機能なので、`docker-compose.yml` の起動オプション `--enable-feature=promql-experimental-functions` で有効にしている。

  exporter を更新して、付属のダッシュボードを入れ替えるときは、同じ点を、もう一度当てる。VPN や DPI を使い始めたときは、その行を、付属のダッシュボードから戻す。

### 回線の疎通・遅延の監視

家のインターネット回線が落ちた時と、建物側のネットワークが遅くなった時に気づけるようにする。判断は [ADR 0018](../../../adr/0018-internet-speed-monitoring.md)。

- **測り方**: blackbox-exporter の ICMP で、4 か所に 5 秒毎に ping する（2026-12-09 に 30 秒毎から変えた。理由は下の「パケットロス」）。通信量はほぼゼロなので、仕事中も止めない。

  | 宛先 | `service` ラベル | 意味 |
  | --- | --- | --- |
  | `10.77.20.1` | `gateway` | 自宅のルーター（ER605。`vm-monitoring` と同じ Servers 側のアドレス） |
  | `172.22.0.1` | `building-router` | 建物の共用ルーター（traceroute の 2 ホップ目） |
  | `1.1.1.1` | `internet-cloudflare` | インターネット（Cloudflare） |
  | `8.8.8.8` | `internet-google` | インターネット（Google） |

- **切り分け**: ルーター → 建物の共用ルーター → インターネットの順に、**どこまで届くか・どこから遅いか**を Grafana「Internet Connectivity」で見る。建物の共用ルーターまでで遅延が増えていれば建物内、そこまで低くてその先で増えていれば ISP 側。どのホップから悪化したかは、[経路のホップごとの計測](#経路のホップごとの計測)（Grafana「Internet Path」）で見る。
- **上段の ①〜④**: 4 か所の、直近 5 分間のロス率（0% が緑、1% 以上が黄、10% 以上が赤）。以前は、直近 2 分に 1 回でも届けば OK とする 2 値だったが、2026-12-09 のように途切れながら重くなる不調では、7 日間で 5 分間のロスが 10% 以上だった 73 分（`1.1.1.1`）のすべてで OK と表示されたため、変えた。
- **回線断**: ルーターに届くのに、直近 3 分の ping の成功率が `1.1.1.1` と `8.8.8.8` の両方で 50% 未満になると `InternetDown`。「2 分連続で失敗」を条件にしていたときは、1 回の成功で待ち時間が戻り、途切れ途切れの断（2026-11-27、2026-12-07）で鳴らなかった（[#163](https://github.com/kanare-dev/homelab/issues/163)）。片方だけ失敗するなら、その宛先側の問題とみなして発報しない。回線断の間は、遅延・パケットロスの通知と、外の名前解決の失敗（`DnsProbeFailed` の `dns-external`）を抑制する。
- **遅延**: `1.1.1.1` への RTT（10 分平均）が 100ms を超えて 15 分続くと `InternetLatencyHigh`。しきい値は `alerts.yml` の `0.1` で変える。2026-11-09 に、平日昼の 50〜65ms 程度の揺らぎ（体感なし）で頻発したため、2 倍・50ms・10 分から引き上げた。2026-12-18 に、「7 日間の中央値の 3 倍」の条件を外し、100ms の固定にした（中央値が 6ms ほどで、3 倍にしても 100ms の下限に届かず、条件が常に効いていなかったため）。
  過去 30 日（2026-12-18 時点、10 分平均を 5 分刻みで 8,640 点）の RTT は、中央値が 6.4ms、99 パーセンタイルが 57ms、最大が 106ms だった。50ms 超が 15 分続いた回数は 22 回、70ms 超と 100ms 超は 0 回で、50ms 付近まで下げると、ほぼ 1.5 日に 1 回鳴るので、100ms にした。50〜60ms の高止まりは、平日の 8〜17 時台に偏っている。2026-12-09 の不調でも、5 分間の最大 RTT は 69ms で、ロスだけが最大 40% まで上がったので、実際の不調はロス（`InternetPacketLoss`）で見る。ダッシュボードには、この基準の線と中央値のパネルを置かない（2026-12-17 に外した。7 日分の集計で、グラフの表示が約 38 秒かかったため）。
- **パケットロス**: `1.1.1.1` と `8.8.8.8` の両方で 10 分間のロスが 10% を超え、かつルーター自身に届いている状態が 5 分続くと `InternetPacketLoss`。片方だけなら、その宛先側の問題とみなして発報しない。LAN 側の障害や作業でルーターごと落ちている間は評価しない（`GatewayUnreachable` が担当する）。2026-11-09 に、2026-11-08 の SG2210P の事故（[インシデント](../../../operations/incidents/2026-11-08-sg2210p-native-vlan-overwrite.md)）や、1〜3 発落ちるだけの数分のバースト（過去 7 日で 10 回発報、体感なし）で誤って鳴ったため、これらの条件を足した。同じ条件を過去 7 日に当てはめると発報は 0 回だった。
  ping の間隔も、2026-12-09 に 30 秒から 5 秒に縮めた。30 秒毎だと、10 分間の標本が 20 回で、1 回の失敗でロス率が 5% 動く。実際のロスが 10% のときの偶然のばらつき（標準偏差）は約 7 ポイントで、しきい値の 10% を判定するには粗い。5 秒毎なら、標本が 120 回になり、1 回の失敗は約 0.8%、ばらつきは約 3 ポイントになる。しきい値の 10% は、1〜2 週間の実測を見てから見直す。
  2026-12-09 の回線の不調では、ロスが 8:50 ごろに始まったのに、発報は 9:39 だった。ロスが波打つたびに待ち時間が最初に戻り、さらに、不調が続いているのに 9:54 ごろに一度解消して、10:23 に再び発報した。そこで、待ち時間を 10 分から 5 分に縮め、解消を 30 分待つようにした（しきい値の 10% は変えていない）。過去 30 日のデータに 1 分刻みで当てはめると、発報の回数は変更の前後とも 8 回で、2026-12-09 の最初の発報は 9:15 になる。引き換えに、解消の通知は 30 分遅れ、以前は鳴らなかった短い不調でも鳴ることがある。
- **建物の共用ルーター宛て**: ICMP に応答しない構成だと誤報になるため、アラートにせず、確認用のグラフだけにしている。上流が変わったとき（引っ越しなど）は `prometheus.yml` の `blackbox_icmp` の宛先を直す（[回線と WAN](../../hld/05-network.md#回線と-wan)）。
- **回線断の通知**: 回線が落ちている間は Slack に通知できない。外部 Heartbeat（Healthchecks.io）の DOWN が先に届き、Slack の `InternetDown` は回線復旧後に届く。
- **限界**: ping は遅延とロスを見るもので、**速度（Mbps）は測らない**。遅延が増えずに帯域だけ絞られる場合は検知できない。`vm-monitoring` は有線なので、Wi-Fi の状態も測れない。

#### 回線速度（Speedtest）を測らない理由

Ookla Speedtest は測定のたびに 30〜60 秒、回線を使い切る（1Gbps 級なら 1 回 1〜2GB 前後）。仕事中のビデオ会議などに影響し、建物の共用回線にも負荷をかけるため、見送った。再検討の条件は [見送りの理由と再検討の条件](../../../operations/roadmap/proposals/speedtest.md)。

#### Wi-Fi 経由の測定（未実装）

`vm-monitoring` は有線なので、Wi-Fi の状態は測れない。「有線では速いが Wi-Fi だけ遅い」ことは、今のところ手元の端末で測るしかない。Wi-Fi 側を自動で測るには、Wi-Fi に常時つないだ端末（Raspberry Pi など）で ping（と必要なら速度）を測り、Prometheus に足す（サービスカタログの「Custom WiFi Monitor」）。有線との差が出れば、原因が建物側か、ルーターの Wi-Fi かを切り分けられる。

#### 家庭内 LAN への拡張（未実装）

まずは回線のみ。LAN 内の速度（VM 間、PVE との間、VLAN 化の前後比較）も同じ仕組みに足せる設計にしてある。

| 手順 | 内容 |
| --- | --- |
| 1 | 測定の相手側に `iperf3 -s` を置く（例: `vm-infra`、`vm-apps`。Ansible のロールで systemd サービス化し、UFW で `vm-monitoring` からだけ許可する） |
| 2 | `vm-monitoring` に `iperf3_exporter`（Prometheus 公式コミュニティ製）を追加し、`prometheus.yml` に `iperf3` ジョブを足す（`/probe?target=<相手>` 形式。blackbox と同じ書き方） |
| 3 | `internet-connectivity.json` に LAN 用の行を足すか、別ダッシュボード「LAN Speed」を作る。アラートは `InternetLatencyHigh` と同じ「7 日間の中央値との比較」で書く |
| 注意 | iperf3 は LAN の帯域を測定中に使い切る。頻度は 1 日数回にし、深夜などに寄せる。VLAN 化（[Omada 導入・VLAN 化](../../../operations/roadmap/vision/omada-vlan.md)）の前に基準値を取っておくと、前後比較に使える |

### 経路のホップごとの計測

[回線の疎通・遅延の監視](#回線の疎通遅延の監視)は、宛先まで届くかと遅延を測るが、道のりのどのホップ（ルーター）から悪化したかは分からない。2026-12-09 の遅延とロスで、建物の共用ルーターより先のどこかまでしか言えなかったため、`mtr` で、ホップごとに測る（[ADR-0054](../../../adr/0054-path-probe-with-mtr-exporter.md)、構想「[インターネット経路の監視と障害区間の分析](../../../operations/roadmap/vision/internet-path-analysis.md)」の Phase 1）。

- **測り方:** `mtr-exporter` が、`jobs.txt` のジョブを cron の分で実行する。宛先は `1.1.1.1`、`8.8.8.8`、`9.9.9.9` で、1 回に 10 発（約 15 秒）。3 分おきで、実行する分を 0・1・2 分にずらしている。同時に実行すると、自宅のルーターと `vm-monitoring` のホストが ICMP の応答（TTL 超過）を 1 秒に 1 回程度に制限するため、手前のホップのロスが実際より大きく出る（2026-12-17 の実測で 70〜80%）。宛先を足すときは、重ならない分を選ぶ。3 分おきなら、宛先は 3 つまでで、4 つ以上にするなら、間隔を延ばす。
- **取り込み:** Prometheus が 60 秒おきに読む。exporter は、`mtr` を実行し終えた時刻を各値に付けて出すので、値は 3 分おきに 1 つ記録される。ホップの IP アドレスは、取り込む前にラベルから外す（`exported_host`、`path_id`、`src`）。ホップは、ホップ番号（`count`）で区別する。
- **見方:** Grafana「Internet Path」を開く。1 番目のホップは `vm-monitoring` のホスト（Docker のブリッジ）で、経路が変わらなければ、2 番目が自宅のルーター、3 番目が建物の共用ルーターである。遅延の折れ線、ロス率と RTT のヒートマップで、不調の時間帯に、どのホップから色が変わるかを見る。
- **読み方の注意:** 途中のホップだけにロスが出て、後ろのホップと宛先に出ないときは、ルーターが自分宛ての ICMP を後回しにしているだけで、転送の障害ではない。後ろのホップにも同じ時間帯にロスが続くときに、そのホップから先を疑う。ホップ間の RTT の差も、区間の遅延とはみなさない。
- **経路の変化:** `mtr_report_path_id` の変化を数えて、「経路の変化」に出す。事業者の網の中の振り分けや切り替えで、同じホップ番号に別のルーターが応答することがある。経路の長さが変わると、最後のホップのラベル（`hop`）が変わり、古い系列が 5 分ほど残る。ダッシュボードでは、`hop` ではなくホップ番号を使う。
- **止まったとき:** `MtrProbeStalled`（15 分間、実行が進まない）と `TargetDown`（exporter に接続できない）で知らせる。`docker logs mtr-exporter` を確認する。
- **未実装:** ホップの逆引き DNS と ASN（Phase 2）、不調のときの詳細な計測（Phase 3）、区間の推定（Phase 4）、`mtr` の値によるアラート（Phase 5）。今は、画面で見るだけで、`mtr` の値からは通知しない。

### 通知の挙動

- 同じ `alertname` + `instance` を 1 通にまとめる。最初の通知まで 30 秒待つ。
- 通知先と再通知の間隔は、アラート名ではなく重要度（`severity`）で一律に決める。

  | 重要度 | 通知先 | 未解消のときの再通知 |
  | --- | --- | --- |
  | critical | critical 用チャンネル（receiver `slack-critical`） | 1 時間毎 |
  | それ以外（warning など） | warning 用チャンネル（receiver `slack-warning`） | 24 時間毎 |
  | 例外: ラベル `channel="environment"`（室内の湿度） | 室内環境用チャンネル（receiver `slack-environment`） | 24 時間毎 |

  過剰割当の解消待ちのように、すぐには直せない warning が続いても、再通知は 1 日 1 通で、critical のチャンネルには出ない。Slack のスレッドにまとめることは、Alertmanager 標準の Slack 通知が対応していないため見送った（自作の中継が要り、保守が重い）。
- 解消時は `[RESOLVED]` を送る。
- Slack のタイトル（`[SEVERITY] アラート名`）のリンクは、Alertmanager の画面（`https://alertmanager.lab.kanare.dev`）へ飛ぶ。起動オプション `--web.external-url` で決まる（未指定だとコンテナ ID のホスト名になり、開けない）。

## 容量の上限設定

ログや時系列データが増え続けないよう、次の上限を設けている（INC-2026-10-22）。

| 対象 | 上限 | 設定場所 |
| --- | --- | --- |
| Prometheus TSDB | 30 日 または 5GB | `docker/compose/monitoring/docker-compose.yml`（5GB は暫定値。実測で調整） |
| homeassistant（センサー） | 2 エンティティ × 60 秒毎。Prometheus のデータ増加は数系列で軽微（TSDB の上限に含まれる） | `prometheus.yml`（`homeassistant` ジョブ）、`configuration.yaml`（`include_entities`） |
| blackbox_icmp | 4 宛先 × 5 秒毎の ping。通信量はほぼゼロ。60 系列で、30 日分は約 50MB と見込む（30 秒毎のときは約 10MB。TSDB の上限に含まれる） | `prometheus.yml`（`blackbox_icmp` ジョブ） |
| adguard（AdGuard の統計） | 30 秒毎。系列は、クライアント・上流・応答の状態の組み合わせの数だけ増える（ヒストグラムを含む）。上位のドメインはドメイン名がラベルに入るので、入れ替わるたびに系列が増える。導入した直後（2026-11-27）は 858 系列（メトリクス名 73 種類）で、Prometheus 全体（8,449）の約 1 割だった。3 日後（2026-11-30）は 1,284 系列（全体は 9,812）に増えた。増えた分の多くは、上位ドメインの `adguard_top_blocked_domains`（286）と `adguard_top_queried_domains`（168）で、ドメインが入れ替わった分である。TSDB は 1.6GB（上限 5GiB）なので、今は絞らない。増え続けるなら、この 2 つを `metric_relabel_configs` で落とす（TSDB の上限に含まれる） | `prometheus.yml`（`adguard` ジョブ）、`docker-compose.yml`（`INTERVAL=30s`） |
| omada（Omada の機器・クライアントの状態） | 60 秒毎。系列は、機器・ポート・クライアントの数だけ増える。端末ごとのメトリクスは 1 台あたり 4 系列で、端末が増えたり入れ替わったりすると増える。動作確認（2026-11-27）では、`omada_*` が 183 系列（機器 2 台、ポート 16、有線の端末 14 台）だった。2026-11-30 は 206 系列（端末 17 台。端末ごとの値は 69 系列）で、端末ごとのメトリクスは残すことにした（TSDB の上限に含まれる） | `prometheus.yml`（`omada` ジョブ）、`docker-compose.yml`（`OMADA_TRACK_CLIENT_METRICS` で端末ごとの値を止められる） |
| mtr-exporter（経路のホップごとの計測） | 3 宛先 × 3 分おき（1 回に 10 発、約 15 秒）。通信量はほぼゼロ。系列は、宛先 1 つにつき約 100 本（13 ホップ × 7 種類の値と、実行の回数など）で、3 宛先で約 300 本。経路が変わると、古い系列が 5 分ほど残る（TSDB の上限に含まれる）。コンテナは CPU 0.2〜0.4%（実行中）、メモリ約 10MiB | `prometheus.yml`（`mtr` ジョブ）、`docker/compose/monitoring/mtr-exporter/jobs.txt` |
| blackbox-exporter | Prometheus のデータ増加は 10 系列 × 数メトリクス程度で軽微（TSDB の上限に含まれる） | `prometheus.yml`（`scrape_interval: 30s`） |
| Docker コンテナログ（monitoring / dns / reverse-proxy / homepage / homeassistant / n8n / freshrss） | 10MB × 3 ファイル | 各 `docker-compose.yml` の `x-logging` |
| Home Assistant の履歴（recorder） | 10 日（既定の `purge_keep_days`）。データベースは `/opt/homeassistant/config` | Home Assistant の既定値（変更していない） |
| n8n の実行履歴 | 7 日。データベースは `/opt/n8n/data` | `docker-compose.yml` の `EXECUTIONS_DATA_MAX_AGE=168` |
| FreshRSS の記事 | 1 フィードあたり 200 件、最長 3 か月（購読の既定値）。データベースは `/opt/freshrss/data` | FreshRSS の設定「アーカイブ」（既定値のまま） |
| Omada コンテナ（`vm-omada`） | メモリ 3GB（`mem_limit`。2026-11-30 に 2.5GB から上げた。exporter を入れたあと、上限の 93.7% を使っていたため）、Java ヒープ 768MB、MongoDB キャッシュ 0.25GB。VM は 4GB、スワップ無し（INC-2026-11-09） | `docker/compose/omada/docker-compose.yml` |
| journald（全 VM） | 200M、1 か月 | `ansible/roles/common`（`journald_system_max_use`、`journald_max_retention`） |
| AdGuard Home クエリログ | 7 日（168h） | `ansible/playbooks/infra.yml`、`group_vars/infra/vars.yml` |
| thin pool の未使用ブロック返却 | 毎週 `fstrim.timer` | `ansible/roles/common` |

## 動作確認の記録

| 日付 | 内容 | 結果 |
| --- | --- | --- |
| 2026-10-22 | `TestAlert` を Alertmanager に直接送信 | Slack に `[WARNING] TestAlert` が届いた |
| 2026-10-22 | vm-code を `qm shutdown` で停止（実機テスト） | 停止から約 3.5 分で `TargetDown`、約 4 分で `PveVmStopped` が発報。Slack に両方届いた（ユーザー確認）。起動後 1 分以内にアラートは解消 |
| 2026-10-22 | Unbound の実障害（`do-ip6` が有効で `max-sends` 超過 → 未キャッシュの名前が `SERVFAIL`） | `UnboundProbeFailing` が pending になり、検知できた。`do-ip6: no` で解消（[dns.md](../network/dns.md)）。待ち時間（3 分）内に復旧したため、Slack 通知は未確認 |
| 2026-10-25 | 外部 Heartbeat の導入。vm-monitoring の `alertmanager` コンテナを 23:39:05 に `docker stop`（実機テスト） | 23:46 に Healthchecks.io から DOWN が Slack とメールの両方に届いた。23:51:19 に起動し、23:52 に UP が両方に届いた（ユーザー確認）。停止から DOWN までは約 7 分（最後の ping が停止の最大 5 分前なので、Period + Grace の 10 分より短い） |
| 2026-10-24 | 外形監視の導入。vm-apps の `homepage` コンテナを `docker stop`（実機テスト） | 約 3.5 分後に `ServiceProbeFailed`（`https://home.lab.kanare.dev`）が Alertmanager で firing。起動後 1 分以内に解消。初回デプロイ時は vm-monitoring の DNS（ルーター）が `lab.kanare.dev` を引けず全 HTTPS が失敗したため、コンテナの `dns:` を AdGuard に指定して解決。Slack 画面の確認は未実施 |
| 2026-11-01 | 回線の疎通・遅延の監視（ICMP）を vm-monitoring にデプロイ（`make setup-monitoring`）。read-only の API で確認 | `blackbox_icmp` の 4 宛先すべてで `probe_success=1`。RTT は ルーター 1.0ms、建物の共用ルーター 2.1ms、8.8.8.8 が 7.8ms、1.1.1.1 が 10.7ms。`NET_RAW` の追加なしで ICMP が通った。発報中のアラートは `Watchdog` のみ。**回線断の実機テスト（`InternetDown` の発報）と Slack 画面の確認は未実施** |
| 2026-11-27 | 室内の温度・湿度の監視を反映した（`make setup-apps`、`make setup-monitoring`）。read-only の API と、`channel="environment"` を付けた `TestAlert` で確認 | `homeassistant` ジョブは `up`。メトリクス名は想定どおりで、温度 23℃、湿度 40%。`room-environment` グループの 4 ルールは読み込まれ、すべて inactive。Grafana から ESP32 のダッシュボードが消え、「Room Environment」が追加された。`TestAlert` は Slack への送信に成功した（`alertmanager_notifications_total` が 1、失敗 0）。Prometheus の再起動直後は、最初の scrape まで `RoomSensorMissing` が pending になり、値が入ると解消した（`for: 30m` 内なので通知は出ない）。`#room-environment` に `TestAlert` が届いたことを、Slack の画面で確認した（ユーザー確認） |
| 2026-11-27 | AdGuard Home の統計を反映した（`make setup-infra`、`make setup-monitoring`）。read-only の API で確認 | `exporter` ユーザーで、`https://adguard.lab.kanare.dev/control/status` が 200（誤ったパスワードでは 401）。`setup-infra` の 2 回目の実行では、ユーザーのタスクは変化なしだった。`adguard` ジョブは `up`、`adguard_scrape_errors_total` は 0。クエリ数は約 10.6 万件、ブロック率は 6.1%、平均の処理時間は約 12ms。AdGuard の DHCP は無効（0）。系列は 858。exporter のポートはホストに公開されていない。`AdGuardExporterFailing` と `TargetDown` は出ていない。Grafana のプロビジョニングはエラーなしで終わった。**ダッシュボードの画面は、まだ見ていない** |
| 2026-11-27 | Omada の exporter（v2.4.5）の動作確認。`vm-monitoring` で、一時的なコンテナとして起動し、Prometheus のコンテナから `/metrics` を 60 秒ごとに 7 回読んだ（本番の compose には入れていない。確認のあとで消した） | コントローラー 6.3.0.111 で、Web API と Open API の両方の認証が通った（Open API は、最初はアプリのモードを誤っていて `-44106` で失敗した）。7 つの collector はすべて成功し、panic は 0。`omada_*` は 183 系列で、7 回とも変わらなかった。1 回の読み取りは、機器が 0.18〜0.37 秒、クライアントが 0.04〜0.09 秒。Omada のコンテナは、メモリが 1.891 → 1.892GiB（上限 2.5GiB）、CPU が 0.7〜1.5% で、目に見える変化は無かった。exporter 自身のメモリは 8.5MiB。本番への反映は、下の行 |
| 2026-11-27 | Omada の exporter を反映した（`make setup-monitoring`）。read-only の API で確認 | `secrets.env` は root だけが読める（0600）。exporter のポートはホストに公開されていない。`omada` ジョブは `up`、系列は 196、有線のクライアントは 14 台。起動した直後の 1 回目の scrape では、全 collector の `omada_collector_last_scrape_completed` が 0 で、`OmadaExporterFailing` が pending になった。2 回目以降は 7 つとも 1 になり、`for: 15m` の内に解けた（通知は出ていない）。Grafana に「Omada Overview」「Omada Device Details」が入った。Omada のコンテナのメモリは 1.894GiB で、反映の前（1.891GiB）とほとんど変わらない。exporter は 9.1MiB。**ダッシュボードの画面は、まだ見ていない** |
| 2026-11-30 | exporter を入れたあとの確認（#83）。系列の数、`vm-omada` のメモリ、exporter の失敗を見た | 系列は AdGuard 1,284、Omada 206、全体 9,812。3 日間、exporter のアラートと collector の失敗は無かった。`vm-omada` は、2026-11-27 の 15〜21 時（JST）に約 360MiB 増え、その後は 2,680MiB 前後で横ばい。`omada` コンテナは 2.34GiB / 2.5GiB（93.7%）で、`memory.events` の `max` が 1,222 回（起動からの合計。`oom_kill` は 0）だったので、`mem_limit` を 3GB に上げた。機器のオフラインの通知は、段階 4（#102）で AP が増えてから決める |
| 2026-12-07 | `InternetDown` の条件を、直近 3 分の成功率に変えて反映した（`make setup-monitoring`。[#163](https://github.com/kanare-dev/homelab/issues/163)） | 反映の前に、`promtool` の構文検査と、17:12 ごろの回線断に近い並びのテストが通った。反映の後、`InternetDown` を含む全ルールの評価が正常で、発報中は `Watchdog` だけだった。**実際の回線断での発報は未確認** |
| 2026-12-09 | `InternetPacketLoss` を、待ち時間 5 分・解消の待ち 30 分に変えて反映した（`make setup-monitoring`。[#173](https://github.com/kanare-dev/homelab/pull/173)）。回線の不調が続いている間に確認した | 37 ルールの評価はすべて正常で、停止している scrape 先は無かった。`InternetPacketLoss` は、反映の直後の 10:53 に pending になり、11:00 の確認では firing だった。Slack への送信は 1 件で成功した（Alertmanager の記録）。**解消を 30 分待つ動きは未確認** |
| 2026-12-09 | `blackbox_icmp` の間隔を 30 秒から 5 秒にして反映した（`make setup-monitoring`。[#175](https://github.com/kanare-dev/homelab/pull/175)）。read-only の API で確認 | 4 宛先すべてで、`scrapeInterval` が 5s、`scrapeTimeout` が 4s、`health` が up。1 回の scrape は 0.00〜0.06 秒。再起動のあとの標本の間隔は 5.0 秒で、2 分間に 18 回（再起動の直後の分を含む）取れた。37 ルールの評価はすべて正常で、停止している scrape 先は無く、発報中は `Watchdog` だけだった。**保存量（30 日で約 50MB の見込み）と、`InternetLatencyHigh` の評価の再開（約 14 時間後）は未確認** |
| 2026-12-09 | Omada のダッシュボードの凡例の短縮と、空のパネルの削除を反映した（`make setup-monitoring`。[#176](https://github.com/kanare-dev/homelab/pull/176)）。スマホの Grafana の画面で確認した（ユーザー確認） | Grafana のログに、ダッシュボードの読み込みエラーは無かった。画面では、先頭の `omada / omada-exporter` が消え、機器とポートが `rtr01 · ER605`、`sw01 · port 1 Port1` の形で読めた。**予測が外れた点:** 端末名が切れる問題は、先頭の固定部分を外せば直ると見ていたが、凡例が `端末名 · MAC アドレス`、`端末名 · SSID` の形なので、名前の長い端末は、まだ末尾が切れた。**未確認:** Overview の先頭の数値のパネルの並びと、VPN・DPI の行が消えたこと（画面に映っていない） |
| 2026-12-09 | Omada のダッシュボードの、MAC アドレスの削除とポートの並び順を反映した（`make setup-monitoring`。[#177](https://github.com/kanare-dev/homelab/pull/177)）。read-only の API で確認 | Prometheus の起動オプションに `--enable-feature=promql-experimental-functions` が入った。`sort_by_label` のクエリは、`rtr01` の 1〜6、`sw01` の 1〜10 の順（10 は 9 の次）で返った。Grafana のログにエラーは無く、停止している scrape 先も無い。再起動の直後は、`OmadaExporterFailing` が pending になり、2 回目の scrape で collector が 7 つとも 1 に戻って解けた（通知は出ていない）。スマホの画面でも、Port link state、Port link speed、PoE by port の 3 つが、`rtr01` の 1〜6、`sw01` の 1〜3 … の順に並んだ（ユーザー確認）。Grafana は、返ってきた順のまま表示する。`sw01` の port 10 が 9 の次に来ることと、MAC アドレスが凡例から消えたことも、画面で確認した（ユーザー確認） |
| 2026-12-17 | Internet Connectivity の整理を反映した（`make setup-monitoring`。[#181](https://github.com/kanare-dev/homelab/pull/181)、[#182](https://github.com/kanare-dev/homelab/pull/182)、[#183](https://github.com/kanare-dev/homelab/pull/183)）。Grafana の画面で確認した（ユーザー確認） | ①〜④は、OK/NG から、直近 5 分間の失敗率（0% が緑）に変わった。ゲージ 2 枚が横に広がり、ping の遅延グラフは、しきい値の線を外したあとは、すぐ表示された（外す前は約 38 秒）。疎通のグラフは、失敗率の推移になった。**予測が外れた点:** 行を 1 つだけ置いたので、畳むと、下の 8 枚のパネルがすべて隠れた（Grafana の行は、次の行までのパネルをすべて抱える）。2 つ目の行を足して直し、行を畳む動きも、画面で確認した（ユーザー確認） |
| 2026-12-17 | 経路のホップごとの計測を反映した（`make setup-monitoring`。[#185](https://github.com/kanare-dev/homelab/issues/185)）。read-only の API と、Grafana の画面で確認した（ブラウザで開いて確認） | `mtr-exporter` は `Up`（`--cap-drop ALL`、非 root、読み取り専用、ポート非公開）。`mtr` ジョブは `up` で、ルール `MtrProbeStalled` と `TargetDown` は評価が正常だった。取り込んだ系列に、IP アドレスのラベル（`exported_host`、`path_id`）は無い。コンテナは CPU 0.2%、メモリ約 10MiB。Grafana「Internet Path」で、ホップ番号が 01〜13 の順に並び、折れ線とヒートマップ 2 枚が描けた。**予測が外れた点:** (1) 3 宛先を同時に 60 秒おきで実行したところ、1 番目と 2 番目のホップに 70〜80% のロスが出た（ICMP の応答の制限）。実行する分をずらして 3 分おきにしたら、0% になった。(2) README の `unless finished` は 0.7.0 で使えなかったが、指定しなくても、実行は重ならなかった。(3) 最初は、ヒートマップが細い縦の棒になった。クエリの最小の間隔を 3 分にして、1 回の実行が 1 つの塊になった。**未確認:** `MtrProbeStalled` の実際の発報、経路が変わったときの「経路の変化」の表示 |

VM 停止の検知は、`TargetDown`（VM 内 OS の応答なし）が 3 分、`PveVmStopped`（PVE が見ている状態）が 3 分の待ち時間に、スクレイプ間隔と評価間隔が加わって、約 4 分で通知される。

### Slack の通知画面（スマホアプリ）

2026-10-22 の動作確認時に、iPhone の Slack アプリで受信した画面。左は発報時（`TestAlert` と、vm-code 停止による `TargetDown` / `PveVmStopped`）、右は復旧後に `[RESOLVED]` が届いた状態である。

<p>
  <img src="../../../../assets/screenshots/slack-alert-firing-ios.png" alt="Slack アプリに届いた発報通知（TestAlert、TargetDown、PveVmStopped）" width="320">
  <img src="../../../../assets/screenshots/slack-alert-resolved-ios.png" alt="Slack アプリに届いた解消通知（RESOLVED）" width="320">
</p>

## 意図的に監視していないもの

| 対象 | 理由 |
| --- | --- |
| vm-dev の TargetDown | `onboot=false` で手動起動のため。停止しても通知しない |
| ubuntu-cloud (9000) | テンプレート VM |

## 限界（既知の弱点）

1. **監視 VM 自身が止まると、Slack には通知されない**。vm-monitoring は PVE と同じストレージ・ホスト上にある。PVE ホストの停止、NIC の停止（INC-2026-10-25）、vm-monitoring の停止、ストレージ全体の障害では Slack に何も届かない。
2. **PVE ホスト自体が落ちた場合も Slack には通知されない**（上と同じ理由）。
3. 1・2 は**外部 Heartbeat で補完する**（[外部 Heartbeat](#外部-heartbeat)）。ただし「何が止まったか」までは通知で区別できない（ホスト停止、NIC 停止、回線断のどれでも同じ通知になる）。
4. Slack への送信失敗は `AlertmanagerNotificationsFailing` で検知するが、Slack に届かないので **UI（`https://alertmanager.lab.kanare.dev`）を見ないと気づけない**。

### 外部 Heartbeat

この判断は [ADR-0010](../../../adr/0010-external-heartbeat.md) に記録している。

| 項目 | 内容 |
| --- | --- |
| 仕組み | Alertmanager が `Watchdog` を webhook で Healthchecks.io の ping URL に 5 分毎に POST する（`group_interval: 1m`、`repeat_interval: 5m`）。途絶えると Healthchecks.io が通知する |
| Healthchecks.io 側の設定 | Period を 5 分、Grace を 5 分にする（約 10 分で検知）。通知は Healthchecks.io から直接送る。Slack（`#homelab-alerts`）とメールの 2 経路。Slack はチャンネル名で指定しているので、チャンネル名を変えたらここも直す（Alertmanager の Webhook URL はチャンネル ID に紐づくので影響を受けない） |
| 検知できる障害 | PVE ホストの停止、NIC の停止、vm-monitoring・Alertmanager の停止、回線断・停電 |
| 区別できないこと | どの障害でも「ping が途絶えた」という同じ通知になる。原因は LAN から `ping`、ARP、`ssh pve01` で切り分ける（[障害時の切り分け](../../../operations/runbooks/11-troubleshooting.md)） |
| 秘密情報 | ping URL を知っていれば誰でも ping できる。`heartbeat_ping_url`（SOPS）で管理し、漏えいしたら再発行して差し替える |
| 動作確認 | 実施済み（2026-10-25）。Alertmanager を止めると DOWN、起動すると UP が Slack とメールに届いた（下の「動作確認の記録」） |

### 外部監視を導入しない判断（2026-10-22）

> **この判断は置き換え済み。** [ADR-0010](../../../adr/0010-external-heartbeat.md)（2026-10-25）で置き換えた。以下は当時の判断と選択肢の記録として残す。

この判断は [ADR-0002](../../../adr/0002-no-external-monitoring.md) に記録している。

**判断**: 監視 VM・PVE ホストの停止を検知する外部監視は、現時点では導入しない。上記 1・2 のリスクは認識したうえで受け入れる。

**理由**:

- 個人の homelab であり、本番サービスのように停止の即時検知が必須ではない。
- 外部サービスのアカウント管理・Webhook/ping URL の秘密情報管理が増える。
- 今回の障害（thin pool 枯渇）は、容量アラートで枯渇前に検知できる想定。ホストそのものの停止は、DNS 不達などの症状で気づける。

**受け入れたリスク**: PVE ホスト停止、vm-monitoring 停止、ストレージ全体障害は、気づくまで通知されない。気づく手段は、DNS・Homepage が使えない症状、または定期的な目視確認のみ。

**再検討の目安**: 不在中に長時間気づけず困った、Home Assistant や n8n などの常時稼働が必要なサービスを載せた、または再び監視 VM を巻き込む障害が起きた場合である。

**将来の選択肢**:

| 案 | 内容 | 長所 | 短所 |
| --- | --- | --- | --- |
| A. 外部 Heartbeat（Dead Man's Switch） | `Watchdog` を Healthchecks.io、Better Stack などへ定期送信し、途絶えたら外部から通知 | 監視 VM・ホスト・ネットワークの停止をすべて検知。無料枠で足りる | 外部サービス依存。ping URL の管理が必要 |
| B. 別ホストでの死活監視 | 別マシン（Raspberry Pi など）が PVE と vm-monitoring に ping/HTTP し、Slack に通知 | 外部サービス不要。LAN 内で完結 | 別ハードの用意と保守が必要。停電・回線断では同時に止まる |
| C. VPS 等でのリモート監視 | 外部の VPS で Uptime Kuma などを動かし、Tailscale 経由で死活確認 | 回線断・停電も検知できる | 常時稼働の VPS の費用と運用負担 |
| D. 監視 VM を別ストレージへ分離 | 監視 VM の置き場所を `local`（dir）や別ディスクにする | ストレージ枯渇に巻き込まれない | 別ディスクがない場合は効果が限定的。ホスト停止は検知できない |
| E. 何もしない（現状） | 上記のリスクを受け入れる | 追加コスト・運用負担なし | 停止は気づくまで検知されない |

当時は **E**。導入するなら、手間が最も少ない **A** を第一候補とした。INC-2026-10-25 を受けて **A** を採用した（ADR-0010）。

## 運用

### 収集スクリプトを変更するときの注意

`pve-storage-metrics.sh` の出力に不正な行（値が空など）があると、node_exporter は **ファイル全体を読み込まず**、`node_textfile_scrape_error 1` になって pve のメトリクスが全て消える。変更したら必ず PVE 上で一時ディレクトリに出力して確認する。

```bash
ssh pve01 'd=$(mktemp -d); cat > $d/s.sh; bash $d/s.sh $d && grep -cE " $" $d/pve_storage.prom; rm -rf $d' < ansible/roles/proxmox/files/pve-storage-metrics.sh
curl -s http://10.77.10.10:9100/metrics | grep node_textfile_scrape_error   # 0 であること
```

2026-10-22 にボリューム別メトリクスを追加した際、非アクティブなテンプレートボリュームの空値で約 6 分間メトリクスが途絶えた（アラートの待ち時間内で発報はなし）。収集が止まった場合は `PveStorageMetricsStale` / `PveStorageMetricsMissing` が検知する。

### デプロイ

```bash
cd ansible
ansible-playbook -i inventory/hosts.yml playbooks/proxmox.yml      # pve の収集スクリプト・node_exporter
ansible-playbook -i inventory/hosts.yml playbooks/infra.yml        # vm-infra の Unbound プローブ・DNS スタック
ansible-playbook -i inventory/hosts.yml playbooks/monitoring.yml   # Prometheus / Alertmanager / ルール
```

### 設定変更時の検証

```bash
# ルール構文
docker run --rm --entrypoint promtool -v "$PWD/docker/compose/monitoring/prometheus:/p:ro" \
  prom/prometheus:v3.10.0 check rules /p/alerts.yml
```

### 通知テスト

```bash
curl -XPOST https://alertmanager.lab.kanare.dev/api/v2/alerts -H 'Content-Type: application/json' \
  -d '[{"labels":{"alertname":"TestAlert","severity":"warning","instance":"manual"},"annotations":{"summary":"通知テスト"}}]'
```

約 30 秒後に Slack へ `[WARNING] TestAlert` が届く。2026-10-22 に動作確認済み。

### 状態確認

| 見たいもの | 場所 |
| --- | --- |
| thin pool の推移・VM ディスク別の割当 | Grafana `https://grafana.lab.kanare.dev/d/homelab-storage/storage-thin-pool` |
| 室内の温度・湿度 | Grafana `https://grafana.lab.kanare.dev/d/homelab-room-environment` |
| 発報中のアラート | `https://alertmanager.lab.kanare.dev` / `https://prometheus.lab.kanare.dev/alerts` |
| ルールの状態 | `https://prometheus.lab.kanare.dev/rules` |
| 外形監視の結果（HTTP / DNS） | `https://prometheus.lab.kanare.dev/targets`（`blackbox_*`）、または Prometheus で `probe_success` を検索 |
| 証明書の残り日数 | Prometheus で `(probe_ssl_earliest_cert_expiry - time()) / 86400` |
| scrape 先の状態 | `https://prometheus.lab.kanare.dev/targets` |
| Slack 送信の成否 | `curl -s https://alertmanager.lab.kanare.dev/metrics \| grep alertmanager_notifications` |
| PVE の生メトリクス | `curl -s http://10.77.10.10:9100/metrics \| grep -E '^(lvm_thin\|pve_)'` |

### Webhook URL の再発行・変更

Slack App の「Incoming Webhooks」で再発行し、`sops ansible/inventory/group_vars/monitoring/secrets.sops.yml` で `slack_webhook_url`（critical 用）、`slack_webhook_url_warning`（warning 用）、または `slack_webhook_url_environment`（室内環境用）を更新して `monitoring.yml` を再実行する。漏えいが疑われる場合は Slack 側で旧 URL を先に削除する。

## アラート発報時の対応

| アラート | 最初にやること |
| --- | --- |
| LvmThinPoolData* | `ssh pve01 lvs -o lv_name,data_percent,metadata_percent pve/data`。各 VM で `sudo fstrim -av`。足りなければ `lvextend`。詳細は [runbook](../../../operations/runbooks/05-slack-alerts.md#slack-アラート通知) |
| LvmThinPoolOverprovisioned | VM ディスクを増やしすぎている。`lvs` で割当を確認し、pool の拡張、ディスクの縮小、不要な VM の削除を検討する。VG に空きが無ければディスクの追加が必要 |
| PveVmIoError | 先にプールを拡張してから `qm resume <vmid>`。強制リセットしない |
| PveVmStopped | PVE の UI で状態確認。`qm start <vmid>`。意図した停止なら `onboot` の設定を見直す |
| TargetDown | VM が起動しているか、`ssh` できるか、`systemctl status node_exporter` を確認 |
| ServiceProbeFailed | `curl -v https://<名前>` で DNS・TLS・応答を切り分ける。DNS なら `dig @10.77.20.10 <名前>`、TLS なら Caddy のログ、5xx ならバックエンドのコンテナを確認する |
| DnsProbeFailed | `dig @10.77.20.10 grafana.lab.kanare.dev`（内部）と `dig @10.77.20.10 cloudflare.com`（外部）で、どちらが落ちているか確認する。`docker ps` で adguard / unbound / coredns を見る。[dns.md](../network/dns.md) 参照 |
| TlsCertExpiring* | vm-infra で `docker logs caddy` を確認する。Cloudflare API トークンの失効が典型。[reverse-proxy-tls.md](../network/reverse-proxy-tls.md) 参照 |
| BlackboxProbeMissing | vm-monitoring で `docker logs blackbox-exporter`、`docker compose ps` を確認する |
| HostDiskUsage* | `du -xh --max-depth=2 /`、`docker system df` |
| RoomHumidityLow / High | 室内の湿度の異常。加湿・除湿・換気する。Grafana「Room Environment」で推移を見る |
| RoomSensorUnavailable | HA の画面（設定 > デバイスとサービス）で SwitchBot Cloud の統合を確認する。Hub 2 の電源と Wi-Fi も確認する |
| AdGuardExporterFailing | `docker logs adguard-exporter` を見る。`401` なら `exporter` ユーザーのパスワード（`make setup-infra` で AdGuard に反映されているか）、接続できなければ `https://adguard.lab.kanare.dev` を開いて Caddy と AdGuard を確かめる |
| OmadaExporterFailing | `docker logs omada-exporter` を見る。`-44106` なら Open API の Client ID・シークレット（アプリのモードが Client か）、ログインの失敗なら `exporter` ユーザーのパスワード、接続できなければ `https://omada.lab.kanare.dev` を開いて Caddy とコントローラーを確かめる |
| RoomSensorMissing | `https://prometheus.lab.kanare.dev/targets` で `homeassistant` ジョブを見る。401 ならトークン（`prometheus_ha_token`）、接続できなければ HA の停止か `vm-apps` の UFW |

## 関連

- [INC-2026-10-22 インシデント記録](../../../operations/incidents/2026-10-22-lvm-thin-exhaustion.md)
- [運用 Runbook](../../../operations/runbooks/README.md)
