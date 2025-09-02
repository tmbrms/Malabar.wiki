# キーコンテナ: MalabarKeyVault

## 基本
|項目名|状態|
|-|-|
|サブスクリプション|従量課金|
|リソース グループ|Malabar|
|Key Vault 名|MalabarKeyVault|
|地域|East Asia|
|価格レベル|Standard|
|論理的な削除|有効|
|保持期間中の消去保護|無効|
|削除されたコンテナーを保持する日数|90 日|

## アクセス構成
|項目名|状態|
|-|-|
|Azure Virtual Machines (展開用)|有効にする|
|Azure Resource Manager (テンプレートの展開用)|有効にする|
|Azure Disk Encryption (ボリューム暗号化用)|無効|
|アクセス許可モデル|Azure ロールベースのアクセス制御|


## ネットワーク

|項目名|状態|
|-|-|
|接続方法|プライベート エンドポイント|

## IAM

この設定をしないと、VMのShared Bastionでログインしようとしたときに参照出来ないようだ

[Azure Bastion と Key Vault の連携手順(Qiita)](https://qiita.com/Isato-Hiyama/items/b34c90da6a30a9d9f6fb)

* キーコンテナ閲覧者
* キーコンテナシクレットユーザー