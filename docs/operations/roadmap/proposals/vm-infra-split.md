# vm-infra の役割を分ける（DNS・リバースプロキシの LXC 化と Tailscale）

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

`vm-infra` の役割を分ける。DNS、リバースプロキシ、Tailscale を、別々に置き、**DNS とリバースプロキシは LXC にする**（2026-11-20、運用者がやりたいことを決めた。**設計は未決定**。次の作業の候補）。

- 今の構成: `vm-infra`（`10.77.20.10`、Servers）の 1 台に、DNS（AdGuard Home、Unbound、CoreDNS）、リバースプロキシ（Caddy、[ADR 0019](../../../adr/0019-caddy-reverse-proxy.md)）、Tailscale（サブネットルーター）が同居している（[構成図](../../../architecture/hld/01-system.md)）。
- やりたいこと: (1) DNS、リバースプロキシ、Tailscale を、別々の置き場所に分ける。(2) DNS とリバースプロキシは、VM でなく LXC にする。
- 動機（運用者）: (1) 構成を綺麗にする。(2) LXC にすることで、リソースを節約できるかもしれない。**節約は小さい見込み**: `vm-infra` は、1.5GB の割り当てのうち約 0.5GB を使っている（2026-11-20）。LXC は、ホストのカーネルを共有するので、VM ごとの OS のぶんは減るが、ホストは 24GB で余裕があり、効くのは数百 MB 程度。主な利点は、構成の分かりやすさと、起動の速さ。
- Tailscale（2026-11-20 の見立て。**未決定**）: 今は、サブネットルーターとして使っている（`10.77.20.0/24` と `10.77.40.0/24` を広告。外出先から、Servers・Lab の VM に IP で入る）。置き場所は、**小さな VM** を推す。理由: 外（tailnet）からの入口なので、ホストのカーネルを共有しない VM のほうが、境界がはっきりする。LXC では、`/dev/net/tun` の受け渡しと設定（特権・cgroup）が要る。LXC にもできる（資源は、さらに軽い）。どちらにするかは、DNS・プロキシの LXC を試したあとで決めてもよい。なお、Mac は、家でも、Servers・Lab を Tailscale の経路（`utun`）で引く（2026-11-20 の観測）。**ER605 の ACL を通らない**ので、ACL を絞るときの試験は、Tailscale を切って行う。
- Tailscale の使い方（2026-11-20 の見立て。**未決定**）: 今は、外出先からのリモートアクセスだけで、`vm-infra` が subnet router（`10.77.20.0/24` と `10.77.40.0/24` を広告）。exit node は使っていない。ACL は既定のまま（全許可）。ポリシーは、2026-11-27 から `tailscale/policy.hujson` を GitOps で適用している（ADR-0040）。
  - **subnet router は続ける。** VM に Tailscale を入れずに済む。
  - **使い方を記録中（2026-11-28〜。1〜2 週間の予定）**: 運用者が、どの端末からどこを使っているかを意識していないため、`vm-infra` で Tailscale 経由の新しい接続を数え、その結果でポリシーを決める（[DNS 構成](../../../architecture/lld/network/dns.md#tailscale-との連携)、`tools/tailscale-usage.py`）。ポリシーを決めたら、記録をやめる。記録を締める作業は [#105](https://github.com/kanare-dev/homelab/issues/105) で追う。
  - **途中の集計（2026-12-04。11-28 から約 6 日分。最終の集計は 12 月 12 日ごろに取り直す）**: Tailscale 経由の新しい接続は、DNS（53）、内部 Web（Caddy への 443。`tcp` と `udp`）、SSH（22）の 3 種類だけだった。端末は Mac と、名前が `localhost` と出る端末の 2 つである。回数が多いのは Mac の DNS（約 11,700 回）と 443（約 2,200 回）で、SSH は 34 回と少ない。`localhost` は、443 と DNS を合わせて約 240 回、`vm-code` への SSH が 12 回だった。ポリシーを絞る材料としては、「DNS、443、SSH だけを許す」で足りる見込みである。`localhost` の正体は未確認で、Tailscale に繋いでいる機器の名前を管理画面で見て確かめる。端末名と IP は、公開のリポジトリに書かない。
  - **Tailscale 側の ACL を絞る。** subnet router の SNAT で、Servers の VM からは、送信元がすべて `vm-infra` に見えるので、ER605 の ACL では、端末ごとに区別できない。タグ（`tag:subnet-router` など）と ACL で、「どの端末が、どこの、どのポートに入れるか」を、Tailscale 側で絞る（例: iPhone は `vm-apps` の 443 だけ、Mac は全部）。ER605 の ACL を絞る日（[ADR-0029](../../../adr/0029-stage3-acl-allow-all-then-tighten.md)）とそろえて行う。
  - **exit node は、試す価値がある。** 利点: 公共 Wi-Fi で、通信を全部、家まで暗号化して運べる。外出先の DNS を、家の AdGuard に向けて、広告ブロックが外でも効く。海外から、日本の IP で出られる。引っ越し先が CGNAT でも使える。注意: 家の上り回線（建物の共用回線、二重 NAT。**上り速度は未測定**）と遅延が、外出先の速度になる。exit node の機器は、任意の通信を中継するので、**LAN に入れない形**（専用のノードで、VLAN と ACL により、インターネットへだけ出られる。LAN への通信は拒否）にする。管理画面で、exit node の承認が要る。
  - **置き場所の案**: `vm-infra` から分けた、専用の小さな VM に、subnet router と exit node の両方を持たせる（上の「Tailscale」の項）。役割が増えるので、先に ACL を絞っておく。
  - ER605 の ACL の試験は、Tailscale を切って行う（Mac は、家でも、Servers・Lab を Tailscale の経路で引くため）。
- LXC の管理（2026-11-20 の見立て。**未検証**）: Terraform は、今のプロバイダー（`telmate/proxmox`）に、LXC のリソース（`proxmox_lxc`）がある。ただし、VM のモジュール（`modules/vm`）とは別に、LXC のモジュールを作る（テンプレートの取得、`nesting` などの機能、VLAN タグ、IP）。Ansible は、LXC に SSH で入れば、VM と同じに扱える。注意: 今の AdGuard・Unbound・Caddy は Docker で動いている。LXC の中で Docker を動かすのは、Proxmox が勧めていないので、**パッケージで直接入れる形に、Ansible のロールを書き直す**のが素直（CoreDNS はバイナリ）。
- 決めること（未決）: Tailscale の置き場所（上）。LXC の VLAN と IP（[IP の規則](../../../adr/0025-address-octets-by-role.md)、VMID の規則 [ADR-0026](../../../adr/0026-vmid-from-vlan-and-octet.md)）。移行の順序と戻し方（DNS が止まると、`*.lab.kanare.dev` と、Tailscale 経由の入口が止まる）。
- VMID: 分割で作る LXC は、最初から新しい VMID の規則（`VLAN ID × 100 + 第 4 オクテット`。[ADR-0026](../../../adr/0026-vmid-from-vlan-and-octet.md)）で作れる（付け替えが要らない）。今の `vm-infra`（VMID 111。付け替えると 2010）は、LXC に置き換わって、なくなる。VMID の付け替え（[#85](https://github.com/kanare-dev/homelab/issues/85)）の対象が、1 台減る。
- 順序（運用者の考え、2026-11-20）: **ACL を絞ってから**行う。ACL の許可元・許可先が、役割ごとの IP（[ADR-0025](../../../adr/0025-address-octets-by-role.md)）で書ければ、あとで置き場所を変えても、IP を引き継げば、ACL を直さずに済む（DNS・プロキシの新しい LXC に、今の `10.77.20.10` を引き継ぐか、新しい IP にして ACL を直すかは、そのとき決める）。
- 採用を決めたら、設計書（[システム構成・環境](../../../architecture/hld/01-system.md)、[DNS](../../../architecture/lld/network/dns.md)）と ADR に移す。
