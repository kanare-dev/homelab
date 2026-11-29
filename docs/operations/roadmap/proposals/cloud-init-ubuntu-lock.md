# apply のあとに ubuntu がロックされないようにする

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

`terraform apply` で cloud-init の設定が変わっても、`ubuntu` が再びロックされないようにする（2026-11-24、運用者が根本対処を求めた。**未検証**）。

- 困りごと: `ipconfig0`、`nameserver`、`sshkeys` を変える `terraform apply` のあとに、cloud-init が再実行されて、全 VM の `ubuntu` がロックされた（`passwd -S` が `L`、`/etc/shadow` の先頭が `!$6`）。コンソールでパスワードを入れても入れなくなる。今は、`common` ロールの `password_lock: false` で、`site.yml` を流すたびに外している。apply のあとに `site.yml` を流し忘れると、気づかないまま残る（[手順](../../runbooks/15-terraform-apply-restart.md#apply-のあとに-ubuntu-がロックされる)、[ADR-0013](../../../adr/0013-vm-console-password.md)）。
- 案 A（運用者に勧めた案）: `common` ロールで、各 VM に `/etc/cloud/cloud.cfg.d/99-ubuntu-unlock.cfg` を置く。中身は `system_info: default_user: lock_passwd: false`。cloud-init が再実行されても、`ubuntu` をロックしなくなる。Terraform の構成は変わらない。**未確認**: cloud-init のバージョンによる動作の差。確かめるには、停止中で影響の小さい `vm-dev` にファイルを置き、cloud-init の設定を 1 つ変えて `terraform apply` し、`passwd -S` が `P` のままかを見る。
- 案 B: Terraform の `cicustom` で user-data を渡す。cloud-init の定義が Git の中で完結する。ただし、Proxmox が自動で作る `ciuser` と `sshkeys` が使われなくなり、user-data を全部自分で書く必要がある。スニペットを pve に置く仕組み（Ansible の `proxmox` ロール）も足すので、変更が大きい。
- 案 C: 今のまま。apply のあとに `site.yml` を流す手順に頼る。追加の作業はないが、流し忘れが起きる。
- 採用を決めたら、手順書の該当の節と ADR-0013 の「影響」を書き換え、案 A なら `common` ロールにタスクを足す。
