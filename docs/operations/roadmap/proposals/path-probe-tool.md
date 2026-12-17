# 経路の計測に使う道具を選ぶ

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

構想「[インターネット経路の監視と障害区間の分析](../vision/internet-path-analysis.md)」の Phase 1 で、外部宛先までの経路をホップごとに測る道具を選ぶ。選ぶ前の比較であり、どれも導入していない。

測る道具には、`mtr` を定期的に実行して結果を Prometheus の形式で出す exporter を使う案と、自作する案がある。既に使っている `blackbox-exporter` は、宛先までの疎通と遅延は測れるが、ホップごとの値は出せない。

## 候補

次の表は、2026-12-17 に、各リポジトリの README、`Containerfile`、リリースの日付を読んで確かめた内容である。権限については、2026-12-17 に `vm-monitoring` で `mtr-exporter` 0.7.0 のイメージを動かして確かめた（「権限の確認」を参照）。

| 候補 | 保守の状況 | 構想の Phase 1 の 4 つの条件 | 気になる点 |
| --- | --- | --- | --- |
| [`mgumz/mtr-exporter`](https://github.com/mgumz/mtr-exporter) | 最新は 0.7.0（2026-05-25）。BSD-3-Clause。amd64 と arm64 のイメージが `ghcr.io` にある | 満たす。`mtr` を cron 式か `@every <間隔>` で実行するので、scrape を待たせない。README には、`unless finished` を付けると、前回の実行が終わっていないときは次を飛ばすとあるが、0.7.0 では動かなかった（「メトリクスと負荷の確認」を参照）。宛先は、ジョブのファイルに足し、`-watch-jobs` で読み直せる。ホップごとのロス、送信数、最新・平均・最良・最悪の RTT、標準偏差が出る | ホップの IP が `host` ラベルに入る。経路全体のハッシュ `path_id` もラベルに入る。イメージは `USER` を指定しておらず、root で動く。確認では、capability を付けなくても、非 root でも動いた |
| [`syepes/network_exporter`](https://github.com/syepes/network_exporter) | 最新は 2.0.0（2026-09-26）。Apache-2.0。スター数は mtr-exporter の約 4 倍 | 満たす。ICMP、MTR、TCP、HTTP を、設定ファイルの宛先ごとに測る。重なった実行は、`--max-concurrent-jobs`（宛先ごと。既定は 3）で抑える。ロス率と RTT のばらつきも出る。実行の遅れを見るメトリクスもある | ホップの IP が `path` ラベルに入る。README の Docker の例は `--privileged` を付けており、`setcap` の例は `cap_net_raw` と `cap_net_admin`。機能が多く、この構想には大きい。TCP での経路の計測もあり、Phase 3 で役に立つかもしれない |
| `Shinzu/mtr_exporter` | 最後のリリースは v0.1.0（2018-08）、最後の push は 2020-08 | 確かめていない | 保守されていないので、候補から外す |
| 自作 | 自分で持つ | 必要な値だけを、自分で決めて出せる | `mtr` の出力の解析と、実行の管理を、自分で書く。上の 2 つが、この構想の条件を満たすので、今は選ぶ理由が弱い |

## 決めること

- どの候補にするか。2 つの exporter は、どちらも構想の Phase 1 の条件を、説明の上では満たす。差は、機能の大きさと、権限と、ラベルの扱いに出る。
- ホップの IP を、ラベルに入れてよいか。構想の基本方針は、Prometheus のラベルに、宛先とホップ番号のような数の限られた値だけを入れるとしている。どちらの exporter も、ホップの IP（と、`mtr-exporter` は `path_id`）をラベルに入れる。自宅から 3 つの宛先を測るだけなら、経路の変化はまれで、系列の数は小さいと見込める。ただし、経路が変わるたびに、古い系列が残る。`mtr-exporter` は、ホップ番号（`count`）のラベルも出すので、IP のラベルを、取り込みの段階（`metric_relabel_configs`）で落としても、系列は区別できる見込みだが、まだ確かめていない。
- 付ける権限。`privileged` は使わず、`NET_RAW` などの capability に絞る。`mtr-exporter` のイメージは既定で root だが、確認では、全 capability を外した非 root でも動いたので、`cap_drop: [ALL]` と非 root で動かせる見込みである。
- 版の固定。サービスカタログと [#172](https://github.com/kanare-dev/homelab/issues/172) の方針に合わせ、イメージはタグとダイジェストで固定する。
- Phase 3（不調のときの詳細な計測）と同じ道具を使えるか。使えない場合は、Phase 3 の提案で別の道具を選ぶ。

## 権限の確認

`vm-monitoring` で、`ghcr.io/mgumz/mtr-exporter:0.7.0` のイメージを使い捨てで動かし、`mtr -j -c 3 -n 1.1.1.1` を実行した。設定ファイルと Prometheus の scrape は、変えていない。

| 条件 | 結果 |
| --- | --- |
| `--cap-drop ALL --cap-add NET_RAW` | 動いた |
| `--cap-drop ALL` | 動いた |
| `--cap-drop ALL`（非 root のユーザー） | 動いた |
| `--cap-drop ALL --cap-add NET_RAW`（非 root のユーザー） | 動いた |

どの条件でも、自宅のルーターから先まで、5 ホップ以上の結果が JSON で出た。Docker の既定で、コンテナの `net.ipv4.ping_group_range` が `0 2147483647` になっており、特権の要らない ICMP のソケットが使えるためと考えられる（原因までは確かめていない）。したがって、Docker の既定の設定を変えない限り、`NET_RAW` も要らない見込みである。ホップの IP アドレスは、公開リポジトリなので、ここには書かない。

## メトリクスと負荷の確認

同じイメージを、`--cap-drop ALL`、非 root、`--read-only` で、`vm-monitoring` に使い捨てで置き、`1.1.1.1` を 20 秒おきに `mtr -n -c 10` で測らせて、`/metrics` を読んだ。測り終えたあと、コンテナを消した。

- **出るメトリクス:** `mtr_report_` に続く `snt`（送信数）、`loss`、`best`、`wrst`、`avg`、`last`、`stdev`、`min_loss`、`path_id`、`count_hubs`、`duration_seconds` と、`mtr_runs_total` である。ホップごとの系列は、`mtr_report_snt` などの 7 つ前後で、宛先 1 つ（13 ホップ）につき全体で 96 系列だった。
- **ラベル:** ホップごとの系列には、宛先（`dst`）、ホップ番号（`count`）、位置（`hop`: `first`、`intermediate`、`last`）、ホップの IP（`host`）、ジョブ名（`mtr_exporter_job`）、`src` などが付く。`src` は、コンテナのホスト名なので、コンテナを作り直すと変わる。`hostname:` で固定する必要がある。
- **実行時間:** `-c 10` で 15.5 秒かかった（`mtr` の既定は、1 秒に 1 パケット）。5 分おきに測るなら、前の実行と重ならない。
- **負荷:** 実行中の CPU は 0.2〜0.4％、メモリは約 10 MiB で、待機中のメモリは約 2 MiB だった。
- **`unless finished`:** README にある `@every 20s unless finished` は、0.7.0 では「`20s unless finished` は期間として読めない」というエラーで、ジョブが登録されなかった。README と、リリースされたコードが、食い違っている。多重起動の防止は、別の方法で確かめるか、実行の間隔と `-c` の組み合わせで、重ならないようにする必要がある。
- **メトリクスの時刻:** exporter が、`mtr` の実行が終わった時刻を、各サンプルに付けて出す。Prometheus には、その時刻で取り込まれる。

## 残りの確かめ方

次の 3 つは、まだ確かめていない。

- IP のラベル（`host`、`path_id`）を、`metric_relabel_configs` で落としても、系列が衝突しないこと。
- 実行が長引いたときに、`unless finished` なしで、実行が重ならないこと。
- 経路が変わったときの、古い系列の消え方。

どれも、本番の scrape を変えずに、使い捨ての Prometheus かコンテナで確かめられる。
