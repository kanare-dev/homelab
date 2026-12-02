# ネットワーク（Omada のパラメーターシート）

画面の場所は、サイト > 構成 > ネットワーク設定 > インターネット・LAN・WLAN である。実機の値は [`snapshot/network.json`](snapshot/network.json) にある。表の読み方は [README](README.md#表の読み方) にある。VLAN の設計は[第5章 ネットワーク](../../../hld/05-network.md)、アドレスの一覧は [IP アドレス一覧](../ip-addresses.md)にある。

## インターネット（WAN）

WAN は ER605 の p1（WAN1）の 1 本だけである。上流は建物の共用ルーターで、DHCP で住所を受け取る（二重 NAT）。

| キー | 値 | 意味 | 理由・備考 |
| --- | --- | --- | --- |
| `enable` | `true` | インターネットへの接続を有効にする | |
| `interval` / `unit` | `2` / `0` | WAN の接続を確かめる間隔と、その単位 | 既定。単位の値の意味は未確認 |
| `wanPortSettings[0].portName` | `WAN1` | WAN のポート | p1 |
| `…wanPortIpv4Setting.protoType` | `1` | IPv4 の接続の種類。0 は静的、1 は DHCP、2 は PPPoE など | 上流の共用ルーターから DHCP で受け取る（2026-11-06 に、`172.22.0.0/21` の範囲の住所を取れた） |
| `…ipv4Dhcp.mtu` | `1500` | MTU | 既定 |
| `…ipv4Dhcp.unicastDhcp` | `false` | DHCP をユニキャストで受け取る | 既定 |
| `…ipv4Dhcp.dhcpOptions`、`wanMultipleIps` | なし | DHCP のオプション、複数の住所 | 使わない |
| `…wanPortIpv4Setting.vlanId` / `qosTagEnable` | `0` / `false` | WAN に VLAN のタグを付ける | 使わない |
| `…wanPortIpv6Setting.enable` | `false` | WAN の IPv6 | 使わない（[ADR-0017](../../../../adr/0017-ipv6-disabled.md)） |
| `…wanPortMacSetting.method` | `0` | WAN の MAC アドレスの決め方。0 は機器の MAC のまま（と見込む。未確認） | MAC クローンは不要だった。上流は MAC で絞っていない（2026-11-06 に確認） |
| `lteWanSettings`、`usbLteSettings` | なし | モバイル回線の WAN | 使わない |

## LAN

LAN のネットワークは、VLAN ごとに 1 つ作っている。すべて ER605 がゲートウェイ（`.1`）になる（`purpose` は `1`。インターフェースとして作る方式）。

| 名前 | VLAN | ゲートウェイ（`gatewaySubnet`） | DHCP（`dhcpSettingsVO`） | 配る DNS（`priDns`） | リース（`leasetime`、分） |
| --- | --- | --- | --- | --- | --- |
| Management(Default) | 10 | `10.77.10.1/24` | 有効。`.240`〜`.250` | `10.77.10.1`（手動） | 60 |
| Servers | 20 | `10.77.20.1/24` | 無効 | — | — |
| Trusted | 30 | `10.77.30.1/24` | 有効。`.100`〜`.199` | `10.77.20.10`（手動） | 2880（48 時間） |
| Lab | 40 | `10.77.40.1/24` | 有効。`.100`〜`.149` | `10.77.20.10`（手動） | 1440（24 時間） |
| IoT | 50 | `10.77.50.1/24` | 有効。`.100`〜`.149` | `10.77.20.10`（手動） | 1440（24 時間） |
| Guests | 60 | `10.77.60.1/24` | 有効。`.100`〜`.199` | `10.77.20.10`（手動） | 240（4 時間） |
| DMZ | 70 | `10.77.70.1/24` | 無効 | — | — |
| Blackhole | 999 | なし | 無効 | — | — |

- **既定のネットワーク**は Management(Default)（`primary` が `true`）である。2026-11-20 に、既定のネットワーク（VLAN1）を VLAN10 に統合した（[ADR-0032](../../../../adr/0032-merge-default-network-into-management-vlan10.md)）。Management の DHCP は、復旧ポート（SG2210P の p8）に繋いだ端末のためにある。
- **配る DNS**: Management は、ルーター自身（`10.77.10.1`）を配る。`vm-infra` が止まっても、管理系の名前解決を止めないためである。ほかの VLAN は、AdGuard（`10.77.20.10`）だけを配り、予備の DNS（`1.1.1.1` など）は配らない（[ADR-0024](../../../../adr/0024-dhcp-dns-single-no-fallback.md)、[ADR-0027](../../../../adr/0027-servers-octet-bands-and-emergency-dns.md)）。2 番目の DNS（`sndDns`）は空である。
- **Servers と DMZ** は DHCP を使わない。Servers のホストの住所は、Terraform で固定している。DMZ には、まだ何も置いていない。
- 配るドメイン名（`domain`）は設定していない。固定の割り当て（予約）は無い（[送信](transmission.md)）。
- すべてのネットワークで、IGMP スヌーピング、MLD スヌーピング、DHCP L2 リレー、DHCP ガード、ポータル、レート制限は無効、IPv6 は設定していない。
- `accessControlRule`（そのネットワークがアクセス制御のルールで使われているか）は、Blackhole だけ `false` である。値の意味は、仕様書の「Show AccessControlRule is enabled or not」以上は分からない（未確認）。
- **Blackhole（2026-11-30 に適用。確認済み）**: Blackhole は、使わないポートのネイティブに割り当てる「どこにも繋がらない VLAN」である。そのため、ゲートウェイを持たない、スイッチだけの VLAN にした。画面（LAN を編集）では、「DHCPサーバーデバイス」を「無し」にすると、IP アドレスの欄が消え、「純粋な L2 スイッチングネットワーク」と表示される。書き出しでは、`gatewaySubnet`、`dhcpSettingsVO`、`lanNetworkIpv6Config` が無くなり、`purpose` が `1` から `0` になった。**`rtr01` のポートは外せなかった**（予測が外れた点）。ポートの選択をすべて外すと「LANインターフェースをゼロにすることはできません」と出て、機器ごと外しても、ゲートウェイの LAN 側のポート（WAN/LAN2、WAN/LAN3、LAN4、LAN5）が自動で付け直される。そのため `interfaceIds` は 4 つのまま残るが、ER605 は VLAN 999 の L3 のインターフェースを持たないので、ほかの VLAN から Blackhole へは届かない。手順は [あるべき姿にそろえる作業](../../../../operations/changes/omada-align-to-target.md) にある。
  - 今は、DHCPサーバーデバイスが `rtr01` で、ER605 に `10.77.99.1/24` のゲートウェイがあり、`interfaceIds` に ER605 の LAN 側のポート p2〜p5 が入っている（2026-11-28 に Open API で発見。それまでの文書は「ER605 のポートには割り当てない」と書いていた）。仕組みの上では、VLAN 999 から ER605 を通って外に出られる。今これが起きないのは、SG2210P の p1 が、タグ付きから 999 を除いているからで、守りが p1 の設定 1 つだけになっている。ゲートウェイを無くして、二重に守る。

## WLAN

| キー | 値 | 意味 | 理由・備考 |
| --- | --- | --- | --- |
| `wlans[0].name` | `既定` | WLAN グループ | 既定。下の 3 つの SSID は、この WLAN グループにある（2026-11-30〜） |

### SSID

2026-11-30 に作り、適用した（確認済み）。実機の値は [`snapshot/network.json`](snapshot/network.json) の `ssid <名前>` にある。パスフレーズ（`pskSetting.securityKey`）は書き出されない。段階 4（AP の EAP653 の導入。[Omada・VLAN 化の構想](../../../../operations/roadmap/vision/omada-vlan.md#段階-4-apeap)）で作る SSID である。名前と WPA モードは [ADR-0045](../../../../adr/0045-ssid-onda-transition-and-no-iot-isolation.md) で決めた。

画面の場所は、ネットワーク設定 > WLAN > SSID > SSID を追加（「新しいワイヤレスネットワークを作成」）である。2026-11-28 に、Claude がブラウザで画面を開き、下の項目があり、下の値を選べることを確かめた（保存はしていない。[ADR-0044](../../../../adr/0044-verify-parameters-on-screen-before-writing.md)）。SSID はサイトの設定なので、AP を採用する前に作れる。Open API のキーは、作ったあとに書き出して埋める。

| 画面の項目 | `Onda` | `Onda-IoT` | `Onda-Guest` | `Onda-IoT-5G` | 理由・備考 |
| --- | --- | --- | --- | --- | --- |
| ネットワーク名 (SSID) | `Onda` | `Onda-IoT` | `Onda-Guest` | `Onda-IoT-5G` | 命名規約（[第5章 ネットワーク](../../../hld/05-network.md#ssid-の命名規約)） |
| バンド | 2.4GHz、5GHz | 2.4GHz のみ | 2.4GHz、5GHz | 5GHz のみ | 6GHz も選べるが、EAP653 は対応しない。IoT の機器（Tapo C200 など）は 2.4GHz にしか対応しない |
| デバイスの選択 | すべてのデバイス | すべてのデバイス | すべてのデバイス | すべてのデバイス | AP は 1 台 |
| ゲスト ネットワーク | 無効 | 無効 | **未決**（段階 4 で試す） | 無効 | 端末どうしの分離は、この項目でしかかけられない。副作用（DNS が引けるか）が確かめられていないので、IoT は無効にする（ADR-0045） |
| セキュリティ | WPA-Personal | WPA-Personal | WPA-Personal | WPA-Personal | 選択肢は、無し、WPA-Personal、WPA-Enterprise、RADIUS を使用しない PPSK、RADIUS を使用した PPSK |
| セキュリティキー | 台帳 | 台帳 | 台帳 | 台帳 | SSID ごとに変える。`Onda` は Buffalo と同じにして、端末をそのまま移す |
| 高度な設定 > バンドステアリング | サイト設定を使用 | サイト設定を使用 | サイト設定を使用 | サイト設定を使用 | 既定。サイトの設定は「5GHz/6GHz を優先」（2026-12-02 に画面で確認。[一般設定のワイヤレス機能](general.md#ワイヤレス機能)） |
| 高度な設定 > SSID ブロードキャスト | 有効 | 有効 | 有効 | 有効 | 既定 |
| 高度な設定 > IoT 接続の強化 | 無効 | 無効 | 無効 | 無効（5GHz なので、選べない） | 既定。画面の注記では、5GHz、6GHz、WPA3 のどれかを使う SSID では有効にできない（`Onda-IoT` は 2.4GHz・WPA2 なので選べるが、無効のままにした）。何をする機能かは未確認 |
| 高度な設定 > VLAN | カスタム（ネットワーク別）: Trusted(30) | カスタム（ネットワーク別）: IoT(50) | カスタム（ネットワーク別）: Guests(60) | カスタム（ネットワーク別）: IoT(50) | 「VLAN の追加」は、ネットワーク別と VLAN ID 別を選べる |
| 高度な設定 > WPA モード | `WPA2-PSK/WPA3-SAE` | `WPA2-PSK` / AES | `WPA2-PSK` / AES | `WPA2-PSK` / AES | 選択肢は、WPA-PSK、WPA2-PSK、WPA/WPA2-PSK、WPA2-PSK/WPA3-SAE。WPA3 だけのモードは無い |
| 高度な設定 > PMF | 対応 | 無効 | 無効 | 無効 | 選択肢は、必須、対応、無効。WPA3 には PMF が要る。「必須」にすると WPA2 の端末が繋がらないので、`Onda` は「対応」にする。`WPA2-PSK` の既定は「無効」 |
| 高度な設定 > 802.11r | 無効 | 無効 | 無効 | 無効 | 既定。AP は 1 台なので、高速ローミングは要らない |

- **`Onda-IoT` を 2.4GHz だけにする理由**: IoT の機器（Tapo C200 など）は 2.4GHz にしか対応しない。スマホのアプリから初期設定（ペアリング）をするとき、SSID が 2.4GHz と 5GHz の両方を出していると、うまくいかないことがある。2.4GHz だけにすれば、「IoT 接続の強化」も使える。テレビは 5GHz に対応するので、テレビなど、5GHz に対応した機器用に、5GHz だけの `Onda-IoT-5G` を足す（[ADR-0053](../../../../adr/0053-tv-on-iot-with-acl-and-5ghz-ssid.md)。2026-12-02 に画面で項目を確かめ、同じ日に作って、書き出しで確かめた）。`Onda-IoT-5G` の列は、IoT の `Onda-IoT` に合わせ、WPA モードを `WPA2-PSK`、PMF を「無効」にした。テレビは、`Onda` の `WPA2-PSK/WPA3-SAE`（PMF は対応）に繋ぎ直せなくなったことがあるので（[テレビの置き場所](../../../../operations/roadmap/archive/tv-placement.md)）、WPA3 を使わない。
- **パラメーターシートに無かった項目**（2026-11-30 に画面で見た。どれも既定のまま）: EoGRE トンネル（無効）、Wi-Fi 通話（無効）、ロードバランス（無効）、条件付き SSID ブロードキャスト制御（無効）、Wi-Fi 共有を禁止する（無効）、MLO（無効。EAP653 は対応しない）、グループキーの更新期間（無効）、クライアント・SSID のレート制限プロファイル（既定）。
- **書き出しのキー**: バンド `band`（`Onda`・`Onda-Guest` は `3`、`Onda-IoT` は `1`、`Onda-IoT-5G` は `2`）、VLAN `vlanSetting.customConfig.bridgeVlan`（30、50、60。`Onda-IoT-5G` は 50）、PMF `pmfMode`（`Onda` は `2` が「対応」、ほかは `3` が「無効」）、ゲスト `guestNetEnable`（すべて `false`）、802.11r `enable11r`（`false`）。

## そのほかのサービス

| キー | 値 | 意味 | 理由・備考 |
| --- | --- | --- | --- |
| `upnp.enable` | `false` | UPnP | 外に何も公開しない方針なので、無効のままにする（2026-11-27 に画面でも確認） |
| `dns-proxy.enable` | `false` | DNS プロキシの拡張（DNSSEC、DoH、DoT、DNS の上書き） | 使わない。名前解決は AdGuard（`vm-infra`）で行う |
| `ddns` | なし | ダイナミック DNS | 使わない |
| `igmp.enable` / `igmp.version` | `false` / `2` | WAN 側の IGMP プロキシ（IPTV 向け）と、その版 | IPTV は使わないので、無効にした（2026-11-28 に決定、2026-11-30 に適用）。画面は、デバイス設定 > ゲートウェイ > IPTV の「IGMP プロキシ」（ネットワーク設定のインターネットではない） |
| `lan-multicasts` | なし | LAN のマルチキャストの設定 | 使わない |
| mDNS の中継 | 下の注 | | |

- **mDNS の中継**（一般設定 > mDNS）は、API の呼び方を確かめていないので、書き出していない。値は[一般設定](general.md#mdns-の中継)に手で書いている。
