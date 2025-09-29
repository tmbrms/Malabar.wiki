### 1. パブリックIP 作成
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

### 3. ユーザー作成・SSH接続設定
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
## インストールの際は可能な限りバイナリ経由ではなく「sudo dnf ～」を使用すること(保守性)
### 4. vuls インストール
* 参考サイト (非推奨)
[vuls インストール by Go](https://vuls.io/docs/en/install-manually.html)  

~~* GoよりもAnsibleを使った方が簡素かも?~~  
~~[vuls インストール by Ansible](https://qiita.com/mamono210/items/c2cbf56c9cccdbcff1dc)~~

* これが一番よさそう？(下の手順はGoが必要でめんどくさい)
[vulsインストール ](https://milestone-of-se.nesuke.com/sv-advanced/sv-security/vuls-install-scan/)

* 事前準備
```
sudo dnf install -y epel-release  # EPELリポジトリの追加
sudo dnf install -y sqlite git gcc make wget  # 必要な開発ツールとユーティリティのインストール
```

### 以下パッケージ経由は非推奨、dnfを使いましょう[手順](https://reintech.io/blog/installing-configuring-go-environment-fedora-38)
#### 4.1. GO インストール
* Goのパッケージ入手 

```
export GO_VERSION=1.25.1  # Goのバージョン指定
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

#### 4.2. vuls関連ツールのインストール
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


* vuls本体のインストール
```
mkdir -p \$GOPATH/src/github.com/future-architect
cd \$GOPATH/src/github.com/future-architect
git clone https://github.com/future-architect/vuls.git  # Vulsのリポジトリをクローン
cd vuls
make install  # ビルドしてインストール
```

#### 4.3. vulsの動作確認
* バージョン確認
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
 
### 5. Java インストール（Microsoft Build of OpenJDK 21）
* 参考サイト  
  [Open JDKインストール](https://learn.microsoft.com/ja-jp/java/openjdk/install)  

* 事前準備 (既に実施済みであればスキップ)
```bash
sudo dnf install -y wget tar
```

### 以下のJDKダウンロードは非推奨[オススメ](https://dexall.co.jp/articles/?p=1061#i-8)
#### 5.1. JDKのダウンロード  
```bash
wget https://aka.ms/download-jdk/microsoft-jdk-21-linux-x64.tar.gz -O microsoft-jdk-21.tar.gz  # Microsoft JDK 21 をダウンロード
```

#### 5.2. 展開先ディレクトリの作成・展開
```bash
sudo mkdir -p /usr/lib/jvm  # JDK用のディレクトリを作成
sudo tar -xvzf microsoft-jdk-21.tar.gz -C /usr/lib/jvm  # JDKを /usr/lib/jvm に展開
ls /usr/lib/jvm  # 展開されたJDKのディレクトリ名を確認（例: jdk-21.0.8+9）
```

#### 5.3. 環境変数の設定  
```bash
tee -a ~/.bash_profile <<EOF
export JAVA_HOME=/usr/lib/jvm/jdk-21.0.8+9  # JAVA_HOME を設定 microsofr-jdk-21にすると展開先のフォルダパスに到達しなくなる
export PATH=\$JAVA_HOME/bin:\$PATH          # PATH に JAVA_HOME/bin を追加
EOF
source ~/.bash_profile  # .bash_profile を読み込んで環境変数の設定を反映
```

#### 5.4. Javaの動作確認  
```bash
java -version  # Javaのバージョンを確認
```

出力例：

```text
openjdk version "21.0.8" 2025-07-15 LTS
OpenJDK Runtime Environment Microsoft-11933203 (build 21.0.8+9-LTS)
OpenJDK 64-Bit Server VM Microsoft-11933203 (build 21.0.8+9-LTS, mixed mode, sharing)
```

### 6. Jenkins インストール
* 参考サイト  
[Jenkins on Azure VM](https://mseeeen.msen.jp/jenkins-on-centos7-on-microsoft-azure/)

* 事前準備  
Open JDK (11以降) がインストールされていること (Jenkinsは10以前のJDKではうまく動作しない)

#### 6.1. Jenkinsリポジトリの追加  
```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo  # Jenkinsリポジトリを追加
```

#### 6.2. GPGキーのインポート  
```bash
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key  # JenkinsのGPGキーをインポート
```

#### 6.3. Jenkinsのインストール  
```bash
sudo dnf install jenkins -y  # Jenkinsをインストール
```

インストールされるバージョン例：

```text
jenkins-2.516.2-1.1.noarch
```

#### 6.4. Jenkinsの起動準備
```bash
sudo systemctl daemon-reload  # systemdの設定を再読み込み
sudo systemctl enable jenkins  # Jenkinsの自動起動を有効化
```

#### 6.5. Jenkinsの起動  
```bash
sudo systemctl start jenkins  # Jenkinsサービスを起動
sudo systemctl status jenkins  # Jenkinsサービスの状態を確認
```

出力例：

```text
Active: active (running)
Main PID: 7285 (java)
Memory: 1.0G
CPU: 12.095s
```
#### 6.6. Jenkins 接続確認
* パブリックIPに紐づくNSGに8080接続を許可するルールを追加
* ブラウザの検索窓に、「http://<VMのIPアドレス>:8080/」を入力して接続確認

#### 6.7. Jenkinsの初期設定
* 管理者権限でパスワード入力して「Contiue」を押下 (以下のコマンドから出力されるパスワードをJenkinsにコピペ)
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

* 「Custmize Jenkins画面」で、「Install suggested plugins」を押下

* 「Create First Admin User画面」で、管理者アカウントの情報を入力して「Save and Finish」を押下

| 項目名         | 情報   |
|----------------|--------|
| ユーザー名     | (略)   |
| パスワード     | (略)   |
| フルネーム     | (略)   |
| メールアドレス | (略)   |


* 「Jenkins is Ready画面」で、「Start using Jenkins」を押下 >> Jenkinsの「ホーム画面」へ

#### 6.8. ShellScript型のジョブで起動確認
* 「ホーム画面」の左側のツリーで「新規ジョブ作成ツリー」をクリック >> ジョブ作成画面へ
* 「ジョブ作成(概要)画面」で、「ジョブ名」を入力して「フリースタイル・プロジェクトのビルド」を選択したのち、「OK」を押下
* 「ジョブ作成(詳細)画面」で、「ビルドカテゴリ」で「シェルの実行」を選択して「シェルスクリプト欄」を記載　最後に「Save」を押下  
```text
echo $ JOB_NAME -これはテストです。
```

* 左側のツリーで「ビルド実行」を押下 >> ジョブが実行される
* 左側のツリーで「ビルド履歴」から#n(#1など)を押下して、「コンソール出力」を押下 >> コンソールにジョブの動作結果が出力される  
```text
Started by user [<ユーザー名>](http://<VMのIPアドレス>:8080/user/＜ユーザー名＞)
Running as SYSTEM
Building in workspace /var/lib/jenkins/workspace/DummyShellJob
[DummyShellJob] $ /bin/sh -xe /tmp/jenkins12324936436422416426.sh
+ echo DummyShellJob - これはテストです。
DummyShellJob - これはテストです。
Finished: SUCCESS
```

#### 6.9. その他
* ログ確認
```bash
sudo grep jenkins /var/log/messages
```
* Jenkinsの停止（任意） 
```bash
sudo systemctl stop jenkins  # Jenkinsサービスを停止
sudo systemctl status jenkins  # Jenkinsサービスの停止状態を確認
```
出力例：
```text
Active: inactive (dead)
Status: "Jenkins stopped"
```
