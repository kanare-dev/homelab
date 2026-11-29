# Glances（Homepage の VM 別バー表示）

[ロードマップ](../README.md)の提案。

**状態:** 見送り（2026-10-30 時点では導入しない）。

- 現状: Homepage の Hosts では、Prometheus の `node_exporter` から取得した CPU、メモリ、ディスクの使用率を、数値で表示している（[Homepage](../../../architecture/lld/apps/homepage.md)）。バーで表示できるのは、Homepage が動いている `vm-apps` 自身だけを測る `resources` ウィジェットだけである。
- 見送る理由: 全 VM に Glances を入れる必要がある（Ansible のロールを作り、公開ポートに対する `DOCKER-USER` と UFW の許可を追加する）。また、`node_exporter` と同じ情報を、二重に集めることになる。今の数値の表示で足りている。
- 再検討する条件: 数値では状況をつかみにくく、バーで見たい場面が増えたとき。
- 導入するときの方針（案）: 全 VM に Glances を入れ、Homepage の Glances ウィジェットで表示する。`vm-apps` の `resources` ウィジェットとは併用しない。
