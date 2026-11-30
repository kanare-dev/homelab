# スイッチのポートを、役割ごとのポートプロファイルに移す

**状態: 実施済み（2026-11-30）。** 予測が外れた点は、末尾の「実施の記録」にある。Issue: [#119](https://github.com/kanare-dev/homelab/issues/119)

[ADR-0050](../../adr/0050-switch-ports-by-role-profiles.md) の実施の手順である。`sw01` のポートを、標準の `All` ＋ ポートごとの「カスタム」から、役割ごとの自作のプロファイルに移す。値は p8 を除いて変えないので、移す前と後で、書き出しの `vlan-membership` が変わらないことを確かめながら進める。段階 4（[段階 4 の作業](network-stage-4-ap.md)）の前に行う。

- **文書が先**の変更である（VLAN。[ADR-0033](../../adr/0033-docs-first-by-change-type-and-diagram-order.md)）。パラメーターシートの PR をマージしてから、実機を変える。
- 画面の操作は運用者が行い、Claude が各手順のあとの確認をする。
- 設定の値は、[プロファイル](../../architecture/lld/network/omada/profiles.md#ポートプロファイル)と [SG2210P](../../architecture/lld/network/omada/device-sw01.md#ポート)のパラメーターシートを正とする。

## 0. 準備

1. Omada のバックアップ（設定とサイト）を取り、iCloud Drive に日付つきで保存する。
2. Mac の Tailscale を止める（`tailscale down`）。
3. 今の状態を控える。
   - `make omada-export` を流し、`git status` で書き出しに差分が無いことを確かめる。
   - `make acl-check` が 35 件すべて PASS する。
   - Prometheus の全ターゲットが `up`、アラートが `Watchdog` だけ。
4. 復旧ポート（p8）に繋ぐケーブルを、Mac のそばに用意する。p1・p2 を誤ったときに使う。

## 1. プロファイルを作る

デバイス設定 > ポートの設定 > タブ「ポートプロファイル」 > 「プロフィールを追加」で、次の 5 つを作る。どれも、PoE は「デバイスの設定を保持」、ほかの基本構成は既定のまま（ループバックコントロールは「スパニングツリー」）にし、「VLAN設定」のスイッチを有効にする。タグなしネットワークは、ネイティブと同じになる。

| 名前 | ネイティブネットワーク | ネットワークタグ設定 | タグ付きネットワーク |
| --- | --- | --- | --- |
| `trunk-gateway` | Management(Default)(10) | カスタム | Servers(20)、Trusted(30)、Lab(40)、IoT(50)、Guests(60)、DMZ(70) |
| `trunk-proxmox` | Blackhole(999) | カスタム | Management(Default)(10)、Servers(20)、Trusted(30)、Lab(40)、IoT(50)、Guests(60)、DMZ(70) |
| `trunk-ap` | Management(Default)(10) | カスタム | Trusted(30)、IoT(50)、Guests(60) |
| `access-recovery` | Management(Default)(10) | 全てブロック | なし |
| `unused` | Blackhole(999) | 全てブロック | なし |

保存の前に、スパニングツリーの設定と高度な設定の既定値が、今の `All` と同じかを見る（違えば、手順を止めて記録する）。

確認: [ ] 一覧に 5 つが増え、どのポートにも当たっていない（プロファイルを作るだけでは、ポートは変わらない）　[ ] `make omada-export` で、`profiles.json` だけに差分が出る

## 2. 使わないポート（p5〜p7、p9、p10）を `unused` にする

デバイス設定 > ポートの設定で、ポートを 1 つずつ編集し、次のとおりにする。

- 「プロファイル」: `unused`
- 「VLAN設定」: プロファイルに従う

確認: [ ] `make omada-export` で、`device-sw01.json` の各ポートの `profileId` が `unused` に変わり、`vlan-membership` は変わらない

## 3. 復旧ポート（p8）を `access-recovery` にする

- 「プロファイル」: `access-recovery`
- 「VLAN設定」: プロファイルに従う

この手順だけ、値が変わる（タグ付きを、すべて許可からすべてブロックにする）。

確認:

- [ ] `make omada-export` で、`vlan-membership` の 20〜70・999 のタグ付きから 8 が外れる。Management のネイティブには 8 が残る
- [ ] Mac を p8 に繋ぎ、`10.77.10.240`〜`.250` の IP を受け取り、`https://10.77.10.3:8043` で Omada の画面に入れる。確かめたら、Mac を元の繋ぎ方に戻す

## 4. p4 を、`access-trusted` に従うことを確かめる

p4 は、すでに `access-trusted` に従っている（「VLAN設定」が「プロファイルに従う」）。変えない。p3 も、段階 4 までは同じである。

確認: [ ] 画面で、p3・p4 のプロファイルが `access-trusted`、「VLAN設定」が「プロファイルに従う」

## 5. p2（Proxmox）を `trunk-proxmox` にする

**誤ると、Proxmox ホストと全 VM、`vm-omada`（コントローラー）に届かなくなる。** 2026-11-20 には、タグ付きに Management(10) を含めずに、VLAN10 が届かなくなった。

1. 編集の画面で、「プロファイル」を `trunk-proxmox`、「VLAN設定」を「プロファイルに従う」にする。
2. 適用の前に、画面に表示されるネイティブ（Blackhole）とタグ付き（10〜70）を、運用者と Claude で確かめる。
3. 適用する。

確認:

- [ ] Omada の画面が開ける（`https://omada.lab.kanare.dev`）
- [ ] Prometheus の全ターゲットが `up`
- [ ] `make omada-export` で、`vlan-membership` が変わらない

戻し方: 画面が開けなくなったら、Mac を p8 に繋いで `https://10.77.10.3:8043` から入り、p2 のプロファイルを `All`、「VLAN設定」を「カスタム」に戻し、ネイティブ Blackhole・タグ 10〜70 にする。

## 6. p1（ER605）を `trunk-gateway` にする

**誤ると、インターネットと、VLAN をまたぐ通信が止まる。**

1. 編集の画面で、「プロファイル」を `trunk-gateway`、「VLAN設定」を「プロファイルに従う」にする。
2. 適用の前に、ネイティブ（Management）とタグ付き（20〜70。999 は含まない）を確かめる。
3. 適用する。

確認:

- [ ] `rtr01` と `sw01` が「接続しました」のまま
- [ ] `make acl-check` が 35 件すべて PASS する
- [ ] Prometheus の全ターゲットが `up`、アラートが `Watchdog` だけ
- [ ] Mac と `vm-dev` がインターネットに出られる

戻し方: p2 と同じく、p8 から入り、p1 のプロファイルを `All`、「VLAN設定」を「カスタム」に戻し、ネイティブ Management・タグ 20〜70 にする。

## 7. 書き出しと文書の仕上げ

1. `make omada-export` を流し、`git diff docs/architecture/lld/network/omada/snapshot/` で、次の差分だけが出ることを確かめる。
   - `profiles.json`: 5 つのプロファイルが増える。
   - `device-sw01.json`: p1・p2・p5〜p10 の `profileId` が変わる。`vlan-membership` は、p8 のタグ付きが外れるところだけが変わる。
2. パラメーターシートの「未適用」を外し、[変更履歴](../../architecture/lld/network/omada-controller.md#変更履歴)に 1 行足す。ADR-0050 のステータスを「採用」にする。書き出しと一緒にコミットする。
3. Omada のバックアップを取り直し、iCloud Drive に保存する。
4. Mac の Tailscale を戻す（`tailscale up`）。

## 実施の記録

2026-11-30 に実施した。運用者の依頼で、画面の操作は Claude がブラウザで行った。p2・p1 は、適用の直前で止めて、画面の値を運用者に見せてから適用した。p8 の実機の確認（Mac を繋いで DHCP と Omada の画面）は、運用者が行った。

- 手順 0: Omada のバックアップを取った。`make omada-export` の差分は無く、`make acl-check` は 35 件すべて PASS、Prometheus は 30 ターゲットすべて `up`、アラートは `Watchdog` だけだった。
- 手順 1: 5 つのプロファイルを作った。作成画面のスパニングツリー（優先度 128、パスコスト 0/0、エッジポート無効、P2P リンク自動、STP セキュリティは BPDU 転送だけ有効）と高度な設定（EEE 無効、LLDP-MED 有効、DHCP L2 リレー無効）の既定値は、`All` と同じだった。書き出しの差分は `profiles.json` だけで、値は手順書どおりだった。
- 手順 2: p5〜p7・p9・p10 を `unused` にした。差分はプロファイルの欄だけで、`vlan-membership` は変わらなかった。
- 手順 3: p8 を `access-recovery` にした。予想どおり、20〜70・999 のタグ付きから 8 が外れ、`networkMode` が `1` から `0` になった。運用者が Mac を p8 に繋ぎ、DHCP と Omada の画面を確かめた。
- 手順 4: p3・p4 は、`access-trusted` に従っていた。
- 手順 5: p2 を `trunk-proxmox` にした。Omada の画面は開けたまま、ターゲットはすべて `up`、`vlan-membership` は変わらなかった。
- 手順 6: p1 を `trunk-gateway` にした。Mac と `vm-dev` はインターネットに出られ、`make acl-check` は 35 件すべて PASS、ターゲットはすべて `up`、機器の稼働時間は途切れなかった。
- 手順 7: 最後の書き出しの差分は、`profiles.json`（5 つ増えた）と、`device-sw01.json`（p1・p2・p5〜p10 のプロファイルと、p8 のタグ）だけだった。

### 予測が外れた点

- **p1 で、アップリンクの警告が出た**: 「これはアップリンクポートです。デフォルトの設定を維持することを推奨します。プロファイルの設定を変更すると、スイッチまたは接続デバイスが接続を失う可能性があります」と出た。手順書には書いていなかった。値は今と同じなので、運用者の判断で進めた。繋がりは保たれた。
- **プロファイルを保存するたびに、案内が出た**: 「スイッチポートのネットワーク設定を行うには、スイッチの詳細ページにアクセスしてポートを編集してください」。保存はできており、ポートの割り当ては、ポートの設定の画面からもできた。
- **プロファイルの一覧が長いと、下の候補が出ない**: ポートの編集で、プロファイルの選択肢は `access-recovery` までしか表示されなかった。欄に名前を入力して絞り込むと選べた。
- **SFP のポート（p9・p10）は、編集の画面の並びが違う**: リンク速度の行が 1 つ多い。
- 画面では、`All` が「すべて」、`Disable` が「無効」と表示される。

### 次に同じ作業をするときの補正

- プロファイルを選ぶときは、欄に名前を入力して絞り込む。
- アップリンクのポートは、警告が出ることを前提にし、適用の前に値が同じかを確かめる。
