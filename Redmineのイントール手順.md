## 目次

1. [システム準備](#システム準備)
2. [Ruby環境のセットアップ](#ruby環境のセットアップ)
3. [必要パッケージのインストール](#必要パッケージのインストール)
4. [Redmine用ユーザーとグループの作成](#redmine用ユーザーとグループの作成)
5. [Redmineのダウンロード](#redmineのダウンロード)
6. [設定ファイルの準備](#設定ファイルの準備)
7. [Bundlerでの依存関係インストール](#bundlerでの依存関係インストール)
8. [データベースの初期化](#データベースの初期化)
9. [Webサーバーの設定](#webサーバーの設定)
10. [サービスの確認](#サービスの確認)


## システム準備

### 日本語ロケールのインストール

```bash
$ sudo dnf install glibc-langpack-ja
```

### ロケールの確認

```bash
$ localectl list-locales
```

ja_JP.UTF-8が表示されることを確認

## Ruby環境のセットアップ

### Ruby moduleの確認
```bash
$ dnf module list ruby
```

### Ruby 3.3の有効化
```bash
$ sudo dnf module -y enable ruby:3.3
AlmaLinux 9 - AppStream                                             22 MB/s |  19 MB     00:00    
AlmaLinux 9 - BaseOS                                                31 MB/s |  28 MB     00:00    
AlmaLinux 9 - Extras                                                36 kB/s |  20 kB     00:00    
Extra Packages for Enterprise Linux 9 - x86_64                      21 MB/s |  20 MB     00:00    
Extra Packages for Enterprise Linux 9 openh264 (From Cisco) - x86_ 1.1 kB/s | 2.5 kB     00:02    
Jenkins-stable                                                     173 kB/s |  32 kB     00:00    
AlmaLinux 9 - AppStream
Name       Stream       Profiles         Summary                                                   
ruby       3.1          common [d]       An interpreter of object-oriented scripting language      
ruby       3.3          common [d]       An interpreter of object-oriented scripting language      

Hint: [d]efault, [e]nabled, [x]disabled, [i]nstalled
```

### Ruby 3.3のインストール

```bash
$ sudo dnf module -y install ruby:3.3/common
```

## 必要パッケージのインストール

### EPEL リポジトリ

```bash
$ sudo dnf install epel-release
```

### 開発ツールとライブラリ
```bash
$ sudo dnf install ruby-devel nodejs nodejs-libs gcc git subversion
```

### CRBリポジトリの有効化

```bash
$ sudo dnf config-manager --set-enabled crb
```

### libyaml-develのインストール
```bash
$ sudo dnf install libyaml-devel
```

## Redmine用ユーザーとグループの作成

### redmineグループの作成
```bash
$ sudo groupadd redmine
```

### redmineユーザーの作成
```bash
$ sudo useradd -g redmine redmine
```

### ユーザー作成の確認
```bash
$ cat /etc/passwd | grep redmine
```

## Redmineのダウンロード

### /var/libディレクトリに移動

```bash
$ cd /var/lib
```

### SVNからRedmine 6.1のチェックアウト

```bash
$ sudo svn co https://svn.redmine.org/redmine/branches/6.1-stable redmine-6.1
```

### 所有者の変更
```bash
$ sudo chown -R redmine:redmine redmine-6.1
```

## 設定ファイルの準備

### redmineユーザーに切り替え
```bash
$ sudo su - redmine
$ cd /var/lib/redmine-6.1
```

## Bundlerでの依存関係インストール

### 依存関係のインストール
```bash
$ bundle config set --local without 'development test'
$ bundle install
```

## データベースの初期化

### シークレットトークンの生成
```bash
$ bundle exec rake generate_secret_token
```

### DBへスキーマの構成
```bash
$ RAILS_ENV=production bundle exec rake db:migrate
```

### デフォルトデータの読み込み
```bash
$ RAILS_ENV=production bundle exec rake redmine:load_default_data
```

言語選択では、enを選択

## Webサーバーの設定

### Webサーバーgemの追加
アプリケーションサーバとしてpumaをインストール

```bash
$ vi Gemfile.local
```

#### Gemfile.localに以下を追加
```ruby
gem "puma"
```

### gemの再インストール
```bash
$ bundle install
```

### サーバーの起動テスト
```bash
$ bundle exec rails server -e production
```

## サービスの確認

### ポート確認
デフォルトでは、Railsサーバーは3000番ポートで起動します。

### ブラウザでのアクセス確認
```
http://[サーバーのIPアドレス]:3000
```

## 追加設定（オプション）

### systemdサービスファイルの作成
本番環境で常時起動させる場合は、systemdサービスファイルを作成します。

```bash
sudo vi /etc/systemd/system/redmine.service
```

#### サービスファイルの内容例 
```ini
[Unit]
Description=Redmine
After=network.target

[Service]
Type=simple
User=redmine
Group=redmine
WorkingDirectory=/var/lib/redmine-6.1
Environment=RAILS_ENV=production
ExecStart=/home/redmine/.local/share/gem/ruby/bin/bundle exec rails server -e production -p 3000
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```
#### 自動化設定

```ini
[Unit]
Description=Redmine
After=network.target

[Service]
Type=simple
User=redmine
Group=redmine
WorkingDirectory=/var/lib/redmine-6.1
Environment=RAILS_ENV=production
ExecStart=/bin/bash -lc 'cd /var/lib/redmine-6.1 && /usr/bin/bundle exec puma -e production -p 3000'
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### サービスの有効化と起動
```bash
sudo systemctl daemon-reload
sudo systemctl enable redmine.service
sudo systemctl start redmine.service
```

### サービス状態の確認
```bash
sudo systemctl status redmine.service
```
## 残設定・残課題

* Application Gateway
* インフラ構築プロジェクトの作成
* Wikiのテスト
* Code Reviewプラグインのテスト
* Scrum用の設定・プラグインのテスト
* リポジトリ連携
