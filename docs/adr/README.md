# ADR（設計判断の記録）

重要な設計判断を、**なぜそう決めたか**とともに残す。構成の説明は [architecture/](../architecture/hld/01-system.md)、サービスの詳細は [services/](../architecture/lld/README.md) に書き、判断の経緯だけをここに切り出す。

## 一覧

| # | タイトル | ステータス | 日付 |
| --- | --- | --- | --- |
| [0001](0001-no-vm-backup.md) | VM のバックアップを取らない | 採用 | 2026-10-22 |
| [0002](0002-no-external-monitoring.md) | 外部監視を導入しない | 置き換え済み（→ 0010） | 2026-10-22 |
| [0003](0003-vlan-address-scheme.md) | VLAN のアドレス体系を `10.<VLAN>.0.0/24` にする | 置き換え済み（→ 0015） | 2026-10-23 |
| [0004](0004-vlan-cutover-all-at-once.md) | VLAN 移行は一斉切り替えにする | 採用（未適用。段階 3 の範囲は → 0028） | 2026-10-23 |
| [0005](0005-tailscale-only-remote-access.md) | 外出先からのアクセスは Tailscale のみにする | 採用 | 記録なし |
| [0006](0006-ci-lint-only.md) | CI は lint のみ。デプロイは自動化しない | 採用 | 記録なし |
| [0007](0007-vm-host-dns-is-router.md) | VM のホスト DNS はルーターにする | 採用 | 記録なし |
| [0008](0008-no-authelia.md) | Authelia を導入しない | 採用（見送り） | 2026-10-24 |
| [0009](0009-router-er605-first.md) | ルーターは ER605 V2 を先に導入し、OPNsense は後で学習用に足す | 採用 | 2026-10-24 |
| [0010](0010-external-heartbeat.md) | 外部 Heartbeat（Healthchecks.io）で監視 VM の停止を検知する | 採用 | 2026-10-25 |
| [0011](0011-home-assistant-on-vm-apps.md) | Home Assistant を vm-apps に Container 版で置き、設定の YAML だけ Git で守る | 採用 | 2026-10-26 |
| [0012](0012-n8n-on-vm-apps.md) | n8n を vm-apps に置き、ワークフローだけ Git で守る | 採用 | 2026-10-30 |
| [0013](0013-vm-console-password.md) | 全 VM の `ubuntu` にコンソール用パスワードを設定する | 採用 | 2026-10-31 |
| [0014](0014-freshrss-on-vm-apps.md) | FreshRSS を vm-apps に置き、購読リストだけ Git の外に退避する | 採用 | 2026-11-01 |
| [0015](0015-vlan-address-scheme-10-77.md) | VLAN のアドレス体系を `10.77.<VLAN>.0/24` にする | 置き換え済み（→ 0022、末尾オクテットは → 0025） | 2026-11-01 |
| [0016](0016-dmz-placement.md) | DMZ は VLAN60 に作り、まず Proxmox 上で公開せずに検証する | 採用（未適用） | 2026-11-01 |
| [0017](0017-ipv6-disabled.md) | IPv6 は無効にし、IPv4 だけで設計する | 採用（未適用） | 2026-11-01 |
| [0018](0018-internet-speed-monitoring.md) | 回線は ping（ICMP）で監視し、Speedtest は回線を使い切るため見送る | 採用（未適用） | 2026-11-01 |
| [0019](0019-caddy-reverse-proxy.md) | リバースプロキシに Caddy を使う | 採用 | 2026-11-01 |
| [0020](0020-dns-three-layer-stack.md) | DNS は AdGuard Home・CoreDNS・Unbound の3層にする | 採用 | 2026-11-01 |
| [0021](0021-ubuntu-lts-for-vms.md) | VM の OS は Ubuntu Server LTS にし、LTS の入れ替えは VM の作り直しで行う | 採用 | 2026-11-01 |
| [0022](0022-vlan-set-and-ids.md) | VLAN を 7 本（Trusted と Lab を含む）にし、ID を信頼度の順に振る | 採用（未適用） | 2026-11-02 |
| [0023](0023-proxmox-trunk-all-tagged.md) | Proxmox 向けの trunk は、全 VLAN をタグ付きにする | 採用（未適用。ホストの `vmbr0.10` への移行は段階 3b。→ 0028） | 2026-11-03 |
| [0024](0024-dhcp-dns-single-no-fallback.md) | DHCP が配る DNS は `vm-infra` だけにし、フォールバックを配らない | 採用（未適用） | 2026-11-03 |
| [0025](0025-address-octets-by-role.md) | 第 4 オクテットは役割で決め直し、Management に緊急用の DHCP プールを置く | 採用（未適用） | 2026-11-05 |
| [0026](0026-vmid-from-vlan-and-octet.md) | VMID は `VLAN ID × 100 + 第 4 オクテット` にし、付け替えは VM の作り直しに合わせる | 採用（未適用） | 2026-11-09 |
| [0027](0027-servers-octet-bands-and-emergency-dns.md) | Servers の第 4 オクテットを役割の帯で分け、緊急用プールの DNS はルーターにする | 採用（未適用） | 2026-11-09 |
| [0028](0028-defer-management-vlan10.md) | 段階 3 では管理系を今の LAN に残し、VLAN10 化は別の段階にする | 採用（未適用。段階 3b の順序は → 0031） | 2026-11-09 |
| [0029](0029-stage3-acl-allow-all-then-tighten.md) | 段階 3 は ACL を全許可のまま切り替え、絞るのは別の日にする | 採用 | 2026-11-10 |
| [0030](0030-stage3-no-rollback-deadline.md) | 段階 3 は戻す時刻を決めず、完了するまで作業する | 採用（未適用） | 2026-11-10 |
| [0031](0031-stage3b-devices-before-controller.md) | 段階 3b は、機器を先に VLAN10 へ移し、そのあとコントローラーを移す | 採用（未適用） | 2026-11-19 |
| [0032](0032-merge-default-network-into-management-vlan10.md) | 既定のネットワークを Management（VLAN10）に統合し、VLAN1 を使わない | 採用（実施済み） | 2026-11-19 |
| [0033](0033-docs-first-by-change-type-and-diagram-order.md) | 文書の更新は、変更の種類で「先」か「同時」かを分け、構成図は to-be を先に、as-is は実機の変更ごとに更新する | 採用 | 2026-11-20 |
| [0034](0034-acl-for-vlan-boundaries-ufw-for-ports.md) | ゲートウェイの ACL は VLAN の境界と UFW の無い宛先を守り、ポートの絞り込みは UFW を正とする | 採用 | 2026-11-26 |
| [0035](0035-network-device-names-by-role.md) | ネットワーク機器のホスト名は、型番ではなく役割と番号で付ける | 採用 | 2026-11-27 |
| [0036](0036-a-record-for-every-fixed-ip-host.md) | 固定 IP を持つホストには、すべてホスト名の A レコードを付ける | 採用 | 2026-11-27 |
| [0037](0037-room-sensors-via-home-assistant-prometheus.md) | 室内の温度・湿度は Home Assistant の Prometheus 連携で集め、既存の Alertmanager から通知する | 採用 | 2026-11-27 |
| [0038](0038-adguard-stats-via-adguard-exporter.md) | AdGuard Home の統計は adguard-exporter で集め、Caddy 経由の HTTPS で読む | 採用 | 2026-11-27 |
| [0039](0039-omada-metrics-via-omada-exporter.md) | Omada の機器・クライアントの状態は omada-exporter（RCooLeR 版）で集め、Caddy 経由の HTTPS で読む | 採用 | 2026-11-27 |
| [0040](0040-config-source-of-truth-by-location.md) | 設定値の正は置き場所で決め、Tailscale と AdGuard Home の設定はコードに移す | 採用 | 2026-11-27 |
| [0041](0041-omada-settings-exported-by-open-api.md) | Omada の設定値は Open API で取り出してリポジトリに置き、文書とのずれを見る | 採用 | 2026-11-28 |
| [0042](0042-ssid-names-by-vlan.md) | Wi-Fi の SSID は `Onda-<VLAN の名前>` で付ける | 置き換え済み（→ 0045） | 2026-11-28 |
| [0043](0043-ap-on-p3-native-management.md) | AP（EAP653）は SG2210P の p3 に繋ぎ、ネイティブを Management にし、IP を `10.77.10.4` にする | 採用 | 2026-11-28 |
| [0044](0044-verify-parameters-on-screen-before-writing.md) | 「文書が先」の設定値は、実機の画面で項目と選択肢を確かめてから書く | 採用 | 2026-11-28 |
| [0045](0045-ssid-onda-transition-and-no-iot-isolation.md) | Trusted の SSID は WPA2/WPA3 の `Onda` 1 つにし、IoT の SSID では端末どうしを分離しない | 採用 | 2026-11-28 |
| [0046](0046-client-device-names-and-diagram-labels.md) | IoT の端末には役割と番号の名前を付け、構成図の端末のラベルを 4 行の決まりで書く | 採用（名前、Trusted と `cam01` の予約・DNS は適用済み。`tv01` の予約と DNS は、[ADR-0053](0053-tv-on-iot-with-acl-and-5ghz-ssid.md) で IoT に置くと決めたので、これから足す） | 2026-11-29 |
| [0047](0047-roadmap-split-by-kind.md) | ロードマップは、タスク・提案・構想に分け、タスクは GitHub Issues で管理する | 採用（未分類の受け皿は → 0048） | 2026-11-30 |
| [0048](0048-triage-issues-and-one-change-per-pr.md) | 思いつきは triage の Issue で受け、1 つの PR には 1 つの変更だけを入れる | 採用 | 2026-11-30 |
| [0049](0049-split-one-off-changes-from-runbooks.md) | 一度きりの変更作業は Runbook から分け、docs/operations/changes/ に置く | 採用 | 2026-11-30 |
| [0050](0050-switch-ports-by-role-profiles.md) | スイッチのポートの VLAN は、役割ごとのポートプロファイルで決める | 採用 | 2026-11-30 |
| [0051](0051-wifi-radio-for-single-ap.md) | Wi-Fi の無線は、AP 1 台に合わせて、チャネル幅を固定し、複数の AP 向けの機能を切る | 採用 | 2026-12-02 |
| [0052](0052-roadmap-priority-levels.md) | ロードマップの項目に、高・中・低の 3 段階の優先度を付ける | 採用 | 2026-12-02 |
| [0053](0053-tv-on-iot-with-acl-and-5ghz-ssid.md) | テレビ（`tv01`）は IoT に置き、端末への UDP を許可し、5GHz の IoT の SSID を足す | 採用（適用済み。ミラーリングは確認済み。有線だけの Mac には制約がある） | 2026-12-02 |
| [0054](0054-path-probe-with-mtr-exporter.md) | 外部宛先までの経路は mtr-exporter で測り、IP アドレスのラベルは取り込む前に外す | 採用（適用済み） | 2026-12-17 |

## 書き方

- ファイル名は `NNNN-<英語のタイトル>.md`。番号は連番で、再利用しない。
- 判断を変えるときは、古い ADR を書き換えず、新しい ADR を追加して古い方のステータスを「置き換え済み（→ NNNN）」にする。
- 日付が記録に残っていないものは「記録なし」とする。推測で書かない。
- 各 ADR は、背景・決定・理由・代替案・影響と再検討の条件を書く。構成や手順の詳細は書かず、該当する文書へリンクする。
