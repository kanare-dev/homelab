# テレビを統合する

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

バックログには「テレビの統合」とだけ書いてあり、何をしたいかは、まだ決まっていない。着手する前に、やりたいことを書き足す。たとえば、Home Assistant からの操作、ほかの機器との連動、テレビの通信の監視などが考えられる（どれも、運用者が決めたものではない）。

関係する決まり: テレビは、IoT に置き、5GHz の `Onda-IoT-5G` に繋ぐ。Trusted と IoT の間で mDNS を中継し、ミラーリングのために、テレビから 4 台への UDP を許可する（[ADR-0053](../../../adr/0053-tv-on-iot-with-acl-and-5ghz-ssid.md)）。名前は `tv01` である（[ADR-0046](../../../adr/0046-client-device-names-and-diagram-labels.md)）。

元の Issue: [#95](https://github.com/kanare-dev/homelab/issues/95)（提案に移して閉じた）
