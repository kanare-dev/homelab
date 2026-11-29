# DNS を冗長化する

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

DNS を冗長化する（2026-11-27 の ChatGPT のレビューから）。今は `vm-infra`（AdGuard、Unbound、CoreDNS）が 1 台だけで、止まると、家じゅうの名前解決と `*.lab.kanare.dev` が止まる（Management だけは、ルーターを DNS に使う）。案は、別の小さな機器（Raspberry Pi など）に 2 台目の AdGuard を置き、DHCP で 2 つ配る形。ただし、(1) 第2章の「冗長化はしない」方針を変えることになる。(2) 2 つ配ると、端末がどちらを使うかを選べず、広告ブロックや `lab.kanare.dev` の答えが食い違うと困る（[ADR 0024](../../../adr/0024-dhcp-dns-single-no-fallback.md) で、フォールバックを配らないと決めた理由）。2 台の設定を同じにする仕組み（AdGuard の設定の同期、CoreDNS のゾーンを両方に配る）が要る。採用するなら、ADR 0024 を見直す ADR を書く。
