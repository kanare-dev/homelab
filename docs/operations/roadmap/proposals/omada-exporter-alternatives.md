# Omada の exporter の他の候補

[ロードマップ](../README.md)の提案。

**状態:** 見送り（2026-11-27）。Omada の機器・クライアントの状態には、`RCooLeR/omada_exporter` を採用した（[ADR-0039](../../../adr/0039-omada-metrics-via-omada-exporter.md)）。

- `charlie-haley/omada_exporter`（ダッシュボード 16343、20854）: 最後のリリースが v0.13.1（2024-08-05）で、更新が止まっている。コントローラー 6.3 に対応しているかが分からない。採用した exporter は、これの流れをくむ。
- Open API を呼ぶ自前の exporter: 取りたい値は、既存の exporter で全部取れた。書いて保守する手間に見合わない。
- SNMP（`snmp_exporter`）で ER605・SG2210P から直接取る: クライアントの数はコントローラーからしか取れない。機器ごとに SNMP の設定も要る。
- 再検討する条件:
  - 採用した exporter の保守が止まった（1 年以上リリースが無く、コントローラーの新しい版で動かなくなった）
  - exporter がコントローラーのメモリを圧迫し、機器とポートの分だけでも SNMP に移したくなった
