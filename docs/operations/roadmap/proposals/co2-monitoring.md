# CO2 濃度の監視

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

部屋の CO2 濃度を監視する。今の SwitchBot Hub 2 では取れない前提である（機種の仕様は未確認）。

運用者は、SwitchBot の CO2 センサーをいずれ買う予定である（2026-12-08。時期は未定）。Home Assistant で値を読めるかは、買う前に確かめる。

購入を伴うので、センサーの機種を決めるまでは提案として扱う。買うと決めたら、購入と設定を Issue にする。

決めること:

- センサーの機種。Home Assistant から値を読めることが条件である。
- 通知のしきい値。

センサーを足したら、温度・湿度と同じ仕組み（Home Assistant の Prometheus 連携。[ADR-0037](../../../adr/0037-room-sensors-via-home-assistant-prometheus.md)）に載せる。

元の Issue: [#93](https://github.com/kanare-dev/homelab/issues/93)（提案に移して閉じた）
