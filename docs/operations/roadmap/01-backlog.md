# 未着手の項目

この文書には、[ロードマップ](README.md)の項目のうち、まだ着手していないものを、領域ごとに載せる。大型の計画は、別の文書にある。

## ネットワーク・DNS

- 方針: 自分だけが使うアクセスは、Tailscale だけで完結させる（[ADR 0005](../../adr/0005-tailscale-only-remote-access.md)）。Cloudflare Tunnel で外部に公開するのは、Tailscale を入れていない他の人と共有したいという具体的なニーズが出たサービスに限る。そのニーズが出るまでは、Cloudflare Tunnel と Split-Horizon DNS には着手しない。
- [ ] **検討中**: Omada Cloud（クラウドアクセス）を使い続けるか、無効にするか。2026-11-03 から、便利そうなので当面は有効にして試している。最終的に無効にするかもしれない。判断の材料は、使い勝手と、リスク（Tailscale と Caddy を通らず、TP-Link ID の認証だけで、コントローラーの管理画面に外から入れる経路が増える。[第5章 ネットワーク](../../architecture/hld/05-network.md#管理画面への外部到達リスクを受け入れる)）。決めたら ADR に残し、無効にするときは、[外部サービスの表](../../architecture/hld/05-network.md#外部サービスへの依存)・[構成図](../../diagrams/as-is-diagram/make-as-is-diagram.py)・[システム構成・環境](../../architecture/hld/01-system.md)の Omada Cloud と、「外から入る経路は Tailscale だけ」の例外の記述（`03-network.md`、`05-security.md`、`01-overview.md`）を消す
- [x] Wi-Fi の SSID の名前を `Onda` と `Onda-Forte` に変える（**2026-11-03 に実施**。移行の前に、運用者が変えた。[第5章 ネットワーク](../../architecture/hld/05-network.md)に記録）。SwitchBot Hub 2 は繋ぎ直し済み（`Onda` に接続）。WPA3 の名前は `Onda-Forte` で設定済み。残り: テレビと仕事用 PC は、運用者が気づいたときに繋ぎ直す（段階 1 の確認の前に、繋ぎ直しておく）。Buffalo 本体のバックアップの取り直しは、運用者が行う。理由は、名前が長くて打ち込みにくいこと、飽きたこと、もう少し homelab らしい名前にしたいこと。**あわせて、バンドステアリング Lite（2.4GHz と 5GHz で共通の SSID にする Buffalo の機能）を使いたい**。調べた範囲では、Lite は信号の強さだけで帯域を切り替え、ルーター全体の設定で、端末ごとには指定できず、既定は無効。使うには共通の SSID を設定する。**共通 SSID の名前を自由に決められるかは未確認**（第三者の記事では `Buffalo-XXXX` と `Buffalo-XXXX-WPA3` という名前になる。このリポジトリの設定の記録にも、共通 SSID は MAC アドレス由来の既定名とある）。AP モードで使えるか、WPA2 と WPA3 の組み合わせがどうなるかも未確認。Buffalo の画面で、バンドステアリング Lite の項目に、名前の入力欄があるかを見る。今の `Ceci n'est pas un Wi-Fi [2.4]` / `[5]` / `[2.4+]` / `[5+]` の 4 つは、WPA2 の 2 つも残す（[第5章 ネットワーク](../../architecture/hld/05-network.md)）。時期は、**移行（段階 1〜3）が落ち着いてから**。移行の最中に変えると、不具合の原因が、ネットワークの変更なのか、SSID の変更なのか、切り分けられなくなる。変えると、全端末が繋ぎ直しになる。SwitchBot Hub は、Wi-Fi の設定をアプリでやり直す必要がある可能性が高い（未確認）。段階 4 で Omada の AP を入れるときは、VLAN ごとの SSID（Trusted / IoT / Guest）を作り直すので、**そこで使う名前を今のうちに決めて、Buffalo に先に付けておけば、端末は 1 回の繋ぎ直しで済む**（AP を替えても、SSID とパスワードが同じなら、端末は設定を変えずに繋がる）。名前の案は、Trusted は今の名前の系統、IoT と Guest は空白や記号のない ASCII（IoT は 2.4GHz のみ）。
- [x] Servers・Lab の VM が、内部の名前（`*.lab.kanare.dev`）を引けないのは、**既定の設計**（2026-11-17 に確認。[ADR-0007](../../adr/0007-vm-host-dns-is-router.md)）。VM のホスト DNS はルーター（Terraform の `nameserver`。段階 3 で `10.77.20.1`、`10.77.40.1`）にし、AdGuard が要るコンテナだけ、`docker-compose.yml` の `dns:` で `10.77.20.10` を指定している（`homepage`、`n8n`、`freshrss`、`monitoring`）。段階 3 の手順 7 で、`vm-monitoring` から `getent hosts omada.lab.kanare.dev` が何も返さないことに気づいたが、ADR-0007 のとおりの動き。外形監視（blackbox）のアラートは、コンテナの `dns:` のおかげで、正常に動いている。新しく困る場面が出たら、そのとき見直す（案: ER605 の DNS プロキシで `lab.kanare.dev` を `vm-infra` に転送する。Omada の画面で設定できるかは未確認）。
- Omada 導入・VLAN 化と OPNsense 導入は、それぞれ大型計画として扱う（下の「大型計画」）

## インフラ・IaC・運用

- [x] `docs/architecture/lld/` の文書を、役割ごとにフォルダ分けした（**2026-11-06 に実施**。`network/`、`platform/`、`apps/`、`dev/`。番号は外した。機器の設定値は、機器ごとの文書に移した（その後、`lld/network/` と `lld/platform/` の文書に統合した）。[lld/README.md](../../architecture/lld/README.md)、[hardware/README.md](../../architecture/lld/hardware/README.md)）
- [ ] **検討中**: `vm-infra` の役割を分ける。DNS、リバースプロキシ、Tailscale を、別々に置き、**DNS とリバースプロキシは LXC にする**（2026-11-20、運用者がやりたいことを決めた。**設計は未決定**。次の作業の候補）。
  - 今の構成: `vm-infra`（`10.77.20.10`、Servers）の 1 台に、DNS（AdGuard Home、Unbound、CoreDNS）、リバースプロキシ（Caddy、[ADR 0019](../../adr/0019-caddy-reverse-proxy.md)）、Tailscale（サブネットルーター）が同居している（[構成図](../../architecture/hld/01-system.md)）。
  - やりたいこと: (1) DNS、リバースプロキシ、Tailscale を、別々の置き場所に分ける。(2) DNS とリバースプロキシは、VM でなく LXC にする。
  - 動機（運用者）: (1) 構成を綺麗にする。(2) LXC にすることで、リソースを節約できるかもしれない。**節約は小さい見込み**: `vm-infra` は、1.5GB の割り当てのうち約 0.5GB を使っている（2026-11-20）。LXC は、ホストのカーネルを共有するので、VM ごとの OS のぶんは減るが、ホストは 24GB で余裕があり、効くのは数百 MB 程度。主な利点は、構成の分かりやすさと、起動の速さ。
  - Tailscale（2026-11-20 の見立て。**未決定**）: 今は、サブネットルーターとして使っている（`10.77.20.0/24` と `10.77.40.0/24` を広告。外出先から、Servers・Lab の VM に IP で入る）。置き場所は、**小さな VM** を推す。理由: 外（tailnet）からの入口なので、ホストのカーネルを共有しない VM のほうが、境界がはっきりする。LXC では、`/dev/net/tun` の受け渡しと設定（特権・cgroup）が要る。LXC にもできる（資源は、さらに軽い）。どちらにするかは、DNS・プロキシの LXC を試したあとで決めてもよい。なお、Mac は、家でも、Servers・Lab を Tailscale の経路（`utun`）で引く（2026-11-20 の観測）。**ER605 の ACL を通らない**ので、ACL を絞るときの試験は、Tailscale を切って行う。
  - Tailscale の使い方（2026-11-20 の見立て。**未決定**）: 今は、外出先からのリモートアクセスだけで、`vm-infra` が subnet router（`10.77.20.0/24` と `10.77.40.0/24` を広告）。exit node は使っていない。ACL は既定のまま（全許可）。ポリシーは、2026-11-27 から `tailscale/policy.hujson` を GitOps で適用している（ADR-0040）。
    - **subnet router は続ける。** VM に Tailscale を入れずに済む。
    - **使い方を記録中（2026-11-28〜。1〜2 週間の予定）**: 運用者が、どの端末からどこを使っているかを意識していないため、`vm-infra` で Tailscale 経由の新しい接続を数え、その結果でポリシーを決める（[DNS 構成](../../architecture/lld/network/dns.md#tailscale-との連携)、`tools/tailscale-usage.py`）。ポリシーを決めたら、記録をやめる。
    - **Tailscale 側の ACL を絞る。** subnet router の SNAT で、Servers の VM からは、送信元がすべて `vm-infra` に見えるので、ER605 の ACL では、端末ごとに区別できない。タグ（`tag:subnet-router` など）と ACL で、「どの端末が、どこの、どのポートに入れるか」を、Tailscale 側で絞る（例: iPhone は `vm-apps` の 443 だけ、Mac は全部）。ER605 の ACL を絞る日（[ADR-0029](../../adr/0029-stage3-acl-allow-all-then-tighten.md)）とそろえて行う。
    - **exit node は、試す価値がある。** 利点: 公共 Wi-Fi で、通信を全部、家まで暗号化して運べる。外出先の DNS を、家の AdGuard に向けて、広告ブロックが外でも効く。海外から、日本の IP で出られる。引っ越し先が CGNAT でも使える。注意: 家の上り回線（建物の共用回線、二重 NAT。**上り速度は未測定**）と遅延が、外出先の速度になる。exit node の機器は、任意の通信を中継するので、**LAN に入れない形**（専用のノードで、VLAN と ACL により、インターネットへだけ出られる。LAN への通信は拒否）にする。管理画面で、exit node の承認が要る。
    - **置き場所の案**: `vm-infra` から分けた、専用の小さな VM に、subnet router と exit node の両方を持たせる（上の「Tailscale の置き場所」）。役割が増えるので、先に ACL を絞っておく。
    - ER605 の ACL の試験は、Tailscale を切って行う（Mac は、家でも、Servers・Lab を Tailscale の経路で引くため）。
  - LXC の管理（2026-11-20 の見立て。**未検証**）: Terraform は、今のプロバイダー（`telmate/proxmox`）に、LXC のリソース（`proxmox_lxc`）がある。ただし、VM のモジュール（`modules/vm`）とは別に、LXC のモジュールを作る（テンプレートの取得、`nesting` などの機能、VLAN タグ、IP）。Ansible は、LXC に SSH で入れば、VM と同じに扱える。注意: 今の AdGuard・Unbound・Caddy は Docker で動いている。LXC の中で Docker を動かすのは、Proxmox が勧めていないので、**パッケージで直接入れる形に、Ansible のロールを書き直す**のが素直（CoreDNS はバイナリ）。
  - 決めること（未決）: Tailscale の置き場所（上）。LXC の VLAN と IP（[IP の規則](../../adr/0025-address-octets-by-role.md)、VMID の規則 [ADR-0026](../../adr/0026-vmid-from-vlan-and-octet.md)）。移行の順序と戻し方（DNS が止まると、`*.lab.kanare.dev` と、Tailscale 経由の入口が止まる）。
  - VMID: 分割で作る LXC は、最初から新しい VMID の規則（`VLAN ID × 100 + 第 4 オクテット`。[ADR-0026](../../adr/0026-vmid-from-vlan-and-octet.md)）で作れる（付け替えが要らない）。今の `vm-infra`（VMID 111。付け替えると 2010）は、LXC に置き換わって、なくなる。VMID の付け替え（下の別の項目）の対象が、1 台減る。
  - 順序（運用者の考え、2026-11-20）: **ACL を絞ってから**行う。ACL の許可元・許可先が、役割ごとの IP（[ADR-0025](../../adr/0025-address-octets-by-role.md)）で書ければ、あとで置き場所を変えても、IP を引き継げば、ACL を直さずに済む（DNS・プロキシの新しい LXC に、今の `10.77.20.10` を引き継ぐか、新しい IP にして ACL を直すかは、そのとき決める）。
  - 採用を決めたら、設計書（[システム構成・環境](../../architecture/hld/01-system.md)、[DNS](../../architecture/lld/network/dns.md)）と ADR に移す。
- [ ] **検討中**: Omada コントローラー（`vm-omada`）を、Proxmox の外（別のハード）に移す（2026-11-08、運用者の考え。別のハードを買ったときに検討する）。理由: コントローラーが、管理する機器（SG2210P）の先の Proxmox の上にあるので、Proxmox が LAN から消えると、コントローラーも消え、スイッチの設定を直せない（[INC-2026-11-08](../incidents/2026-11-08-sg2210p-native-vlan-overwrite.md)）。当面は、IP（`https://192.168.11.12:8043`）でのアクセスと、ER605 の LAN ポートへの直結の切り戻し（[障害時切り分け](../runbooks/11-troubleshooting.md#proxmox-ホストと全-vm-にlan-から届かない)）で補う。
- [ ] **検討中**: `terraform apply` で cloud-init の設定が変わっても、`ubuntu` が再びロックされないようにする（2026-11-24、運用者が根本対処を求めた。**未検証**）。
  - 困りごと: `ipconfig0`、`nameserver`、`sshkeys` を変える `terraform apply` のあとに、cloud-init が再実行されて、全 VM の `ubuntu` がロックされた（`passwd -S` が `L`、`/etc/shadow` の先頭が `!$6`）。コンソールでパスワードを入れても入れなくなる。今は、`common` ロールの `password_lock: false` で、`site.yml` を流すたびに外している。apply のあとに `site.yml` を流し忘れると、気づかないまま残る（[手順](../runbooks/15-terraform-apply-restart.md#apply-のあとに-ubuntu-がロックされる)、[ADR-0013](../../adr/0013-vm-console-password.md)）。
  - 案 A（運用者に勧めた案）: `common` ロールで、各 VM に `/etc/cloud/cloud.cfg.d/99-ubuntu-unlock.cfg` を置く。中身は `system_info: default_user: lock_passwd: false`。cloud-init が再実行されても、`ubuntu` をロックしなくなる。Terraform の構成は変わらない。**未確認**: cloud-init のバージョンによる動作の差。確かめるには、停止中で影響の小さい `vm-dev` にファイルを置き、cloud-init の設定を 1 つ変えて `terraform apply` し、`passwd -S` が `P` のままかを見る。
  - 案 B: Terraform の `cicustom` で user-data を渡す。cloud-init の定義が Git の中で完結する。ただし、Proxmox が自動で作る `ciuser` と `sshkeys` が使われなくなり、user-data を全部自分で書く必要がある。スニペットを pve に置く仕組み（Ansible の `proxmox` ロール）も足すので、変更が大きい。
  - 案 C: 今のまま。apply のあとに `site.yml` を流す手順に頼る。追加の作業はないが、流し忘れが起きる。
  - 採用を決めたら、手順書の該当の節と ADR-0013 の「影響」を書き換え、案 A なら `common` ロールにタスクを足す。
- [x] Proxmox ホスト（`pve01`）の DNS と NTP を、設計に合わせる（**2026-11-26 に実施**。DNS は `10.77.10.1`、NTP は `ntp_servers`。[Proxmox ホスト](../../architecture/lld/platform/proxmox-host.md)の変更履歴）。2026-11-26 に、ACL の許可表の見直しで見つけた。運用者が方針に同意した。今の DNS は、建物の共用ルーター（`172.22.0.1`）を直接引いており、「WAN 側は設計から切り離す」方針（[第5章 ネットワーク](../../architecture/hld/05-network.md#wan-側は設計から切り離す)）に反する。引っ越しなどで上流が変わると、`pve01` だけ名前が引けなくなる。NTP は、Debian の既定（`2.debian.pool.ntp.org`）のままで、`ntp_servers`（`ntp.nict.jp`、`time.google.com`）が配られていない（`pve01` は `common` ロールの対象外）。直し方: DNS は、`vm-omada` と同じルーター（`10.77.10.1`）にする（`vm-infra` にすると、ホストが自分の上の VM に頼る循環になる）。NTP は、chrony の `sources.d` に `ntp_servers` を書く。どちらも、Ansible の `proxmox` ロールで管理する。直したら、[Proxmox ホスト](../../architecture/lld/platform/proxmox-host.md)の設定値と変更履歴を更新する。ACL を絞る日の前後どちらでもよい（どちらの通信も ACL の対象外）
- [ ] 学習用に Traefik を `vm-apps` 上で試す。既存の入口（`vm-infra` の Caddy、[ADR 0019](../../adr/0019-caddy-reverse-proxy.md)）は置き換えず、`vm-apps` のコンテナ向けの別の入口として並べる。Docker ラベルによる自動検出、ダッシュボード、ミドルウェアを触るのが目的。Caddy を置き換えるかは、試したあとに新しい ADR で判断する
- [ ] **検討中**: 取り直せないデータを、restic で暗号化して Amazon S3 に送る（2026-11-26、運用者の考え。**採用は未決定**。料金を見て決める）。ハイブリッドクラウドを試したいという目的もある。
  - 案: VM 全体（`vzdump`）ではなく、VM の中にしか無いデータだけを送る。対象は、Omada コントローラーのバックアップ、Home Assistant の `.storage/`、n8n の `/opt/n8n/data` などで、[バックアップの状況](../../architecture/hld/02-reliability.md#バックアップの状況)の表で「なし」になっている行から選ぶ。合計は 1GB 未満の見込み（未確認）。ホストを失ったら、Terraform と Ansible で VM を作り直してから、このデータを戻す。
  - アップグレードの巻き戻しには、作業の直前に、ホストの `local`（空き約 48GiB。2026-11-26）へ `vzdump` を取る案がある。thin pool の使用量は約 55GiB（2026-11-26）で、zstd で圧縮すると 20〜35GB ほどになる見込み（未検証）。クラウドから 30GB を戻すと時間がかかるので、巻き戻しは手元のコピーで行う。
  - 料金の見立て（**未確認**。東京リージョンの単価は、[AWS の料金表](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/ap-northeast-1/index.csv)で確かめる）: 1GB 未満なら、どのストレージクラスでも月に数円で済む。仮に VM 全体を 60GB 置くと、S3 Standard で月 $1.5 前後、Standard-IA で $0.8 前後になる。Glacier Deep Archive は安いが、取り出しに最大 12 時間かかり、最低 180 日分の料金がかかるので、巻き戻しには向かない。比べる相手は Cloudflare R2（10GB まで無料、取り出しの転送料が無料）と Backblaze B2（単価が最も安い）である。S3 を選ぶ理由は、料金の差が小さく、IAM、ライフサイクル、Terraform の AWS プロバイダーを学べることにある。
  - 決めること: 暗号化の鍵（restic のリポジトリのパスワード）を SOPS に置き、台帳と iCloud Keychain にも残すこと。AWS のリソース（バケット、IAM ユーザーと最小の権限、ライフサイクル）を Terraform で管理するか（`terraform/aws/` を作る案）。restic をどこで動かすか（各 VM か、ホストか）と、実行の間隔。送り終わったかを監視する方法。費用の上限（AWS Budgets のアラート）。
  - 採用を決めたら、[ADR 0001](../../adr/0001-no-vm-backup.md) を置き換える ADR を書き、[災害対策](../../architecture/hld/02-reliability.md)と[サービスカタログ](../../homelab-service-catalog.md)を更新する。下の Omada のバックアップの保存先の項目も、これで決まる。
- [ ] VM の OS を Ubuntu 26.04 LTS に移行する（[ADR 0021](../../adr/0021-ubuntu-lts-for-vms.md)）。新しい cloud image で `ubuntu-cloud`（VMID 9000）を作り直し、まず `vm-dev` で Ansible が通るか確認してから、VM を 1 台ずつ作り直す。その場更新はしない。24.04 のサポートは 2029 年 4 月までなので急がない。**検討中**: VM のバックアップの仕組みを作ってから移行する（2026-11-26、運用者の考え。**採用は未決定**）。作り直すと、Home Assistant の `.storage/`、n8n の認証情報、Omada コントローラーの設定など、VM の中にしか無いデータが消える（[バックアップの状況](../../architecture/hld/02-reliability.md#バックアップの状況)）。順番の案は、上の「restic で S3 に送る」項目でバックアップを作って復元を確かめ、そのあとで移行する。バックアップがあれば、データを持つ VM はその場更新で上げることも選べる（ADR 0021 の再検討の条件）
- [ ] VM の VMID を、新しい規則（`VLAN ID × 100 + 第 4 オクテット`。[ADR-0026](../../adr/0026-vmid-from-vlan-and-octet.md)）に付け替える。段階 3 の後、VM を作り直すとき（上の Ubuntu LTS の入れ替えなど）に行う。状態を持たない VM（`vm-dev`）で先に手順を試す。データを持つ VM は、`qm clone` で複製して Terraform の state を付け替える案がある（未検証）。付け替えるたびに、`terraform.tfvars`、[Runbook 01](../runbooks/01-vm-startup-shutdown.md) の VMID、[IP アドレス一覧](../../architecture/lld/network/ip-addresses.md)、`vm-omada` と `vm-code` の文書の VMID を直す
- [ ] PVE ホストを 9.1 → 9.2 に更新する。保留 248 パッケージ（セキュリティ修正 61 件）が溜まっている。QEMU 10 → 11 とカーネル更新で、全 VM の停止を伴う再起動が要る。見送りの理由と再検討の条件は[障害記録 §4.3](../incidents/2026-10-22-pve-webui-broken-by-ansible-patch.md)。バックアップ（`vzdump`）を先に入れる順番が望ましい
- [x] thin pool の過剰割当を解消した（`LvmThinPoolOverprovisioned`。**2026-11-05 に実施**）。`vm-omada`（20G）を足した 2026-11-03 に、割当の合計が 243.5G、pool（155.6G）に対する比率が 1.57 になり、しきい値 1.5 を超えていた。(1) `vm-dev` のディスクを 30G → 10G にした（Terraform は縮小できないので、`terraform apply -replace='module.vm["vm-dev"].proxmox_vm_qemu.vm'` で作り直し、`ansible-playbook playbooks/site.yml --limit vm-dev` で再構成した。残すデータは無かった）。(2) `vm-windows`（60G、VMID 130）を削除した。vzdump を 1 回取ったが、復元しない方針にして 2026-11-06 に消した（必要になったら ISO から作り直す。手順は[バックアップの手順](../runbooks/06-backup-restore.md#vm-windows-の削除と作り直し2026-11-05)）。結果は、割当の合計 163.5G、比率は約 1.05、pool の使用率は 54.5% → 33.7%。メモリも、`vm-windows` を起動すると 24GB を超える状態が解消した。しきい値は、1.6 が INC-2026-10-22 の障害時の値なので、上げていない。作り直すと 60G の割当が戻り、比率は約 1.5 になるので、`vm-dev` を縮めるなど、割当を空けてから作る
- [ ] **検討中**: ER605・SG2210P の設定（VLAN、DHCP、ACL、ポートの割り当て）をコード化できるか（2026-11-03、運用者の疑問）。調べた範囲では、(1) Omada コントローラーに **Open API**（REST。OAuth のクライアント認証。設定は Global view > Settings > Platform Integration > Open API）がある。(2) **公式の Terraform プロバイダーはない**（TP-Link の担当者は、その方法をサポートしないと回答している）。(3) コミュニティ製の [Tohaker/terraform-provider-omada](https://github.com/Tohaker/terraform-provider-omada) がある（コントローラー v5.x・v6.x 対応とされる。VLAN・ACL・ポートの設定を扱えるかは**未確認**）。移行（段階 1〜3）のあとに、コントローラーの Open API の文書（コントローラーの画面から開ける）で、VLAN・ACL・DHCP・スイッチのポートのエンドポイントがあるかを見て、プロバイダーの対応範囲と照らす。コード化できない部分は、設計書の許可表と設定値の表を正にして、バックアップを併用する（Buffalo と同じ運用）。コード化するなら、クライアントの鍵は SOPS に入れる。
- [ ] **検討中**: Omada コントローラーのバックアップの保存先を、iCloud Drive から S3 などに広げるか。今は手で取って、iCloud Drive に暗号化せずに置く（決定 2026-11-03。運用者は、今の段階では厳密さを求めない）。設定の唯一の記録がコントローラーの中にあり（[第5章 ネットワーク](../../architecture/hld/05-network.md)）、Mac だけだと、Mac と `vm-omada` が同時に失われたときに戻せない。S3 にするなら、バックアップファイルを暗号化してから置く（設定と認証情報が入るため）。バックアップ全般の方針（[ADR 0001](../../adr/0001-no-vm-backup.md)、NAS・PBS・restic の検討）と合わせて決める。2026-11-26 から、restic で S3 に送る案を検討している（上の項目）
- [x] `vm-omada` の Omada コントローラーの画面（HTTPS）の外形監視を、blackbox に加える。2026-11-06 に、`omada.lab.kanare.dev` を Caddy・DNS・`prometheus.yml` の `blackbox_http` に足した（`router.lab.kanare.dev` を置き換えた）。2026-11-27 に、`probe_success` が 1 であることを確かめた。`vm-omada` の OS の死活は、2026-11-03 から `node_exporter` の scrape と `TargetDown` で見ている
- [ ] **検討中**: `vm-omada` だけに、プロセス・コンテナ別のメモリの履歴を取る仕組みを入れる（2026-11-09、[INC-2026-11-09](../incidents/2026-11-09-omada-memory-exhaustion.md) のアクションアイテム #3）。**採用は未決定**。
  - 動機: node_exporter は VM 全体の値しか出さず、01:46 の +327MB が Java か MongoDB かを特定できなかった。上限の設定（Java ヒープ 768MB、MongoDB キャッシュ 0.25GB、`mem_limit` 2.5GB）が効くかを、適用後に実測で確かめたい。
  - 案 A: **cAdvisor**（`gcr.io/cadvisor/cadvisor`）を `vm-omada` に 1 コンテナ置き、Prometheus が `:8080` を scrape する。`container_memory_working_set_bytes{name="omada"}` で、コンテナ単位の履歴と `mem_limit` への近さが取れる。UFW は `vm-monitoring`（`192.168.11.13`）からだけ許可する。メモリは 50〜100MB 程度（`mem_limit` を付ける）。系列数を絞る（`--docker_only`、使わないメトリクスの除外）。**限界**: Java と MongoDB は同じコンテナの中なので、cAdvisor では、どちらが増えたかは分からない。
  - 案 B: **process-exporter**（プロセス名ごとに RSS を出す。`java` と `mongod` を別の系列にする）を、`vm-omada` に systemd で置く。**今回知りたかった「Java か MongoDB か」に答えられる**。コンテナ内のプロセスも、ホストの `/proc` から見える。設定は、プロセス名の一致（`java`、`mongod`）を書いた YAML 1 つ。
  - 案 C: 入れない。適用後の数日だけ、`docker stats` と `ps` を手で見る（再発したら入れる）。
  - 見立て: 今回の目的には B が合う。コンテナ単位の傾向も見たければ A も足す。Omada 以外の VM には、必要になるまで入れない。
  - 決める条件・確認: Prometheus の TSDB の上限（5GB）への影響（`vm-omada` だけなら軽い）。`HostMemoryLow` に加えて、コンテナ・プロセス別のアラートを足すかは、実測を見てから決める。
  - 採用を決めたら、設計書（[監視・アラート](../../architecture/lld/platform/monitoring.md)、[Omada コントローラー](../../architecture/lld/network/omada-controller.md)）と ADR に移す。
- [x] Omada のメトリクスを Grafana で見られるようにする（2026-11-09、運用者の希望。**2026-11-27 に、動作確認のうえで採用し、適用した**）。`RCooLeR/omada_exporter`（v2.4.5。コードを読んで、通信先が Omada コントローラーだけであることを確かめ、ダイジェストで固定した）を `vm-monitoring` に置き、Caddy 経由の HTTPS で、閲覧専用のユーザー `exporter` と Open API のアプリ `exporter` として読む。元の `charlie-haley/omada_exporter` は 2024 年 8 月から更新が止まっていたので、見送った。動作確認では、コントローラー 6.3.0.111 で全項目が取れ、Omada のコンテナのメモリと CPU に目に見える変化は無かった。判断は [ADR-0039](../../adr/0039-omada-metrics-via-omada-exporter.md)、構成は[監視・アラート](../../architecture/lld/platform/monitoring.md#omada-の機器クライアントの状態)。残りは、反映のあと数日は Omada のコンテナのメモリを見ること、系列の数を数日後にもう一度測ること、端末ごとのメトリクスを残すかを見直すこと、機器のオフラインに通知を付けるかを実測を見てから決めること。
- [x] AdGuard Home のダッシュボードを Grafana で見られるようにした（2026-11-20、運用者の希望。**2026-11-27 に採用し、適用した**）。`henrywhitaker3/adguard-exporter`（v1.2.3。コードを読んで、通信先が AdGuard だけであることを確かめ、ダイジェストで固定した）を `vm-monitoring` に置き、Caddy 経由の HTTPS で、exporter 専用の `exporter` ユーザーとして AdGuard の API を読む。判断は [ADR-0038](../../adr/0038-adguard-stats-via-adguard-exporter.md)、構成は[監視・アラート](../../architecture/lld/platform/monitoring.md#adguard-home-の統計)。残りは、系列の数を数日後にもう一度測ることと、統計の値に通知を付けるかを、実測を見てから決めること。
- [ ] **検討中**: 回線の瞬断のときに、`UnboundProbeFailing`（warning）が鳴らないようにする（2026-11-27、運用者の判断で**今は変更しない**）。**採用は未決定**。
  - きっかけ: 2026-11-27 17:31〜17:34 に、1.1.1.1 と 8.8.8.8 の両方へ ping が通らなくなった（ISP か建物側の瞬断とみられる）。Unbound は外部の権威サーバーに届かず、SERVFAIL（`exceeded the maximum number of sends` など）を返し、`UnboundProbeFailing` が 17:34〜17:35 に鳴った。Unbound そのものには問題がなかった。原因の回線断を知らせる `InternetDown` は、両方の宛先が同時に失敗していた時間が 2 分の `for` に届かず、鳴らなかった。そのため Slack には、結果として起きた Unbound の warning だけが届いた。
  - 過去 30 日（2026-10-28〜11-27）の発報は 7 回だった。11-06 と 11-08 は `InternetPacketLoss` と同じ時間帯で、11-19 と 11-20 夜はネットワークの移行作業（既定 LAN の移行、VLAN1 の VLAN10 への統合）の最中だった。回線の瞬断だけが原因とみられるのは、11-20 08:56 と 11-27 の 2 回にとどまる。
  - 案 A: 条件式に、回線断のときを除く条件を足す（`unbound_probe_success == 0 unless on() (probe_success{service="internet-cloudflare"} == 0 and on() probe_success{service="internet-google"} == 0)`）。両方に届かない間は待機がリセットされるので、短い瞬断では鳴らず、Unbound 自体の障害は今と同じ 3 分で検知できる。ただし、パケットロスが断続的に続く場合は ping がときどき通るので、抑制されない。
  - 案 B: `InternetPacketLoss` から `UnboundProbeFailing` への inhibit ルールを足す。11-08 のようにパケットロスが長く続くとき、同じ原因の通知が重なるのを減らせる。`InternetDown` を元にした inhibit は、今回のように `InternetDown` が鳴らない短い瞬断には効かない。
  - 案 C: `for` を 3 分から 5 分に延ばす。Unbound の本当の障害に気づくのが常に 2 分遅れるので、勧めない。
  - 今は変更しない理由: 減らせる通知は月 1〜2 回の warning で、すぐ resolved になる。移行作業の最中の発報は、外向きの DNS が影響を受けたことを知らせており、役に立っていた。ルールに条件を足すと、あとで読むときに「なぜ鳴らなかったか」を追う手間が増える。
  - 再検討する条件: 瞬断による発報が週に何度も届くようになったら案 A を、パケットロスによる重複した通知が気になったら案 B を検討する。採用を決めたら、[監視・アラート](../../architecture/lld/platform/monitoring.md)と `docker/compose/monitoring/` のルールを同じ変更で直す。
- [ ] **検討中**: 詳細設計書を整備し、「文書が先」の運用にする（2026-11-20、運用者の希望）。**運用の分け方と構成図の運用は、採用し、`CLAUDE.md` に反映した（2026-11-20）。設定値の正を置き場所で決める方針（コードはコード、画面だけのものは文書。Tailscale と AdGuard Home はコードに移す）は、採用した（2026-11-27、[ADR-0040](../../adr/0040-config-source-of-truth-by-location.md)）。抽出スクリプト、詳細設計書の置き場所、差分の検査は、未決定**。
  - やりたいこと: (1) Omada、Tailscale、AdGuard Home などの設定値を、詳細設計書として文書にする。(2) 構成を変えるときは、文書を更新してから変える。(3) Omada のバックアップファイルから、スクリプトで設定値を抽出して、詳細設計書を作れないか。
  - 今ある文書: 機器の設定値は `docs/architecture/lld/network/` と `docs/architecture/lld/platform/` の各文書、Omada は [Omada コントローラー](../../architecture/lld/network/omada-controller.md)、DNS と Tailscale は [DNS 構成](../../architecture/lld/network/dns.md)。今の決まり（`CLAUDE.md`）は、「設定を変えたら、**同じ変更で**文書を更新する」。足りないのは、(a) 全項目をそろえること、(b) 実機との**差分の検査**、(c) 「先に書く」変更の線引き。
  - **運用の分け方と構成図の運用は、採用した（2026-11-20）**: 変更の種類で、文書が先か、同時かを分ける。構成図は、to-be を先に、as-is は実機の変更ごとに更新する。詳細は [ADR-0033](../../adr/0033-docs-first-by-change-type-and-diagram-order.md) と `CLAUDE.md`。
  - 文書は「あるべき姿」、抽出は「実際の姿」。**差分が、ドリフト（実機と文書のずれ）**。抽出スクリプトで実際の値を出し、設計書と比べる。
  - 抽出の方法（2026-11-20 の調べ。**未検証**）:
    - **Omada のバックアップファイル（`.cfg`）からは、おすすめしない。** 先頭がランダムに見える並びで（`PK` でも gzip でもない）、暗号化か独自形式の可能性が高い（中身は読んでいない）。復号の方法は、公開されていない。管理者の認証情報や Wi-Fi のパスワードも入る。
    - **Omada は決定（2026-11-28、[ADR-0041](../../adr/0041-omada-settings-exported-by-open-api.md)）**: Open API で取り出し（`tools/omada-export.py`、`make omada-export`）、`docs/architecture/lld/network/omada/snapshot/` に置いて Git で管理する。Viewer のクライアントで、バックアップのスケジュール以外は読めた。パラメーターシート（`omada-controller.md`）は、書き出した値を元に、画面の区分ごとに整える（未着手）。以前の候補（Open API、MongoDB、併用）は、ADR の代替案に移した。
    - AdGuard Home: 2026-11-27 に確かめると、Ansible が書き換えるのは 4 項目（上流の DNS、フォールバック、クエリログの保持期間、exporter のユーザー）だけで、ほかは画面の値だった（以前は「Ansible で配っている」と書いていたが、誤り）。設定ファイル全体を Ansible のテンプレートにする（[ADR-0040](../../adr/0040-config-source-of-truth-by-location.md)。下の項目）。
    - Tailscale: ACL は、公式の GitOps（`tailscale/gitops-acl-action`）で、リポジトリのファイル（HuJSON）にする（[ADR-0040](../../adr/0040-config-source-of-truth-by-location.md)。下の項目）。**文書が先**の運用に、そのまま乗る。
  - 抽出した値の扱い（リポジトリは公開）: MAC アドレス、認証情報、Wi-Fi のパスワード、アカウントのハッシュは、**抽出の段階で落とす**（既存の決まり: 機器の MAC は書かない）。抽出した値は、手書きの文書と分けて置く案（例: `generated/`）。置き場所は、今の `docs/architecture/lld/` と `docs/architecture/lld/hardware/` を広げる案（新しい階層は作らない）。**未決**。
  - 決めること（未決）: 置き場所（上）。「文書が先」の変更の線引きの、細かい基準。`CLAUDE.md`（図の項を含む）と ADR への入れ方（採用を決めたあと）。差分の検査を、CI に入れるか、手元で実行するか。上の「ドキュメント体系を整理する」項目との前後（書式をそろえてから整備するほうが、手戻りが少ない）。
  - 採用を決めたら、運用の方針を `CLAUDE.md` と ADR に移す。
- [ ] **検討中**: 実機と構成図（as-is）のずれを、機械で見つける（2026-11-27、運用者の希望。**採用は未決定**）。上の「詳細設計書を整備し」の項目の「差分の検査」のうち、構成図に絞った部分である。
  - きっかけ: 2026-11-27 に実機と図を突き合わせたところ、`vm-omada` の `node_exporter` と Omada コントローラーの Docker、`vm-monitoring` の Alertmanager（`:9093`）が、図から抜けていた。どれも図を作った時点からの抜けで、変更のときに更新を忘れたものではない。`CLAUDE.md` の「VM・サービスを変えたら as-is を更新する」という決まりでは、最初からある食い違いは見つからない。
  - 案 1（本命）: コードと図を突き合わせる検査を、`make lint-all` に入れる。図のスクリプト（`make-as-is-diagram.py`）が持つ VM ごとのサービスの一覧を、コードから取った一覧と比べる。コードの側は、playbook がどのホストにどの `docker/compose/*` を置くか、ロール（`node_exporter` など）、`prometheus.yml` の監視対象から取る。pre-push フックと CI で毎回走るので、今回の 2 件は、どちらもこの検査で見つかったはずである。
  - 案 2（補助）: 実機と図を突き合わせる手順を、`make` の目標（例: `make diagram-check-live`）と Runbook にする。各 VM に SSH して、`docker ps`、`ss -ltn`、`qm list`、IP と OS を取り、図と比べる。CI からは実機に届かないので、大きな作業のあとや月に 1 回など、手で実行する。Ansible の外で入れたもの（Tailscale など）や、手で動かしたコンテナを拾える。
  - `CLAUDE.md` への追記は、小さくする案である。as-is の図に影響するファイル（`docker/compose/`、playbook のロール、`prometheus.yml` の監視対象）を変えたら、同じ変更で図も直す、ときっかけを具体的に書く。強制は、案 1 の検査に任せる。
  - 決めること（未決）: 案 1 の比べる範囲（サービス名だけか、ポートまでか）。図のスクリプトのデータを、検査から読める形に分けるか。to-be の図も検査するか（to-be は実機を追わないので、対象外にする案）。案 2 の頻度。
  - 採用を決めたら、[ADR-0033](../../adr/0033-docs-first-by-change-type-and-diagram-order.md) を補う ADR と `CLAUDE.md` に移し、検査のスクリプトを作る。
- [ ] **検討中**: 構成図のアイコン素材（`docs/diagrams/assets/`）を Git で管理し、HTML から画像を参照する形にする（2026-11-30、運用者の希望。**今はやらない**）。
  - きっかけ: as-is と to-be の HTML は、アイコンとフォントを base64 で埋め込んだ単体のファイルにしている。素材が Git 管理外なので、参照にすると、リポジトリや GitHub で開いたときにアイコンが出なくなるためである。その結果、HTML が 1 枚あたり約 1.5MB になり、`git diff` も読めない。書き出し直すたびに、HTML と PNG 2 枚で 5MB ほどが履歴に積み上がる。
  - 素材を Git 管理外にした理由が、他社のロゴや製品の絵だからだとしても、同じ絵は、公開している構成図（PNG と HTML）にすでに載っている。リポジトリに入れても、公開の範囲は変わらない（運用者の判断）。
  - 進め方の案: 図で使う素材だけを、縮小してリポジトリに入れる（21MB の全部ではない）。HTML は、その素材を相対パスで参照する。フォントも同じ扱いにするかを決める。PNG の容量（1 枚 1.6〜1.8MB）は、この案では減らないので、別に考える。
  - 採ったら、`CLAUDE.md` と図の README の「アイコン素材は Git 管理外。無ければ取得する」を直す。
- [ ] **検討中**: ドキュメント体系を整理する（2026-11-09、運用者の希望）。**採用は未決定**。**ER605 の ACL を絞ったあとに、包括的に行う**（2026-11-26、運用者の希望。以前は「移行（段階 1〜3）が終わったあと」としていた）。移行と ACL の作業の最中は構成と文書が頻繁に変わるので、先に整理しても、すぐに崩れる。ACL を絞る日（[ADR-0029](../../adr/0029-stage3-acl-allow-all-then-tighten.md)）が、ネットワーク構成の大きな変更の区切りになる。
  - 文書の種類ごとに**テンプレートを用意する**（2026-11-26、運用者の希望）: 設計書（HLD・LLD）、ADR、Runbook、障害記録、ロードマップ、機器の設定の文書、サービス別の文書。見出しの構成、書く項目、日付・状態の書き方をそろえ、新しい文書はテンプレートから書き始める。テンプレートは、**その種類の文書が入っているディレクトリの中に置く**（運用者の考え、2026-11-26。例: `docs/adr/` に ADR のテンプレート、`docs/operations/runbooks/` に Runbook のテンプレート）。同じ種類の文書は、同じディレクトリに入れる。今の配置がこの決まりに合っていない文書は、整理のときに移す。今は ADR だけ、書き方が `docs/adr/README.md` にある。ファイル名（例: `_template.md`）と、markdownlint・リンク検査・文書の一覧から外す方法は**未決**。
  - 古くなった文書を整理する: 移行前の構成の記述、完了した計画、役目を終えた検討記録。**残しておくべき情報（経緯、判断の理由、障害から得た教訓、予測が外れた点）は、ADR・障害記録・設計書に移してから**、残りを削除・統合する。消すものは一覧にして運用者が確認する。
  - **LLD を実機の設定とそろえる（パラメーターシート）**（2026-11-26、運用者の希望）: `docs/architecture/lld/` の詳細設計書を、パラメーターシートの形にする。機器ごと・画面ごとに、各パラメーターの設定値を、実機から正確に写し取る（Omada コントローラー、ER605、SG2210P、Buffalo、Proxmox ホスト）。画面の階層（メニューのパス）と項目名は、実機の表記に合わせる。写し取った項目は「確認済み」と確認日を書き、まだ見ていない項目は「未確認」と書く。MAC アドレスと秘密の値は書かない（台帳へ）。コードで管理する設定（Terraform、Ansible、AdGuard、Tailscale）は、**パラメーターシートを作らない**（運用者の考え、2026-11-26。[ADR-0040](../../adr/0040-config-source-of-truth-by-location.md) で採用）。コードが正なので、LLD からはコードへリンクする。ただし、AdGuard と Tailscale は、2026-11-27 の時点では設定の大半が画面にあり、コードに移すまでは画面の値が正になる。
  - 写し取りの方法（運用者の考え、2026-11-26）: 最低限、手で写し取る。あわせて、**Claude にブラウザ（Claude in Chrome など）で管理画面を開かせ、値を読み取らせる方法を試す**。試すときは、設定を変える操作（保存、適用、削除）をさせず、読み取りだけにする。読み取った値は、運用者が画面と突き合わせて確かめてから「確認済み」にする。画面に出る MAC アドレス・パスワード・鍵は、文書に書かない。Open API などで機械的に抽出する方法は、すぐ上の「設定のドリフト検査」の項目と同じ論点で、あわせて決める。
  - **ロードマップを整理する**（2026-11-26、運用者の希望）: 2026-11-30 に、置き方を決めた（[ADR-0047](../../adr/0047-roadmap-split-by-kind.md)）。ファイルを `vision/`、`proposals/`、`archive/` に分けた。残りは、この文書の項目を、タスク（Issue）と提案に分けて、この文書を消すこと（2 つめの PR）。`archive/` の文書へのリンクを ADR・設計書へ付け替えて、`archive/` を空にすることも残る。
  - 記載内容を、人間が読んで整理する: 運用者が通読して、重複、古い記述、書きすぎ・足りなさを直す。文書は Claude Code と一緒に書き足してきたので、機械的な点検では拾えない読みづらさを、人の目で見る。
  - **README と基本設計書（HLD）は、運用者が全面的にレビューする**（2026-11-26、運用者の希望）: リポジトリの `README.md`、`docs/` の各 README、`docs/architecture/hld/` の各章を対象にする。AI が書いた文章に特有の言い回し（細かすぎる注記、括弧書きの多用、日付や経緯の書き込みすぎ、同じ説明の繰り返し）を推敲し、初めて読む人が通読できる文章にする。細かい経緯や値は、ADR・LLD・ロードマップに移す。
  - ドキュメントの運用方法を明確化する: どの情報をどの文書に書くか（正の置き場所）、更新の契機、検討中と採用済みの分け方、見直しの頻度。今のルールは `docs/README.md` の「文書の運用」と `CLAUDE.md` に分かれているので、一本化するか（`CLAUDE.md` は参照だけにするか）も決める。文書の lint（今は markdownlint とリンク検査）を足すかも含める。
  - 進め方（案）: 文書の棚卸し（一覧、役割、最終更新）→ 方針を決める（テンプレート、削除の基準、パラメーターシートの書式）→ 領域ごとに少しずつ直す。パラメーターシートは、テンプレートを決めてから、機器ごとに実機を見て書く。方針は ADR に残す。
- [ ] **検討中**: Authentik による SSO（シングルサインオン）を試すか検討する（2026-11-09、運用者の希望）。**採用は未決定**。
  - 位置づけ: Authelia を見送った [ADR 0008](../../adr/0008-no-authelia.md) は、Authentik / Keycloak を「1.5GB の `vm-infra` と 1 人の利用に対して過剰」として見送っている。この項目はそれを覆すのではなく、**条件が変わったか、学習として試すか**を確かめるもの。ADR 0008 の再検討の条件（人や端末の増加、認証のないサービスの増加、管理画面への 2 要素認証）のどれに当たるか、または学習目的かを、最初に決める。
  - 決めること:
    - 目的: ログインの一元化、2 要素認証、認証のない画面（Prometheus・Alertmanager・Homepage）の保護、学習のどれか。
    - 置き場所: `vm-infra` は 1.5GB で足りない見込み（Authentik は PostgreSQL などの構成要素が要る。**必要なメモリは未確認**）。新しい VM を作るか、`vm-apps` に置くか。VLAN 化（[Omada 導入・VLAN 化](vision/omada-vlan.md)）の後の Servers の番号と合わせる。
    - 守り方: アプリが OIDC に対応していれば OIDC で連携する（Grafana と Proxmox は対応している。他のサービスは未確認）。対応していない画面は、Caddy の前段認証（forward auth）で守る。ただし、Caddy を通らないポート直打ちは素通りになる（ADR 0008 の理由 4）。
    - 止まったときの扱い: Authentik が落ちると、連携した画面に入れなくなる。各サービスのローカル管理者のログインを残す（緊急用）。特に Proxmox と Grafana。`vm-omada` を別のハードへ移す検討（上の項目）と同じ、依存の向きの問題。
    - 秘密値: クライアントの鍵と Authentik の初期設定は SOPS に入れる。バックアップは、DB と設定をどうするか（[ADR 0001](../../adr/0001-no-vm-backup.md) の方針と合わせる）。
  - 時期: **移行（段階 1〜3）が落ち着いてから**。アドレスと VLAN が固まる前に置くと、作り直しになる。
  - 採用するなら、新しい ADR で ADR 0008 を置き換える（ステータスを「置き換え済み」にする）。そのあとで、設計書（[セキュリティ](../../architecture/hld/06-security.md)）に移す。
- [ ] k3s などのクラスタ構成を検討する（学習用クラスタとして分離運用し、Grafana / PVE / AdGuard Home 等の安定稼働中サービスは当面 Docker Compose のまま維持する）。より重いワークロードや複数アプリの分離運用もここで扱う
  - GitOps（Argo CD）: k3s を入れるなら、マニフェストを Git に置き、Argo CD がクラスタに同期する形にする（2026-11-27 の ChatGPT のレビューから。**検討中**）。今の Docker Compose の構成には入れない。Docker Compose のままでも Ansible で「Git が正」になっているので、GitOps を学ぶ場としては、k3s の上で試す方が筋がよい。
- [ ] **検討中**: 非機能要件を定義し、それを満たすように構成を直していく（2026-11-27 の ChatGPT のレビューから。サービスを増やすより、学びが大きいという助言）。今あるのは、[災害対策の目標（暫定）](../../architecture/hld/02-reliability.md#災害対策の目標暫定)の RPO・RTO（ホスト全体で 1 つ）、[通信ポリシー](../../architecture/hld/05-network.md#通信ポリシー)と[通信マトリクス](../../diagrams/README.md#vlan-間の通信マトリクスacl-matrix)、障害対応の[手順書](../runbooks/README.md)である。足りないのは、サービスごとの可用性の目標（どれが止まると困るか、何分まで許すか）、サービスごとの RPO（VM の中のデータを、どこまで失ってよいか）、セキュリティ要件（何を、誰から守るか）。決めたら、第2章・第6章に書き、目標に届かないところを、この文書の項目（バックアップ、DNS の冗長化など）の優先順位に使う。
- [ ] **検討中**: 復旧の演習をする（2026-11-27 の ChatGPT のレビューから）。(1) リストア試験: バックアップ（restic、`vzdump`、Omada の設定）から、実際に戻せるかを、定期的に確かめる。(2) 再構築の演習: 第2章の RTO（数時間〜1 日）は実測していないので、`vm-dev` などで、Terraform と Ansible から作り直す時間を測る。(3) 障害注入: VM やサービスを意図して止め、アラートが届くか、手順書どおりに戻せるかを試す（Chaos Engineering の小さな版）。どれも費用はかからない。バックアップを入れる項目（restic、`vzdump`）のあとに行う。結果は、障害記録の形で残す案。
- [ ] **検討中**: DNS を冗長化する（2026-11-27 の ChatGPT のレビューから）。今は `vm-infra`（AdGuard、Unbound、CoreDNS）が 1 台だけで、止まると、家じゅうの名前解決と `*.lab.kanare.dev` が止まる（Management だけは、ルーターを DNS に使う）。案は、別の小さな機器（Raspberry Pi など）に 2 台目の AdGuard を置き、DHCP で 2 つ配る形。ただし、(1) 第2章の「冗長化はしない」方針を変えることになる。(2) 2 つ配ると、端末がどちらを使うかを選べず、広告ブロックや `lab.kanare.dev` の答えが食い違うと困る（[ADR 0024](../../adr/0024-dhcp-dns-single-no-fallback.md) で、フォールバックを配らないと決めた理由）。2 台の設定を同じにする仕組み（AdGuard の設定の同期、CoreDNS のゾーンを両方に配る）が要る。採用するなら、ADR 0024 を見直す ADR を書く。
- [ ] `docker/compose/<サービス>/` を、1 段浅い `docker/<サービス>/` にする。`docker/` の下には `compose/` しかなく、独自のイメージ（Caddy の `Dockerfile`）も compose の隣に置いているので、`compose/` の 1 段は役に立っていない。直す場所は、`docker/compose` を含む約 90 か所（2026-11-27 に数えた）。`Makefile`（lint の対象）、Ansible の playbook（`monitoring.yml`・`apps.yml`・`infra.yml`。VM へ配るファイルの元のパス）、`.gitignore`、設計書と手順書。VM 側の置き場所（`/opt/...`）は変わらないので、動いているサービスには影響しない。障害記録は、当時の記録なので書き換えない。進め方: 1 つの PR で `git mv` と参照の書き換えをまとめ、`ansible-playbook --check --diff` を `infra.yml`・`monitoring.yml`・`apps.yml` で流して、パスの漏れが無いこと（差分が出ないこと）を確かめてからマージする。急がない。

## ハードウェア・拡張

- [ ] NAS の導入（TrueNAS）。**将来は、NAS 専用機で TrueNAS を動かしたい**（2026-11-20、運用者の考え）。その前の段階として、下の「USB SSD の NAS」を試す。導入後は、PBS / restic による自動バックアップ（[ADR 0001](../../adr/0001-no-vm-backup.md)）と、Home Assistant の `.storage/` と履歴の保護（[ADR 0011](../../adr/0011-home-assistant-on-vm-apps.md) の再検討の条件）も見直す

- [ ] **検討中**: Proxmox ホストに USB の外付け SSD を付けて、NAS にする（USB SSD の NAS。2026-11-20、運用者の構想。**設計は未決定**）。将来の専用機（上の TrueNAS）の前の段階。
  - 決めたこと（運用者、2026-11-20）: 用途は、**ファイル共有**と**写真・動画の管理**。方式は、**ホストでマウントして、LXC の Samba で配る**。容量は **1TB 前後**で、消えても困らないものが中心。バックアップ先（vzdump、PBS、restic）は、今回の用途に入れていない。
  - 前提: ホスト（ThinkCentre M70q Tiny）には PCIe スロットがなく、外付けは USB だけ。内蔵の NVMe は 256GB の 1 枚で、プールの空きは小さい（[ハードウェア](../../architecture/lld/hardware/thinkcentre-m70q-tiny.md)）。冗長化はしない（SSD 1 台。壊れたら、データは消える）。
  - 見立て（**未検証**）:
    - ディスク: 背面の USB 3.2 Gen 2 に直接つなぐ（ハブを通さない）。UASP 対応のケース。給電と熱に注意。ファイルシステムは **ext4**（ZFS は USB だと不安定になりやすい）。`/etc/fstab` に UUID で書き、**`nofail`** にする（ディスクが外れていても、ホストが起動する）。
    - LXC: 特権なしの LXC に、ホストのマウント先を bind マウントし、Samba を**パッケージで**入れる。特権なしの LXC は UID がずれるので、共有用の UID・GID の対応（idmap）を決める。メモリは軽い（100〜200MB 程度）。
    - 置き場所: Servers の未使用の帯（`.40–.49`。[ADR-0027](../../adr/0027-servers-octet-bands-and-emergency-dns.md)）に置く案。VMID は規則（[ADR-0026](../../adr/0026-vmid-from-vlan-and-octet.md)）に従い、`2040` など。Trusted から SMB（445/tcp）で入るので、ACL を絞るときに許可を足す。外出先からは、Tailscale のサブネットルーターが `10.77.20.0/24` を広告しているので、入れる。
    - 写真・動画: アプリ（Immich など。[サービスカタログ](../../homelab-service-catalog.md)では未検討）は `vm-apps` に置き、**DB は内蔵の NVMe**、原本だけを NAS（SMB か NFS）に置く。
    - 監視: node_exporter のファイルシステムの使用率、マウントの有無（外れたときのアラート）。SMART は、USB ブリッジ越しに見えないことがある（`smartctl -d sat` を試す）。
  - **リスクと未決**:
    - 写真の原本は、取り直せない。「消えても困らない」とのずれがある。写真の原本は、元の端末にも残すか、別の場所に二次バックアップを取るか、決める。
    - USB の切断（ケーブル・給電・省電力）で、I/O エラーが出る。外れたときの挙動（Samba の LXC が固まらないか）を、試す。
    - SSD の製品・容量・つなぐ USB ポート。共有の構成（フォルダ、ユーザー）。VLAN・IP（上）。
  - 将来の専用機（TrueNAS）への引っ越し: 共有名・フォルダの構成・UID を、あとで写せるようにそろえておく（`rsync` でデータを移す）。
  - 順序: LXC を Terraform・Ansible で管理する流れは、`vm-infra` の分割（上の項目）と共通。**DNS・プロキシは止まると影響が大きいので、止まっても困らない、この NAS の LXC を、最初の LXC として試す**案がある。ACL を絞るあと（運用者の考え）に、どちらを先にするかも決める。
  - 採用を決めたら、設計書（[システム構成・環境](../../architecture/hld/01-system.md)、[監視・アラート](../../architecture/lld/platform/monitoring.md)）と ADR に移す。
- [ ] UPS 導入と自動シャットダウン

- [ ] **検討中（長い目で見た構想）**: Proxmox をクラスタにし、HA を組む（2026-11-27 の ChatGPT のレビューから）。レビューの案は、`pve01`〜`pve03` の 3 台をクラスタにし、各ノードにインフラの VM と k3s のノードを 1 つずつ置き、ストレージ（TrueNAS）とバックアップ（Proxmox Backup Server）を別の機器に分ける構成。段階は、(1) 外部バックアップ、(2) 重要なサービス（DNS）の冗長化、(3) ストレージの分離、(4) クラスタ化（VM の移行とメンテナンスが楽になる）、(5) HA（クォーラム、共有か複製のストレージ、自動フェイルオーバー）の順。(1)〜(3) は、上の項目（restic・`vzdump`、DNS の冗長化、NAS）に当たる。(4)・(5) は、機器を 2 台以上買い足す必要があり、費用が大きい。第2章の「冗長化はしない」方針を変えるので、着手するなら ADR を書く。ルーター、スイッチ、NAS は、クラスタにしても単一障害点のまま残る。

## ホームオートメーション

- [ ] Home Assistant の機器の検出と VLAN を決める（[VLAN 化](vision/omada-vlan.md)と合わせて。Servers から Trusted・IoT への mDNS の中継か、置き場所の変更。Cast や Matter を使う前に）
- [ ] MQTT (Mosquitto) + ESP32 連携

  ```plaintext
  ESP32 → MQTT → HomeAssistant → Prometheus → Grafana
  ```

- [ ] CO2 濃度の監視。今の SwitchBot Hub 2 では取れない前提（運用者の話。機種の仕様は未確認）。CO2 に対応するセンサーを足したら、温度・湿度と同じ仕組み（[ADR-0037](../../adr/0037-room-sensors-via-home-assistant-prometheus.md)）に載せる。機種としきい値は未定。

- [ ] IP カメラ + Frigate の導入。**2026-11-28 に、運用者がカメラ（Tapo C200。[資料](../../architecture/lld/hardware/tapo-c200.md)）を購入した。** C200 は 2.4GHz の Wi-Fi にしか繋がらないので、AP（EAP653）の段階 4（[Omada・VLAN 化](vision/omada-vlan.md#段階-4-apeap)）で `Onda-IoT` を出してから、IoT に置く。
  - 録画の方針（2026-11-28、運用者の希望）: **ストレージの基盤ができるまでは、録画を最小限にする。** 案（**検討中**）は、常時録画をせず、人などを検知したときのクリップとスナップショットだけを、数日（例: 3〜7 日）残す形。録画は、Frigate 専用の小さな仮想ディスク（例: 20GB）に置き、Frigate が容量を使い切っても、ほかの VM に響かないようにする（thin pool が枯れた [INC-2026-10-22](../incidents/2026-10-22-lvm-thin-exhaustion.md) があるため）。今の thin pool（約 155GiB）は、割り当てがほぼ埋まっているので、ディスクを足すと `LvmThinPoolOverprovisioned`（1.5 倍）までの余裕がどれだけ残るかを確かめる。ストレージの基盤（2.5 インチのベイに SSD か HDD を足す、NAS など）ができたら、常時録画と保存期間を見直す。
  - 決めること（未決）: Frigate を置く VM（`vm-apps` に同居か、専用の VM か）。物体検知を CPU だけで動かすか、ホストの Intel UHD 630 を VM に渡して OpenVINO を使うか。Servers → IoT の許可（Frigate からカメラの RTSP `554` だけ。ACL の変更なので文書が先）。カメラのインターネットへの通信を、初期設定のあとに止めるか。RTSP 用のカメラのアカウントを SOPS に置くか。Home Assistant との連携。
- [ ] メディアサーバーの導入（Jellyfin / Plex / Emby）
- [ ] テレビの統合

## 大型計画

- [ ] [Omada 導入・VLAN 化](vision/omada-vlan.md)
- [ ] [GPU 搭載ゲーミング PC 兼ホームサーバー](vision/gpu-pc.md)
- [ ] [ネットワーク通信の収集・可視化](vision/network-traffic-analysis.md)（ntopng などでパケットレベルの通信を可視化）
- [ ] [DMZ と外部公開](vision/dmz.md)（DMZ の VLAN にハニーポットや公開用 Web サーバーを置く）
- [ ] [OPNsense 導入](vision/opnsense.md)（Omada・VLAN 化のあと。補助的に検証し、ER605 の後継にする）
- [ ] [ラックの導入と 3D プリントのマウント](vision/rack.md)（10 インチラックに ThinkCentre Tiny・ER605・SG2210P を載せる。マウントは業者に印刷を頼む）
