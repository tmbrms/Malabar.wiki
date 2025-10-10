

### 1. 日本語環境の導入
#### 1.1. glibc-langpack-ja のインストール（RHEL 9）

* Redmineの日本語表示対応のため、日本語言語パックをインストール  
* インストール時にglibc関連パッケージもアップグレードされる

```bash
sudo dnf install glibc-langpack-ja
```

#### 1.2. 利用可能なロケールの確認

* インストールされたロケール一覧を確認  
* `ja_JP.UTF-8` が含まれていることを確認し、日本語環境の設定が可能であることを確認

```bash
localectl list-locales
```


### 2. Ruby環境の構築
#### 2.1. Rubyモジュールの有効化とインストール（バージョン 3.3）

* Redmineの動作に必要なRuby環境を構築  
* `dnf module list ruby` で利用可能なバージョンを確認  
* `ruby:3.3` モジュールを有効化し、`common` プロファイルでインストール
* `ruby'インストール確認(-v)

```bash
sudo dnf module list ruby
sudo dnf module -y enable ruby:3.3
sudo dnf module -y install ruby:3.3/common
ruby -v
```


### 3. EPELリポジトリの導入と開発ツールのインストール
#### 3.1. EPELリポジトリの導入

* `sudo dnf epel-release` コマンドでは正常にインストールできなかったため、EPELリポジトリを直接RPMパッケージから導入  
* EPELリポジトリは、Redmineの依存パッケージをインストールするために必要

```bash
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
```

#### 3.2. 開発ツールおよび依存パッケージのインストール

```bash
sudo dnf install ruby-devel nodejs nodejs-libs gcc git subversion
```


#### 3.3. libyaml-devel のインストール

* Redmineの依存ライブラリである `libyaml` の開発用パッケージをインストール  
* `psych`（YAMLパーサ）などのRubyライブラリが `libyaml` を利用するため、ビルド時に必要

```bash
sudo dnf install libyaml-devel
```


### 4. Redmineのセットアップ

#### 4.1. Redmine用ユーザーとグループの作成

* Redmine専用のシステムユーザーとグループを作成  
* Redmineのファイル所有者として設定するため、`redmine` ユーザーを `redmine` グループに所属させる

```bash
sudo groupadd redmine
sudo useradd -g redmine redmine
cat /etc/passwd | grep redmine
```

#### 4.2. Redmineのソースコード取得と配置

* Subversionを使用して、Redmineの安定版（6.1）を /var/lib に取得
* 所有者を redmine ユーザーに変更

```bash
cd /var/lib/
sudo svn co https://svn.redmine.org/redmine/branches/6.1-stable redmine-6.1
sudo chown -R redmine:redmine redmine-6.1
```

#### 4.3. SQLiteの導入

* RedmineのデータベースとしてSQLiteを使用するため、必要なパッケージをインストール

```bash
sudo dnf install sqlite sqlite-devel
```

#### 4.4. Redmineユーザーによる依存関係のインストール

* redmine ユーザーに切り替え、Redmineディレクトリへ移動
* bundle を使用して開発・テスト環境を除いた依存関係をインストール

```bash
sudo su - redmine
cd /var/lib/redmine-6.1
bundle config set --local without 'development test'
bundle install
```

#### 4.5. シークレットトークンの生成

* Redmineのセッション管理に必要なシークレットトークンを生成

```bash
bundle exec rake generate_secret_token
```

#### 4.6. 初期データの登録

* Redmineの初期設定データ（トラッカー、ステータス、ロールなど）をデータベースに登録  
* `RAILS_ENV=production` を指定して本番環境用にロード  
* 対話形式で言語選択が求められるため、`en`（英語）を入力

```bash
RAILS_ENV=production bundle exec rake redmine:load_default_data
```

```text
実行時に表示される言語選択肢例：
Select language: ar, az, bg, bs, ca, cs, da, de, el, en, en-GB, es, es-PA, et, eu, fa, fi, fr, gl, he, hr, hu, id, it, ja, ko, lt, lv, mk, mn, nl, no, pl, pt, pt-BR, ro, ru, sk, sl, sq, sr, sr-YU, sv, ta-IN, th, tr, uk, vi, zh, zh-TW [en]
en を選択した場合、英語環境で初期データが登録されます。

実行結果：
Default configuration data loaded.
```


### 5. Redmineの起動

#### 5.1. アプリケーションサーバの起動（Puma）

* Redmineを本番環境モードで起動  
* デフォルトでは `http://localhost:3000` でアクセス可能  
* Pumaサーバがシングルモードで起動される

```bash
bundle exec rails server -e production
```

```text
出力ログの例
=> Booting Puma
=> Rails 7.2.2.2 application starting in production
=> Run `bin/rails server --help` for more startup options
Puma starting in single mode...
```


### 6. Redmineのサービス化（systemd）

#### 6.1. systemd ユニットファイルの作成

* Redmineを systemd 管理下で起動・停止できるようにするため、サービス定義ファイルを作成  

```bash
sudo vi /etc/systemd/system/redmine.service
```
* ファイルの内容
```text
```

#### 6.2. Redmineサービスの有効化と起動
* 作成したサービス定義を systemd に認識させるため、daemon-reload を実行
* Redmineサービスを有効化し、起動・状態確認を実施

```bash
sudo systemctl daemon-reload
sudo systemctl enable redmine
sudo systemctl restart redmine
sudo systemctl status redmine
```



### 7. パスベースのルーティング設定

#### 7.1. Environment.rbの設定

* Redmineを `/redmine` パスで公開するため、`config/environment.rb` にベースパスを設定  
* `Rails.application.config.relative_url_root` に `/redmine` を指定することで、URLルーティングが正しく機能するようになる

```bash
cd /var/lib/redmine-6.1/
vi config/environment.rb
```

```
# Set Redmine base path for Puma
Rails.application.config.relative_url_root = "/redmine"

# Make sure there's no plugin in vendor/plugin before starting
vendor_plugins_dir = File.join(Rails.root, "vendor", "plugins")
if Dir.glob(File.join(vendor_plugins_dir, "*")).any?
  $stderr.puts "Plugins in vendor/plugins (#{vendor_plugins_dir}) are no longer allowed. " \
    "Please, put your Redmine plugins in the `plugins` directory at the root of your " \
    "Redmine directory (#{File.join(Rails.root, "plugins")})"
  exit 1
end

# Initialize the Rails application
Rails.application.initialize
```

#### 7.2. config.ruの設定

```bash
vi config/environment.rb
```

```text
map "/redmine" do
  run Rails.application
end
```

* 上記設定後に、6.2.のsystemctlコマンドを実行する (enableは不要)

