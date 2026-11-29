# テレビを統合する

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

バックログには「テレビの統合」とだけ書いてあり、何をしたいかは、まだ決まっていない。着手する前に、やりたいことを書き足す。たとえば、Home Assistant からの操作、ほかの機器との連動、テレビの通信の監視などが考えられる（どれも、運用者が決めたものではない）。

関係する決まり: テレビは、段階 4 で IoT の SSID（`Onda-IoT`）に移し、Trusted と IoT の間で mDNS を中継する（[Omada・VLAN 化](../vision/omada-vlan.md#段階-4-apeap)）。名前は `tv01` である（[ADR-0046](../../../adr/0046-client-device-names-and-diagram-labels.md)）。

元の Issue: [#95](https://github.com/kanare-dev/homelab/issues/95)（提案に移して閉じた）
