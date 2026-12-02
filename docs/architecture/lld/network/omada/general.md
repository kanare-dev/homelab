# 一般設定（Omada のパラメーターシート）

画面の場所は、サイト > 構成 > ネットワーク設定 > 一般設定（サイト設定、SSH、スケジュール、mDNS、VoIP、CLI 設定、SNMP）である。実機の値は [`snapshot/general.json`](snapshot/general.json) にある。表の読み方は [README](README.md#表の読み方) にある。

| 画面 | 使っているか |
| --- | --- |
| サイト設定 | 使う（[下の節](#サイト設定)、[ワイヤレス機能](#ワイヤレス機能)） |
| SSH | 使わない（[下の節](#ssh)） |
| スケジュール | 使わない（再起動・更新のスケジュールは無い） |
| mDNS | ルールを作ってあるが、無効（[下の節](#mdns-の中継)） |
| VoIP、CLI 設定 | 使わない（書き出していない） |
| SNMP | 使わない（[下の節](#snmp)） |

## サイト設定

| キー | 値 | 意味 | 理由・備考 |
| --- | --- | --- | --- |
| `site.name` | `kanare-homelab` | サイトの名前 | 2026-11-06 に決めた |
| `site.region` | `Japan` | 国・地域 | |
| `site.timeZone` | `Asia/Tokyo` | タイムゾーン（画面の表記は「(UTC+09:00) 大阪、札幌、東京」） | 2026-11-06 に確認 |
| `site.scenario` | `General` | 用途（シナリオ） | 既定 |
| `site.dst.enable` | `false` | 夏時間 | 日本に夏時間は無い |
| `site.ntpEnable` / `ntp.ntpEnable` | `true` | 機器に NTP の時刻を配る | 2026-11-06 に設定 |
| `site.ntpServers` | `ntp.nict.jp` | NTP のサーバー | ER605・SG2210P に配る時刻 |
| `led.enable` | `true` | 機器の LED（サイト全体） | 既定。機器ごとの設定は「サイトの設定に従う」 |
| `lldp.lldp.enable` | `true` | LLDP（隣の機器の情報を交換する） | 既定 |

## ワイヤレス機能

画面の場所は、サイト設定 > ワイヤレス機能である。サイトの全 AP に効く。この区分の値は、書き出しの窓口が分からないので書き出していない（`general.json` に無い）。値は、画面で読んで手で書く。2026-12-02 に、Claude がブラウザで画面を開き、下の項目があり、下の値を選べることを確かめた（保存はしていない。[ADR-0044](../../../../adr/0044-verify-parameters-on-screen-before-writing.md)）。

AP は 1 台なので、AP が複数あるときの機能を切る。決めた理由は [ADR-0051](../../../../adr/0051-wifi-radio-for-single-ap.md) にある。2026-12-02 に適用した（確認済み）。保存のあと、画面を開き直して、値が残っていることを確かめた。

画面では、親の項目を無効にすると、従う項目が画面から消える。メッシュを無効にすると、自動フェイルオーバー、接続性検出、フルセクター DFS が消える。高速ローミングを無効にすると、ノンスティックローミング、Ping-Pong ローミング防止、AI ローミングが消える。そのため、画面で切ったのは、メッシュと高速ローミングの 2 つだけである。

| 画面の項目 | 値 | 理由・備考 |
| --- | --- | --- |
| メッシュ | 無効 | AP は有線で繋いでいて、中継しない。無効にすると、画面に「メッシュ機能が無効になっている場合、接続中のワイヤレスデバイスは切断されます」と出る（メッシュで繋がった AP のこと。家には無い） |
| 自動フェイルオーバー、接続性検出、フルセクター DFS | （メッシュが無効なので、画面に出ない） | メッシュに従う項目。無効にする前は、それぞれ有効、自動（推奨）、有効だった。フルセクター DFS は、レーダーを見つけたとき、サイトの全 AP のチャネルを一緒に変える機能で、DFS のチャネルも使わない（[ap01 のワイヤレス](device-ap01.md#ワイヤレス)） |
| 高速ローミング | 無効 | AP の間の移動を速くする機能。AP は 1 台 |
| ノンスティックローミング、Ping-Pong ローミング防止、AI ローミング | （高速ローミングが無効なので、画面に出ない） | 高速ローミングに従う項目。無効にする前は、それぞれ有効、有効（5 分間に 4 回）、無効だった。ノンスティックローミングは、電波の弱い端末を切って、別の AP に移らせる機能で、AP が 1 台では、切れるだけになりうる |
| バンドステアリング | 5GHz/6GHz を優先 | 既定。両方のバンドを出す SSID（`Onda`、`Onda-Guest`）の端末を 5GHz に寄せる。`Onda-IoT` は 2.4GHz だけなので、影響しない。SSID の設定は「サイト設定を使用」（[ネットワーク > SSID](network.md#ssid)） |

- **予測が外れた点**: 6 つの項目をそれぞれ無効にするつもりだったが、画面では、従う項目が親と一緒に消えた。隠れた項目の値が内部でどうなっているか（有効のまま残り、親を有効に戻すと復活するのか）は、確かめていない。AP を増やして親を有効に戻すときは、従う項目の値を画面で見直す。
- マルチキャスト/ブロードキャストレート制限と、管理フレーム制御は、画面ではまだ開いていない。

## デバイスアカウント

ER605・SG2210P に共通の管理者のアカウントである（サイト設定 > デバイスアカウント）。機器に直接入るとき（Omada Discovery Utility、SSH、単体の動作に戻したときの本体の画面）に使う。パスワードを変えると、全機器に反映される。

| キー | 値 | 意味 | 理由・備考 |
| --- | --- | --- | --- |
| `device-account.username` | `admin` | 管理者の名前 | 既定 |
| パスワード | （書かない） | | Keychain（台帳）。書き出しでは落としている |

> [!WARNING]
> Open API の Viewer の権限でも、このパスワードが平文で読める（2026-11-28 に確認）。危険と対策は [Omada コントローラーと管理対象機器](../omada-controller.md#viewer-の権限で機器のパスワードが読める危険)にある。

## SSH

| キー | 値 | 意味 | 理由・備考 |
| --- | --- | --- | --- |
| `ssh.sshEnable` | `false` | 機器の SSH を有効にする | 使わない。設定はコントローラーから行う |
| `ssh.sshServerPort` | `22` | SSH のポート | 既定 |
| `ssh.layer3Access` | `false` | ほかのサブネットから SSH で入れる | 既定 |

## SNMP

| キー | 値 | 意味 | 理由・備考 |
| --- | --- | --- | --- |
| `snmp.snmpV1V2CEnable` | `false` | SNMP v1・v2c | 使わない。機器の状態は omada-exporter が Omada の API から読む（[ADR-0039](../../../../adr/0039-omada-metrics-via-omada-exporter.md)） |
| `snmp.snmpV3Enable` | `false` | SNMP v3 | 使わない |
| `snmp.contact` / `snmp.location` | 空 | 連絡先・場所 | |

## リモートログ

画面の場所は、ネットワーク設定ではなく、ログ > 設定 > アドバンス > リモートログである。API では、サイトの設定として読める。

| キー | 値 | 意味 | 理由・備考 |
| --- | --- | --- | --- |
| `remote-logging.remoteLog.enable` | `false` | 機器のログを syslog で送る | 受け手がまだ無い。syslog の収集は[syslog 収集の提案](../../../../operations/roadmap/proposals/syslog-collection.md) で検討中。ゲートウェイ ACL のログを使うにも、これが要る |
| `remote-logging.remoteLog.port` | `514` | syslog のポート | 既定 |
| `remote-logging.remoteLog.moreClientLog` | `false` | クライアントのログも送る | 既定 |

## mDNS の中継

API の呼び方を確かめていないので、書き出していない。値は、画面で見たものを手で書いている（2026-11-11 に作成。運用者の報告）。

| 項目 | 値 | 理由・備考 |
| --- | --- | --- |
| ルール | `mdns-trusted-iot`（有効） | 2026-11-30 に、テレビを `Onda-IoT` に移したときに有効にして、実機で確かめた（[Omada・VLAN 化の構想](../../../../operations/roadmap/vision/omada-vlan.md#段階-4-apeap)） |
| Bonjour サービス | AirPlay、Google Cast | 2026-11-30 に、Google Cast を足した（テレビが Google TV のため。運用者が決めた）。Omada の「AirPlay」の定義は `_airplay._tcp.local`、`_raop._tcp.local`、`_appletv-v2._tcp.local` を中継する。**2026-11-28 に画面（ルールの編集）で見ると、選ばれていたのは AirPlay だけだった**。この文書は「AirPlay と Google Cast」と書いていた（ずれ）。テレビが Google TV なら Google Cast も要るので、有効にするときに足すかを決める。Google Cast は一覧に無いので、`Google Cast` / `_googlecast._tcp.local` を追加した（サービス ID は `_A._B.local` の形）。`_googlezone._tcp` などの追加が要るかは、有効にするときに確かめる |
| バンド VLAN | VLAN ID 別 | |
| サービスネットワーク VLAN | 50（IoT） | 機器（テレビなど）を置く側 |
| クライアントネットワーク VLAN | 30（Trusted） | 操作する端末の側 |

- **確かめた結果（2026-11-30）**: Mac（Trusted）から `dns-sd -B` で見ると、テレビ（IoT）の Google Cast（`_googlecast._tcp`）は、有効にした直後から見えた。AirPlay（`_airplay._tcp`）は、テレビの AirPlay の設定を一度オフにしてオンにするまで見えなかった（テレビが、IoT に移ったあとに案内を出し直していなかった）。中継の定義は正しかった。
- **画面のミラーリングは、IoT からは映らない**: AirPlay で YouTube は映るが、画面のミラーリングは「接続済み」と出て映らない。テレビを `Onda`（Trusted）に繋ぐと映った。ミラーリングには IoT → Trusted の通信が要り、ゲートウェイの ACL が拒否している（[第5章 ネットワーク](../../../hld/05-network.md)の注記どおり）。このため、テレビは IoT に置いたまま、`tv01` から 4 台への UDP を許可することにした（[ADR-0053](../../../../adr/0053-tv-on-iot-with-acl-and-5ghz-ssid.md)。ACL は未適用）。
