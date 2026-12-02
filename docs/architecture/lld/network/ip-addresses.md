# IP アドレス一覧

この文書は、homelab の IP アドレスを 1 か所にまとめた一覧である。アドレスの範囲、VLAN、ホスト、FQDN の宛先を示す。**IP アドレスについては、この文書が正である。**

- 設計の理由は、[第5章 ネットワーク](../../hld/05-network.md)と ADR（[0015](../../../adr/0015-vlan-address-scheme-10-77.md)、[0022](../../../adr/0022-vlan-set-and-ids.md)、[0024](../../../adr/0024-dhcp-dns-single-no-fallback.md)、[0025](../../../adr/0025-address-octets-by-role.md)、[0026](../../../adr/0026-vmid-from-vlan-and-octet.md)、[0027](../../../adr/0027-servers-octet-bands-and-emergency-dns.md)）にある。移行の手順は、[移行計画](../../../operations/roadmap/archive/er605-sg2210p-migration-plan.md)。
- 実際に設定している値は、VM の IP が `terraform/proxmox/terraform.tfvars`、ホストが `ansible/inventory/`、Caddy の転送先が `docker/compose/reverse-proxy/Caddyfile`、DNS のレコードが CoreDNS のゾーンにある（[更新のしかた](#更新のしかた)）。
- 秘密の値と、機器の MAC アドレスは書かない。

アドレスは、`10.77.0.0/16` を VLAN ごとに `10.77.<VLAN>.0/24` に分けて使っている。ER605 の既定のネットワークは Management（VLAN10、`10.77.10.0/24`）に統合しており、VLAN1 は使わない（[ADR-0032](../../../adr/0032-merge-default-network-into-management-vlan10.md)）。`10.77.99.0/24` は `Blackhole`（VLAN 999）で、DHCP はなく、どこにも繋がない。

## アドレス体系

VLAN ID とサブネットの第 3 オクテットを揃える（第 2 オクテットは `77` で固定）。第 4 オクテットは、現在の値を引き継がず、役割で決める（[ADR-0025](../../../adr/0025-address-octets-by-role.md)、[ADR-0027](../../../adr/0027-servers-octet-bands-and-emergency-dns.md)）。

## VLAN 一覧

VLAN の ID は、信頼度の高い順（内側から外側）に振る。外部に触れるもの（Guests、DMZ）を末尾に置く（[ADR-0022](../../../adr/0022-vlan-set-and-ids.md)）。

| VLAN | 名前 | サブネット | ゲートウェイ | DHCP プール | 置くもの |
| --- | --- | --- | --- | --- | --- |
| 10 | Management | `10.77.10.0/24` | `.1` | `.240–.250`（緊急用） | ルーター、Managed Switch、AP、Omada コントローラー、Proxmox ホスト |
| 20 | Servers | `10.77.20.0/24` | `.1` | なし（固定のみ） | 常時稼働のサーバー: `vm-infra`、`vm-monitoring`、`vm-apps`、`vm-code` |
| 30 | Trusted | `10.77.30.0/24` | `.1` | `.100–.199` | 母艦 PC、スマホ、タブレットなどの日常端末 |
| 40 | Lab | `10.77.40.0/24` | `.1` | `.100–.149` | 一時的な検証用 VM、開発環境（`vm-dev`） |
| 50 | IoT | `10.77.50.0/24` | `.1` | `.100–.149` | テレビ（AirPlay / Google TV）などのデバイス |
| 60 | Guests | `10.77.60.0/24` | `.1` | `.100–.199` | 来客の端末 |
| 70 | DMZ | `10.77.70.0/24` | `.1` | なし（固定のみ） | ハニーポット、公開用の Web サーバー、`cloudflared`（[DMZ と外部公開](../../../operations/roadmap/vision/dmz.md)）。VLAN は作成済みで、置くものは 07 の計画で追加する |
| 999 | Blackhole | `10.77.99.0/24` | `.1` | なし | 使わないポートの native。どこにも繋がない |

各 VLAN のゲートウェイは、ルーターの VLAN インターフェース（`.1`）。ルーター自身の管理アドレスは、Management の `10.77.10.1`。

## アドレス帯の区切り

全 VLAN で同じ区切りにする。

| 範囲 | 用途 |
| --- | --- |
| `.1` | ゲートウェイ（ルーターの VLAN インターフェース） |
| `.2–.9` | ネットワーク機器（Management のみ使う。他の VLAN では未使用） |
| `.10–.49` | 固定アドレス（VM、サーバーなど） |
| `.50–.99` | DHCP 予約（ドック、テレビなど。プールの外に置くので、予約とプールが衝突しない） |
| `.100–.149` / `.100–.199` | DHCP プール（範囲は VLAN ごと。上の表。DHCP を使う VLAN のみ） |
| `.200–.254` | 予備（将来の拡張）。Management の `.240–.250` は緊急用プール |

## Servers の固定アドレスの帯

Servers（`10.77.20.0/24`）の固定アドレス（`.10–.49`）は、役割の帯に分ける（[ADR-0027](../../../adr/0027-servers-octet-bands-and-emergency-dns.md)）。新しい VM は、役割の帯の空きに置く。帯は番号の整理のためで、ネットワークの隔離ではない（同じ VLAN の中の通信は、ER605 の ACL を通らない）。ほかの VLAN は、台数が少ないので連番にする。

| 範囲 | 役割 | 割り当て |
| --- | --- | --- |
| `.10–.19` | 基盤・運用 | `vm-infra` が `.10`、`vm-monitoring` が `.11` |
| `.20–.29` | アプリ | `vm-apps` が `.20` |
| `.30–.39` | 開発・作業用 | `vm-code` が `.30` |
| `.40–.49` | 未使用 | 将来の拡張 |

## DHCP

- DHCP が配る DNS サーバーは、`10.77.20.10`（`vm-infra`）。フォールバックは配らない（[ADR-0024](../../../adr/0024-dhcp-dns-single-no-fallback.md)）。**例外: Management の緊急用プールは、ルーター（`10.77.10.1`）を配る**（[ADR-0027](../../../adr/0027-servers-octet-bands-and-emergency-dns.md)）。`vm-infra` が止まっていても、外部の名前を引ける。`*.lab.kanare.dev` は引けないので、管理機器は IP で開く。
- リース時間は VLAN ごとに決める。Management の緊急用プールは 1 時間、Trusted は 48 時間、Lab と IoT は 24 時間、Guests は 4 時間。Guests は短くして、来客の端末の情報を長く保持しない。
- Lab は、Terraform で固定 IP を振る VM（`vm-dev` など）と、手で立てる使い捨ての VM が混在する。前者は `.10–.49`、後者は DHCP の `.100–.149` に入れる。
- Trusted の常用機は、DHCP 予約（`.50–.99`）で固定する。有線の PC（MacBook と仕事用の Windows）は、ディスプレイに内蔵されたドック（`dock01`）を通して繋ぐので、予約はドックに付ける。予約は MAC アドレスに付くため、ドックに挿した PC は、どれも同じ IP を使う（[ADR-0046](../../../adr/0046-client-device-names-and-diagram-labels.md)）。
- Servers・DMZ は DHCP を配らない。DMZ に侵入した端末が自動でアドレスを得るのを避ける。
- Management は、平時は使わない緊急用プール（`.240–.250`）だけを置く。Mac を直結する緊急の作業と、工場出荷時の機器の採用のため。工場出荷時の機器が DHCP の無い VLAN でどう振る舞うかを実機で確認できたら、外す（[ロードマップ](../../../operations/roadmap/archive/ip-address-and-dhcp-review.md)）。Management に出せるのは SG2210P の物理ポートだけで、使わないポートは Management にしない。

## VMID

VM の IP は Terraform（`terraform.tfvars`）で固定する。VMID の規則は、`VLAN ID × 100 + 第 4 オクテット`（[ADR-0026](../../../adr/0026-vmid-from-vlan-and-octet.md)）である。今の VM の VMID は、以前の規則（IP の末尾オクテットに 100 を足した値）のままで、VM を作り直すときに付け替える。下の[ホスト別の IP](#ホスト別の-ip)に、現在の VMID と作り直し後の VMID を並べた。

## ホスト別の IP

| ホスト | 現 VMID | 作り直し後の VMID | IP | VLAN | 備考 |
| --- | --- | --- | --- | --- | --- |
| ルーター（`rtr01`） | — | — | `10.77.10.1`（ER605） | 10 | VLAN10 のゲートウェイ。既定のネットワークと同じ（[ADR-0032](../../../adr/0032-merge-default-network-into-management-vlan10.md)） |
| Managed Switch（`sw01`、SG2210P） | — | — | `10.77.10.2` | 10 | 静的 |
| Omada コントローラー（`vm-omada`） | 112 | 1003 | `10.77.10.3` | 10 | NIC 1 枚（VLAN10） |
| AP（`ap01`、EAP653） | — | — | `10.77.10.4` | 10 | 2026-11-28 に決定し、2026-11-30 に適用（[ADR-0043](../../../adr/0043-ap-on-p3-native-management.md)）。段階 4 で Buffalo と差し替え、`ap01` の名前を引き継ぐ（[ADR-0035](../../../adr/0035-network-device-names-by-role.md)）。採用のときは緊急用プールから IP を受け取り、採用したあとに固定にする |
| Proxmox（`pve01`） | — | — | `10.77.10.10` | 10 | タグ付きの `vmbr0.10`。ホスト名は `pve01`（2026-11-24 に `pve` から変更。[ホスト名の変更の作業](../../../operations/changes/rename-pve-host-to-pve01.md)）。FQDN `pve01.lab.kanare.dev` も `10.77.10.10` |
| `vm-infra` | 111 | 2010 | `10.77.20.10` | 20 | DNS、Caddy、Tailscale |
| `vm-monitoring` | 113 | 2011 | `10.77.20.11` | 20 | |
| `vm-apps` | 120 | 2020 | `10.77.20.20` | 20 | |
| `vm-code` | 122 | 2030 | `10.77.20.30` | 20 | |
| `vm-dev` | 121 | 4010 | `10.77.40.10` | 40 | 手動起動 |
| ドック（`dock01`、Dell U2725QE に内蔵） | — | — | `10.77.30.51` | 30 | DHCP 予約（`.50–.99`）で固定（2026-11-30〜）。有線。挿した PC（MacBook、仕事用の Windows）が、この IP を使う。予約を付けたら A レコードも足す（[ADR-0036](../../../adr/0036-a-record-for-every-fixed-ip-host.md)、[ADR-0046](../../../adr/0046-client-device-names-and-diagram-labels.md)） |
| iPhone（`canales-iphone-14`） | — | — | `10.77.30.52` | 30 | DHCP 予約（`.50–.99`）で固定（2026-11-30〜）。無線。Wi-Fi のプライベートアドレスを「固定」にしているので、予約が MAC アドレスに合い続ける（ネットワークを削除すると変わる）。予約を付けたら A レコードも足す（[ADR-0036](../../../adr/0036-a-record-for-every-fixed-ip-host.md)） |
| iPad（`canales-ipad-a16`） | — | — | `10.77.30.53` | 30 | DHCP 予約（`.50–.99`）で固定（2026-11-30〜）。iPhone と同じ |
| Mac の Wi-Fi 側（`canales-macbook-pro-m5`） | — | — | `10.77.30.54` | 30 | DHCP 予約（`.50–.99`）で固定（2026-12-02〜。端末は、次のリース更新か再接続で、この IP に移る）。無線（`Onda`）。テレビのミラーリングの宛先に使う（[ADR-0053](../../../adr/0053-tv-on-iot-with-acl-and-5ghz-ssid.md)）。ドック経由の有線は `dock01` の IP を使う。A レコードは、`group_vars/infra/vars.yml` に足した |
| テレビ（`tv01`、Sony BRAVIA KJ-43X81L） | — | — | `10.77.50.51` | 50 | DHCP 予約（`.50–.99`）で固定（2026-12-02〜。端末は、次のリース更新か再接続で、この IP に移る）。無線（`Onda-IoT-5G`。2026-12-02 に繋いだ）。名前は [ADR-0046](../../../adr/0046-client-device-names-and-diagram-labels.md)。画面のミラーリングのために、ここから Trusted の 4 台への UDP を許可する（2026-12-02 に適用し、ミラーリングが映ることを確かめた。有線だけの Mac は、発見できないので、Wi-Fi もオンにする。[ADR-0053](../../../adr/0053-tv-on-iot-with-acl-and-5ghz-ssid.md)）。A レコードも足した（[ADR-0036](../../../adr/0036-a-record-for-every-fixed-ip-host.md)） |
| カメラ（`cam01`、TP-Link Tapo C200） | — | — | `10.77.50.50` | 50 | DHCP 予約（`.50–.99`）で固定（2026-11-30〜）。帯の先頭を使う。無線。Frigate が RTSP で読む。名前は [ADR-0046](../../../adr/0046-client-device-names-and-diagram-labels.md)。予約と A レコードは [#124](https://github.com/kanare-dev/homelab/issues/124) で足した |
| `ubuntu-cloud` | 9000 | 9000 | — | — | VM のテンプレート。IP なし |

スマホなどの日常端末は、DHCP で受け取る（Trusted。常用機は予約）。有線の PC は、ドック（`dock01`）の IP を使う。Mac（`canales-macbook-pro-m5`）と仕事用の PC（`worklaptop01`）は、Wi-Fi で繋いだときは別のクライアントになり、DHCP で受け取る（予約しない。ただし、Mac の Wi-Fi 側は、テレビのミラーリングの宛先にするため、予約する予定である。[ADR-0053](../../../adr/0053-tv-on-iot-with-acl-and-5ghz-ssid.md)。[ADR-0046](../../../adr/0046-client-device-names-and-diagram-labels.md)）。

## FQDN の宛先

内部 DNS は `lab.kanare.dev` ゾーン（CoreDNS が権威）。名前の付け方は [第5章 ネットワーク](../../hld/05-network.md#ドメイン命名規約)。Caddy 経由の FQDN は、DNS が Caddy（`10.77.20.10`）に解決し、Caddy が宛先へ転送する。

| FQDN | 用途 | 宛先 |
| --- | --- | --- |
| `alertmanager.lab.kanare.dev` | Alertmanager | `10.77.20.11:9093` |
| `grafana.lab.kanare.dev` | Grafana | `10.77.20.11:3000` |
| `prometheus.lab.kanare.dev` | Prometheus | `10.77.20.11:9090` |
| `pve.lab.kanare.dev` | Proxmox Web UI | `10.77.10.10:8006`（2026-11-19 から。Caddy が転送）。ホスト名を `pve01` に変えても、このサービス名は変えない |
| `home.lab.kanare.dev` | Homepage | `10.77.20.20:3001` |
| `ha.lab.kanare.dev` | Home Assistant | `10.77.20.20:8123` |
| `n8n.lab.kanare.dev` | n8n | `10.77.20.20:5678` |
| `rss.lab.kanare.dev` | FreshRSS | `10.77.20.20:8081` |
| `adguard.lab.kanare.dev` | AdGuard Home Web UI | `10.77.20.10:3000` |
| `code.lab.kanare.dev` | code-server | `10.77.20.30:8080` |
| `cloudcli.lab.kanare.dev` | CloudCLI | `10.77.20.30:3001` |
| `omada.lab.kanare.dev` | Omada コントローラーの管理画面（HTTPS） | `10.77.10.3:8043`（Caddy が転送。2026-11-19 から） |
| `infra.lab.kanare.dev` / `vm-infra.lab.kanare.dev` | `vm-infra` への直接アクセス | `10.77.20.10` |
| `vm-monitoring.lab.kanare.dev` | `vm-monitoring` への直接アクセス | `10.77.20.11` |
| `vm-apps.lab.kanare.dev` | `vm-apps` への直接アクセス | `10.77.20.20` |
| `vm-code.lab.kanare.dev` | SSH / mosh の直接アクセス（Moshi など） | `10.77.20.30` |
| `pve01.lab.kanare.dev` | Proxmox ホストへの直接アクセス（SSH） | `10.77.10.10` |
| `rtr01.lab.kanare.dev` | ER605 への直接アクセス | `10.77.10.1` |
| `sw01.lab.kanare.dev` | SG2210P への直接アクセス | `10.77.10.2` |
| `vm-omada.lab.kanare.dev` | `vm-omada` への直接アクセス | `10.77.10.3` |
| `ap01.lab.kanare.dev` | EAP653 への直接アクセス | `10.77.10.4` |
| `vm-dev.lab.kanare.dev` | `vm-dev` への直接アクセス | `10.77.40.10`（手動起動。止まっている間は繋がらない） |
| `dock01.lab.kanare.dev`、`canales-iphone-14.lab.kanare.dev`、`canales-ipad-a16.lab.kanare.dev` | Trusted の常用機（DHCP 予約） | `10.77.30.51`〜`.53` |
| `cam01.lab.kanare.dev` | カメラ（IoT。DHCP 予約） | `10.77.50.50` |
| `tv01.lab.kanare.dev`、`canales-macbook-pro-m5.lab.kanare.dev` | テレビ（IoT）と Mac の Wi-Fi 側（Trusted）。DHCP 予約（2026-12-02〜） | `10.77.50.51`、`10.77.30.54` |

固定 IP を持つホストには、すべてホスト名の A レコードを付ける（[ADR-0036](../../../adr/0036-a-record-for-every-fixed-ip-host.md)）。監視と緊急時の手順は、DNS が止まっても使えるように、IP で書く。

## その他のアドレス

| 項目 | アドレス | 備考 |
| --- | --- | --- |
| 建物の共用ルーター | `172.22.0.1` | 上流。ER605 の WAN は DHCP で受ける（二重 NAT）。上流が `10.x` を配っていると、`10.77.0.0/16` と被りうる（[ADR-0015](../../../adr/0015-vlan-address-scheme-10-77.md)） |
| Tailscale の広告範囲 | `10.77.20.0/24`、`10.77.40.0/24` だけ | `vm-infra` が subnet router。Management には届かない（[第5章 ネットワーク](../../hld/05-network.md#外出先からのアクセスtailscale)） |
| AdGuard のフォールバック DNS | `1.1.1.1`、`9.9.9.9` | upstream に接続できないときだけ使う。DHCP では配らない（[DNS 構成](dns.md)） |

## 更新のしかた

IP アドレスを変えたら（ホストの追加・削除、移行を含む）、**同じ変更で、この文書を更新する**。あわせて、実際の設定を直す。

| 直すもの | 場所 |
| --- | --- |
| VM の IP | `terraform/proxmox/terraform.tfvars` |
| ホスト | `ansible/inventory/`（`hosts.yml`、`group_vars/`、`host_vars/`） |
| Caddy の転送先 | `docker/compose/reverse-proxy/Caddyfile` |
| DNS のレコード | CoreDNS のゾーン（[DNS 構成](dns.md)） |
| 監視の対象 | Prometheus の scrape 対象（[監視・アラート](../platform/monitoring.md)） |
| 機器の設定値 | [ER605](omada-controller.md#er605ルーター)、[SG2210P](omada-controller.md#sg2210pスイッチ)、[Buffalo](wsr-1800ax4p.md)、[ThinkCentre](../platform/proxmox-host.md) の文書 |
| 構成図 | [現状の構成図](../../../diagrams/as-is-diagram/make-as-is-diagram.py)、[to-be の構成図](../../../diagrams/to-be-diagram/make-to-be-diagram.py)、[物理構成図](../../../diagrams/physical-diagram/make-physical-diagram.py)（生成スクリプトの「配置」） |
