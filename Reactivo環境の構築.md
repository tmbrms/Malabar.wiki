1. パブリックIPの作成
#### 基本情報
| 項目名                     | 状態                                 |
|---------------------------|--------------------------------------|
| リソース名 | pip-operation-japaneast-reactivo3 |
| リソース グループ | Reactivo |
| 場所 | Japan East |
| サブスクリプション | 従量課金 |
| サブスクリプション ID | 5c0de4be-d858-4303-803c-5e610ee7fac1 |
| SKU | Standard |
| レベル | Regional |
| IP アドレス | 48.218.98.81 |
| DNS 名 | - |


#### パブリック IP アドレス

| 項目名                     | 状態                                 |
|---------------------------|--------------------------------------|
| リソースの GUID           | 0c6fe9c7-5dc9-40a6-b62a-447275be03d1 |
| IP アドレス               | 48.218.98.81                         |
| IP アドレスのバージョン   | IPv4                                 |
| プロビジョニングの状態   | Succeeded                            |
| 割り当て方法             | Static                               |
| ドメイン名ラベルのスコープ | -                                    |
| アイドル タイムアウト (変更) | 4                                    |
| 関連付け先                 | reactivo3476_z1                      |
| 仮想マシン                 | reactivo3                            |
| ルーティングの優先順位     | Microsoft ネットワーク               |

#### DDoS 保護

| 項目名       | 状態                             |
|--------------|----------------------------------|
| 保護の状態   | バックエンドに接続されていません |
| 保護の種類   | ネットワークの継承された保護     |
| プラン ID     | -                                |
　


2. ネットワークセキュリティグループにSSHインバウンドルールを追加
#### 基本 (既存のNSG)
| 項目名                     | 状態                                                                 |
|--------------------------|----------------------------------------------------------------------|
| リソース名      | reactivo3-nsg                                                             |

#### 受信セキュリティ規則
| 項目名                     | 状態                                                                 |
|--------------------------|----------------------------------------------------------------------|
| ソース      | Any                                                                   |
| ソースポート範囲          | *                                                                    |
| サービス     | Any                                                                   |
| 宛先ポート範囲     | 22                                                                   |
| プロトコル                 | TCP                                                                  |
| アクション                 | Allow                                                                |
| 優先度                | 100                                                                  |
| ルールの名前                     | AllowAnySSHInbound                                                   |

3. VMにユーザー作成
#### 前提条件
* Azure Bastion による接続が可能
* GitHub に SSH 公開鍵が登録済み（例: `https://github.com/<your-github-username>.keys`）

3.1. ユーザーの作成
```
sudo adduser <username>  # ユーザーの作成
sudo passwd <username>   # パスワード設定（任意）
sudo usermod -aG wheel <username>  # sudo 権限を付与（必要に応じて）
```

3.2. 公開鍵の配置
```
sudo su - <username>  # 作成したユーザーに切り替え
mkdir -p ~/.ssh       # SSH ディレクトリ作成
chmod 700 ~/.ssh      # ディレクトリのパーミッション設定
curl https://github.com/<your-github-username>.keys >> ~/.ssh/authorized_keys  # GitHub から公開鍵を取得して登録
chmod 600 ~/.ssh/authorized_keys  # 公開鍵ファイルのパーミッション設定
```
3.3. SSH 接続を有効にする設定確認
```
sudo vi /etc/ssh/sshd_config  # SSH 設定ファイルを編集
```

* 以下の設定が有効であることを確認・必要に応じて修正
```
# PermitRootLogin no
# PasswordAuthentication no
# PubkeyAuthentication yes
# AuthorizedKeysFile .ssh/authorized_keys
```
3.4. SSH 接続テスト（ローカル端末から）
```
ssh -i ~/.ssh/id_rsa <username>@<vm-public-ip>  # GitHub に登録済みの秘密鍵を使って接続
```
