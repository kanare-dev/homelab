# 更新手順

## OS アップデート（全 VM）

```bash
# Ansible で一括実行
cd ansible
ansible all -m apt -a "upgrade=dist update_cache=yes" --become
```

## 再起動

セキュリティ更新のあとの再起動は、必要なときだけ、7 時台に自動で行う（VM ごとに 5 分ずつずらし、`vm-infra` が最後。時刻は `ansible/inventory/hosts.yml` の `common_auto_reboot_time`、設定は `common` ロール）。PVE ホスト（`pve01`）と `vm-dev` は対象外で、手動で再起動する。

再起動待ちかどうかは、VM で `ls /var/run/reboot-required` を実行して見る（ログイン時のメッセージにも出る）。待てずに今すぐ再起動するときは、VM を 1 台ずつ指定し、`vm-infra`（DNS が数十秒〜数分止まる）を最後にする。`all` を指定しない（`pve01` が含まれる）。

```bash
cd ansible
ansible vm-monitoring -m reboot --become
```

## Docker イメージ更新

イメージは、`docker/compose/<サービス>/docker-compose.yml` で、版とダイジェスト（`image: 名前:版@sha256:...`）を指定して固定している。`docker compose pull` だけでは、版は変わらない。版を上げるときは、次の順に進める。

1. 新しい版を、リリースノートで確かめる（設定の書式の変更や、削除された機能が無いか）。
2. 新しい版のダイジェストを、手元で取る。`docker buildx imagetools inspect <名前>:<新しい版>` の `Digest` を使う。
3. `docker-compose.yml` の `image:` の、版とダイジェストを書き換える。PR にして、マージする。
4. 実機に反映して、動くことを確かめる。反映は、そのサービスの Ansible（`make setup-monitoring` など）で行う。
5. 動かなければ、PR を戻して、もう一度反映する。

```bash
# 反映したあとに、古いイメージを消す（vm-monitoring の例）
docker image prune -f
```

## Terraform Provider 更新

```bash
cd terraform/proxmox
terraform init -upgrade
terraform plan   # 差分を確認
```
