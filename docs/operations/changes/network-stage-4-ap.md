# 段階 4: Buffalo を EAP653 に置き換え、SSID ごとに VLAN を出す（2026-11）

**状態: 実施済み（2026-11-30）。** 予測が外れた点は、末尾の「実施の記録」にある。Issue: [#102](https://github.com/kanare-dev/homelab/issues/102)

[Omada 導入・VLAN 化の段階 4](../roadmap/vision/omada-vlan.md#段階-4-apeap) の手順書である。SG2210P の p3 に繋いでいる Buffalo（AP モード）を外し、EAP653 を繋いで、Omada コントローラーに採用する。この手順書では、Trusted の `Onda` を EAP653 に移し、Trusted の常用機に DHCP 予約を付けるところまでを行う。IoT への機器の移動（テレビ、SwitchBot Hub 2、Echo Dot、Tapo C200、Kindle）と、その DHCP 予約、mDNS の中継の有効化は、落ち着いてから別の日に行う（[Omada・VLAN 化の段階 4](../roadmap/vision/omada-vlan.md#段階-4-apeap)。手順書は、移す前に書く）。

| 変更 | 設定値（パラメーターシート） | 判断 |
| --- | --- | --- |
| SSID を 3 つ作る（`Onda`、`Onda-IoT`、`Onda-Guest`） | [ネットワーク > SSID](../../architecture/lld/network/omada/network.md#ssid) | [ADR-0045](../../adr/0045-ssid-onda-transition-and-no-iot-isolation.md) |
| SG2210P の p3 を trunk にする（ネイティブ Management、タグ 30・50・60） | [SG2210P > ポート](../../architecture/lld/network/omada/device-sw01.md#ポート) | [ADR-0043](../../adr/0043-ap-on-p3-native-management.md) |
| EAP653 を採用し、`ap01`・`10.77.10.4` にする | 採用したあとに画面で確かめて書く（下の手順 4） | [ADR-0043](../../adr/0043-ap-on-p3-native-management.md) |
| Trusted の `dock01`、`canales-iphone-14`、`canales-ipad-a16` に DHCP 予約を付け、A レコードを足す | [IP アドレス一覧](../../architecture/lld/network/ip-addresses.md) | [ADR-0046](../../adr/0046-client-device-names-and-diagram-labels.md)、[ADR-0036](../../adr/0036-a-record-for-every-fixed-ip-host.md) |

- **文書が先**の変更である（Omada の GUI と VLAN。[ADR-0033](../../adr/0033-docs-first-by-change-type-and-diagram-order.md)）。この手順書の PR をマージしてから、実機を変える。
- 手順 2 から手順 3 の途中まで、Wi-Fi が止まる。止まる時間は、AP の採用とプロビジョニングにかかる時間で、数分の見込み（未確認）。
- SSID のセキュリティキー（パスフレーズ）は、**運用者が入力する**。Claude は入力しない。台帳の値を `pbcopy` でクリップボードに入れて貼り、画面と会話に値を出さない。

## 役割

| 作業 | 誰が |
| --- | --- |
| Omada の画面の操作（セキュリティキーの入力を除く） | Claude（Chrome）。保存の前に、入力した値を運用者に見せて確かめる |
| セキュリティキーの入力 | 運用者 |
| Buffalo と EAP653 の差し替え（ケーブルの抜き差し） | 運用者 |
| 端末の繋ぎ直し、電波の確認 | 運用者 |

## 0. 準備

1. この手順書の PR がマージされている。
2. Mac を有線で繋ぐ（ディスプレイ経由。SG2210P の p4、Trusted）。Wi-Fi が止まっても、作業を続けられるようにする。
3. Omada のバックアップ（設定とサイト）を取り、iCloud Drive に日付つきで保存する。
4. Buffalo の設定のバックアップが、今の状態で取れているかを確かめる（無ければ取る。[WSR-1800AX4P の設定](../../architecture/lld/network/wsr-1800ax4p.md)）。戻すときに使う。
5. 台帳に、`Onda`（Buffalo と同じ値）、`Onda-IoT`、`Onda-Guest` のパスフレーズがあることを確かめる。`Onda-IoT` と `Onda-Guest` の値は、まだ無ければ新しく作って台帳に足す（チャットに貼らない）。
6. 今の状態を控える。
   - `make omada-export` を流し、`git status` で、書き出しに差分が無いことを確かめる。
   - Prometheus の全ターゲットが `up`、アラートが `Watchdog` だけ。
   - EAP653 の箱から本体と取り付けキットを出しておく。PoE で給電するので、電源アダプターは要らない。

## 1. SSID を 3 つ作る（Wi-Fi は止まらない）

ネットワーク設定 > WLAN > SSID > 「SSID を追加」で、[パラメーターシート](../../architecture/lld/network/omada/network.md#ssid)の表のとおりに、`Onda`、`Onda-IoT`、`Onda-Guest` を作る。AP がまだ無いので、作っても電波は出ない。

1. Claude が、セキュリティキー以外の項目を入力する。
2. 運用者が、セキュリティキーを貼る。
3. Claude が、入力した値をスクリーンショットで運用者に見せ、運用者が確かめてから「適用」を押す。

確認:

- [ ] SSID の一覧に 3 つが出る（VLAN の列が 30、50、60）
- [ ] `rtr01` と `sw01` が「接続しました」のまま

## 2. Buffalo を外し、p3 を trunk にする（ここから Wi-Fi が止まる）

**順番を守る。** Buffalo を繋いだまま p3 を trunk にすると、Buffalo がネイティブの Management をそのまま無線に流し、Wi-Fi の端末が Management に入ってしまう（Management の緊急用プール `.240–.250` から IP を受け取る）。

1. 運用者が、Buffalo のケーブル（ケーブル B。p3 側に繋がっている）を、**Buffalo 側で**抜く。Buffalo の電源も切る。
2. Claude が、デバイス > `sw01` > ポート > ポート 3 を編集で、次のとおりにする（[ADR-0050](../../adr/0050-switch-ports-by-role-profiles.md)。プロファイル `trunk-ap` は、[ポートプロファイルへの移行](switch-port-profiles.md)で作ってある）。
   - 「プロファイル」: `trunk-ap`（ネイティブ `Management(Default)(10)`、タグ付き Trusted(30)・IoT(50)・Guests(60)）
   - 「VLAN設定」: プロファイルに従う（今のまま）
   - 「ポート設定」は変えない（PoE は有効のまま）
3. Claude が、入力した値を運用者に見せ、運用者が確かめてから「適用」を押す。

確認:

- [ ] ポートの一覧で、p3 のタイプが「トランク」、ネイティブネットワークが `Management(Default)(10)`
- [ ] `sw01` が「接続しました」のまま
- [ ] Mac（有線）からインターネットに出られる

## 3. EAP653 を繋ぎ、採用する

1. 運用者が、ケーブル B を EAP653 の LAN ポートに挿す。PoE で電源が入る。置き場所は、まず今の Buffalo の位置にする（天井や壁への取り付けは、電波を見てから）。
2. EAP653 が起動し、Management の緊急用プール（`10.77.10.240`〜`.250`）から IP を受け取り、コントローラーに「保留中」（採用待ち）として出るのを待つ。数分かかる見込み。
3. Claude が、デバイスの一覧で EAP653 を「採用」する。
4. 採用とプロビジョニングが終わり、「接続しました」になるのを待つ。手順 1 で作った SSID が、ここで配られる。

確認:

- [ ] EAP653 が「接続しました」
- [ ] デバイスの一覧のモデル欄に、ハードウェアの版が出る（[EAP653 の資料](../../architecture/lld/hardware/eap653.md)の「未確認」を埋める）
- [ ] 運用者の端末（iPhone など）から `Onda` が見え、繋ぎ直さずに繋がる
- [ ] `Onda` の端末が `10.77.30.x` を受け取り、インターネットに出られる

**`EAP653` が「保留中」に出てこない場合**: p3 の設定（ネイティブが Management か）と、PoE の給電（EAP653 の LED が点くか）を確かめる。15 分待っても出なければ、下の「戻し方」で Buffalo に戻し、記録を残してから日を改める。

## 4. AP の名前と IP を決める

採用したあとに、AP の設定の画面が出る。**先に画面で項目と選択肢を確かめ、パラメーターシートに書いてから保存する**（[ADR-0044](../../adr/0044-verify-parameters-on-screen-before-writing.md)）。この会話のなかで、パラメーターシートの差分を運用者に見せて確かめる。PR は、手順 6 でまとめる。

決めている値（[ADR-0043](../../adr/0043-ap-on-p3-native-management.md)）:

| 項目 | 値 | 画面の場所と項目名 |
| --- | --- | --- |
| デバイス名 | `ap01` | 未確認（デバイスの詳細のデバイス名の編集の見込み） |
| IP | 静的。`10.77.10.4/24`、ゲートウェイ `10.77.10.1`、DNS `10.77.10.1` | 未確認（AP の「設定」タブの IP 設定の見込み）。DNS は `sw01` と同じにする |
| 管理 VLAN | 無効（タグなしの Management を使う） | 未確認 |

1. Claude が、画面で上の項目を探し、選べる値を確かめる（保存しない）。
2. パラメーターシート（新しく `omada/device-ap01.md` を作る見込み）に値を書き、運用者が確かめる。
3. Claude が、デバイス名と IP を設定して保存する。IP を変えると、AP がいったん切れて、`10.77.10.4` で戻る。

確認:

- [ ] EAP653 が `ap01`、`10.77.10.4` で「接続しました」
- [ ] Mac から `ping 10.77.10.4` が通る（Trusted → Management の ICMP は許可している。[通信ポリシー](../../architecture/hld/05-network.md#個別の許可)）
- [ ] `Onda` の端末が繋がったまま

## 5. 端末を繋ぎ直す

1. 運用者が、今 `Onda-Forte` に繋いでいた端末を、`Onda` に繋ぎ直す。
2. WPA3 に対応した端末が WPA3 で繋がっているかを、Omada のクライアントの一覧で見る（表示があれば）。

確認:

- [ ] 普段使う Wi-Fi の端末が、すべて `Onda` に繋がる
- [ ] テレビの AirPlay・Cast が、今までどおり動く（テレビはまだ Trusted にいる）
- [ ] Prometheus の全ターゲットが `up`、アラートが `Watchdog` だけ

## 6. Trusted の DHCP 予約と A レコード

Trusted の常用機 3 台（`dock01`、`canales-iphone-14`、`canales-ipad-a16`）に、DHCP 予約を付ける（[ADR-0046](../../adr/0046-client-device-names-and-diagram-labels.md)）。予約する IP は、[IP アドレス一覧](../../architecture/lld/network/ip-addresses.md)の値を使う。IP は、この手順書の PR で一覧に書いておく（文書が先）。

1. 運用者が、iPhone と iPad で、`Onda` の「プライベート Wi-Fi アドレス」が「固定」になっていることを確かめる（設定 > Wi-Fi > `Onda` の (i)）。予約は MAC アドレスに付くので、「ローテーション」だと効かない。
2. Claude が、Omada のクライアントの一覧で端末を開き、「クライアントを管理」から、IP を固定する設定を入れる。**画面の項目と選択肢は未確認**である。当日に画面で確かめ、保存の前に、入力した値を運用者に見せる。
3. 端末に、新しい IP を受け取らせる。
   - `dock01`: Mac のネットワーク設定で、有線の DHCP リースを更新する（またはケーブルを抜き差しする）。
   - iPhone と iPad: Wi-Fi を一度切り、入れ直す。
4. `ansible/inventory/group_vars/infra/vars.yml` の `dns_records` に、3 台の A レコードを足す。`make setup-infra` で `vm-infra` に配り、`dig` で確かめる（コードの変更は、手順 7 の PR に入れる）。

確認:

- [ ] Omada のクライアントの一覧で、3 台が予約した IP になっている
- [ ] `dig dock01.lab.kanare.dev`、`dig canales-iphone-14.lab.kanare.dev`、`dig canales-ipad-a16.lab.kanare.dev` が、予約した IP を返す
- [ ] Mac から、有線のまま、インターネットと `*.lab.kanare.dev` のサービスに繋がる

## 7. 書き出しと文書の仕上げ

1. `make omada-export` を流し、`git diff docs/architecture/lld/network/omada/snapshot/` で、次の差分だけが出ることを確かめる。
   - `network.json`: `ssid Onda`、`ssid Onda-IoT`、`ssid Onda-Guest` の 3 つが増える。パスフレーズ（`pskSetting.securityKey`）は書き出されない。
   - `device-sw01.json`: p3 の `profileId` が `trunk-ap` になり、ネイティブが Management、タグがカスタム（30、50、60）になる。
   - `devices.json`: EAP653（`ap01`、`10.77.10.4`）が増える。
   - `device-ap01.json` が増える（一般設定、IP、VLAN、無線、LLDP など）。スクリプトは 2026-11-28 に AP と SSID に対応させたが、AP が無かったので、AP の窓口はまだ試していない。`_error` が出たら、窓口を直す。

   手順 6 の DHCP 予約が書き出しに出るかは、未確認である。出たら、予約の項目に MAC アドレスが入っていないかを確かめる。

   書き出したファイルに、パスフレーズや MAC アドレスが残っていないことを、コミットの前に確かめる（`git diff` で `securityKey` と MAC の形の文字列を探す）。

   予想と違う差分が出たら、その値が何かを確かめてから、パラメーターシートに書く。
2. パラメーターシートの「未適用」を外し、SSID の表に Open API のキーを足す。[変更履歴](../../architecture/lld/network/omada-controller.md#変更履歴)に 1 行足す。
3. ほかの文書とコードを直す。
   - [IP アドレス一覧](../../architecture/lld/network/ip-addresses.md): `ap01` を `10.77.10.4`（EAP653）にし、Buffalo の行を外す。`dock01`、iPhone、iPad の「未適用」を外す。
   - `ansible/inventory/group_vars/infra/vars.yml` の `dns_records`: `ap01` を `10.77.10.4` にする。手順 6 で足した 3 件も、同じ PR に入れる。`make setup-infra` で `vm-infra` に配り、`dig ap01.lab.kanare.dev` で確かめる。
   - [第5章 ネットワーク](../../architecture/hld/05-network.md#配置の方針)の「Wi-Fi は、Buffalo（AP モード）が出す…」の段落を、EAP653 に書き換える。
   - [WSR-1800AX4P の設定](../../architecture/lld/network/wsr-1800ax4p.md)と[機器の一覧](../../architecture/lld/hardware/README.md): Buffalo を退役（予備）にする。
   - as-is の構成図と物理構成図: p3 の先を EAP653 にする。as-is の構成図の `dock01`、iPhone、iPad を `DHCP reserved` にする。
4. 書き出し、文書、コード、図を、1 つの PR にまとめる。
5. Omada のバックアップを取り直し、iCloud Drive に保存する。

## 戻し方

- **手順 1 のあと**: SSID を消せば元に戻る。AP が無いので、残しておいても害は無い。
- **手順 2 以降（Wi-Fi が使えない、AP が採用できない）**:
  1. EAP653 からケーブル B を抜く。
  2. p3 を編集し、「VLAN設定」を「プロファイルに従う」（`access-trusted`。ネイティブ Trusted(30)、タグはすべてブロック）に戻して適用する。**Buffalo を挿す前に戻す。**
  3. Buffalo の電源を入れ、ケーブル B を Buffalo の INTERNET ポートに挿す。`Onda` と `Onda-Forte` が、今までどおり出る。
  4. コントローラーで EAP653 を「忘れる」かは、そのときに決める。
- **コントローラーや機器に入れない**: Mac を復旧ポート（SG2210P の p8）に繋ぎ、`https://10.77.10.3:8043` から入る。それでも戻せなければ、手順 0 のバックアップから戻す。

## 実施の記録

2026-11-30 に実施した。画面の操作は Claude がブラウザで行い、セキュリティキーの入力、ケーブルの抜き差し、端末の繋ぎ直しは運用者が行った。p3 の変更と AP の IP の保存は、適用の前に、画面の値を運用者に見せてから行った。

- 手順 0: Mac を有線（`dock01`）で繋ぎ、Omada と Buffalo のバックアップを取った。書き出しの差分は無く、Prometheus は 30 ターゲットすべて `up` だった。
- 手順 1: SSID を 3 つ作った。セキュリティキーは運用者が貼った（ブラウザ操作の道具は、SSID 名の欄の値も伏せて表示したので、名前は運用者が画面で確かめた）。
- 手順 2: 運用者が Buffalo を外し、Claude が p3 のプロファイルを `trunk-ap` にした。Mac（有線）はインターネットに出られたまま、`sw01` も繋がったままだった。
- 手順 3: EAP653 を繋ぐと、約 1 分半で、緊急用プールの `10.77.10.241` で「保留中」に出た（その間、p3 は 1000Mbps でリンクし、PoE は 1.3W だった）。採用から約 1 分で「接続しました」になった。運用者の iPhone は、パスフレーズを入れ直さずに `Onda` に繋がり、`10.77.30.109` を受け取った。
- 手順 4: 名前を `ap01`、IP を `10.77.10.4`（静的）にした。保存の前に、画面で項目と選択肢を確かめ、[パラメーターシート](../../architecture/lld/network/omada/device-ap01.md)に書いた。保存のあと、約 1 分で `10.77.10.4` で戻り、Mac から `ping` が通った。
- 手順 5: 運用者が端末を `Onda` に繋ぎ直した。運用者は、同じ日に IoT の機器（`hub01`、`speaker01`、`ereader01`、`cam01`、`tv01`）も `Onda-IoT` に移した（下の「予測が外れた点」）。Prometheus は 30 ターゲットすべて `up`、アラートは `Watchdog` だけだった。
- 手順 6: `dock01`（`.51`）、`canales-iphone-14`（`.52`）、`canales-ipad-a16`（`.53`）に DHCP 予約を付け、名前を付けた。iPhone と iPad の「プライベート Wi-Fi アドレス」は「固定」だった。端末が新しい IP を受け取ったことを、Omada の一覧で確かめた。A レコードを 3 件足し、`ap01` を `10.77.10.4` に付け替え、`dig` で確かめた。
- 手順 7: 書き出しの差分は、予想どおり `network.json`（SSID 3 つ）、`device-sw01.json`（p3）、`devices.json`（`ap01`）、`device-ap01.json`（新しい窓口。`_error` は無かった）、`transmission.json`（DHCP 予約 3 件）だった。パスフレーズは書き出されず、DHCP 予約の MAC アドレスは書き出しのスクリプトが伏せていた。

### 予測が外れた点

- **IoT の機器も、同じ日に移った**: 手順書では、IoT への移動を別の日にする予定だった。運用者が当日に移したので、予定していた mDNS の中継（`mdns-trusted-iot`）も、この日に有効にした。Bonjour サービスに Google Cast を足した（運用者が決めた）。
- **テレビの AirPlay は、テレビの設定を入れ直すまで見えなかった**: 中継を有効にすると、Google Cast はすぐに Trusted から見えたが、AirPlay（`_airplay._tcp`）は見えなかった。テレビの AirPlay の設定を一度オフにしてオンにすると見えた。テレビが、IoT に移ったあとに AirPlay の案内を出し直していなかった。
- **IoT からは、画面のミラーリングが映らない**: AirPlay で YouTube は映るが、画面のミラーリングは「接続済み」と出て映らない。テレビを `Onda` に繋ぐと映った。ミラーリングには IoT → Trusted の通信が要り、ACL が拒否している。テレビは、仮に `Onda` に置き、2026-12-02 に、IoT に置いて許可を足すと決めた（[ADR-0053](../../adr/0053-tv-on-iot-with-acl-and-5ghz-ssid.md)）。
- **テレビは 5GHz に対応している見込み**: Claude は当日、「テレビは有線なので `Onda-IoT` が 2.4GHz だけでも影響しない」と説明したが、誤りだった。テレビは無線で、仕様では 5GHz に対応する（[#121](https://github.com/kanare-dev/homelab/issues/121)）。
- **Apple の端末の名前が変わった**: iPhone・iPad・Mac の Wi-Fi 側が、一覧で「iPhone」「iPad」「Mac」と表示された。手順 6 で Omada のクライアント名を付けて直した。
- **DHCP 予約の画面の場所**: 手順書では「クライアントを管理」から入れる見込みだった。実際は、クライアントの詳細の「設定」タブにある「固定IPアドレスを使用」で付ける。ネットワークを選ぶと、サーバーデバイスに `rtr01` が自動で入る。画面に「DHCPプール範囲: 10.77.30.1 - 10.77.30.254」と出るが、実際のプールは `.100`〜`.199`（書き出しの `ipaddrStart`／`ipaddrEnd`）のままだった。
- **AP の IP を保存すると、確認のダイアログが出た**: 「設定が正しいか確認してください。誤りがあると、デバイスはコントローラーに接続できず、工場出荷時の設定へのリセットが必要となる場合があります」。「了解」にチェックを入れて確定した。
- **ブラウザの応答が一度止まった**: Buffalo を抜いた直後、ブラウザ操作の道具が一度応答しなかった。Mac は有線のままで、次の操作では戻った。

### 次に同じ作業をするときの補正

- IoT の機器を移すときは、mDNS の中継を先に有効にし、テレビの AirPlay の設定を入れ直す。
- AirPlay の画面のミラーリングを使う機器は、IoT に置くと ACL の許可が要る。置き場所を決めてから移す。
