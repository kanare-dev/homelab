# Cloudflare Tunnel と Split-Horizon DNS

[ロードマップ](../README.md)の提案である。

**状態:** 見送り

自分だけが使うアクセスは、Tailscale だけで完結させる（[ADR 0005](../../../adr/0005-tailscale-only-remote-access.md)）。Cloudflare Tunnel で外部に公開するのは、Tailscale を入れていない他の人と共有したいという具体的なニーズが出たサービスに限る。そのニーズが出るまでは、Cloudflare Tunnel と Split-Horizon DNS には着手しない。

再検討する条件: Tailscale を入れていない他の人と、特定のサービスを共有したくなったとき。外部公開の経路は、[DMZ と外部公開](../vision/dmz.md)の構想でも扱う。
