# Home Assistant の機器の検出と VLAN

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

Home Assistant は Servers（`vm-apps`）にいて、host ネットワークで動いている。Trusted と IoT の機器（テレビ、Cast、Matter の機器など）を、mDNS などで見つけて使うには、VLAN をまたぐ必要がある。Cast や Matter を使う前に、方法を決める。

案:

- 案 A: Servers と Trusted・IoT の間で、mDNS を中継し、必要なポートを許可する。Home Assistant の置き場所は変えない。中継できるかと、必要なコントローラーの版は、実機で確かめる（[Omada・VLAN 化](../vision/omada-vlan.md)）。
- 案 B: Home Assistant を IoT か Trusted に置く。中継は要らないが、Servers の外にサービスを置くことになる。

関係: [Home Assistant](../../../architecture/lld/apps/home-assistant.md)、[構成レビューの改善案](design-review-ideas.md)の 8 番

元の Issue: [#91](https://github.com/kanare-dev/homelab/issues/91)（提案に移して閉じた）
