# 実機と文書・構成図のずれを見つける

[ロードマップ](../README.md)の提案である。

**状態:** 検討中。運用の分け方（[ADR-0033](../../../adr/0033-docs-first-by-change-type-and-diagram-order.md)）、設定値の正の置き場所（[ADR-0040](../../../adr/0040-config-source-of-truth-by-location.md)）、Omada の書き出し（[ADR-0041](../../../adr/0041-omada-settings-exported-by-open-api.md)）は採用済み。残るのは、差分の検査と、抽出した値の置き場所である。

設定値と構成図について、実機とのずれ（ドリフト）を見つける仕組みを考える。3 つの節は、もとはバックログの別々の項目だった。

## 設定値と詳細設計書

詳細設計書を整備し、「文書が先」の運用にする（2026-11-20、運用者の希望）。**運用の分け方と構成図の運用は、採用し、`CLAUDE.md` に反映した（2026-11-20）。設定値の正を置き場所で決める方針（コードはコード、画面だけのものは文書。Tailscale と AdGuard Home はコードに移す）は、採用した（2026-11-27、[ADR-0040](../../../adr/0040-config-source-of-truth-by-location.md)）。抽出スクリプト、詳細設計書の置き場所、差分の検査は、未決定**。

- やりたいこと: (1) Omada、Tailscale、AdGuard Home などの設定値を、詳細設計書として文書にする。(2) 構成を変えるときは、文書を更新してから変える。(3) Omada のバックアップファイルから、スクリプトで設定値を抽出して、詳細設計書を作れないか。
- 今ある文書: 機器の設定値は `docs/architecture/lld/network/` と `docs/architecture/lld/platform/` の各文書、Omada は [Omada コントローラー](../../../architecture/lld/network/omada-controller.md)、DNS と Tailscale は [DNS 構成](../../../architecture/lld/network/dns.md)。今の決まり（`CLAUDE.md`）は、「設定を変えたら、**同じ変更で**文書を更新する」。足りないのは、(a) 全項目をそろえること、(b) 実機との**差分の検査**、(c) 「先に書く」変更の線引き。
- **運用の分け方と構成図の運用は、採用した（2026-11-20）**: 変更の種類で、文書が先か、同時かを分ける。構成図は、to-be を先に、as-is は実機の変更ごとに更新する。詳細は [ADR-0033](../../../adr/0033-docs-first-by-change-type-and-diagram-order.md) と `CLAUDE.md`。
- 文書は「あるべき姿」、抽出は「実際の姿」。**差分が、ドリフト（実機と文書のずれ）**。抽出スクリプトで実際の値を出し、設計書と比べる。
- 抽出の方法（2026-11-20 の調べ。**未検証**）:
  - **Omada のバックアップファイル（`.cfg`）からは、おすすめしない。** 先頭がランダムに見える並びで（`PK` でも gzip でもない）、暗号化か独自形式の可能性が高い（中身は読んでいない）。復号の方法は、公開されていない。管理者の認証情報や Wi-Fi のパスワードも入る。
  - **Omada は決定（2026-11-28、[ADR-0041](../../../adr/0041-omada-settings-exported-by-open-api.md)）**: Open API で取り出し（`tools/omada-export.py`、`make omada-export`）、`docs/architecture/lld/network/omada/snapshot/` に置いて Git で管理する。Viewer のクライアントで、バックアップのスケジュール以外は読めた。パラメーターシート（`omada-controller.md`）は、書き出した値を元に、画面の区分ごとに整える（[#87](https://github.com/kanare-dev/homelab/issues/87)）。以前の候補（Open API、MongoDB、併用）は、ADR の代替案に移した。
  - AdGuard Home: 2026-11-27 に確かめると、Ansible が書き換えるのは 4 項目（上流の DNS、フォールバック、クエリログの保持期間、exporter のユーザー）だけで、ほかは画面の値だった（以前は「Ansible で配っている」と書いていたが、誤り）。2026-11-28 に、設定ファイル全体を Ansible のテンプレートにした（[ADR-0040](../../../adr/0040-config-source-of-truth-by-location.md)）。
  - Tailscale: ACL は、公式の GitOps（`tailscale/gitops-acl-action`）で、リポジトリのファイル（HuJSON）にした（2026-11-27、[ADR-0040](../../../adr/0040-config-source-of-truth-by-location.md)）。**文書が先**の運用に、そのまま乗る。
- 抽出した値の扱い（リポジトリは公開）: MAC アドレス、認証情報、Wi-Fi のパスワード、アカウントのハッシュは、**抽出の段階で落とす**（既存の決まり: 機器の MAC は書かない）。抽出した値は、手書きの文書と分けて置く案（例: `generated/`）。置き場所は、今の `docs/architecture/lld/` と `docs/architecture/lld/hardware/` を広げる案（新しい階層は作らない）。**未決**。
- 決めること（未決）: 置き場所（上）。「文書が先」の変更の線引きの、細かい基準。`CLAUDE.md`（図の項を含む）と ADR への入れ方（採用を決めたあと）。差分の検査を、CI に入れるか、手元で実行するか。[ドキュメント体系の整理](../vision/docs-reorganization.md)との前後（書式をそろえてから整備するほうが、手戻りが少ない）。
- 採用を決めたら、運用の方針を `CLAUDE.md` と ADR に移す。

## 構成図

実機と構成図（as-is）のずれを、機械で見つける（2026-11-27、運用者の希望。**採用は未決定**）。上の節の「差分の検査」のうち、構成図に絞った部分である。

- きっかけ: 2026-11-27 に実機と図を突き合わせたところ、`vm-omada` の `node_exporter` と Omada コントローラーの Docker、`vm-monitoring` の Alertmanager（`:9093`）が、図から抜けていた。どれも図を作った時点からの抜けで、変更のときに更新を忘れたものではない。`CLAUDE.md` の「VM・サービスを変えたら as-is を更新する」という決まりでは、最初からある食い違いは見つからない。
- 案 1（本命）: コードと図を突き合わせる検査を、`make lint-all` に入れる。図のスクリプト（`make-as-is-diagram.py`）が持つ VM ごとのサービスの一覧を、コードから取った一覧と比べる。コードの側は、playbook がどのホストにどの `docker/compose/*` を置くか、ロール（`node_exporter` など）、`prometheus.yml` の監視対象から取る。pre-push フックと CI で毎回走るので、今回の 2 件は、どちらもこの検査で見つかったはずである。
- 案 2（補助）: 実機と図を突き合わせる手順を、`make` の目標（例: `make diagram-check-live`）と Runbook にする。各 VM に SSH して、`docker ps`、`ss -ltn`、`qm list`、IP と OS を取り、図と比べる。CI からは実機に届かないので、大きな作業のあとや月に 1 回など、手で実行する。Ansible の外で入れたもの（Tailscale など）や、手で動かしたコンテナを拾える。
- `CLAUDE.md` への追記は、小さくする案である。as-is の図に影響するファイル（`docker/compose/`、playbook のロール、`prometheus.yml` の監視対象）を変えたら、同じ変更で図も直す、ときっかけを具体的に書く。強制は、案 1 の検査に任せる。
- 決めること（未決）: 案 1 の比べる範囲（サービス名だけか、ポートまでか）。図のスクリプトのデータを、検査から読める形に分けるか。to-be の図も検査するか（to-be は実機を追わないので、対象外にする案）。案 2 の頻度。
- 採用を決めたら、[ADR-0033](../../../adr/0033-docs-first-by-change-type-and-diagram-order.md) を補う ADR と `CLAUDE.md` に移し、検査のスクリプトを作る。

## Omada の設定のコード化

2026-11-28 に、Omada の設定は Open API で書き出して Git に置くことにした（[ADR-0041](../../../adr/0041-omada-settings-exported-by-open-api.md)）。次の記録は、それより前の調べで、書き出しの先の、設定そのものをコードで管理できるかの論点として残す。

ER605・SG2210P の設定（VLAN、DHCP、ACL、ポートの割り当て）をコード化できるか（2026-11-03、運用者の疑問）。調べた範囲では、(1) Omada コントローラーに **Open API**（REST。OAuth のクライアント認証。設定は Global view > Settings > Platform Integration > Open API）がある。(2) **公式の Terraform プロバイダーはない**（TP-Link の担当者は、その方法をサポートしないと回答している）。(3) コミュニティ製の [Tohaker/terraform-provider-omada](https://github.com/Tohaker/terraform-provider-omada) がある（コントローラー v5.x・v6.x 対応とされる。VLAN・ACL・ポートの設定を扱えるかは**未確認**）。移行（段階 1〜3）のあとに、コントローラーの Open API の文書（コントローラーの画面から開ける）で、VLAN・ACL・DHCP・スイッチのポートのエンドポイントがあるかを見て、プロバイダーの対応範囲と照らす。コード化できない部分は、設計書の許可表と設定値の表を正にして、バックアップを併用する（Buffalo と同じ運用）。コード化するなら、クライアントの鍵は SOPS に入れる。
