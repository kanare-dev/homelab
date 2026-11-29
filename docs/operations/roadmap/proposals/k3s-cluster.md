# k3s のクラスタと GitOps

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

k3s などのクラスタ構成を検討する（学習用クラスタとして分離運用し、Grafana / PVE / AdGuard Home 等の安定稼働中サービスは当面 Docker Compose のまま維持する）。より重いワークロードや複数アプリの分離運用もここで扱う。

- GitOps（Argo CD）: k3s を入れるなら、マニフェストを Git に置き、Argo CD がクラスタに同期する形にする（2026-11-27 の ChatGPT のレビューから。**検討中**）。今の Docker Compose の構成には入れない。Docker Compose のままでも Ansible で「Git が正」になっているので、GitOps を学ぶ場としては、k3s の上で試す方が筋がよい。
