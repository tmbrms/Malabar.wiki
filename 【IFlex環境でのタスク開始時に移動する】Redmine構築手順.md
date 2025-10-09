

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

```bash
sudo dnf module list ruby
sudo dnf module -y enable ruby:3.3
sudo dnf module -y install ruby:3.3/common
```
