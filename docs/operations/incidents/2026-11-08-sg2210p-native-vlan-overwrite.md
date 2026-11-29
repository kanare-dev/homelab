# INC-2026-11-08: Omada で VLAN を作った操作で、SG2210P の p2 の Native が書き換わり、Proxmox と全 VM が LAN から消えた

| 項目 | 内容 |
| --- | --- |
| 状態 | **解決済み**（2026-11-08 17:32 に、すべて復旧を確認）。残りは §5 の #4（コントローラーの置き場所の検討。バックログ） |
| 発生 | 2026-11-08 01:50〜01:56 ごろ（Management（VLAN10）のネットワークを作った操作。正確な時刻は**未確認**） |
| 発見 | 2026-11-08 01:56 ごろ（運用者が、名前が引けず、`192.168.11.11` と `192.168.11.12` に届かないことに気づいた）。Heartbeat の途絶でも、検知された（外部の Healthchecks.io）。Slack には、何も届かなかった |
| 復旧 | 2026-11-08 17:07 ごろ（Proxmox のケーブルを ER605 に仮に挿し替えて、LAN に戻した）。その後、SG2210P の p2 を直して、p2 に戻した |
| 直接原因 | SG2210P の p2 のポート設定が、**Native Network = Management(10)、Network Tags = Block All** に書き換わり、Proxmox のタグなしの通信が、既定の LAN（VLAN1）に届かなくなった |
| 根本原因 | Omada でネットワーク（LAN）を作るウィザードの、**「Select Device Port」の手順で、ポートを選ぶと、そのポートの Native が、作るネットワークに書き換わる**（画面に警告がない）。作成の手順（Runbook）にも、その警告がなく、**「p2 に VLAN を通す」つもりで p2 を選ぶ**と起きる（**運用者に確認した**。§2.2）。操作の誤りではなく、**UI の分かりにくさと、手順書の不足**が原因 |
| 影響 | 約 15 時間（01:5x〜17:07）、Proxmox ホストと全 VM（DNS、Caddy、監視、Omada コントローラーなど）に LAN から届かなかった。インターネット自体（IP）は、使えた。データ損失は確認されず |

> 書式は [INC-2026-10-22](2026-10-22-lvm-thin-exhaustion.md) に合わせる。**確定（観測した事実）**、**推定**、**未確認**を区別する。blameless。

## 要約

段階 3 のリハーサルとして、Omada に Management（VLAN10）のネットワークを作った直後から、`vm-infra`（DNS）、`vm-omada`、Proxmox に、LAN から届かなくなった。ER605 とインターネット（IP）には、届いた。Heartbeat が途絶し、Omada Cloud はオフラインになった。

前回の障害（[INC-2026-10-25](2026-10-25-nic-hardware-unit-hang.md)）と症状が似ていたが、**NIC の送信停止ではなかった**（`Hardware Unit Hang` なし、リンクの上下なし）。原因は、**SG2210P の p2 の VLAN 設定が、ネットワークの作成のウィザードで書き換わったこと**だった。コントローラー（`vm-omada`）は、Proxmox の上にあるので、**止まった Proxmox を、コントローラーから直せない**循環があり、復旧が遅れた。

## 1. 時系列

時刻は JST。

| 時刻 | 事象 | 区分 |
| --- | --- | --- |
| 2026-11-08 01:23 | 自動復旧のタイマーの動作確認（ネットワークに影響しない） | 確定 |
| 01:2x〜01:3x | リハーサルの B: Proxmox の `vmbr0` を VLAN-aware にした。VM は動き続け、リンクの上下はなかった | 確定（`journalctl -k` に 11/08 のリンクの上下なし） |
| 01:50〜01:56 | **Omada で Management（VLAN10）のネットワークを作った**。ウィザードの手順 2 で p2 を選んで次に進むと、**直後に**接続が切れた（`192.168.11.10`・`.11`・`.12` に、Mac から届かなくなり、Heartbeat も途絶えた） | 確定（運用者の記憶）。時刻は未確認 |
| 01:56 | Mac から ER605（`.1`）と `1.1.1.1` に届くが、`192.168.11.11` の DNS が応答せず、Mac の DNS を `1.1.1.1` にして凌いだ | 確定 |
| 夜間 | Heartbeat が途絶。Healthchecks.io から通知。運用者は、深夜のため、翌日に回した | 確定（通知の時刻は未確認） |
| 11-08 16:5x | ThinkCentre にモニターとキーボードを繋いだ。`Hardware Unit Hang` なし、`Link detected: yes`、`vmbr0` は `192.168.11.10/24`、**`ping 192.168.11.1` が `Destination Host Unreachable`** | 確定 |
| 17:0x | Proxmox のケーブルを、SG2210P の p2 から、**ER605 の WAN/LAN3 に挿し替えた**。ホストから `.1` に届き、`ip neigh` で `.1`、`.11`、`.13` が REACHABLE | 確定 |
| 17:07 | Mac から `192.168.11.10`・`.11`・`.12` に届き、`dig @192.168.11.11 google.com` が正常に答えた | 確定 |
| 17:1x | コントローラーに、IP（`https://192.168.11.12:8043`）で入れた。**SG2210P の p2 が Native = Management(10)、Block All** になっていることを確認 | 確定 |
| 17:3x〜 | p2 を、Custom で Native = Default(1)、Network Tags = Allow All に直した。SG2210P の p1・p3・p4 と、ER605 の WAN/LAN2〜LAN5 が、Native = Default のままであることを確認した。Proxmox のケーブルを p2 に戻し、`.1` に届くことを確認した | 確定 |
| 17:32 | Mac の DNS を元（自動）に戻した。Heartbeat が復旧（Slack に解消の通知）。`https://omada.lab.kanare.dev` が開けた。`dig @192.168.11.11 api.anthropic.com`（UDP）が、3 ms で正常に答えた | 確定 |

## 2. 調査結果

### 2.1 切り分け

| 確認 | 結果 | 分かったこと |
| --- | --- | --- |
| Mac から ER605（`.1`）、`1.1.1.1` | 届く | ルーターと回線は生きている |
| Mac から `.10`、`.11`、`.12` | 届かない（`host is down`） | Proxmox の側の L2 に届いていない |
| `dmesg`、`journalctl -k \| grep nic0` | `Hardware Unit Hang` なし。最後のリンクの上下は 11/07 17:40 | **NIC の送信停止ではない**（前回と違う） |
| `ethtool nic0` | `Link detected: yes` | リンクは生きている |
| ホストから `ping 192.168.11.1` | `Destination Host Unreachable`（ARP が解決しない） | Proxmox から先の L2 が、ER605 に届いていない |
| ER605 の WAN/LAN3 に挿し替え | 届く | **SG2210P の p2 の側が原因**（Proxmox の NIC・設定・VM は正常） |

### 2.2 根本原因（SG2210P の p2）

コントローラー（IP で開いた）で、p2 の VLAN Configuration を見た。

| 項目 | 障害中の値 | 本来の値 |
| --- | --- | --- |
| Native Network | **Management(10)** | Default(1) |
| Network Tags Setting | **Block All** | Allow All |
| Untagged Network | **Management(10)** | Default(1) |

- Proxmox は、**タグなし**で通信する。p2 の Native が Management(10) になったため、通信が VLAN10 に入り、既定の LAN（VLAN1。`192.168.11.1` がいる）に届かなくなった。これが、ARP を解決できなかった理由である。
- **確認済み（運用者の記憶）**: Management を作るウィザードの「Select Device Port」（手順 2）で、**p2 に VLAN10 のタグ付きの通信を通すつもりで、p2 を選んだ**。次の手順に進むと、すぐに接続が切れ、Heartbeat も途絶えた。ウィザードの設定結果（Native が作るネットワーク、タグは Block All）と、p2 の値が一致する。当時の画面そのものは、記録していない。
- **同じ操作が、ポートの種類で逆の結果になった**: リハーサルで VLAN30・VLAN50 を作ったときも、運用者は、ウィザードの手順 2 で **p5・p6 を選んだ**（それぞれ Native = Trusted(30)、IoT(50)、Block All）。p5・p6 は、その VLAN の端末を直接繋ぐ**アクセスポート**で、これは意図どおりの設定（リハーサルの A-2）だった。同じ流れで VLAN10 を作るときに、**トランクの p2**（Proxmox。タグなしの VLAN1 と、タグ付きの複数の VLAN を通す）を選んだため、逆効果になった。「VLAN を作ったら、そのポートを選ぶ」という、リハーサルの経験が、そのまま当てはまる、自然な操作だった。
- **意図と結果の食い違い**: 運用者の意図は、「p2 に VLAN10 を**タグ付きで**通す」だった。ウィザードの「ポートを選ぶ」は、**タグなし（Native）として所属させ、タグ付きを Block All にする**操作だった。画面に、その説明はない。
- ER605 の LAN ポートは、変わっていなかった（Native は Default のまま）。

### 2.3 なぜ復旧が遅れたか

- **循環**: コントローラー（`vm-omada`）は、Proxmox の上にある。Proxmox が LAN から消えると、コントローラーも消え、**p2 の設定を、コントローラーの画面から直せない**。
- 当初は、前回の障害（NIC の送信停止）と症状が似ていたため、NIC を疑った。コンソールの確認（モニターとキーボード）が、翌日になった。
- 夜間で、運用者が休んだ（人的な事情。仕組みの問題ではない）。

### 2.4 なぜ Slack に何も届かなかったか

- 監視と通知は、`vm-monitoring` の上にある。Proxmox が LAN から消えると、Alertmanager も外に出られない。
- [INC-2026-10-25](2026-10-25-nic-hardware-unit-hang.md) と同じ構造（[ADR-0002](../../adr/0002-no-external-monitoring.md) で受け入れたリスク）。**外部の Heartbeat（Healthchecks.io）が、途絶を検知して、メールで通知した**（設計どおり）。

### 2.5 DNS の UDP の件（自然に解消）

復旧の直後に、Mac から `@192.168.11.11` への問い合わせで、**TCP は答えるが、UDP はタイムアウト**する名前（`api.anthropic.com`）があった。`vm-infra` の中の Unbound は、直接問い合わせると正常で、外向きの DNS も通っていた。Unbound のログには、障害中（16:57）の `SERVFAIL`（ルートへの到達の失敗）だけが残っていた。

その後、p2 を直し、Proxmox を p2 に戻して、17:32 に再確認したところ、**UDP でも 3 ms で正常に答えた**。障害中の状態（キャッシュ、AdGuard の上流の状態など）の名残で、**一時的な問題**だったと見ている。原因は**未確認**（再発したら、`docker logs adguard`、AdGuard のレート制限、UFW を調べる）。

> [!NOTE]
> **追記（2026-11-09）: 再発し、原因は Mac の AdGuard for Mac と確認した。** Mac から `@192.168.11.11` への UDP だけが、100% タイムアウトした（TCP、`vm-monitoring`・`vm-apps` からの UDP、`vm-infra` 内の問い合わせは正常。`vm-infra` の `tcpdump` に、Mac の UDP クエリは届いていなかった。UFW は `53/udp` を許可済み）。Mac の AdGuard for Mac（ネットワーク拡張による DNS のフィルタ）の保護をオフにすると、UDP でも 3〜4 ms で答えた（運用者の操作。確認した）。**サーバー側の「一時的な問題」ではなく、Mac 側の問題だった**。11-08 の件も同じ原因だった可能性が高いが、**当時の状態は未確認**。なぜ `.11` だけが落ちたか（ER605 `.1` や `1.1.1.1` への UDP は通った）は未確認。

## 3. 復旧

1. Proxmox のケーブルを、ER605 の LAN ポート（WAN/LAN3）に、仮に挿し替えた（SG2210P を迂回）。`vm-omada` が戻った。
2. コントローラーに、IP で入り、SG2210P の p2 を直した（Native = Default(1)、Network Tags = Allow All）。
3. SG2210P の p1・p3・p4、ER605 の WAN/LAN2〜LAN5 が、変わっていないことを確認した。
4. Proxmox のケーブルを、p2 に戻した。`.1`、`.10`、`.11`、`.12` に届くことを確認した。

## 4. 恒久対応

### 4.1 Runbook の警告（適用済み）

[段階 3 のリハーサル](../runbooks/22-network-stage-3-rehearsal.md)の A-1 と B の 6 に、**「ネットワークを作るウィザードの『Select Device Port』は、アクセスポートだけ選ぶ。トランク（p1、p2）は選ばない」**という警告を書いた。作成のあと、SG2210P の p1〜p4 の VLAN Configuration を確認する、という手順も足した。

### 4.2 障害時切り分けの追加（適用済み）

[障害時切り分け](../runbooks/11-troubleshooting.md)に、「Proxmox ホストと全 VM に届かない」の節を足した（コンソールでの確認と、**ER605 の LAN ポートに直結する切り戻し**）。

## 5. アクションアイテム

| # | 内容 | 状態 |
| --- | --- | --- |
| 1 | リハーサル・段階 3 の Runbook に、ウィザードの警告と、作成後の確認を書く | 済み |
| 2 | 障害時切り分けに、「Proxmox に届かない」の節を足す | 済み |
| 3 | 段階 3 の本番の設定でも、ポートの設定は、**ウィザードではなく、ポートの画面で**行う。変更の前に、物理コンソールと、ER605 への直結の切り戻しを、用意する（Runbook に反映） | 済み（段階 3 の Runbook に追記） |
| 4 | 循環（コントローラーが、止まる対象の先にある）を、設計で見直す。**コントローラーを Proxmox の外（別のハード）に移す**案。運用者は、別のハードを買ったときに検討する。当面は、IP でのアクセスと、ER605 への直結の切り戻しで、補う（[ロードマップの提案](../roadmap/proposals/omada-controller-off-proxmox.md)） | 検討中（バックログ） |
| 5 | Mac から AdGuard への UDP が応答しない件を調べる | 済み（17:32 に正常。2026-11-09 に再発し、原因は Mac の AdGuard for Mac と確認。§2.5 の追記） |
| 6 | Heartbeat の復旧、`https://omada.lab.kanare.dev` の復旧を確認する。Mac の DNS を、元（自動）に戻す | 済み（17:32） |

## 6. ポストモーテム

- **うまくいったこと**: 外部の Heartbeat が、監視 VM の途絶を検知した（INC-2026-10-25 の対策が、機能した）。`Hardware Unit Hang` の有無と、リンクの上下の記録で、前回の障害と、早く切り分けられた。ER605 への直結の切り戻し（Runbook にあった手順）が、効いた。
- **うまくいかなかったこと**: Runbook に、ウィザードの落とし穴の警告がなかった（作った側の記述の不足）。コントローラーが、止まる対象の先にあり、直せなかった。夜間に、物理的な確認の手段（モニターとキーボード）が、すぐ使えなかった。
- **運が良かったこと**: データ損失がなかった。Mac を `1.1.1.1` にすれば、インターネットは使えた。

## 関連ドキュメント

- [段階 3 のリハーサル](../runbooks/22-network-stage-3-rehearsal.md)（警告を追記）
- [障害時切り分け](../runbooks/11-troubleshooting.md)
- [INC-2026-10-25](2026-10-25-nic-hardware-unit-hang.md)（症状が似た前回の障害）
- [SG2210P の設定](../../architecture/lld/network/omada-controller.md#sg2210pスイッチ)、[Omada コントローラー](../../architecture/lld/network/omada-controller.md)
