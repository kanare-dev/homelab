# DNS を冗長化する

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

DNS を冗長化する（2026-11-27 の ChatGPT のレビューから）。今は `vm-infra`（AdGuard、Unbound、CoreDNS）が 1 台だけで、止まると、家じゅうの名前解決と `*.lab.kanare.dev` が止まる（Management だけは、ルーターを DNS に使う）。案は、別の小さな機器（Raspberry Pi など）に 2 台目の AdGuard を置き、DHCP で 2 つ配る形。ただし、(1) 第2章の「冗長化はしない」方針を変えることになる。(2) 2 つ配ると、端末がどちらを使うかを選べず、広告ブロックや `lab.kanare.dev` の答えが食い違うと困る（[ADR 0024](../../../adr/0024-dhcp-dns-single-no-fallback.md) で、フォールバックを配らないと決めた理由）。2 台の設定を同じにする仕組み（AdGuard の設定の同期、CoreDNS のゾーンを両方に配る）が要る。採用するなら、ADR 0024 を見直す ADR を書く。

## Proxmox のホストを足すときの構成案（2026-12-07、検討中）

運用者は、将来 Proxmox のホストを足して DNS を冗長化するときに、どの構成が整うかに関心がある。次は、その案である。[vm-infra の分割](vm-infra-split.md)で DNS を LXC にすることを前提にする。

2 台のホストに同じ作りの LXC を 1 つずつ置き、DNS のサービス用の IP（`10.77.20.10`）を keepalived（VRRP）で持ち回る。

| 箱 | ホスト | IP |
| --- | --- | --- |
| `ct-dns01` | `pve01` | 自分の IP（例: `.15`） |
| `ct-dns02` | `pve02` | 自分の IP（例: `.16`） |
| サービス用の IP | 動いている側が持つ | `10.77.20.10` |

- DHCP が配る DNS は 1 つのままなので、端末がどちらを使うかを選ぶ問題が起きない。[ADR-0024](../../../adr/0024-dhcp-dns-single-no-fallback.md) の「フォールバックを配らない」理由とも衝突しない。DHCP、ACL の `grp-dns`、Tailscale の Split DNS は変えずに済む。
- AdGuard Home の設定と CoreDNS のゾーンは、すでにコードが正なので、同じ Ansible のグループに 2 台を入れれば揃う。同期のためのツールは足さない。クエリログと統計は、台ごとに分かれる。
- Proxmox のクラスタも HA も要らない。独立したホスト 2 台で成り立つ。[クラスタ化](../vision/proxmox-cluster-ha.md)とは別に進められる。
- keepalived は、プロセスが生きているかではなく、名前を引けるかを調べて、IP を渡すようにする。
- ルーターとスイッチは、単一障害点のまま残る。

### リバースプロキシと Tailscale

運用者は、Raspberry Pi は今は高いので、2 台目を足すなら小型 PC（TinyMiniMicro）の Proxmox になり、Caddy も冗長化することになると考えている（2026-12-07）。

- Caddy も DNS と同じ形にする。`ct-proxy01` と `ct-proxy02`（案 B なら VM 2 台）を置き、サービス用の IP を keepalived で持ち回る。Caddy 経由の名前は、このサービス用の IP に向ける。
- 後ろのサービスから見た送信元は、サービス用の IP ではなく、各台の IP である。UFW、`trusted_proxies`、`TRUSTED_PROXY` には、2 台分を書く。
- 証明書は、台ごとに DNS-01 で取る想定である（2 台が同時に取って問題が無いかは未確認）。
- Tailscale は、2 台目にも同じ経路を広告させれば、サブネットルーターの切り替えを Tailscale が行う（プランの条件は未確認）。keepalived は要らない。
- Caddy を冗長化しても、後ろのサービスが `pve01` にしか無ければ、`pve01` の停止中に使える画面はほとんど無い。効果を出すには、監視（`vm-monitoring`）などを `pve02` に置くことも合わせて決める。

決めること: `pve02` に置く VM、keepalived が unprivileged の LXC で動くか（未確認）、`pve02` を繋ぐスイッチのポートの設定。採用するときは、第2章の「冗長化はしない」方針を見直す ADR を書く。
