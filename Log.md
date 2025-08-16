## 2025/08/16

* AzureにMalabarリソースグループを作成
* 仮想ネットワークを作成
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
