# vm-omada のプロセス別のメモリの履歴を取る

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

`vm-omada` だけに、プロセス・コンテナ別のメモリの履歴を取る仕組みを入れる（2026-11-09、[INC-2026-11-09](../../incidents/2026-11-09-omada-memory-exhaustion.md) のアクションアイテム #3）。**採用は未決定**。

- 動機: node_exporter は VM 全体の値しか出さず、01:46 の +327MB が Java か MongoDB かを特定できなかった。上限の設定（Java ヒープ 768MB、MongoDB キャッシュ 0.25GB、`mem_limit` 2.5GB。2026-11-30 に 3GB へ上げた）が効くかを、適用後に実測で確かめたい。
- 案 A: **cAdvisor**（`gcr.io/cadvisor/cadvisor`）を `vm-omada` に 1 コンテナ置き、Prometheus が `:8080` を scrape する。`container_memory_working_set_bytes{name="omada"}` で、コンテナ単位の履歴と `mem_limit` への近さが取れる。UFW は `vm-monitoring`（`192.168.11.13`）からだけ許可する。メモリは 50〜100MB 程度（`mem_limit` を付ける）。系列数を絞る（`--docker_only`、使わないメトリクスの除外）。**限界**: Java と MongoDB は同じコンテナの中なので、cAdvisor では、どちらが増えたかは分からない。
- 案 B: **process-exporter**（プロセス名ごとに RSS を出す。`java` と `mongod` を別の系列にする）を、`vm-omada` に systemd で置く。**今回知りたかった「Java か MongoDB か」に答えられる**。コンテナ内のプロセスも、ホストの `/proc` から見える。設定は、プロセス名の一致（`java`、`mongod`）を書いた YAML 1 つ。
- 案 C: 入れない。適用後の数日だけ、`docker stats` と `ps` を手で見る（再発したら入れる）。
- 見立て: 今回の目的には B が合う。コンテナ単位の傾向も見たければ A も足す。Omada 以外の VM には、必要になるまで入れない。
- 決める条件・確認: Prometheus の TSDB の上限（5GB）への影響（`vm-omada` だけなら軽い）。`HostMemoryLow` に加えて、コンテナ・プロセス別のアラートを足すかは、実測を見てから決める。
- 採用を決めたら、設計書（[監視・アラート](../../../architecture/lld/platform/monitoring.md)、[Omada コントローラー](../../../architecture/lld/network/omada-controller.md)）と ADR に移す。
