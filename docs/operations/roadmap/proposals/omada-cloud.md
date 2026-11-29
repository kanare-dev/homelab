# Omada Cloud（クラウドアクセス）を使い続けるか

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

Omada Cloud（クラウドアクセス）を使い続けるか、無効にするか。2026-11-03 から、便利そうなので当面は有効にして試している。最終的に無効にするかもしれない。判断の材料は、使い勝手と、リスク（Tailscale と Caddy を通らず、TP-Link ID の認証だけで、コントローラーの管理画面に外から入れる経路が増える。[第5章 ネットワーク](../../../architecture/hld/05-network.md#管理画面への外部到達リスクを受け入れる)）。決めたら ADR に残し、無効にするときは、[外部サービスの表](../../../architecture/hld/05-network.md#外部サービスへの依存)・[構成図](../../../diagrams/as-is-diagram/make-as-is-diagram.py)・[システム構成・環境](../../../architecture/hld/01-system.md)の Omada Cloud と、「外から入る経路は Tailscale だけ」の例外の記述（`03-network.md`、`05-security.md`、`01-overview.md`）を消す
