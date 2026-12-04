# Brother P-touch CUBE PT-P710BT

ホームラボの機器、ケーブル、収納に貼るラベルを作るための、ラベルプリンターである。Bluetooth で繋ぐスマートフォンのアプリと、USB で繋ぐ PC のソフトウェアで使う。購入は済んでいる。ラベルをコードで作って印刷する計画は、[Label as Code](../../../operations/roadmap/vision/label-as-code.md)にある。公式の資料へのリンクと、製品ページの仕様をまとめる。

> [!NOTE]
> 確認日は 2026-12-04。日本の公式ページ（`brother.co.jp`）の仕様表による。英語の公式ページ（`brother.com/en/products/pt-p710bt`）は、確認したときに 404 を返した。購入した個体の版（ファームウェア）は未確認である。数値は、原文のまま載せている。

## 公式の資料

| 資料 | リンク |
| --- | --- |
| 製品ページ | [PT-P710BT](https://www.brother.co.jp/product/labelwriter/ptp710bt/) |
| 仕様 | [仕様](https://www.brother.co.jp/product/labelwriter/ptp710bt/spec/index.aspx) |
| 特長 | [特長](https://www.brother.co.jp/product/labelwriter/ptp710bt/feature/index.aspx) |
| コマンドを直接送って印刷する方法（機種の指定なし） | [Printing by Directly Sending Commands](https://support.brother.com/g/s/es/dev/en/print/command/index.html) |
| コマンドリファレンスの機種の一覧 | [Command Reference](https://support.brother.com/g/s/es/dev/en/command/reference/index.html) |
| Windows 向けの開発ツール | [b-PAC](https://support.brother.com/g/s/es/dev/en/bpac/index.html) |
| iOS・Android 向けの開発ツール | [Mobile SDK](https://support.brother.com/g/s/es/dev/en/mobilesdk/index.html) |

## 仕様

| 項目 | 内容 |
| --- | --- |
| テープ | TZe 規格のテープカセットで、幅は 3.5、6、9、12、18、24mm。付属のサンプルは、24mm 幅のラミネートテープ（白地・黒文字と、プレミアムゴールド地・黒文字） |
| 印字できる高さ | 最大 18.0mm（24mm 幅のテープを使うとき） |
| 解像度 | 180×180dpi（標準）。180×360dpi（高解像度）は、PC から印刷するときだけ |
| 接続 | USB 2.0（フルスピード）と Bluetooth 5.0（Class 2）。PC との接続には、付属の USB ケーブルを使い、Bluetooth は使えないと、仕様の脚注にある（公式のソフトウェアの場合） |
| 電源 | リチウムイオン電池（PA-BT-005、付属）。充電は、USB ケーブルで PC に繋ぐか、USB の AC アダプター（別売）を使う |
| 自動電源オフ | 電池のときは、最後の操作から約 10 分。USB で繋いでいるときは、約 1 時間 |
| カッター | 本体に内蔵した自動式。1 枚ずつ切る。寿命は約 20,000 回で、フルカットだけ |
| 印字速度 | 最高 20mm/秒 |
| 大きさと重さ | 約 128×67×128mm。約 580g（電池を入れて約 640g） |
| 対応する OS（仕様の表） | Windows 7/8.1/10、macOS 10.14.x、10.15.x、11。新しい macOS に対応するかは未確認 |
| スマートフォンのアプリ | P-touch Design&Print 2（無料。iOS と Android） |

## 未確認と、使うときの注意

- ハーフカットは、公式のページに記載がない。オープンソースの Python ライブラリ `ptouch` の README は、PT-P710BT のファームウェアがハーフカットのコマンドを無視すると書いている（[ptouch](https://github.com/nbuchwitz/ptouch)）。複数枚を続けて印刷するときの扱いは、実機で確かめる。
- PT-P710BT 用のコマンドリファレンス（ラスターコマンド）は、公式のコマンドリファレンスの機種の一覧に載っていない（PT-P910BT、PT-P950NW、PT-P900 系は載っている）。オープンソースのツールが、どの資料を元にしているかは、[提案](../../../operations/roadmap/proposals/label-printing-tools.md)に書く。
- ラミネートなしのテープ、フレキシブル ID テープ、自己融着テープなど、TZe のうちどの種類が使えるかは、仕様のページに記載がない。ケーブルに巻くラベルに使う前に、実機で確かめる。
- b-PAC は Windows 向けで、PT-P710BT を対応機種として挙げたページは、確認した範囲に無かった。Mobile SDK も同じである。
- Editor Lite のような、USB の記憶装置として見えるモードの有無は、仕様のページに記載がない。
