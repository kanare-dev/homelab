# 回線の瞬断で UnboundProbeFailing を鳴らさない

[ロードマップ](../README.md)の提案である。

**状態:** 見送り

回線の瞬断のときに、`UnboundProbeFailing`（warning）が鳴らないようにする（2026-11-27、運用者の判断で**今は変更しない**）。**採用は未決定**。

- きっかけ: 2026-11-27 17:31〜17:34 に、1.1.1.1 と 8.8.8.8 の両方へ ping が通らなくなった（ISP か建物側の瞬断とみられる）。Unbound は外部の権威サーバーに届かず、SERVFAIL（`exceeded the maximum number of sends` など）を返し、`UnboundProbeFailing` が 17:34〜17:35 に鳴った。Unbound そのものには問題がなかった。原因の回線断を知らせる `InternetDown` は、両方の宛先が同時に失敗していた時間が 2 分の `for` に届かず、鳴らなかった。そのため Slack には、結果として起きた Unbound の warning だけが届いた。
- 過去 30 日（2026-10-28〜11-27）の発報は 7 回だった。11-06 と 11-08 は `InternetPacketLoss` と同じ時間帯で、11-19 と 11-20 夜はネットワークの移行作業（既定 LAN の移行、VLAN1 の VLAN10 への統合）の最中だった。回線の瞬断だけが原因とみられるのは、11-20 08:56 と 11-27 の 2 回にとどまる。
- 案 A: 条件式に、回線断のときを除く条件を足す（`unbound_probe_success == 0 unless on() (probe_success{service="internet-cloudflare"} == 0 and on() probe_success{service="internet-google"} == 0)`）。両方に届かない間は待機がリセットされるので、短い瞬断では鳴らず、Unbound 自体の障害は今と同じ 3 分で検知できる。ただし、パケットロスが断続的に続く場合は ping がときどき通るので、抑制されない。
- 案 B: `InternetPacketLoss` から `UnboundProbeFailing` への inhibit ルールを足す。11-08 のようにパケットロスが長く続くとき、同じ原因の通知が重なるのを減らせる。`InternetDown` を元にした inhibit は、今回のように `InternetDown` が鳴らない短い瞬断には効かない。
- 案 C: `for` を 3 分から 5 分に延ばす。Unbound の本当の障害に気づくのが常に 2 分遅れるので、勧めない。
- 今は変更しない理由: 減らせる通知は月 1〜2 回の warning で、すぐ resolved になる。移行作業の最中の発報は、外向きの DNS が影響を受けたことを知らせており、役に立っていた。ルールに条件を足すと、あとで読むときに「なぜ鳴らなかったか」を追う手間が増える。
- 再検討する条件: 瞬断による発報が週に何度も届くようになったら案 A を、パケットロスによる重複した通知が気になったら案 B を検討する。採用を決めたら、[監視・アラート](../../../architecture/lld/platform/monitoring.md)と `docker/compose/monitoring/` のルールを同じ変更で直す。
