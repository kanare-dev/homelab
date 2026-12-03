# 変更作業

一度きりの変更作業の手順書と、その実施の記録を置く。何度も使う手順（日常の運用と障害対応）は [Runbook](../runbooks/README.md) に置く。分け方は [ADR-0049](../../adr/0049-split-one-off-changes-from-runbooks.md) で決めた。

## 書き方

ファイル名は `<名前>.md` にし、番号は付けない。冒頭に `**状態:**` の行を置き、次のどちらかを書く。手順書を使う作業に Issue があれば、同じ行に Issue の番号（`#N`）を書き、Issue からもこの手順書にリンクする。

- 計画中: 手順を書いたが、まだ実施していない。
- 実施済み: 実施した。日付を書く。

実施したら、手順書を消さずに、実施の記録として残す。当日の経過、予測が外れた点、次に同じ作業をするときの補正を、同じ文書に書く。障害の記録（[incidents/](../incidents/README.md)）と同じ扱いで、あとから書き換えない。

実施の記録の中に、障害のときなどに繰り返し使える手順があれば、[Runbook](../runbooks/README.md) に抜き出すか、Runbook からリンクする。

## 一覧

| 作業 | 状態 |
| --- | --- |
| [Proxmox ホストを更新する（9.1 から 9.3。#86 の題は 9.2）](pve-upgrade-9-2.md) | 計画中（下書き。[#86](https://github.com/kanare-dev/homelab/issues/86)） |
| [スイッチのポートを、役割ごとのポートプロファイルに移す](switch-port-profiles.md)（ADR-0050） | 実施済み（2026-11-30。[#119](https://github.com/kanare-dev/homelab/issues/119)） |
| [段階 4: Buffalo を EAP653 に置き換え、SSID ごとに VLAN を出す](network-stage-4-ap.md) | 実施済み（2026-11-30。[#102](https://github.com/kanare-dev/homelab/issues/102)） |
| [Omada の設定を、あるべき姿にそろえる](omada-align-to-target.md)（IGMP、SFP ポート、Blackhole） | 実施済み（2026-11-30。[#109](https://github.com/kanare-dev/homelab/issues/109)） |
| [ゲートウェイの ACL を絞る](network-acl-tighten.md)（ADR-0029、ADR-0034） | 実施済み（2026-11-27） |
| [Proxmox ホストの名前を `pve01` に変える](rename-pve-host-to-pve01.md) | 実施済み（2026-11-24） |
| [既定のネットワークを VLAN10 に統合する](merge-default-network-into-vlan10.md)（ADR-0032） | 実施済み（2026-11-20） |
| [Proxmox ホストを VLAN10（`vmbr0.10`）に移す](pve-move-to-vmbr0-10.md) | 実施済み（2026-11-19） |
| [段階 3b: 管理系を VLAN10 へ移す](network-stage-3b-management-vlan10.md) | 実施済み（2026-11-19） |
| [段階 3 の当日の作業（VLAN と `10.77.x.x` への一斉切り替え）](network-cutover-stage-3.md) | 実施済み（2026-11-17） |
| [段階 3 のリハーサル](network-stage-3-rehearsal.md) | 実施済み |
| [段階 1・2 の当日の作業（ER605・SG2210P の導入）](network-cutover-stage-1-2.md) | 実施済み（2026-11-06） |
