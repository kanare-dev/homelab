# Tailscale の ACL と exit node

[ロードマップ](../README.md)の提案である。[vm-infra の役割を分ける](vm-infra-split.md)の提案から、Tailscale の使い方の部分を分けた（2026-12-05）。Tailscale の置き場所（VM か LXC か）は、元の提案で決める。

**状態:** 検討中

Tailscale の使い方（2026-11-20 の見立て。**未決定**）: 今は、外出先からのリモートアクセスだけで、`vm-infra` が subnet router（`10.77.20.0/24` と `10.77.40.0/24` を広告）。exit node は使っていない。ACL は既定のまま（全許可）。ポリシーは、2026-11-27 から `tailscale/policy.hujson` を GitOps で適用している（ADR-0040）。

- **subnet router は続ける。** VM に Tailscale を入れずに済む。
- **使い方の記録（2026-11-28〜12-17。終わった）**: 運用者が、どの端末からどこを使っているかを意識していないため、`vm-infra` で Tailscale 経由の新しい接続を数え、その結果でポリシーを決める（[DNS 構成](../../../architecture/lld/network/dns.md#tailscale-との連携)、`tools/tailscale-usage.py`）。記録は 2026-12-17 に止めた（[#105](https://github.com/kanare-dev/homelab/issues/105)）。
- **最終の集計（2026-12-17。11-28 から 19 日分。記録は止めた）**: Tailscale 経由の新しい接続は、途中の集計（12-04）と同じく、DNS（53。`tcp` と `udp`）、内部 Web（Caddy への 443。`tcp` と `udp`）、SSH（22）の 3 種類に、`vm-monitoring` の Prometheus（9090）と Alertmanager（9093）への数十〜百数十回を足したものだった。端末は、Mac と、名前が `localhost` と出る端末の 2 つだけである。回数は、Mac の DNS が約 3 万回、443 が約 3,500 回、SSH が約 120 回で、`localhost` は 443 が約 360 回、DNS が約 215 回、`vm-code` への SSH が 13 回だった。ポリシーを絞る材料としては、「DNS、443、SSH と、Prometheus・Alertmanager の Web だけを許す」で足りる。`localhost` の正体は未確認で、Tailscale の管理画面で、繋いでいる機器の名前を見て確かめる。端末名と IP は、公開のリポジトリに書かない。
- **Tailscale 側の ACL を絞る。** subnet router の SNAT で、Servers の VM からは、送信元がすべて `vm-infra` に見えるので、ER605 の ACL では、端末ごとに区別できない。タグ（`tag:subnet-router` など）と ACL で、「どの端末が、どこの、どのポートに入れるか」を、Tailscale 側で絞る（例: iPhone は `vm-apps` の 443 だけ、Mac は全部）。ER605 の ACL を絞る日（[ADR-0029](../../../adr/0029-stage3-acl-allow-all-then-tighten.md)）とそろえて行う。
- **exit node は、試す価値がある。** 利点: 公共 Wi-Fi で、通信を全部、家まで暗号化して運べる。外出先の DNS を、家の AdGuard に向けて、広告ブロックが外でも効く。海外から、日本の IP で出られる。引っ越し先が CGNAT でも使える。注意: 家の上り回線（建物の共用回線、二重 NAT。**上り速度は未測定**）と遅延が、外出先の速度になる。exit node の機器は、任意の通信を中継するので、**LAN に入れない形**（専用のノードで、VLAN と ACL により、インターネットへだけ出られる。LAN への通信は拒否）にする。管理画面で、exit node の承認が要る。
- **置き場所の案**: `vm-infra` から分けた、専用の小さな VM に、subnet router と exit node の両方を持たせる（置き場所は、[元の提案](vm-infra-split.md)で決める）。役割が増えるので、先に ACL を絞っておく。
- ER605 の ACL の試験は、Tailscale を切って行う（Mac は、家でも、Servers・Lab を Tailscale の経路で引くため）。
- 関係: 使い方の記録を締める作業は [#105](https://github.com/kanare-dev/homelab/issues/105)。ポリシーは `tailscale/policy.hujson` で管理している（[ADR-0040](../../../adr/0040-config-source-of-truth-by-location.md)）。
- 決めること（未決）: ポリシーの内容（記録の最終の集計のあと）。exit node を使うか、使うなら置き場所と LAN に入れない ACL。
- 採用を決めたら、設計書（[DNS 構成](../../../architecture/lld/network/dns.md)、[第6章 セキュリティ](../../../architecture/hld/06-security.md)）と ADR に移す。
