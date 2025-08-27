
## 2025/08/27
### 無料アカウントで関数アプリの作成に挑戦→空の関数は作成できたが、コードデプロイができない
* ポータルの手動操作でコードデプロイできなかった　VScodeもしくはCLIでデプロイが必要
* Flex従量課金プランやFunctions Premiumではポータル上でコードデプロイできるが、無料アカウントには権限が無かった
* そもそも無料アカウントではクォータ引き上げができず、JapanEastでは従量課金プランのFunctionsを作成できなかった　Canadaリージョンでは作成できた

## 2025/08/25
### 黒坂無料アカウントにてVM作成 [参考サイト](https://qiita.com/erio_vallecu/items/e61284dde21c145fb54c)

## 2025/08/22
### 黒坂が丹原さん環境に参加

## 2025/08/21
### 従来の管理方式からの変更
サブスクリプションに対して、tmbrms@outlook.jpを「従来のサービス管理者」から「所有者」に変更した

### MalabarKeyVaultへのキーの登録
* サブスクリプション管理者でも権限が足りないみたい。
* 「キーコンテナ管理者」を足したら権限的にはOK
* ネットワーク設定でパブリックからのアクセス不可になっていて登録失敗。許可に変更。
* maladminkeyを追加。この証明書でmalabar1にログイン可能・・・のはず

### 黒坂さんを追加
* サブスクリプションの共同作成者として追加

## 2025/08/16

### リソースグループ作成
名前はMalabar

### 仮想ネットワークを作成
* 基本情報
  * サブスクリプション
    * 従量課金
  * リソース グループ
    * Malabar
  * 名前
    * Operation
  * Azure リージョン
    * Japan East
* セキュリティ
  * Azure Bastion
    * 無効
  * Azure Firewall
    * 無効
  * Azure DDoS ネットワーク保護
    * 無効
* IP アドレス
  * アドレス空間
    * 10.0.0.0/16 (65,536 個のアドレス)
  * サブネット
    * default (10.0.0.0/24) (256 個のアドレス)
  * サブネット
    * AzureBastionSubnet (10.0.1.0/26) (64 個のアドレス)

### プライベートDNSゾーン
* 基本情報
  * サブスクリプション
    * 従量課金
  * リソース グループ
    * Malabar
  * リソース グループの場所
    * Japan East
  * 名前
    * malabar.one
* DNS Zone Record Set(s)
  * Number of record sets
    * 0 record set(s)
* Virtual network link(s)
  * Numer of Virtual Network Links
    * 0 virtual network link(s)

### VMを作成
[malabar1](malabar1_vm)を作成

### Key Vaultを作成
[MalavarKeyVault](malabar1_vm)を作成

しかし、キーが権限の問題で登録出来ない
