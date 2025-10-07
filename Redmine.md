* 参考資料
  * https://blog.redmine.jp/articles/6_0/install/ubuntu24/
  * https://qiita.com/RK_Nakagawa/items/b8fbd85700661fd29b4b

## OSの設定

### ロケール
* ja_JP.UTF-8を設定すること

### ユーザー作成
* redmine:redmine

### OSのパッケージのインストール

* Ruby
  * dnf module list ruby
  * dnf module -y reset ruby
  * dnf module -y enable ruby:3.3
  * dnf module -y install ruby:3.3/common
  * dnf install epel-release
  * dnf install ruby-devel nodejs nodejs-libs gcc git subversion httpd mod_ssl
  * dnf config-manager --set-enabled crb
  * dnf install libyaml-devel
* SQLite
* git

## Redmineのインストール

* インストール先
  * /var/lib/redmine ?
  * /var/www/html/の下にsvn co
* git clone -b
* config/database.yml
* config/configuration.yml
* gemfile.local
  * pumaを追加
* bundle install --without development test
* db:migrate
* デフォルトデータロード
* 起動テスト
* systemdに登録

## 初期設定

* adminユーザーのパスワード変更
* 言語設定

* gitリポジトリ
* wikiのセットアップ
* ユーザー登録

## ネットワーク設定

クライアント認証
