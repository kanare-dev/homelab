# 0053. テレビ（`tv01`）は IoT に置き、端末への UDP を許可し、5GHz の IoT の SSID を足す

- ステータス: 採用（`Onda-IoT-5G`、DHCP 予約、A レコード、ACL は適用済み。ミラーリングの確認は、テレビを繋ぎ替えたあとの [#142](https://github.com/kanare-dev/homelab/issues/142)）
- 日付: 2026-12-02
- 置き換えるもの: なし（第5章の「テレビは IoT に置く」を、許可と帯域まで決めて確定する）

## 背景

設計では、ベンダーのクラウドに繋がる機器として、テレビ（`tv01`、Sony BRAVIA KJ-43X81L）を IoT に置くことにしていた。段階 4 で `Onda-IoT` に繋ぐと、画面のミラーリングが映らなかった。`Onda`（Trusted）に繋ぐと映る。

[実験の記録](../operations/roadmap/archive/tv-placement.md)から、原因は、ミラーリングの時刻合わせで、テレビから Mac へ UDP を新しく始める必要があり、その最初のパケットを、IoT → Trusted を拒否する ACL が止めることだと考えている（ゲートウェイのログでは確かめていない）。宛先のポートは、端末がセッションごとに選ぶ一時的なポートで、ポートで絞った許可は書けない。mDNS の中継は、Trusted から IoT のテレビを見つける向きで動いており、原因ではない。

`Onda-IoT` は 2.4GHz だけだが、テレビは 5GHz に対応する。

運用者は、Trusted に置く案（案 A）より、IoT の隔離を保つ案（案 B）を選んだ。

## 決定

1. `tv01` は IoT（VLAN50）に置く。
2. ゲートウェイの ACL に、`tv01` から次の端末への UDP を、ポートを問わず許可するルールを 1 つ足す。宛先は、DHCP 予約した次の 4 台である。Trusted 全体には開けない。
   - `dock01`
   - `canales-iphone-14`
   - `canales-ipad-a16`
   - Mac の Wi-Fi 側（`canales-macbook-pro-m5`。DHCP 予約を新しく付ける）
3. `tv01` の DHCP 予約（IoT の `.50–.99`）と、Mac の Wi-Fi 側の DHCP 予約（Trusted の `.50–.99`）を付け、両方に A レコードを付ける（[ADR-0036](0036-a-record-for-every-fixed-ip-host.md)）。
4. テレビ用に、5GHz だけの IoT の SSID `Onda-IoT-5G` を足す。`Onda-IoT`（2.4GHz）は、IoT の機器の初期設定のために、そのまま残す。
5. SSID の命名規約（[ADR-0042](0042-ssid-names-by-vlan.md)、[ADR-0045](0045-ssid-onda-transition-and-no-iot-isolation.md)）に、「同じ VLAN で、帯域だけを分けた SSID には、末尾に `-5G` を付ける」を足す。
6. mDNS の逆向きの中継（IoT → Trusted。`mdns-iot-trusted` のようなルール）は、今は作らない。実験では、必要という結果が出ていない。IoT の機器が Trusted のサービスを探す場面が実際に出たときに、別の変更として検討する。

## 理由

- 許可は、テレビ 1 台から、映す端末 4 台への UDP に限る。Trusted の全端末に開けるより、ずっと狭い。
- 5GHz の SSID を別に足せば、IoT の機器のペアリングのために `Onda-IoT` を 2.4GHz だけにした判断を変えずに、テレビを 5GHz で繋げる。
- 帯域だけが違う SSID に `-5G` を付けるのは、`Onda-IoT` と見分けやすく、VLAN の名前で始まる規約を保てる。用途（テレビ）を名前に入れないので、5GHz の IoT 機器が増えても、名前を変えずに済む。

## 受け入れるリスク

- ポートを問わない UDP が、`tv01` から 4 台に届く。テレビが乗っ取られると、この 4 台の UDP に届く（TCP は、新しく始められない）。
- 宛先の端末の IP は、DHCP 予約で固定する。予約が外れると、許可が別の端末に当たるか、効かなくなる。
- AirPlay が、テレビの再起動や時間の経過のあとに、Trusted から見えなくなることがある（IoT に移した直後に 2 回起きた。テレビの AirPlay の設定を入れ直すと戻った）。起きたら、運用に書く対処（入れ直し）をする。
- 画面のミラーリングで、Mac の Wi-Fi 側に許可を付けるので、Mac が `Onda` に繋いだときの IP が変わると、予約を直す必要がある。
- iPhone と iPad から、同じ通信になるかは、確かめていない。

## 代替案

| 案 | 採らなかった理由 |
| --- | --- |
| テレビを Trusted に置く（案 A） | IoT の隔離が弱くなる。運用者が、隔離を保つ案 B を選んだ |
| テレビ用に、`Onda-IoT` で 5GHz も出す（B-3） | IoT の機器の初期設定（ペアリング）が、うまくいかなくなることがある |
| 2.4GHz のまま使う（B-1） | テレビは 5GHz に対応するので、使える帯域を捨てる |
| 有線で繋ぐ（B-4） | ケーブルを引く必要がある |
| 宛先を Trusted 全体にする | 許可が広くなる。予約が要らなくなる利点は、隔離の弱さに見合わない |

## 結果

- [第5章 ネットワーク](../architecture/hld/05-network.md)、[IP アドレス一覧](../architecture/lld/network/ip-addresses.md)、構成図（to-be）に書いた。
- 提案 `tv-placement.md` は、採用したので `archive/` に移した。
- 実機を変える作業は、Issue にして、1 つずつ「文書が先 → 実機 → 確認」で進める。次の項目がある。
  - `Onda-IoT-5G` の追加
  - `tv01` と Mac の Wi-Fi 側の DHCP 予約、A レコード
  - ACL の追加と `make acl-check` の項目の追加
  - テレビの繋ぎ替え
- Omada の画面で確かめていない値（SSID の項目、ACL の項目）は、パラメーターシートに書かず、作業の中で確かめてから書く（[ADR-0044](0044-verify-parameters-on-screen-before-writing.md)）。
- 再検討の条件: ミラーリングの通信が、ポートで絞れる形に変わったとき。AirPlay が見えなくなる頻度が高く、運用に耐えないとき。

詳細: [テレビの置き場所の提案（検討の経緯）](../operations/roadmap/archive/tv-placement.md)、[ADR-0046](0046-client-device-names-and-diagram-labels.md)
