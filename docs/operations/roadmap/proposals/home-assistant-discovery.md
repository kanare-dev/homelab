# Home Assistant の機器の検出と VLAN

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

Home Assistant は Servers（`vm-apps`）にいて、host ネットワークで動いている。Trusted と IoT の機器（テレビ、Cast、Matter の機器など）を、mDNS などで見つけて使うには、VLAN をまたぐ必要がある。Cast や Matter を使う前に、方法を決める。

案:

- 案 A: Servers と Trusted・IoT の間で、mDNS を中継し、必要なポートを許可する。Home Assistant の置き場所は変えない。中継できるかと、必要なコントローラーの版は、実機で確かめる（[Omada・VLAN 化](../vision/omada-vlan.md)）。
- 案 B: Home Assistant を IoT か Trusted に置く。中継は要らないが、Servers の外にサービスを置くことになる。

影響を受ける機能（2026-12-05 の構成レビューの指摘。**どの統合が実際に影響を受けるかは、未確認**）:

- 今の許可表は、Servers → IoT を拒否している（[通信ポリシー](../../../architecture/hld/05-network.md#通信ポリシー)）。Home Assistant は Servers にいて、テレビ（IoT）や Tapo のカメラ（IoT）に、ローカルの通信で届かない。SwitchBot Cloud と Spotify のように、クラウド経由で動く統合は影響しない。
- 届かなくなる見込みのもの: IoT の機器のローカルの統合（Tapo のローカル API など）、mDNS・SSDP による機器の自動検出、テレビの Cast・AirPlay の制御。どれを使うかは、使う統合を決めたときに、実機で確かめる。
- Frigate からカメラへの RTSP（554）も、同じ Servers → IoT の許可の問題である。決めることは [Frigate の提案](frigate.md)に書いてある。Home Assistant の分と合わせて、Servers → IoT の許可を、宛先とポートを限って足す案も比べる。ACL の変更なので、文書が先になる。

関係: [Home Assistant](../../../architecture/lld/apps/home-assistant.md)、[構成レビューの改善案](design-review-ideas.md)の 8 番

元の Issue: [#91](https://github.com/kanare-dev/homelab/issues/91)（提案に移して閉じた）
