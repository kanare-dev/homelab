# ラベルプリンター（PT-P710BT）を動かすツール

[ロードマップ](../README.md)の提案である。[Label as Code](../vision/label-as-code.md)の Phase 0〜2 で、どのツールで PT-P710BT に印刷するかを決める。

**状態:** 検討中

## 目的

PT-P710BT（[仕様と公式資料](../../../architecture/lld/hardware/pt-p710bt.md)）に、コードから印刷したい。ラベルの絵（レイアウト、文字、QR コード）は、自分で作る前提にして、プリンターへ送る部分（ドライバー）は、できるだけ既存のオープンソースを使う。独自にプロトコルを実装することは、避ける。

## 調べた結果

2026-12-04 に、公式ページと各プロジェクトの README を読んだ。ソースコードは読んでいない。Mac での USB 印刷の可否は、どのプロジェクトの README にも書かれていなかったので、**実機で試すまで分からない**。

| ツール | 言語・ライセンス | PT-P710BT | 接続 | 機能 | 保守の様子 |
| --- | --- | --- | --- | --- | --- |
| [ptouch-print](https://git.familie-radermacher.ch/linux/ptouch-print.git/)（Dominic Radermacher） | C、GPL-3.0（GitHub のフォークの表示による） | 対応機種の一覧にある（`--list-supported`） | USB（libusb）。Bluetooth は記載なし。macOS は記載なし | 2 値の PNG、テキスト（1〜4 行）、テープ幅の取得（`--info`）。新しいコミットに、`--cut-every`、`--halfcut`、`--feed`、`--hires`、`--list-connected` の追加がある | 最新のタグは v1.9（2026-09-25）。最新のコミットは 2026-11-14 |
| [ptouch](https://github.com/nbuchwitz/ptouch)（Python。PyPI の `ptouch`） | Python 3.11 以上、LGPL-2.1 以降 | GitHub の README の対応機種にある。PyPI の 1.1.0（2026-02-05）の一覧には**ない** | USB（pyusb）とネットワーク。Bluetooth は記載なし | CLI と Python の API、画像、テキスト、フォント、複数枚の印刷、フルカット。QR コード、テープ幅の取得、状態の取得は記載なし | ベータ。GitHub に 52 コミット、星 32、未解決の Issue 6 件 |
| [crdx/label](https://github.com/crdx/label) | Go、MIT | README に PT-P710BT と明記 | USB を先に試し、だめなら Bluetooth（Bluetooth は Linux のみ） | テキストのラベルだけ。`--chain`（切らない）、`status`、ターミナルでのプレビュー | 星 0。コミット 19 件。最終コミットの日付は不明 |
| [pt-p710bt-label-maker](https://github.com/robby-cornelissen/pt-p710bt-label-maker)（robby-cornelissen） | Python、CC BY 4.0 | README に明記 | Bluetooth（RFCOMM）のみ。README の手順は Linux のみ | PNG（高さ 128px）。24mm 幅に固定、1 枚ずつ | 星 57。Issue 3 件。最終コミットの日付は不明 |
| labelprinterkit（PyPI） | — | — | — | — | PyPI のページが読めず、確認できなかった。検索結果の要約では、PT-P710BT は「ほぼ動くが、公式の対応ではない」と書かれていた（未確認） |
| Brother 公式: P-touch Editor、P-touch Design&Print 2 | — | 対応 | PC は USB。スマートフォンは Bluetooth | GUI で作る。コードで管理できない | 公式。仕様の表に載る macOS は 11 まで |
| Brother 公式: b-PAC、Mobile SDK | — | 確認した範囲では、対応機種に名前がない | — | b-PAC は Windows 向け | 公式 |

PT-P710BT 向けのコマンドリファレンスは、公式の一覧に載っていない。robby-cornelissen のツールの README は、Brother が公開しているラスターコマンドのリファレンスを元にしたと書いている。どの機種のものかは、確かめていない。

依頼のときに名前が挙がっていた `ptouch-lib`、`brother_pt`、`brother-label-api`、`label-printer-plugin` は、検索では、その名前のプロジェクトが見つからなかった。`brother_ql` の系統は、QL シリーズ向けで、PT-P710BT は対象外である（確認できた範囲）。名前だけ似た別のプロジェクト（`libptouch`、Go の `jaykay/ptouch` など）は、機種が違うか、保守が古い。

## 案

案 A は、ptouch-print で印刷する方法である。ラベルの絵を、自分のコードで 2 値の PNG にして、`ptouch-print --image` に渡す。C 製の単体の CLI で、保守が最も活発に見える。ただし、Mac で動くかは、記載が無い。macOS では、ソースからのビルドと libusb が要ると見込む（未確認）。

案 B は、Python の `ptouch` を使う方法である。Python から API で呼べるので、印刷のサービスを作るときに繋ぎやすい。PyPI のリリースには PT-P710BT が入っていないので、GitHub から入れる必要がある。QR コードやテープ幅の取得を、自分で補う。

案 C は、Brother 公式のアプリで、手作業で作る方法である。コードで管理できないので、目的に合わない。案 A と案 B が、Mac で動かなかったときの逃げ道と、最初に印刷できることを確かめる手段（Phase 0）に使う。

## 暫定の見立て

最初に試す順序は、案 A、案 B である。ラベルの絵は、どちらを使っても自分で作るので、ドライバーを後で入れ替えられるように、「絵を 2 値の PNG にして渡す」という境目を保つ。そうすれば、Mac で動かなかったときに、別のドライバー（Linux の環境など）に替えられる。

## 決めること

- Mac から USB で、案 A と案 B のどちらが動くか。動かなければ、Linux の環境（VM、小型の機器）を使うか、案 C に倒すか。
- 複数のラベルを続けて印刷するときの切り方。PT-P710BT はフルカットだけで、ハーフカットのコマンドを無視するという報告がある（案 B の README）。ラベルの間の余白で、テープをどのくらい使うかを実測する。
- 印刷の高解像度（`--hires`、180×360dpi）を使うか。使うと、細かい文字や QR コードを、小さいテープで読めるようにできる。
- テープの種類。ケーブルに巻くラベルに、どの TZe が使えるか（自己融着、ラミネートなし、フレキシブル ID）。

## 未確認

- Mac での USB 印刷（ptouch-print、ptouch の両方）。
- PT-P710BT の USB のプロダクト ID（crdx/label の README には、Linux 用の udev の設定に `04f9:20af` とある。この値が、この機種のものかは、実機で確かめる）。
- Bluetooth での印刷が、Mac で動くか。動くとしても、公式は、PC との接続に Bluetooth を使えないと書いている。
- 自動電源オフ（USB 接続で約 1 時間）の間に、USB の機器が消えるか。消えると、サービスを常時動かす設計に影響する（[印刷サービスの提案](label-print-service.md)）。
