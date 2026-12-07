# vm-infra の役割を分ける（DNS・リバースプロキシの LXC 化と Tailscale）

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

`vm-infra` の役割を分ける。DNS、リバースプロキシ、Tailscale を、別々に置き、**DNS とリバースプロキシは LXC にする**（2026-11-20、運用者がやりたいことを決めた。**設計は未決定**。次の作業の候補）。

- 今の構成: `vm-infra`（`10.77.20.10`、Servers）の 1 台に、DNS（AdGuard Home、Unbound、CoreDNS）、リバースプロキシ（Caddy、[ADR 0019](../../../adr/0019-caddy-reverse-proxy.md)）、Tailscale（サブネットルーター）が同居している（[構成図](../../../architecture/hld/01-system.md)）。
- やりたいこと: (1) DNS、リバースプロキシ、Tailscale を、別々の置き場所に分ける。(2) DNS とリバースプロキシは、VM でなく LXC にする。
- 動機（運用者）: (1) 構成を綺麗にする。(2) LXC にすることで、リソースを節約できるかもしれない。**節約は小さい見込み**: `vm-infra` は、1.5GB の割り当てのうち約 0.5GB を使っている（2026-11-20）。LXC は、ホストのカーネルを共有するので、VM ごとの OS のぶんは減るが、ホストは 24GB で余裕があり、効くのは数百 MB 程度。主な利点は、構成の分かりやすさと、起動の速さ。
- Tailscale（2026-11-20 の見立て。**未決定**）: 今は、サブネットルーターとして使っている（`10.77.20.0/24` と `10.77.40.0/24` を広告。外出先から、Servers・Lab の VM に IP で入る）。置き場所は、**小さな VM** を推す。理由: 外（tailnet）からの入口なので、ホストのカーネルを共有しない VM のほうが、境界がはっきりする。LXC では、`/dev/net/tun` の受け渡しと設定（特権・cgroup）が要る。LXC にもできる（資源は、さらに軽い）。どちらにするかは、DNS・プロキシの LXC を試したあとで決めてもよい。なお、Mac は、家でも、Servers・Lab を Tailscale の経路（`utun`）で引く（2026-11-20 の観測）。**ER605 の ACL を通らない**ので、ACL を絞るときの試験は、Tailscale を切って行う。
- Tailscale の ACL と exit node（使い方の記録、ポリシー、exit node）は、別の提案に分けた（[Tailscale の ACL と exit node](tailscale-acl-exit-node.md)。2026-12-05）。この提案で決めるのは、置き場所だけである。
- LXC の管理（2026-11-20 の見立て。**未検証**）: Terraform は、今のプロバイダー（`telmate/proxmox`）に、LXC のリソース（`proxmox_lxc`）がある。ただし、VM のモジュール（`modules/vm`）とは別に、LXC のモジュールを作る（テンプレートの取得、`nesting` などの機能、VLAN タグ、IP）。Ansible は、LXC に SSH で入れば、VM と同じに扱える。注意: 今の AdGuard・Unbound・Caddy は Docker で動いている。LXC の中で Docker を動かすのは、Proxmox が勧めていないので、**パッケージで直接入れる形に、Ansible のロールを書き直す**のが素直（CoreDNS はバイナリ）。
- 決めること（未決）: Tailscale の置き場所（上。exit node を持たせるかは[別の提案](tailscale-acl-exit-node.md)で決める）。LXC の VLAN と IP（[IP の規則](../../../adr/0025-address-octets-by-role.md)、VMID の規則 [ADR-0026](../../../adr/0026-vmid-from-vlan-and-octet.md)）。移行の順序と戻し方（DNS が止まると、`*.lab.kanare.dev` と、Tailscale 経由の入口が止まる）。
- VMID: 分割で作る LXC は、最初から新しい VMID の規則（`VLAN ID × 100 + 第 4 オクテット`。[ADR-0026](../../../adr/0026-vmid-from-vlan-and-octet.md)）で作れる（付け替えが要らない）。今の `vm-infra`（VMID 111。付け替えると 2010）は、LXC に置き換わって、なくなる。VMID の付け替え（[#85](https://github.com/kanare-dev/homelab/issues/85)）の対象が、1 台減る。
- 順序（運用者の考え、2026-11-20）: **ACL を絞ってから**行う。ACL の許可元・許可先が、役割ごとの IP（[ADR-0025](../../../adr/0025-address-octets-by-role.md)）で書ければ、あとで置き場所を変えても、IP を引き継げば、ACL を直さずに済む（DNS・プロキシの新しい LXC に、今の `10.77.20.10` を引き継ぐか、新しい IP にして ACL を直すかは、そのとき決める）。
- 採用を決めたら、設計書（[システム構成・環境](../../../architecture/hld/01-system.md)、[DNS](../../../architecture/lld/network/dns.md)）と ADR に移す。

## 推している構成（2026-12-07、検討中）

2026-12-07 に、運用者は次の方向に基本的に賛成した。採用は決めていない。

使い分けは「家の中の基盤は LXC に直接入れる。外との境界と、Docker のアプリは VM に置く」の 1 行で説明できる形にする。管理の仕方が 2 通りになるので、採用するときは、この使い分けを ADR に書く。LXC の名前は `ct-` で始める。

| 役割 | 案 A（ct / ct / vm） | 案 B（ct / vm / vm） |
| --- | --- | --- |
| DNS（AdGuard Home、CoreDNS、Unbound） | LXC `ct-dns` | LXC `ct-dns` |
| リバースプロキシ（Caddy） | LXC `ct-proxy` | VM で Docker Compose のまま |
| Tailscale | 小さな VM | 小さな VM |

DNS の 3 つは、名前解決という 1 つの役割なので、さらに分けない。CoreDNS は、すでに Docker を使わず直接入れているので（`ansible/roles/coredns`）、書き直すのは AdGuard Home と Unbound である。

案 A と B は、Caddy の扱いで決める。今の Caddy は、Cloudflare の DNS プラグインを組み込んでビルドしている（`docker/compose/reverse-proxy/Dockerfile`）。LXC に直接入れるときにビルドと更新が重くなるなら、案 B にする。

実用性だけなら、3 つとも VM で Docker Compose のままにするのが一番手間が少ない。それでも LXC を使うのは、構成を整理することと、LXC を学ぶことが目的だからである。

### IP の持たせ方

今の `10.77.20.10` は、DNS の宛先と、Caddy の送信元・宛先の両方に使っている。DNS に `10.77.20.10` を残すと、DHCP が配る DNS を変えずに済む。代わりに、次の参照は、Caddy の新しい IP に直す。

- `dns_records` のうち、Caddy 経由の名前
- `vm-apps` の UFW（8123）、Home Assistant の `trusted_proxies`、FreshRSS の `TRUSTED_PROXY`
- Omada の IP グループ `grp-vm-infra` を使う ACL（使っている規則は未確認。GUI の変更なので文書が先）

[DNS の冗長化](dns-redundancy.md)を考えると、`ct-dns` には自分の IP（例: `10.77.20.15`）を持たせ、`10.77.20.10` は DNS のサービス用の IP として足すのがよい。VMID は第 4 オクテットから決まる（[ADR-0026](../../../adr/0026-vmid-from-vlan-and-octet.md)）ので、`.10` をホストの IP にすると、あとで分けるときに VMID の付け直しになるためである。

### 先に確かめること

- Tailscale の Split DNS は、`vm-infra` の Tailscale の IP を指している。DNS を分けるときは、向き先を `10.77.20.10`（サブネット経由）に変える。
- `PveVmStopped` などの監視は、VM を前提にしている。LXC が対象になるかは未確認である。
- unprivileged の LXC で、追加の IP（keepalived を使う場合を含む）と node_exporter が期待どおりに動くかは未確認である。

### 進める順序

1. Lab に試しの LXC を作り、Caddy のビルドと監視を確かめて、案 A か B かを決める。
2. `ct-dns` を `vm-infra` と並べて立て、名前解決を確かめてから `10.77.20.10` を移す。戻すときは、`10.77.20.10` を `vm-infra` に返す。
3. リバースプロキシを移す。
4. [#105](https://github.com/kanare-dev/homelab/issues/105) の記録が終わってから Tailscale を移し、`vm-infra` を消す。
