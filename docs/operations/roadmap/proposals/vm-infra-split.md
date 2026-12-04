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
