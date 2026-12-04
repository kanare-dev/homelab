# Proxmox ホストを 9.1 から 9.3 に更新する

**状態: 計画中（下書き）。** Issue: [#86](https://github.com/kanare-dev/homelab/issues/86)。`pve01` の Proxmox VE を 9.1.7 から 9.3.1 に上げ、保留中のパッケージ（289 件。うちセキュリティ修正 61 件。2026-12-03 時点）をまとめて入れる。リポジトリが 9.2 のあとも進んだので、上がる先は 9.2 ではなく 9.3 である。ファイル名の `9-2` は、最初に 9.2 を想定していた名残で、Issue からのリンクを保つために変えていない。この文書は下書きで、「未確認」と書いた項目は、実施の前に実機かリリースノートで確かめて書き直す。

- **全 VM が止まる。** カーネルと QEMU の更新を反映するために、ホストを再起動する。止まる時間は、再起動と VM の起動を合わせて 20 分ほどと見込んでいる（2026-11-24 のホスト名の変更が約 20 分だった。未確認）。
- **VM のディスクのバックアップは無い**（[ADR-0001](../../adr/0001-no-vm-backup.md)）。ホストの NVMe は 1 本だけなので、更新で VM のディスクが壊れても、戻す手段が無い。そのため、戻せないデータを先に退避する（手順 2）。
- **カーネルが 6.17 から 7.0 に上がる見込み**（「今の状態」を見る）。 2026-10-25 に NIC（e1000e）が送信を止めた障害（[INC-2026-10-25](../incidents/2026-10-25-nic-hardware-unit-hang.md)）の回避策が、新しいカーネルでも効くかを、再起動のあとに確かめる（手順 6）。
- 秘密の値と、機器の MAC アドレスは書かない（台帳へ）。

## 所要時間と、始めてよい条件

実施の日は、先に決めず、時間に余裕があるときに行う。そのために、所要時間の見込みと、始めてよい条件を、ここに書く。所要時間は、予行（2026-12-04）で測った値と、公式の情報からの見積もりであり、`apt` のダウンロードと更新のインストールの時間は、測っていない。

| 区分 | 内容 | 見込み |
| --- | --- | --- |
| VM は動いたまま | 手順 1〜3（容量の実測、退避、ダンプ、Mac への写し） | 30〜40 分。ダンプは、`vm-dev` の 10GiB で 19 秒、Mac への写しは 1.07GB で約 18 秒（約 60MB/s）だった。3 台の合計約 15GB なら、ダンプに数分、写しに 4〜5 分、ハッシュの比較に数分と見込む。残りは、Omada のバックアップと、各退避のコマンドと確認 |
| **全 VM が止まる** | 手順 4〜5（更新、再起動、起動の確認） | 20〜30 分。2026-11-24 のホスト名の変更が、再起動と VM の復帰を含めて約 20 分だった。今回は、更新のインストールが加わる（289 件。時間は未測定）。停止の待ちは、`down` の秒数の上限で 60 秒前後、起動の待ちは `up` の合計で約 90 秒 |
| VM は動いている | 手順 6〜7（サービスと既存の対策の確認、文書の更新） | 20〜30 分 |
| 合計 | | 約 1.5〜2 時間。そのうち、全 VM が止まるのは 20〜30 分 |
| 戻すとき | 手順 3.4（ダンプからの復元）は、1 台あたり数分。ただし、原因の切り分けに時間がかかる | 余裕を 30 分以上見る |

**始めてよい条件**（すべて満たすときに始める。1 つでも満たさなければ、日を改める）:

- [ ] 2 時間以上、`pve01` の前（または、物理コンソールを繋げる場所）にいられる。更新の途中で、手を離せない。
- [ ] DNS（`vm-infra`）、Home Assistant、Omada コントローラーが、20〜30 分止まっても困らない。ほかの作業や、リモートからの接続で、`homelab` を使っていない。
- [ ] Mac の空きが 30GB 以上、`pve01` の `local` の空きが 30GB 以上、thin pool の使用率が 80% 未満（手順 3.1）。
- [ ] 実施の直前に、「実施の直前の確認」で「今の状態」を測り直し、更新の件数と版が、この文書と大きく違わない。
- [ ] 作業中に、`terraform apply` や `ansible-playbook` を動かさない（Mac の別の作業と衝突しない）。

## 決めること

| 項目 | 内容 | 状態 |
| --- | --- | --- |
| VM ディスクのバックアップ | **取る**（2026-12-03、運用者が了承した方針）。`local` に取り、Mac に写す。対象は、`vm-omada`（112）、`vm-apps`（120）、`vm-monitoring`（113）。S3 は使わない（別の作業。[提案](../roadmap/proposals/offsite-backup.md)） | 決定。詳細は手順 3 |
| 実施する日と時間帯 | 日時は決めない。所要時間（約 1.5〜2 時間。全 VM が止まるのは 20〜30 分）と、「始めてよい条件」を満たす時間があるときに行う | 決定（2026-12-04） |
| 9.3 のリリースノートの確認 | 破壊的変更と既知の不具合を読み、この文書に書く（9.2 と 9.1 の分も読んだ） | 手順 0 で完了 |

## リリースノートから分かったこと

2026-12-04 に、公式のロードマップのページ（[Roadmap - Proxmox VE](https://pve.proxmox.com/wiki/Roadmap)）を、Claude Code のサブエージェントに読ませて調べた。9.3、9.2、9.1 の節は、原文を通して読んだ。9.3、9.2、9.1 の既知の問題と、更新履歴の破壊的変更も、原文で確かめた（9.0 以前は読んでいない）。サブエージェントは、引用の長さに制限があったので、全文の転載ではなく、要点の確認である。

`pve01` に関係しうるものと、確かめた結果は次のとおりである。

| 公式の記載 | `pve01` への影響 |
| --- | --- |
| 9.3 の既知の問題: ファイアウォールの規則の検証が厳しくなり、以前は通った規則が拒否または読み飛ばされる。更新後に、システムログで読み飛ばしの警告を確かめるよう書かれている | 当たらない。PVE のファイアウォールは `disabled`（2026-12-04 に確認）で、どの VM も `firewall=1` ではない |
| 9.3: 既存のゲストにバックアップを戻すとき、別のゲストのバックアップだと拒否される。`allow-identity-mismatch` で上書きできる（`force` だけでは足りない） | 当たりうる。予行（2026-12-04）は、9.1 で行った。更新のあとに、同じ VMID に戻す手順（3.4）が通るかは、更新後に確かめる必要がある |
| 9.3: ゲストに固有の ID（`uid`）が付く。9.3 のノードが、初めて設定を書くときに付く。単体のノードにも、ID（`/etc/pve/cluster-id`）が付く。また、VM の起動に `VM.PowerMgmt` の権限が要る（作成、復元、スナップショットの巻き戻しのあと。9.2） | 権限は問題ない（`root@pam` で操作する）。更新のあと、VM の設定ファイルが書き換わる。更新の前に取ったダンプとの関係（戻したときに ID が食い違うか）は、確かめていない |
| 9.3: クラスタの CA の証明書が、更新のあとに 1 度だけ更新される。証明書を厳密に検証するクライアントは、新しい CA に入れ替える必要がある | 影響しない見込み。Caddy は `tls_insecure_skip_verify`、Terraform は `pm_tls_insecure = true` で、`pve01` の証明書を検証していない。リポジトリの中で、`pve01` の API に、証明書を検証して繋ぐものは見つからなかった（grep の範囲） |
| 9.2: `proxmox-boot-tool` を使う機器で、memtest86+ の起動項目が選ばれる | 当たらない。`pve01` は `proxmox-boot-tool` を使っていない |
| 9.2、9.3: Windows の VM（ホストの CPU 種別と VBS）が一瞬止まる | 当たらない。Windows の VM は無い |
| 9.1 の既知の問題: NVIDIA vGPU、Dell PowerEdge でカーネル 6.17 が起動しない、LINSTOR/DRBD、AMD Zen5 の `RDSEED` | 当たらない。vGPU、DRBD は使わず、機器は ThinkCentre M70q（Intel）である |
| 9.2: 起動用の ISO のカーネルが、megaraid_sas の RAID コントローラーと NVMe の JBOD で問題を起こす。7.0.14-15 で直った | 当たらない。RAID コントローラーも JBOD も使わず、入るカーネルは 7.0.14-31 |
| 9.2 と 9.3: HA、iSCSI、ZFS、Ceph、LXC に関する項目 | 当たらない。単体のホストで、LVM-thin と QEMU の VM だけを使っている |

公式のページに**書かれていなかった**ことは、次のとおりである（問題が無いという意味ではない）。

- カーネル 7.0 と、Intel の `e1000e`、NVMe の組み合わせの問題。NIC の回避策が効くかは、更新のあとに実機で確かめる（手順 6）。
- `libzfs` や ZFS のパッケージが、更新で削除されること。シミュレーションでは、`libzfs6linux` が削除される。`pve01` に ZFS のプールは無い（`zpool list` は、`no pools available`。2026-12-04）ので、影響は小さい見込みである。
- apt のリポジトリ（`pve-no-subscription`）の変更。

## 影響するもの

| 場所 | 影響 | 直し方 |
| --- | --- | --- |
| VM と、その上のサービス | 再起動の間、止まる。DNS（`vm-infra`）が止まると、`vm-monitoring` の外形監視も失敗する | 手順 4。サイレンスを設定し、起動順（[VM 自動起動・停止](../runbooks/01-vm-startup-shutdown.md)）どおりに戻ることを確かめる |
| VM の中の DB（Home Assistant、n8n など） | 強制停止になると壊れるおそれがある | `startup` の `down` の秒数で正常停止を待つ。手順 4 で、停止のログを見る |
| `proxmox-widget-toolkit` | 更新で `proxmoxlib.js` が入れ替わり、`pve-nag-buster` のフックが走る。管理画面が開かなくなる可能性がある（[INC-2026-10-22-b](../incidents/2026-10-22-pve-webui-broken-by-ansible-patch.md)） | [PVE の管理画面が開かないとき](../runbooks/13-pve-webui-recovery.md) |
| NIC の回避策（`ethtool -K nic0 tso off gso off gro off`） | カーネルが変わると、NIC の名前（`nic0`）や、ドライバの動作が変わる可能性がある | 手順 6 で、`ethtool -k nic0` の値と `Hardware Unit Hang` のログを確かめる |
| `ansible/roles/proxmox` | 更新後に、既存のタスクが壊れないか | 手順 6 で、`ansible-playbook playbooks/proxmox.yml` を実行し、`changed=0` になることを確かめる |
| 文書 | `docs/architecture/lld/platform/proxmox-host.md` の OS とカーネルの版、変更履歴 | 手順 7 |

## 今の状態（2026-12-03 12:38 に、読み取りのコマンドだけで測った）

実施の直前に、もう一度測って書き直す。`apt update` は実行していないので、更新の一覧は、2026-12-02 22:39 に取得した情報（Proxmox のリポジトリ）に基づく。

| 項目 | 測った値 |
| --- | --- |
| 版 | `pve-manager` 9.1.7、`proxmox-ve` 9.1.0、`pve-qemu-kvm` 10.1.2-3、`qemu-server` 9.0.30、`proxmox-widget-toolkit` 5.2.10。カーネルは 6.17.2-1-pve。稼働は 1 週間と 1 日 |
| 更新の件数 | 289 件（#86 に書いた 248 件より増えた） |
| **更新後の版** | **`pve-manager` 9.3.1、`proxmox-ve` 9.3.0、`pve-qemu-kvm` 11.1.3-4、`qemu-server` 9.2.24。9.2 ではなく、9.3 に上がる**。リポジトリが 9.2 のあとも進んだため |
| カーネル | `apt-get -s dist-upgrade` の結果では、`proxmox-kernel-7.0.14-31-pve` と `proxmox-kernel-6.17.13-21-pve` の両方が入る。既定のカーネル（`proxmox-default-kernel` 2.1.0）は 7.0 に依存する。起動するのは、版番号が最も新しい 7.0 の見込み（GRUB の既定。未確認）。今の 6.17.2-1 も残るので、起動時に選べば戻せる |
| 削除されるパッケージ | `libzfs6linux` が削除される（シミュレーションの結果）。ZFS のプールは使っていない見込み（`zpool list` は未確認） |
| 起動ローダー | `proxmox-boot-tool` は使っていない（`/etc/kernel/proxmox-boot-uuids` が無い）。memtest86+ の既知の問題は、当たらない |
| リポジトリ | `pve-no-subscription` が有効で、`pve-enterprise` と ceph は無効。Debian は trixie |
| ストレージ | `local-lvm`（thin pool、155.6GiB）の使用率は、データ 36.76%、メタデータ 2.46%（使用 約 57GiB）。VG の空きは 2.0GiB。`local`（`/` と同じ LV、68GiB）は、使用 17GiB、空き 48GiB。VM のディスクの割り当ての合計は 160GiB で、pool を少し超える（過剰割り当て）。使用量が一番多い VM は、`vm-code`（30GiB のうち 67%、約 20GiB） |
| VM | 111 `vm-infra`、112 `vm-omada`、113 `vm-monitoring`、120 `vm-apps`、121 `vm-dev`、122 `vm-code` が running。9000 `ubuntu-cloud`（テンプレート）は stopped。`vm-dev` 以外は `onboot: 1`。`startup` は、手順書（[VM 自動起動・停止](../runbooks/01-vm-startup-shutdown.md)）と一致 |
| `vzdump` | ジョブは無い（`/etc/pve/vzdump.cron` は空） |
| NIC | ドライバは `e1000e`。`nic0` の TSO、GSO、GRO は off。今回の起動後に `Hardware Unit Hang` は 0 件 |
| メモリ | 23GiB のうち、使用 18GiB、`available` 4.8GiB |
| 今回の起動後のエラー（`journalctl -b -p err`） | `pveproxy` の inotify の警告と、`10.77.20.10`（`vm-infra`）からの `root@pam` の認証失敗（11 月下旬に数回）。今回の更新とは関係が無い見込み。認証失敗の出どころは未確認 |
| 未実施 | `terraform plan`（手元の Mac で実行する。「実施の直前の確認」で行う）、`zpool list`、更新のパッケージ一覧の全文の確認 |

## 0. 準備（当日の前）

- [x] 公式のリリースノートを読み、上の節に書いた（2026-12-04。`proxmox-boot-tool` は使っていない）。9.3、9.2、9.1 の既知の問題は、原文で確かめた。
- [x] 同じ VMID に `--force` で戻す予行（手順 3.4.1）を、`vm-dev`（121）で行い（2026-12-04 に実施。更新の前の分）、結果を「予行の記録」に書く。更新の前に、本番と同じ戻し方が通ることを確かめるためである。
- [x] 実施の日時は決めない。「所要時間と、始めてよい条件」を満たす時間があるときに行う（2026-12-04、運用者の方針）。

## 実施の直前の確認（手順 1 の前）

次の項目は、実施の日の当日に、手順 1 の前に行う。どれも、`pve01` の設定は変えない。

- [ ] 物理コンソール（キーボードとモニター）を、すぐ繋げられる場所に置く。Mac に、有線の口（SG2210P の p6、緊急用）がある。
- [ ] 「今の状態」のコマンドを実行し、結果を書き直す。thin pool に、`vzdump` の分の余裕があるかを判断する。更新の件数と版が、この文書と大きく違わないことを確かめる。
- [ ] 手順 3 の容量の条件（`local` の空き）を、手順 1 の実測で確かめる。足りなければ、対象を絞る。
- [ ] Mac に、ダンプの保存先（`~/Backups/homelab-pve-dumps/`。Git のリポジトリと iCloud Drive の外）を作り、空きが 30GB 以上あることを確かめる（2026-12-04 時点で 342GiB）。
- [ ] Alertmanager のサイレンスを、手順 4 の直前に設定できるようにしておく。外部の Heartbeat（INC-2026-10-25 で入れたもの）が、止まる間に通知を出すかも確かめる。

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
- [ ] `vm-code`（ダンプを取らない）に、失ってはいけない作業が無いことを確かめる。各リポジトリで、`git status --short` と、`git log @{u}..HEAD` を見る。2026-12-04 に見たときは、`~/dotfiles` に未 commit の変更が 2 件あった（`git/.gitconfig` の SSH 署名の設定と、`claude/settings.json` の `moshi-hook` の hooks。どちらも `vm-code` の絶対パスを含み、ツールが書き足したもの）。これは、`vm-code` を作り直したときに、ツールを入れ直せば戻るので、失ってよいと判断した（運用者の了承、2026-12-05）。放置し、commit も破棄もしない。ほかに、新しい未 commit・未 push が増えていないかを、実施の直前に見る。Git の外にある `~/.claude` なども、失ってよいかを決める。
- [ ] ホストの設定を退避する。

```bash
cp -a /etc/network/interfaces /root/interfaces.bak-$(date +%Y%m%d)
tar czf /root/etc-pve.bak-$(date +%Y%m%d).tgz --exclude=pve/priv -C /etc pve
```

退避したファイルを、Mac の iCloud Drive の `homelab/` にもコピーする（`scp`）。`/etc/pve` の退避には、VM の設定が入っている。Git には入れない。

## 3. VM のディスクのバックアップを取る

今回は重い更新（QEMU のメジャー更新、カーネルの系列の変更、PVE のマイナーバージョンの更新）なので、VM のダンプを取る。軽い更新と中くらいの更新では取らない（更新の種類ごとの扱いは、実施のあと、`runbooks/02-updates.md` に抜き出す）。

方針は、「`local` に取り、Mac に写し、更新が成功してから `local` のダンプを消す」である。目的は、ホストの NVMe の故障への備えではなく、更新に失敗したときに VM を戻すことである。S3 などの外部への保存は、この手順に含めない。

対象は、VM の中にしかないデータを持つ 3 台とする。

| VMID | VM | 取る理由 |
| --- | --- | --- |
| 112 | `vm-omada` | Omada の設定が VM の中にある。手動のバックアップも、手順 2 で取る |
| 120 | `vm-apps` | Home Assistant の `.storage/`、n8n の認証情報、FreshRSS のデータがある |
| 113 | `vm-monitoring` | Prometheus と Grafana の履歴。失ってもよい扱いだが、`local` に余裕があれば取る |

`vm-apps` のダンプは、Home Assistant の `.storage/` と DB、n8n の認証情報と実行履歴、FreshRSS のユーザーと記事の、**唯一の控え**になる（[バックアップの状況](../../architecture/hld/02-reliability.md#バックアップの状況)の表で「なし」の行。手順 2 で取る YAML、ワークフロー、購読リストには含まれない）。クラッシュコンシステントなダンプなので、戻すときは、起動時の復旧に頼る。

`vm-infra`（111）、`vm-code`（122）、`vm-dev`（121）は取らない。Terraform と Ansible で作り直せ、Git に入っていない作業を置かない運用である（[ADR-0001](../../adr/0001-no-vm-backup.md)）。

### 3.1 容量を確かめる

次の条件を、**すべて**満たしたときだけ進める。満たさなければ、対象を絞るか、中止して運用者に相談する。

- [ ] 手順 1 で測った `local` の空きが、取るダンプの見積もりの合計に、15GiB を足した値より大きい（ルートの LV を埋めると、ホストが動かなくなるため）。
- [ ] thin pool の使用率が、80% 未満である。
- [ ] 見積もりは、**1 台目を取ったあとの実際のサイズ**で出し直す。

必要な容量の見積もりは、次のとおりである（2026-12-04）。予行で、`vm-dev` の使用量約 3.3GiB が、ダンプ 1.07GB（約 3 割）になった。圧縮の効き方は VM によって違うので、3〜6 割の幅で見る。

| VM | ディスクの使用量（thin pool の使用率から） | ダンプの見積もり |
| --- | --- | --- |
| `vm-omada`（112） | 約 5.7GiB（20GiB の 28.6%） | 約 2〜4GB |
| `vm-apps`（120） | 約 10.5GiB（40GiB の 26.3%） | 約 3〜6GB |
| `vm-monitoring`（113） | 約 7.6GiB（40GiB の 18.9%） | 約 2〜5GB。Prometheus のデータは圧縮が効きにくい |
| 合計 | 約 24GiB | **約 7〜15GB** |

- **`pve01` の `local`:** 空きは 47〜48GiB なので、合計 15GB のダンプを置いても、約 32GiB が残る。「15GiB を足した値より大きい」の条件を、余裕をもって満たす。
- **Mac:** ダンプの合計の約 15GB に余裕を足して、**空きが 30GB あれば足りる**。最低でも 20GB は要る。今の空きは 342GiB（2026-12-04）で、問題ない。
- ダンプは、使い終わったら消す（3.5）。Mac と `local` の両方で、更新が成功したあとに消し、Mac に残すのは 1〜2 週間までにする。

### 3.2 取る

`pve01` で、小さい VM から 1 台ずつ実行する。

```bash
# 例: vm-omada（112）
vzdump 112 --storage local --mode snapshot --compress zstd --notes-template '{{guestname}} before pve upgrade'
ls -lh /var/lib/vz/dump/
df -h /var/lib/vz
```

- [ ] 1 台取るたびに、ダンプのサイズと `local` の空きを控え、3.1 の条件をもう一度確かめる。
- [ ] 実行中の VM に対する `snapshot` モードは、QEMU が動いたまま取る。VM が一瞬重くなることがある。3 台とも `agent: 0`（QEMU のゲストエージェントは無効。2026-12-03 に確認）なので、ファイルシステムは静止せず、クラッシュコンシステントなダンプになる。DB（`vm-apps` の Home Assistant、n8n）は、戻したときに、起動時の復旧で立ち上がる前提である（未検証）。
- [ ] 取れたら、ダンプの整合を確かめる。

```bash
zstd -t /var/lib/vz/dump/vzdump-qemu-112-*.vma.zst
```

### 3.3 Mac に写す

Mac から `pve01` へ SSH で入れる（Trusted → Management は、すでに使っている経路。ACL の変更は要らない）ので、Mac から引き取る。

```bash
mkdir -p ~/Backups/homelab-pve-dumps/<日付>
rsync -av --partial --progress pve01:/var/lib/vz/dump/ ~/Backups/homelab-pve-dumps/<日付>/
# 両方のハッシュを比べる
ssh pve01 'cd /var/lib/vz/dump && sha256sum vzdump-qemu-*.vma.zst'
(cd ~/Backups/homelab-pve-dumps/<日付> && shasum -a 256 vzdump-qemu-*.vma.zst)
```

- [ ] 2 つのハッシュが一致する。
- [ ] ダンプを、Git のリポジトリと iCloud Drive の中に置かない（大きく、VM の中の秘密を含むため）。保存先は、「実施の直前の確認」で作ったフォルダにする。
- [ ] 値（ハッシュ）は、手順書や記録に書かない。

### 3.4 戻し方（確かめていない手順）

更新のあとに、VM が壊れたとき、同じ VMID に戻す。**戻す前に、運用者に確認する。** 壊れた VM のディスクを上書きするため。

```bash
# Mac から、ダンプを pve01 に戻す（local のダンプを先に消していた場合）
rsync -av ~/Backups/homelab-pve-dumps/<日付>/vzdump-qemu-112-*.vma.zst pve01:/var/lib/vz/dump/

# pve01 で、VM を止めてから、同じ VMID に戻す
qm stop 112
qmrestore /var/lib/vz/dump/vzdump-qemu-112-<日時>.vma.zst 112 --force --storage local-lvm
qm start 112
```

- `--force` は、既存の VM を上書きする。VMID が同じなので、Terraform の state とは食い違わない見込みである（未確認。戻したあとに `terraform plan` で確かめる）。
- 戻した VM は、`onboot` と `startup` の設定がダンプの時点のものになる。戻したあとに `qm config` で確かめる。
- 別の VMID に戻す予行は、2026-12-04 に `vm-dev` で行った（下の「予行の記録」）。**同じ VMID に `--force` で上書きする戻し方は、まだ試していない。** 手順 3.4.1 で、更新の前に試す。

#### 3.4.1 同じ VMID に戻す予行（更新の前）

本番で壊れたときに使う戻し方を、更新の前に `vm-dev`（121）で試す。`vm-dev` は、状態を持たず、手動起動の VM なので、上書きしても失うものが無い。`vm-dev` の中に、Git に入っていない作業を置いていないことは、始める前に確かめる。

- [ ] 戻す前の状態を控える。`qm config 121` を実行し、`net0`、`startup`、`tags`、`onboot` の有無、`scsi0` などのディスクの行を書き留める。
- [ ] ダンプを取り、`zstd -t` で確かめる（手順 3.2 と同じ）。`vm-dev` は、止めても取ってもよい。
- [ ] `vm-dev` を止める（`qm stop 121`）。
- [ ] 同じ VMID に、`--force` で戻す。

```bash
qmrestore /var/lib/vz/dump/vzdump-qemu-121-<日時>.vma.zst 121 --force --storage local-lvm
```

- [ ] `qm config 121` を、控えた内容と比べる。`net0` の MAC アドレスは、`--unique` を付けないので、元と同じになる見込みである。
- [ ] 起動して（`qm start 121`）、SSH で入れ、Docker など中のサービスが上がることを確かめる。元の VM を上書きしたので、IP は重ならない。
- [ ] 古いディスクの LV（`vm-121-disk-*`）が残っていないか、`lvs` で確かめる。thin pool の使用率が、元に戻ることも確かめる。
- [ ] `terraform plan` で、変更 0 件になる。変更が出たら、内容を「予行の記録」に書く。
- [ ] 使ったダンプを、`local` から消す。

更新のあと（手順 6）にも、同じ予行を `vm-dev` で繰り返す。9.3 では、既存のゲストにバックアップを戻すときの検証が厳しくなったためである（「リリースノートから分かったこと」の表）。

### 3.5 ダンプを消す

- [ ] 手順 6 の確認が終わり、数日、問題が無かったら、`pve01` の `local` のダンプを消す（`rm /var/lib/vz/dump/vzdump-qemu-*`）。**消す前に、Mac のダンプが開けること（`zstd -t`）を確かめる。**
- [ ] Mac のダンプは、さらに 1〜2 週間、様子を見てから消す。
- [ ] 消した日を、実施の記録に書く。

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

- [ ] `pveversion -v` で `pve-manager` が 9.3 系（9.3.1 の見込み）になり、`uname -r` が 7.0 系になっている。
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
- [ ] `vm-dev` で、同じ VMID に `--force` で戻す予行（手順 3.4.1）を、更新のあとにもう一度行う。更新の前に取ったダンプではなく、更新のあとに取り直したダンプで行う。

## 7. 文書を直す

- [ ] `docs/architecture/lld/platform/proxmox-host.md` の OS とカーネルの版を直し、変更履歴に 1 行足す。
- [ ] 設定変更が、監視や容量に影響したときは、[監視・アラート](../../architecture/lld/platform/monitoring.md)の「容量の上限設定」を直す。
- [ ] 手順 3.5 に従って、`local` のダンプを消した日を記録する。
- [ ] この文書の状態を「実施済み」にし、「実績」の節に、予測が外れた点を書く。繰り返し使える手順があれば、Runbook（[更新手順](../runbooks/02-updates.md)など）に抜き出す。
- [ ] [提案: 取り直せないデータを VM の外へバックアップする](../roadmap/proposals/offsite-backup.md)に、今回の判断（取った、または取らなかった理由）を書き足す。
- [ ] #86 を閉じる。

## 戻し方

更新後にホストが起動しない、または VM が壊れたときの戻し方は、事前に確定していない。次の順に考える。

1. カーネルだけの問題なら、起動時に GRUB の「Advanced options」から、前のカーネル（6.17.2-1-pve。更新後も残る見込み）か、6.17.13-21 を選ぶ。物理コンソールが要る。
2. 管理画面だけの問題なら、[手順書](../runbooks/13-pve-webui-recovery.md)に従う。
3. VM のディスクが壊れたら、手順 3 で取ったバックアップから戻す。バックアップが無い VM は、Terraform と Ansible で作り直し、手順 2 で退避したデータを戻す（[災害対策](../../architecture/hld/02-reliability.md)）。

## 予行の記録（2026-12-04）

更新の前に、`vm-dev`（121）を使って、手順 3 の取り方、写し方、別の VMID への戻し方を試した。`vm-dev` は、状態を持たず、手動起動の VM なので選んだ。戻した先は、ADR-0026 の規則で `vm-dev` が付け替わる先の `4010` にした。本番の VM には、何も変えていない。

| 手順 | 結果 |
| --- | --- |
| `vzdump 121`（`snapshot`、`zstd`） | 19 秒。ディスクは 10GiB（使用は約 3GiB）で、ダンプは 1.07GB。`local` の空きは 48GB から 47GB に減り、thin pool の使用率は変わらなかった。実行中の VM を止めずに取れた |
| `zstd -t` | 通った |
| Mac への `rsync` と、ハッシュの比較 | 約 18 秒。ハッシュが一致し、Mac 側の `zstd -t` も通った |
| `qmrestore ... 4010 --unique --storage local-lvm` | 14 秒。thin pool の使用率が約 2 ポイント増えた（ディスク 10GiB の約 30%） |
| 戻した VM の起動 | ネットワークを切って（`link_down=1`）起動し、60 秒後も running。ディスクを約 160MB 読み、メモリを約 400MB 使っていた。画面の出力は、黒ではなかった（中身までは見ていない） |
| `terraform plan`（`vm-dev-rehearsal` が存在する間） | 変更 0 件。`4010` は state に無いので、無視される |
| 後始末 | `qm destroy 4010 --purge` と、`local` のダンプの削除。LV は残っていない。Mac のダンプ（`~/Backups/homelab-pve-dumps/rehearsal-2026-12-04/`）も、記録を残したあとの 2026-12-04 に消した |

予測が外れた点と、手順への反映:

- **戻した VM は、元と同じ固定 IP（cloud-init）を持つ。** そのまま起動すると、動いている元の VM と IP が重なる。予行では、`qm set <VMID> --net0 <元の設定>,link_down=1` で、ネットワークを切ってから起動した。本番で別の VMID に戻して確かめるときも、同じ扱いにする。
- **`--unique` を付けると、MAC アドレスと `smbios1` の UUID が新しくなる。** cloud-init は、新しい VM として動き直す可能性がある（ネットワークを切っていたので、確かめていない）。
- **戻した VM の名前は、元と同じになる。** `qm set --name` で変えた。名前の重複は、Proxmox に拒まれなかった。
- `startup` と `tags` は、ダンプの時点のものが残った。`onboot` は、元の `vm-dev` に無いので、戻した VM にも無い。
- ダンプの大きさは、ディスクの使用量（約 3GiB）に対して 1.07GB だった。圧縮と、ゼロのブロック（69%）の除外が効いている。`vm-apps`（40GiB のうち約 26%、約 10GiB）の見積もりは、まだ立てられない。1 台ずつ取って測る（3.1）。
- 起動したあとのサービスの動作（ネットワークを切っていたため）は、確かめていない。同じ VMID に `--force` で戻す手順は、手順 3.4.1 で、更新の前と後に試す（結果は下に書く）。

### 同じ VMID に戻す予行（手順 3.4.1）の記録

更新の前の分を、2026-12-04 に実施した（9.1.7、カーネル 6.17.2-1-pve）。更新のあとの分は、手順 6 で行い、ここに書き足す。

| 手順 | 結果 |
| --- | --- |
| 始める前の確認 | `vm-dev` は起動中（稼働 1 週間と 3 日）だったが、Git のリポジトリ、コンテナ、ホームの作業物は無かった |
| `vzdump 121`（`snapshot`、`zstd`） | 18 秒。ダンプは約 1.1GB。`zstd -t` が通った |
| `qm stop 121` のあと、`qmrestore ... 121 --force --storage local-lvm` | 14 秒。10GiB のうち 69.8% が空のブロックだった |
| 戻したあとの `qm config` | 戻す前との差は `vmgenid` の 1 行だけ。`net0` の MAC アドレス、`startup`、`tags`、`ipconfig0`、`sshkeys` は同じだった |
| 起動 | `qm start` で `generating cloud-init ISO` が出て、約 1 分で SSH に入れた。`cloud-init status` は `done`、`systemctl is-system-running` は `running`、IP は元と同じ固定 IP |
| ディスクの LV | `vm-121-disk-0` と `vm-121-cloudinit` が 1 本ずつで、古い LV は残らなかった。thin pool の使用率は、戻す前と同じ（36.5% 台） |
| `terraform plan` | 変更 0 件 |
| 後始末 | `local` のダンプと、比較に使った一時ファイルを消した |

予測が外れた点:

- **`vmgenid` が新しくなる。** `--unique` を付けなくても、`qmrestore` が新しい値を付ける。ゲストは、VM の世代が変わったと気付く。`vm-dev` では問題が出なかった。DB を持つ `vm-apps` などでは、起動後の動作を見る。
- **cloud-init の ISO は、起動のときに作り直される。** 戻した直後の `vm-121-cloudinit` は 0% で、起動後に元の使用率（9.38%）に戻った。
- ダンプの大きさは、前回の予行（`vm-dev`、約 3GiB 使用で 1.07GB）より少し大きく、約 1.1GB だった。
- 状態を持つ VM（`vm-apps` の DB など）を同じ VMID に戻したときの、中のサービスの復旧は、`vm-dev` では確かめられない。この予行で確かめたのは、手順（`--force` の上書き、設定の保持、LV の入れ替え、Terraform との整合）である。

## 実績

実施したあとに書く。
