# Authentik による SSO

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

Authentik による SSO（シングルサインオン）を試すか検討する（2026-11-09、運用者の希望）。**採用は未決定**。

- 位置づけ: Authelia を見送った [ADR 0008](../../../adr/0008-no-authelia.md) は、Authentik / Keycloak を「1.5GB の `vm-infra` と 1 人の利用に対して過剰」として見送っている。この項目はそれを覆すのではなく、**条件が変わったか、学習として試すか**を確かめるもの。ADR 0008 の再検討の条件（人や端末の増加、認証のないサービスの増加、管理画面への 2 要素認証）のどれに当たるか、または学習目的かを、最初に決める。
- 決めること:
  - 目的: ログインの一元化、2 要素認証、認証のない画面（Prometheus・Alertmanager・Homepage）の保護、学習のどれか。
  - 置き場所: `vm-infra` は 1.5GB で足りない見込み（Authentik は PostgreSQL などの構成要素が要る。**必要なメモリは未確認**）。新しい VM を作るか、`vm-apps` に置くか。VLAN 化（[Omada 導入・VLAN 化](../vision/omada-vlan.md)）の後の Servers の番号と合わせる。
  - 守り方: アプリが OIDC に対応していれば OIDC で連携する（Grafana と Proxmox は対応している。他のサービスは未確認）。対応していない画面は、Caddy の前段認証（forward auth）で守る。ただし、Caddy を通らないポート直打ちは素通りになる（ADR 0008 の理由 4）。
  - 止まったときの扱い: Authentik が落ちると、連携した画面に入れなくなる。各サービスのローカル管理者のログインを残す（緊急用）。特に Proxmox と Grafana。`vm-omada` を別のハードへ移す検討（[提案](omada-controller-off-proxmox.md)）と同じ、依存の向きの問題。
  - 秘密値: クライアントの鍵と Authentik の初期設定は SOPS に入れる。バックアップは、DB と設定をどうするか（[ADR 0001](../../../adr/0001-no-vm-backup.md) の方針と合わせる）。
- 時期: **移行（段階 1〜3）が落ち着いてから**。アドレスと VLAN が固まる前に置くと、作り直しになる。
- 採用するなら、新しい ADR で ADR 0008 を置き換える（ステータスを「置き換え済み」にする）。そのあとで、設計書（[セキュリティ](../../../architecture/hld/06-security.md)）に移す。
