# 方針のない候補

[ロードマップ](../README.md)の提案。

**状態:** 見送り。

理由や設計を詰めていない候補である。既存の構成で役割が足りているので、優先度は低い。必要になったら、ほかの提案のように、1 件ずつファイルにして、理由と条件を書いてから着手する。

- nginx と Nginx Proxy Manager は、リバースプロキシを Caddy で足りているので見送っている（理由と再検討の条件は [ADR 0019](../../../adr/0019-caddy-reverse-proxy.md) に書いた）。Traefik は、学習用に試す項目として、[#89](https://github.com/kanare-dev/homelab/issues/89)に移した。
- telegraf と InfluxDB は、メトリクスを Prometheus で集められるので見送っている。
- Portainer は、Docker の状態を可視化するツールで、今のところ必要としていない。
- VM テンプレートの Packer 化は、テンプレートを Terraform と cloud-init で再現できるので見送っている。
- MQTT（Mosquitto）と ESP32 の連携は、見送っている（2026-12-08）。ESP32 でやろうとしていた部屋の温度と湿度の監視が、SwitchBot と Home Assistant でできたので、ESP32 を使う予定が当面ない。ESP32 を再び使うときか、Frigate の検知の通知などで MQTT のブローカーが必要になったときに、再検討する（元の Issue は [#92](https://github.com/kanare-dev/homelab/issues/92)）。
