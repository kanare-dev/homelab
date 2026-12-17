# 更新手順

## OS アップデート（全 VM）

```bash
# Ansible で一括実行
cd ansible
ansible all -m apt -a "upgrade=dist update_cache=yes" --become

# 再起動が必要な場合
ansible all -m reboot --become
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
