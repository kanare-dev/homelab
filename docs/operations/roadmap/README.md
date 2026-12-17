# roadmap

このホームラボの、これからのことを置く場所である。今の構成は `README.md` と `docs/architecture/` に書き、ここには、まだ決めていないこと、目指していること、見送ったことを書く。置き方は [ADR-0047](../../adr/0047-roadmap-split-by-kind.md) で決めた。

## 置き方

ロードマップに入れるものは、寿命と粒度で 3 種類に分け、置き場所を変える。その手前に、思いついただけで、まだ仕分けていないものの受け皿（未分類）を置く（[ADR-0048](../../adr/0048-triage-issues-and-one-change-per-pr.md)）。迷ったら、案の比較が要るかどうかで決める。案の比較が要らず、1 回の作業か 1 つの PR で終わるものはタスクにする。案の比較が要るものは提案にする。複数の提案やタスクを束ねる、長い期間の目標は構想にする。

| 種類 | 置き場所 | 書くこと | 終わったら |
| --- | --- | --- | --- |
| 未分類 | GitHub Issues（`triage` ラベル） | 思いついたこと。タイトル 1 行とメモ程度でよい | 仕分けて、タスク・提案・構想のどれかにするか、閉じる |
| タスク | [GitHub Issues](https://github.com/kanare-dev/homelab/issues)（`triage` なし） | 何をするかと、関係する提案・設計書へのリンク。本文は短くする | close する。閉じた Issue が、そのまま完了の記録になる |
| 提案 | `proposals/<名前>.md` | 目的、案と比較、リスク、未確認の点。冒頭に状態を書く | 採用したら、設計書と ADR に移し、ファイルは `archive/` に移す。見送ったら、状態を「見送り」にし、理由と再検討の条件を書いて残す |
| 構想 | `vision/<名前>.md` | 目的、目指す形、進める順序（Phase や段階）。細かい案は提案に分ける | すべて終わったら `archive/` に移す |

提案の冒頭には、`**状態:**` の行を置き、次のどれかを書く。サービスカタログの「状況」と同じ語を使う。

- 検討中: まだ決めていない。
- 採用: 決めて、設計書と ADR に移した。移したら、ファイルを `archive/` に移す。
- 見送り: 検討して、今は導入しないと決めた。理由と再検討の条件を書く。
- 廃止: 導入したあとに外した。理由と再検討の条件を書く。

`archive/` は、採用・完了した提案と構想の、検討の経緯を一時的に残す場所である。ADR や設計書から経緯へのリンクがあるうちは残し、リンクを ADR や設計書へ付け替えたら、ファイルを消す（最終的には空にする）。

ファイル名には番号を付けない。種類はフォルダで、状態はファイルの冒頭で表す。新しいファイルを足したら、下の一覧と `docs/README.md` を更新する。

検討中の案をここに書き、採用するまで設計書と ADR に書かない、という分け方は変わらない（[文書の運用](../../README.md#文書の運用)）。

## 進め方

1 つのテーマは、たいてい次の順に進む。まず、構想に「こうしたい」を書く。進めるうちに、どの方法にするかを決める必要が出てきたら、そのことを提案に分ける。提案を採用したら、決めたことを ADR と設計書に移し、提案のファイルは `archive/` に移す。決めたことを実際に行う作業は、Issue にして、PR の本文に `Closes #N` と書いて閉じる。実機を変える作業で手順書が要るときは、[変更作業](../changes/README.md)に手順書を書き、Issue と互いにリンクする。

構想に書く段階（Phase）ごとのチェックリストは、その段階に着手するときに Issue にする。まだ着手しない段階は、構想の中のチェックリストのままでよい。

### 思いつきの受け皿と仕分け

作業の途中で思いついたことは、`triage` ラベルを付けた Issue に書き留める。今の PR には入れない。git の外に書くので、作業中のブランチは汚れない。`triage` の Issue はタスクではなく、まだ仕分けていないメモである。Claude Code では、`/roadmap-add <やりたいこと>` を使うと、この README の基準で仕分けてから、Issue・提案・構想のどれかとして追加できる（`.claude/skills/roadmap-add/SKILL.md`）。

仕分けは、PR をマージしたときか、次の作業を始める前に行う。「すぐ作業に入れるか」で、次のどれかにする。

- すぐ作業に入れる: `triage` を外し、領域のラベルを付けて、タスクにする。
- 案の比較が要る: 提案のファイルにし、Issue は理由と提案へのリンクを書いて閉じる（not planned）。
- 長い期間の目標になる: 構想に書き足し、Issue は同じように閉じる。
- 要らない: 閉じる。

1 つの PR に、どこまで入れてよいかは、`CLAUDE.md` の「PR と main への直接 push」に書いた。

### 始め方と見分け方

どの段階から始めてもよい。やることが最初から決まっていれば、`triage` や構想・提案を通さずに、いきなりタスクの Issue にする。迷ったときは、「この Issue を見て、すぐ作業に入れるか」で決める。入れるなら Issue にし、どの方法にするかを先に考える必要があるなら提案にする。

提案の段階では、Issue を作らない。提案に、方法が決まり、手順や終わりの条件をそのまま Issue に書けるところまで中身が充実して、すぐ作業に取りかかれる状態になったら、そのときに Issue にする。まだ決めることが残っている間は、提案に書き足していき、「あとでやること」を先取りして Issue にしない。提案の中の 1 項目だけが先に固まったときは、その項目だけを Issue にしてよい。

購入を伴うものは、機種と予算を決めるまでは提案にする。買うと決めたら、購入・設置・設定を Issue にする。Phase がいくつもある大きなもの（ラック、GPU PC など）は構想にする。

### リンクとラベル

Issue と文書は、互いにリンクする。Issue の本文には、関係する提案・構想・設計書へのリンクを書く。構想と提案には、関係する Issue の番号（`#N`）を書く。提案を採用して Issue に分けたときは、提案の側に、その Issue の番号を書き足す。

タスクの Issue には、領域のラベルを 1 つ以上付ける。`triage` の Issue は、領域のラベルが分かれば付けるが、無くてもよい。

| ラベル | 領域 |
| --- | --- |
| `area:network` | ネットワーク（Omada、VLAN、DNS、Wi-Fi） |
| `area:infra` | Proxmox、VM、Terraform、Ansible、Docker |
| `area:monitoring` | 監視・アラート |
| `area:docs` | 設計書・手順書・ロードマップ |
| `area:home` | ホームオートメーションと家の機器 |
| `area:hardware` | 機器の購入・設置 |
| `triage` | 未分類の思いつき（タスクではない） |

完了の一覧は作らない。終わった作業は閉じた Issue で、決めたことは ADR で追う。

### 優先度

次に何をするかを選びやすくするために、タスク・提案・構想に、高・中・低の 3 段階の優先度を付ける（[ADR-0052](../../adr/0052-roadmap-priority-levels.md)）。タスクの Issue には `priority:high`・`priority:medium`・`priority:low` のラベルを 1 つ付け、提案と構想は、下の一覧の表の「優先度」の列に書く。`triage` の Issue には付けず、仕分けるときに付ける。見送り・廃止の提案は「—」にする。

| 優先度 | ラベル | 付けるもの |
| --- | --- | --- |
| 高 | `priority:high` | すぐ終わるもの、毎日の使い勝手がよくなるもの、運用者がすぐやってみたいもの、放置すると危ないもの（セキュリティ修正など） |
| 中 | `priority:medium` | 急がないが、いずれやるもの |
| 低 | `priority:low` | 購入を伴うもの、前提の作業が終わっていないもの |

購入を伴うものは、運用者がすぐやってみたいときを除いて、低にする。手元にある機器だけで試せるもの（購入済みのカメラで Frigate を試すなど）は、購入を伴うものに含めない。

優先度は、運用者の関心や状況で変わる。PR をマージしたときや、次の作業を選ぶときに見直し、変えたらラベルか表を直す。高の一覧は、`gh issue list --label priority:high` と、下の表で「高」の行を見ればわかる。

## 構想

| 文書 | 状態 | 優先度 | 内容 |
| --- | --- | --- | --- |
| [Omada 導入・VLAN 化](vision/omada-vlan.md) | 進行中（段階 1〜4 は完了。残りは未決事項） | 高 | ER605・SG2210P・AP（EAP653）と VLAN の段階、チェック項目 |
| [OPNsense 導入](vision/opnsense.md) | 未着手 | 低 | 補助的な役割での検証から ER605 の後継へ。購入基準、Phase 1〜3 |
| [GPU 搭載ゲーミング PC 兼ホームサーバー](vision/gpu-pc.md) | 未着手 | 低 | 目的、構成、Phase 1〜6 |
| [ネットワーク通信の収集・可視化](vision/network-traffic-analysis.md) | 未着手 | 低 | 要件、Wi-Fi 端末の取得位置、Phase 1〜4 |
| [DMZ と外部公開](vision/dmz.md) | 未着手 | 中 | DMZ の VLAN、ハニーポット（Cowrie）、公開用 Web サーバー、外部公開の経路、Phase 1〜5 |
| [ラックの導入と 3D プリントのマウント](vision/rack.md) | 未着手 | 低 | 10 インチラックに M70q・ER605・SG2210P を載せる。マウントの調達、パッチパネル、移設、Phase 1〜5 |
| [Proxmox のクラスタ化と HA](vision/proxmox-cluster-ha.md) | 未着手 | 低 | 3 台のクラスタ、ストレージとバックアップの分離、HA。段階 (1)〜(5) |
| [ドキュメント体系の整理](vision/docs-reorganization.md) | 一部が進行中 | 中 | テンプレート、古い文書の整理、パラメーターシート、運用ルールの一本化 |
| [インターネット経路の監視と障害区間の分析](vision/internet-path-analysis.md) | 進行中（Phase 1 完了） | 高 | 外部宛先までの経路をホップごとに測り、遅延とロスを Grafana で見る。ASN の情報、不調のときの詳細な計測、障害区間の推定。Phase 1〜5 |
| [Label as Code（ホームラボの物理資産のラベル）](vision/label-as-code.md) | 未着手 | 高 | PT-P710BT で、機器・ケーブル・収納のラベルを、データとデザインをコードで管理して作る。Phase 0〜5 |

## 提案

| 文書 | 状態 | 優先度 | 内容 |
| --- | --- | --- | --- |
| [構成レビューの改善案](proposals/design-review-ideas.md) | 検討中 | 中 | 構成図のレビューから、取り入れられそうな改善案（通信許可マトリクス、管理アクセスの制限など） |
| [syslog によるネットワーク機器のログ収集](proposals/syslog-collection.md) | 検討中 | 中 | ER605・SG2210P などのログを `vm-monitoring` に集める。案 A（rsyslog）、B-1（Alloy + Loki）、B-2（Fluent Bit + Loki） |
| [Omada Cloud](proposals/omada-cloud.md) | 検討中 | 中 | クラウドアクセスを使い続けるか、無効にするか |
| [Cloudflare Tunnel と Split-Horizon DNS](proposals/cloudflare-tunnel.md) | 見送り | — | 他の人と共有したいニーズが出るまで着手しない |
| [vm-infra の役割を分ける](proposals/vm-infra-split.md) | 検討中 | 中 | DNS・リバースプロキシを LXC にし、Tailscale を分ける。移行の順序と戻し方 |
| [Tailscale の ACL と exit node](proposals/tailscale-acl-exit-node.md) | 検討中 | 中 | 使い方の記録（#105）、ポリシーの絞り方、exit node |
| [Omada コントローラーを Proxmox の外に移す](proposals/omada-controller-off-proxmox.md) | 検討中 | 低 | 別のハードを買ったときに検討する |
| [apply のあとに ubuntu がロックされないようにする](proposals/cloud-init-ubuntu-lock.md) | 検討中 | 中 | 案 A（cloud-init の設定）、B（`cicustom`）、C（今のまま） |
| [取り直せないデータを VM の外へバックアップする](proposals/offsite-backup.md) | 検討中 | 高 | restic と S3。Omada のバックアップの保存先 |
| [更新の方針と、自動更新の範囲](proposals/update-policy.md) | 検討中 | 中 | OS、コンテナ、PVE、ファームウェアを、どの基準で更新するか。案 A（きっかけで上げる）、B（月に 1 回）。OS のセキュリティ更新の自動化、Renovate か Dependabot か |
| [vm-omada のプロセス別のメモリ](proposals/omada-process-memory.md) | 検討中 | 低 | 案 A（cAdvisor）、B（process-exporter）、C（入れない） |
| [ホップの逆引き DNS と ASN の取得元](proposals/hop-asn-source.md) | 検討中 | 高 | Team Cymru（DNS）、RIPEstat（API）、手元のデータベースの比較。ホップの IP の取り方、結果の持ち方 |
| [回線断のときの経路を自動で記録する](proposals/outage-route-capture.md) | 検討中 | 中 | きっかけ（アラート、定期実行、常時）、`traceroute` か `mtr` か、保存先と期間 |
| [回線の瞬断で UnboundProbeFailing を鳴らさない](proposals/unbound-alert-on-outage.md) | 見送り | — | 今は変えない。再検討の条件つき |
| [実機と文書・構成図のずれを見つける](proposals/drift-detection.md) | 検討中 | 中 | 設定値と構成図の差分の検査。Omada の設定のコード化 |
| [Authentik による SSO](proposals/authentik-sso.md) | 検討中 | 中 | ADR-0008（Authelia を見送り）の条件が変わったか、学習として試すか |
| [サーバーへのアクセス手段（Teleport・Termix）](proposals/infra-access.md) | 検討中 | 中 | 案 A（Teleport）、B（Termix）、C（今のまま、または Tailscale SSH）。目的、置き場所、鍵の扱い |
| [k3s のクラスタと GitOps](proposals/k3s-cluster.md) | 検討中 | 中 | 学習用クラスタと Argo CD |
| [DNS を冗長化する](proposals/dns-redundancy.md) | 検討中 | 中 | 2 台目の AdGuard と、ADR-0024 の見直し |
| [NAS（USB SSD で試す）](proposals/nas-usb-ssd.md) | 検討中 | 高 | 1 段階目。持っている 1TB の USB SSD を、ホストでマウントし、LXC の Samba で配る実験 |
| [NAS（将来の TrueNAS 専用機）](proposals/nas.md) | 検討中 | 低 | 2 段階目。数か月〜数年後に、専用機を買う。候補は UGREEN DXP4800 Plus など |
| [IP カメラと Frigate](proposals/frigate.md) | 検討中 | 高 | 録画の方針、置き場所、物体検知、カメラへの通信の許可 |
| [Home Assistant の機器の検出と VLAN](proposals/home-assistant-discovery.md) | 検討中 | 中 | 案 A（mDNS の中継）、B（Home Assistant を IoT か Trusted に置く） |
| [有線ポートの端末から、IoT のテレビを mDNS で発見する](proposals/wired-mdns-discovery.md) | 検討中 | 中 | 案 A（Omada の設定で有線側にも中継）、B（avahi などのリフレクター）、C（今のまま Wi-Fi をオンにする） |
| [UPS と自動シャットダウン](proposals/ups.md) | 検討中 | 低 | 機種、予算、繋ぐ機器、シャットダウンの仕組み（NUT など） |
| [CO2 濃度の監視](proposals/co2-monitoring.md) | 検討中 | 低 | センサーの機種としきい値 |
| [ネットワーク対応の三色灯でアラートを知らせる](proposals/signal-tower.md) | 検討中 | 低 | 案 A（警子ちゃん）、B（PATLITE の LAN 対応品）、C（USB 接続）、D（ESP32 で自作）。Alertmanager との連携、点灯のルール、置く VLAN |
| [加湿器を遠隔・自動で動かす](proposals/remote-humidifier.md) | 検討中 | 低 | 案 A（スマートプラグ）、B（SwitchBot の赤外線）、C（Wi-Fi 対応の機種）。Home Assistant の自動化と湿度のアラート |
| [ホストのラベルの書き方](proposals/label-format.md) | 検討中 | 高 | 書く内容、テープ幅、貼る場所と対象。5 台に貼って試した |
| [ケーブルタグの規約](proposals/cable-tags.md) | 検討中 | 高 | タグに書く内容と書式、タグの種類、パッチパネルとの関係 |
| [ケーブルの色の規約](proposals/cable-colors.md) | 検討中 | 低 | 案 A（今の色に役割を割り当てる）、B（色付きのブーツ・タグ）、C（買い替えのときにそろえる） |
| [Cisco の IP 電話と自宅の内線](proposals/ip-phone.md) | 検討中 | 低 | MPP（3PCC）版の機種、Asterisk・FreePBX、Voice VLAN、PoE の予算 |
| [メディアサーバー](proposals/media-server.md) | 検討中 | 中 | Jellyfin、Plex、Emby のどれにするか。置き場所とメディアの置き場所 |
| [テレビを統合する](proposals/tv-integration.md) | 検討中 | 低 | まず、テレビで Grafana のプレイリストを見る（案 A: Mac からキャスト、B: テレビのブラウザ、C: HA 経由）。ほかは、まだ決まっていない |
| [ゲスト Wi-Fi のキャプティブポータルと QR コード](proposals/guest-wifi-portal.md) | 検討中 | 中 | 案 A（PSK と QR コードだけ）、B（PSK と認証なしのポータル）、C（オープンとパスワード・バウチャー）。QR コードを公開しない作り方 |
| [Wi-Fi のヒートマップ](proposals/wifi-heatmap.md) | 検討中 | 中 | 案 A（Omada のマップで予測）、B（NetSpot などで実測）、C（両方）。間取りの画像の置き場所 |
| [uptime-kuma](proposals/uptime-kuma.md) | 見送り | — | 外形監視とステータスページ |
| [Loki + Grafana Alloy](proposals/loki-alloy.md) | 見送り | — | 全ホストの journald と Docker のログの収集 |
| [回線速度の定期測定（Speedtest）](proposals/speedtest.md) | 見送り | — | 回線の速度の定期測定 |
| [社用 PC を Guests に入れる](proposals/work-pc-guests.md) | 見送り | — | ドックを共有する有線のまま分ける方法（案 X・Y・Z・D）と、見送る理由、再検討の条件 |
| [ラベルプリンター（PT-P710BT）を動かすツール](proposals/label-printing-tools.md) | 検討中 | 中 | ptouch-print、Python の ptouch などの調査。Mac での USB 印刷は未確認 |
| [ラベルのデータの置き方と、ID の付け方](proposals/label-data-model.md) | 検討中 | 中 | 既存の情報から作る、公開と非公開のデータを分ける、ID と QR コードの中身 |
| [ラベルの印刷サービスと Claude Code の連携](proposals/label-print-service.md) | 検討中 | 低 | Mac から始める。USB パススルーと自動電源オフの問題。API と MCP |
| [Glances](proposals/glances.md) | 見送り | — | Homepage での VM ごとのバー表示 |
| [Scanopy](proposals/scanopy.md) | 廃止 | — | ネットワークの探索とトポロジー図の自動作成 |
| [AdGuard Home の exporter の他の候補](proposals/adguard-exporter-alternatives.md) | 見送り | — | 採用しなかった exporter と、再検討の条件 |
| [Omada の exporter の他の候補](proposals/omada-exporter-alternatives.md) | 見送り | — | 採用しなかった exporter と、再検討の条件 |
| [方針のない候補](proposals/minor-candidates.md) | 見送り | — | 理由や設計を詰めていない小さな候補（telegraf、Portainer、Packer など） |
| [Debian（VM の OS）](proposals/debian-for-vms.md) | 見送り | — | VM の OS を Ubuntu から Debian に替える |

## 過去の記録（archive）

| 文書 | 内容 |
| --- | --- |
| [完了済みの項目](archive/completed.md) | 2026-11-30 までに完了した項目の一覧。これ以降の完了は、閉じた Issue と ADR で追う |
| [経路の計測に使う道具を選ぶ](archive/path-probe-tool.md) | `mtr-exporter` を採用した比較と確認の記録（[ADR-0054](../../adr/0054-path-probe-with-mtr-exporter.md)） |
| [ER605・SG2210P の移行計画](archive/er605-sg2210p-migration-plan.md) | Omada・VLAN 化の段階 1〜3 の具体的な計画と記録 |
| [to-be の IP 割り当てと DHCP の見直し](archive/ip-address-and-dhcp-review.md) | 採用済み（[ADR-0025](../../adr/0025-address-octets-by-role.md)〜[ADR-0027](../../adr/0027-servers-octet-bands-and-emergency-dns.md)）。検討の経緯と選択肢 |
| [管理系の VLAN10 化（段階 3b）](archive/management-vlan10.md) | 実施済み（2026-11-19。[ADR-0028](../../adr/0028-defer-management-vlan10.md)、[ADR-0031](../../adr/0031-stage3b-devices-before-controller.md)、[ADR-0032](../../adr/0032-merge-default-network-into-management-vlan10.md)）。前提、試験と本番の記録 |
| [テレビ（tv01）の置き場所](archive/tv-placement.md) | 採用（2026-12-02。案 B と B-2。[ADR-0053](../../adr/0053-tv-on-iot-with-acl-and-5ghz-ssid.md)）。ミラーリングの通信を調べた経緯 |
| [スイッチのポートプロファイル](archive/switch-port-profiles.md) | 採用（[ADR-0050](../../adr/0050-switch-ports-by-role-profiles.md)）。検討の経緯と、画面で確かめたこと |
| [ホストの名前と DNS のレコード](archive/host-names-and-dns-records.md) | 採用・適用済み（[ADR-0035](../../adr/0035-network-device-names-by-role.md)、[ADR-0036](../../adr/0036-a-record-for-every-fixed-ip-host.md)）。検討の経緯 |
