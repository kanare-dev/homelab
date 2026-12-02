# Proxmox ホストを 9.1 から 9.2 に更新する

**状態: 計画中（下書き）。** Issue: [#86](https://github.com/kanare-dev/homelab/issues/86)。`pve01` の Proxmox VE を 9.1.7 から 9.2 に上げ、保留中のパッケージ（248 件。うちセキュリティ修正 61 件。2026-11 時点）をまとめて入れる。この文書は下書きで、「未確認」と書いた項目は、実施の前に実機かリリースノートで確かめて書き直す。

- **全 VM が止まる。** カーネルと QEMU の更新を反映するために、ホストを再起動する。止まる時間は、再起動と VM の起動を合わせて 20 分ほどと見込んでいる（2026-11-24 のホスト名の変更が約 20 分だった。未確認）。
- **VM のディスクのバックアップは無い**（[ADR-0001](../../adr/0001-no-vm-backup.md)）。ホストの NVMe は 1 本だけなので、更新で VM のディスクが壊れても、戻す手段が無い。そのため、戻せないデータを先に退避する（手順 2）。
- **カーネルが 6.17 から 7.0 に上がる。** 2026-10-25 に NIC（e1000e）が送信を止めた障害（[INC-2026-10-25](../incidents/2026-10-25-nic-hardware-unit-hang.md)）の回避策が、新しいカーネルでも効くかを、再起動のあとに確かめる（手順 6）。
- 秘密の値と、機器の MAC アドレスは書かない（台帳へ）。

## 決めること

| 項目 | 内容 | 状態 |
| --- | --- | --- |
| VM ディスクのバックアップ | 取る（一部の VM だけ、または全部）か、取らずに受け入れるか。保存先は `local`（同じ NVMe、空き約 48GiB。2026-11-26）しかなく、thin pool は過剰割り当て（約 1.05 倍）なので、`vzdump` の `snapshot` モードが pool を使い切るおそれがある。容量を実測してから決める（手順 1） | 未決。[提案](../roadmap/proposals/offsite-backup.md)（検討中）と関係する |
| 実施する日と時間帯 | 全 VM が止まるので、DNS と Home Assistant が止まっても困らない時間にする | 未決 |
| 9.2 のリリースノートの確認 | 破壊的変更と既知の不具合を読み、この文書に書く | 手順 0 |

## リリースノートから分かったこと（二次情報。実施の前に、公式で確かめる）

2026-12-02 に Web の検索で調べた。公式のロードマップのページ（[Roadmap - Proxmox VE](https://pve.proxmox.com/wiki/Roadmap)）の既知の問題は、一部しか読めていないので、全文を読み直す。

- 9.2 は、Debian 13（Trixie）ベースで、カーネル 7.0、QEMU 11.0、LXC 7.0、ZFS 2.4 になる。出典は[比較の記事](https://blog.gntech.me/posts/2026-05-22-proxmox-9-2-upgrade-guide/)など。リリース日は記事によって食い違う。
- 公式の既知の問題として、次が載っている。`pve01` が当たるかを確かめる。
  - 起動ローダーを `proxmox-boot-tool` で管理している機器で、9.2 が足した memtest86+ の起動項目が選ばれることがある（OVH の機器で報告）。`pve01` が `proxmox-boot-tool` を使うかを、手順 0 で確かめる。
  - Windows の VM（ホストの CPU 種別と VBS）が一瞬止まることがある。`vm-windows` は削除済みなので、当たらない。
  - HA の更新が止まることがある。`pve01` は単体で、HA を使わないので、当たらない見込み。
- 二次情報（ブログ）では、カーネル 7.0 で LXC が起動しない報告と、GPU パススルーが動かなくなった報告がある。`pve01` に LXC と GPU パススルーは無いので、当たらない見込み。
- cgroup v1 を前提にした LXC の設定は、非推奨になる。LXC は使っていないので、影響しない。

## 影響するもの

| 場所 | 影響 | 直し方 |
| --- | --- | --- |
| VM と、その上のサービス | 再起動の間、止まる。DNS（`vm-infra`）が止まると、`vm-monitoring` の外形監視も失敗する | 手順 4。サイレンスを設定し、起動順（[VM 自動起動・停止](../runbooks/01-vm-startup-shutdown.md)）どおりに戻ることを確かめる |
| VM の中の DB（Home Assistant、n8n など） | 強制停止になると壊れるおそれがある | `startup` の `down` の秒数で正常停止を待つ。手順 4 で、停止のログを見る |
| `proxmox-widget-toolkit` | 更新で `proxmoxlib.js` が入れ替わり、`pve-nag-buster` のフックが走る。管理画面が開かなくなる可能性がある（[INC-2026-10-22-b](../incidents/2026-10-22-pve-webui-broken-by-ansible-patch.md)） | [PVE の管理画面が開かないとき](../runbooks/13-pve-webui-recovery.md) |
| NIC の回避策（`ethtool -K nic0 tso off gso off gro off`） | カーネルが変わると、NIC の名前（`nic0`）や、ドライバの動作が変わる可能性がある | 手順 6 で、`ethtool -k nic0` の値と `Hardware Unit Hang` のログを確かめる |
| `ansible/roles/proxmox` | 更新後に、既存のタスクが壊れないか | 手順 6 で、`ansible-playbook playbooks/proxmox.yml` を実行し、`changed=0` になることを確かめる |
| 文書 | `docs/architecture/lld/platform/proxmox-host.md` の OS とカーネルの版、変更履歴 | 手順 7 |

## 今の状態（未確認。実施の直前に確認する）

次のコマンドで確かめて、結果をこの節に書き直す。

- `pveversion -v`、`uname -r`。9.1.7 と、カーネル 6.17.2-1-pve のはずである。
- `apt update && apt list --upgradable`。保留の件数と、`pve-manager`、`proxmox-kernel-*`、`qemu-server`、`pve-qemu-kvm` の版。更新の中身を読み、公式のリリースノートと照らす。
- `proxmox-boot-tool status`。使っていれば、memtest86+ の項目が入るかを確かめる。
- `lvs`、`vgs`、`df -h /var/lib/vz`。thin pool の使用率（`Data%`、`Meta%`）と、`local` の空き。
- `qm list`。全 VM の VMID と状態。`onboot` の VM がすべて running のはずである。
- `ethtool -k nic0 | grep -E "tcp-segmentation|generic-segmentation|generic-receive"` と、`journalctl -k | grep -c "Hardware Unit Hang"`。回避策が効いている基準値として控える。
- `terraform plan`（`terraform/proxmox/`）が、変更 0 件であること。

## 0. 準備（当日の前）

- [ ] 公式のリリースノートと既知の問題を全文読み、上の節を書き直す。`proxmox-boot-tool` を使うかも確かめる。
- [ ] 「今の状態」のコマンドを実行し、結果を書く。thin pool に、`vzdump` の分の余裕があるかを判断する。
- [ ] 「決めること」のバックアップの方針を決める。取る場合は、対象の VM、保存先、`stop` か `snapshot` かを、この文書に書く。
- [ ] 物理コンソール（キーボードとモニター）をすぐ繋げられるようにする。Mac に、有線の口（SG2210P の p6、緊急用）がある。
- [ ] 平日の 9〜18 時を避け、実施の日時を決める。
- [ ] Alertmanager のサイレンスを、実施の直前に設定できるようにしておく（手順 4）。外部の Heartbeat（INC-2026-10-25 で入れたもの）が、止まる間に通知を出すかも確かめる。

## 1. 容量を測る

`pve01` に、SSH で入る。**読み取りのコマンドだけを実行する。**

```bash
lvs -a
vgs
df -h /var/lib/vz
pvesm status
```

thin pool の使用率が高い場合（目安は 80% 以上。未確認）は、`vzdump` を取らない。取る場合の見積もりは、VM のディスクの使用量の合計を圧縮率で割って出す（提案では、zstd で 20〜35GB の見込み。未検証）。

## 2. 戻せないデータを退避する

VM の中にしかないデータを、先に手元へ取る。

- [ ] Omada の手動バックアップ（コントローラーとサイトの 2 つ）を、iCloud Drive の `homelab/` に保存する（`omada-backup` skill）。
- [ ] `make ha-config-pull`、`make n8n-workflows-pull`、`make freshrss-opml-pull FRESHRSS_USER=<ユーザー名>` を実行し、差分があればコミットする（[バックアップの手順](../runbooks/06-backup-restore.md)）。
- [ ] 非公開の台帳（`private/secrets-inventory.md`）に、SSH 鍵、`terraform.tfstate`、証明書が揃っているかを確かめる。age 秘密鍵が iCloud Keychain にあるかも確かめる。
- [ ] ホストの設定を退避する。

```bash
cp -a /etc/network/interfaces /root/interfaces.bak-$(date +%Y%m%d)
tar czf /root/etc-pve.bak-$(date +%Y%m%d).tgz --exclude=pve/priv -C /etc pve
```

退避したファイルを、Mac の iCloud Drive の `homelab/` にもコピーする（`scp`）。`/etc/pve` の退避には、VM の設定が入っている。Git には入れない。

## 3. VM のディスクのバックアップ（決めたあとに書く）

「決めること」で、取ると決めた場合だけ実施する。手順と、戻し方（`qmrestore`）は、決めたあとにここへ書く。取らないと決めた場合は、その旨を、受け入れるリスクとして実施の記録に書く。

## 4. 更新して再起動する

- [ ] 作業の直前に、Alertmanager のサイレンスを設定する（`TargetDown`、`PveVmStopped`、`ServiceProbeFailed` など。期間は 1 時間ほど）。
- [ ] 更新を入れる。

```bash
apt update
apt dist-upgrade
```

`apt` が、設定ファイルの上書きを聞いてきたら、既定（現在のものを残す）を選び、どのファイルかを記録する（未確認）。

- [ ] 更新の途中で出たエラーと警告を記録する。管理画面が開かなければ、[手順書](../runbooks/13-pve-webui-recovery.md)に従う。
- [ ] 再起動する。ホストの再起動は、全 VM に ACPI のシャットダウンを送り、`startup` の `down` の秒数まで待つ。

```bash
reboot
```

- [ ] 再起動の間、物理コンソールで、起動の様子を見る（ネットワークが戻らないとき、SSH では見えない）。

## 5. 起動を確かめる

- [ ] `pveversion -v` が 9.2 になり、`uname -r` が 7.0 系になっている。
- [ ] `qm list` で、`onboot` の VM がすべて running になっている。起動の順序は、[VM 自動起動・停止](../runbooks/01-vm-startup-shutdown.md#起動順序)の表のとおりである。
- [ ] 管理画面（`https://pve.lab.kanare.dev`）が開く。開かなければ、ブラウザのキャッシュを消してから、[手順書](../runbooks/13-pve-webui-recovery.md)を見る。
- [ ] `journalctl -b -p err` で、ブート時のエラーを確かめる。

## 6. サービスと既存の対策を確かめる

- [ ] DNS（`dig @10.77.20.10 <内部の名前>`）と、外部の名前の解決が通る。
- [ ] Omada の画面が開き、`ap01` と `sw01` がオンラインになっている。
- [ ] Prometheus で、`TargetDown` が無く、`pve01` の exporter が `up` になっている。サイレンスを解除する。
- [ ] NIC の回避策が効いている。`ethtool -k nic0`（名前が変わっていれば `ip link` で探す）で、TSO、GSO、GRO が `off` であり、`journalctl -k | grep "Hardware Unit Hang"` に新しい出力が無い。
- [ ] `ansible-playbook playbooks/proxmox.yml` を実行して、`changed=0` で終わる。`changed` が出たら、内容を記録する。
- [ ] `terraform plan` が、変更 0 件である。
- [ ] thin pool の使用率が、更新の前と大きく変わっていない。
- [ ] `vm-omada` のメモリが、更新の前と大きく変わっていない（INC-2026-11-09）。

## 7. 文書を直す

- [ ] `docs/architecture/lld/platform/proxmox-host.md` の OS とカーネルの版を直し、変更履歴に 1 行足す。
- [ ] 設定変更が、監視や容量に影響したときは、[監視・アラート](../../architecture/lld/platform/monitoring.md)の「容量の上限設定」を直す。
- [ ] この文書の状態を「実施済み」にし、「実績」の節に、予測が外れた点を書く。繰り返し使える手順があれば、Runbook（[更新手順](../runbooks/02-updates.md)など）に抜き出す。
- [ ] [提案: 取り直せないデータを VM の外へバックアップする](../roadmap/proposals/offsite-backup.md)に、今回の判断（取った、または取らなかった理由）を書き足す。
- [ ] #86 を閉じる。

## 戻し方

更新後にホストが起動しない、または VM が壊れたときの戻し方は、事前に確定していない。次の順に考える。

1. カーネルだけの問題なら、起動時に、前のカーネル（6.17.2-1-pve）を選ぶ。`proxmox-boot-tool kernel list` で、前のカーネルが残っているかを、手順 0 で確かめる（未確認）。
2. 管理画面だけの問題なら、[手順書](../runbooks/13-pve-webui-recovery.md)に従う。
3. VM のディスクが壊れたら、手順 3 で取ったバックアップから戻す。バックアップが無い VM は、Terraform と Ansible で作り直し、手順 2 で退避したデータを戻す（[災害対策](../../architecture/hld/02-reliability.md)）。

## 実績

実施したあとに書く。
