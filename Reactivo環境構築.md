### 1. パブリックIPの作成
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
　


### 2. ネットワークセキュリティグループにSSHインバウンドルールを追加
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

### 3. ユーザーの作成・SSH接続の設定
#### 前提条件
* Azure Bastion による接続が可能
* GitHub に SSH 公開鍵が登録済み（例: `https://github.com/<your-github-username>.keys`）

#### 3.1. ユーザーの作成 by Bastion
```
sudo adduser <username>  # ユーザーの作成
sudo passwd <username>   # パスワード設定（任意）
sudo usermod -aG wheel <username>  # sudo 権限を付与（必要に応じて）
```

#### 3.2. 公開鍵の配置 by Bastion
```
sudo su - <username>  # 作成したユーザーに切り替え
mkdir -p ~/.ssh       # SSH ディレクトリ作成
chmod 700 ~/.ssh      # ディレクトリのパーミッション設定
curl https://github.com/<your-github-username>.keys >> ~/.ssh/authorized_keys  # GitHub から公開鍵を取得して登録
chmod 600 ~/.ssh/authorized_keys  # 公開鍵ファイルのパーミッション設定
```

#### 3.3. SSH 接続テスト by ローカル端末

```
ssh -i ~/.ssh/id_rsa <username>@<vm-public-ip>  # GitHub に登録済みの秘密鍵を使って接続
```

#### AlmaLinux 9.6 に Vuls をインストールする手順書

この手順書では、Azure VM 上の AlmaLinux 9.6 に Vuls をインストールする方法をまとめています。ユーザー `<user>` が sudo 権限を持っている前提です。

---

#### 4. vulsのインストール (*参考サイト)

* 事前準備
```
sudo dnf install -y epel-release  # EPELリポジトリの追加
sudo dnf install -y sqlite git gcc make wget  # 必要な開発ツールとユーティリティのインストール
```

4.1. GOのインストール
* Goのパッケージ入手

```
export GO_VERSION=1.25.1  # Goのバージョン指定
cd /tmp  # 一時ディレクトリに移動
wget https://dl.google.com/go/go${GO_VERSION}.linux-amd64.tar.gz  # Goのバイナリをダウンロード
sudo tar -C /usr/local -xzf go${GO_VERSION}.linux-amd64.tar.gz  # Goを /usr/local に展開
```

* Goの環境変数の設定
```
sudo tee /etc/profile.d/goenv.sh <<EOF
export GOROOT=/usr/local/go
export GOPATH=\$HOME/go
export PATH=\$PATH:\$GOROOT/bin:\$GOPATH/bin
EOF

source /etc/profile.d/goenv.sh  # 環境変数を読み込み
```

4.2. Vuls関連ツールのインストール
* ログディレクトリの作成

```
sudo mkdir /var/log/vuls  # Vuls用ログディレクトリ作成
sudo chown <user> /var/log/vuls  # 所有者を<user>に変更
sudo chmod 700 /var/log/vuls  # アクセス権を制限
```

* go-cve-dictionary のインストールとデータ取得
```
mkdir -p \$GOPATH/src/github.com/vulsio
cd \$GOPATH/src/github.com/vulsio
git clone https://github.com/vulsio/go-cve-dictionary.git  # リポジトリをクローン
cd go-cve-dictionary
make install  # ビルドしてインストール
go-cve-dictionary fetch nvd  # NVD脆弱性データを取得
go-cve-dictionary fetch jvn  # JVNデータも取得（日本語対応）
```
* gost のインストールとデータ取得
```
sudo mkdir /var/log/gost  # gost用ログディレクトリ作成
sudo chown yusuke /var/log/gost
sudo chmod 700 /var/log/gost

cd \$GOPATH/src/github.com/vulsio
git clone https://github.com/vulsio/gost.git  # リポジトリをクローン
cd gost
make install  # ビルドしてインストール
gost fetch redhat  # Red Hatの脆弱性データ
```


* Vuls本体のインストール
```
mkdir -p \$GOPATH/src/github.com/future-architect
cd \$GOPATH/src/github.com/future-architect
git clone https://github.com/future-architect/vuls.git  # Vulsのリポジトリをクローン
cd vuls
make install  # ビルドしてインストール
```

4.3. 動作確認
* vulsのバージョン確認
```
vuls -v  
```
* ローカルスキャン
```
mkdir -p ~/vuls
cd ~/vuls
tee config.toml <<EOF
>
[servers]

[servers.localhost]
host        = "localhost"
port        = "local"
scanMode    = ["fast"]
cpeNames    = []
EOF

vuls configtest -config=/home/yusuke/vuls/config.toml # スキャン前の準備 (相対パスでは動作しない)
vuls configtest -config=/home/yusuke/vuls/config.toml # スキャン実行

```
