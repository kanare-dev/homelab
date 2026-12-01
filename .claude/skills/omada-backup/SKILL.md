---
name: omada-backup
description: Omada コントローラーの手動バックアップ（コントローラーとサイトの 2 つ）を、ブラウザで書き出し、iCloud Drive の homelab/ に保存する。Omada の設定を変えたあと、変える前、「バックアップ取って」「Omada のバックアップ」「バックアップを取り直して」などで使う。
---

# Omada のバックアップを取る

Omada の設定を変えたら、手動のバックアップを取る（[Omada コントローラー](../../../docs/architecture/lld/network/omada-controller.md)の決まり）。バックアップは 2 つある。コントローラー全体のものと、サイト（`kanare-homelab`）のものである。どちらも取る。

画面の操作は Claude in Chrome で行う。ブラウザの道具を使う前に、`claude-in-chrome` の skill を読む。

## 1. 取り直しが要るかを確かめる

保存先は iCloud Drive の `homelab/`（`~/Library/Mobile Documents/com~apple~CloudDocs/homelab/`）である。

```sh
/bin/ls -lt ~/Library/Mobile\ Documents/com~apple~CloudDocs/homelab/ | grep -E 'omada_backup_|sitebackup_' | head -4
```

最新のファイルの時刻が、最後に設定を変えた時刻より前なら、取り直す。`ls` は別名で別のコマンドに置き換わっていることがあるので、`/bin/ls` を使う。

## 2. ログインする

1. 新しいタブで `https://omada.lab.kanare.dev` を開く。
2. ログインの画面が出たら、**運用者にログインしてもらう**。パスワードは Claude が入力しない。
3. 運用者が「ログインした」と言っても、タブがログインの画面のままのことがある。そのときは、同じ URL を開き直す。

## 3. コントローラーのバックアップ

1. グローバルビュー（サイトに入る前の画面）の左のメニューで、「設定」 > 「メンテナンス」を開く（`#/setting/maintenance`）。
2. 「バックアップ」の区分で、バックアップ内容（設定、ユーザー情報、認証済みクライアント、ファームウェアアップデートログ）がすべて有効で、エクスポートが「ローカルファイルにエクスポート」であることを見る。
3. 区分の下の「エクスポート」を押す。「バックアップ中」が 100% になり、「バックアップ完了」と出る。

**同じ画面の上にある「復元」の区分（「参照」「復元」のボタン）には触らない。**

## 4. サイトのバックアップ

1. サイト `kanare-homelab` に入る。グローバルビューのサイトの一覧で、サイトの名前を押す。サイトの一覧の「アクション」の列（編集、コピー、削除、URL のコピー、入る）には、バックアップは無い。削除のアイコンを押さないよう、ここは使わない。
2. サイトの左のメニューの一番下、「メンテナンス」 > 「メンテナンス」を開く。
3. 「サイトバックアップ」の区分で、バックアップ内容（設定、認証済みクライアント、ファームウェアアップデートログ）がすべて有効で、「ローカルファイルにエクスポート」であることを見る。
4. 「エクスポート」を押す。

ここでも、上の「サイト復元」の区分には触らない。

## 5. 保存されたことを確かめる

Chrome は、前に保存した場所（iCloud Drive の `homelab/`）に直接保存する。`~/Downloads` には来ないことが多い。

```sh
/bin/ls -lt ~/Library/Mobile\ Documents/com~apple~CloudDocs/homelab/ | head -3
```

今日の日付の `omada_backup_<版>_<日時>.cfg` と `sitebackup_kanare-homelab_<日時>.cfg` があればよい。`~/Downloads` に保存されていたら、`homelab/` に移す。ファイルの中身は読まない。

## 6. 後片付けと報告

1. 開いたタブを閉じる。
2. 運用者に、2 つのファイル名と大きさを伝える。
3. 段階の作業や変更作業の途中で取ったときは、その手順書の「実施の記録」に、ファイル名を書く（過去の記録と同じく、`omada_backup_...<日時>.cfg` の形でよい）。

## 注意

- バックアップは暗号化していない。保存先は iCloud Drive だけにし、リポジトリや scratchpad に置かない（[ロードマップの提案](../../../docs/operations/roadmap/proposals/offsite-backup.md)）。
- 画面の名前が変わっていたら（Omada の更新のあとなど）、運用者に伝え、この skill と `omada-controller.md` を直すかを聞く。
