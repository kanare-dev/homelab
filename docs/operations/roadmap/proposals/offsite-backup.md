# 取り直せないデータを VM の外へバックアップする（restic と S3）

[ロードマップ](../README.md)の提案である。

**状態:** 検討中

運用者は、**将来はバックアップを取れるようにしたい**と考えている（2026-12-05）。方式（restic で S3 に送る案、NAS の専用機に PBS か `vzdump` で取る案）は、まだ決めていない。NAS の案は、[NAS の提案](nas.md)にある。

## restic で S3 に送る

取り直せないデータを、restic で暗号化して Amazon S3 に送る（2026-11-26、運用者の考え。**採用は未決定**。料金を見て決める）。ハイブリッドクラウドを試したいという目的もある。

- 案: VM 全体（`vzdump`）ではなく、VM の中にしか無いデータだけを送る。対象は、Omada コントローラーのバックアップ、Home Assistant の `.storage/`、n8n の `/opt/n8n/data` などで、[バックアップの状況](../../../architecture/hld/02-reliability.md#バックアップの状況)の表で「なし」になっている行から選ぶ。合計は 1GB 未満の見込み（未確認）。ホストを失ったら、Terraform と Ansible で VM を作り直してから、このデータを戻す。
- アップグレードの巻き戻しには、作業の直前に、ホストの `local`（空き約 48GiB。2026-11-26）へ `vzdump` を取る案がある。thin pool の使用量は約 55GiB（2026-11-26）で、zstd で圧縮すると 20〜35GB ほどになる見込み（未検証）。クラウドから 30GB を戻すと時間がかかるので、巻き戻しは手元のコピーで行う。
- 料金の見立て（**未確認**。東京リージョンの単価は、[AWS の料金表](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/ap-northeast-1/index.csv)で確かめる）: 1GB 未満なら、どのストレージクラスでも月に数円で済む。仮に VM 全体を 60GB 置くと、S3 Standard で月 $1.5 前後、Standard-IA で $0.8 前後になる。Glacier Deep Archive は安いが、取り出しに最大 12 時間かかり、最低 180 日分の料金がかかるので、巻き戻しには向かない。比べる相手は Cloudflare R2（10GB まで無料、取り出しの転送料が無料）と Backblaze B2（単価が最も安い）である。S3 を選ぶ理由は、料金の差が小さく、IAM、ライフサイクル、Terraform の AWS プロバイダーを学べることにある。
- 決めること: 暗号化の鍵（restic のリポジトリのパスワード）を SOPS に置き、台帳と iCloud Keychain にも残すこと。AWS のリソース（バケット、IAM ユーザーと最小の権限、ライフサイクル）を Terraform で管理するか（`terraform/aws/` を作る案）。restic をどこで動かすか（各 VM か、ホストか）と、実行の間隔。送り終わったかを監視する方法。費用の上限（AWS Budgets のアラート）。
- 採用を決めたら、[ADR 0001](../../../adr/0001-no-vm-backup.md) を置き換える ADR を書き、[災害対策](../../../architecture/hld/02-reliability.md)と[サービスカタログ](../../../homelab-service-catalog.md)を更新する。下の「Omada のバックアップの保存先」も、これで決まる。Ubuntu 26.04 への移行（[#84](https://github.com/kanare-dev/homelab/issues/84)）は、このバックアップで復元を確かめてから行う案である。

## Omada のバックアップの保存先

Omada コントローラーのバックアップの保存先を、iCloud Drive から S3 などに広げるか。今は手で取って、iCloud Drive に暗号化せずに置く（決定 2026-11-03。運用者は、今の段階では厳密さを求めない）。設定の唯一の記録がコントローラーの中にあり（[第5章 ネットワーク](../../../architecture/hld/05-network.md)）、Mac だけだと、Mac と `vm-omada` が同時に失われたときに戻せない。S3 にするなら、バックアップファイルを暗号化してから置く（設定と認証情報が入るため）。バックアップ全般の方針（[ADR 0001](../../../adr/0001-no-vm-backup.md)、NAS・PBS・restic の検討）と合わせて決める。2026-11-26 から、restic で S3 に送る案を検討している（上の節）
