## 2025/10/10
* Redmineログイン後にVMプライベートに遷移される問題を解消
  * GW側でパスのオーバーライドを「有効化」➡「無効化」に切り替え
  * 「有効化」の場合、クライアント側のレスポンスをそのままGWに返す仕様らしい

## 2025/10/10
* Application Gatewayの相互TLSが成功
  * サーバー認証が開発管理者のオレオレ証明書
  * 開発管理者が発行したクライアント証明書(秘密鍵付)を開発者に配布 & 開発管理者が自己証明書をGWにUP
* redmine パスベースルーティングの検証(ログイン後にプライベートIPに変換されるが、それ以外は普通に動く)

## 2025/10/08
* iFlex環境のreactivoにRedmineをインストール (Redmine wiki起動後にガイドを移行)

## 2025/10/07
* reactivo3にRedmineをインストール

## 2025/10/03
* 複数のAPI仕様(.json)を元にAPIサーバーを立てることに成功 [参照](https://github.com/tmbrms/Malabar/issues/13) 
* あとはAPI内部の処理ロジックをどうするか
  * __deferredを返す問題
     * モックだけによらず、全体のアーキテクチャにも影響
     * SFデータ取得担当のフェッチャーがデータを取るときに再帰的にデータを取りに行くのか？
     * コンストラクターが処理する直前に別の再帰処理担当のフェッチャーがデータを取りに行くのか？
 * 楽にAPI内部の処理を書きたい(API仕様を見ながらロジックを考えるのはしんどい)
* まだまだタスクがある (10月：インフラ作り、11月 : 単体テストの構想)

## 2025/10/02

* malabar1にパブリックIPを付けたらmalabar1からInternetへの送信アクセスが出来なくなった問題を解決
  * IP構成が間違っていた。パブリックIPを付けるのにIP構成を追加するのは間違い。既存のプライベートIPが着いている構成を変更してそこに付けるのが正しい
  * これでやっとmalabar1にSSH接続出来るようになった

## 2025/10/01
### openapi-generator導入 (その7)
* マルチAPI仕様のMockサーバーの運用検討をした。
* 明日は、APIの内部ロジックと例外処理の検討が必要

## 2025/09/30
### openapi-generator導入 (その6)
* モックAPIサーバー →  Azure関数 → Azure Queストレージ
* SFのAPIを入れて、マルチAPIを作る　  

## 2025/09/29
### openapi-generator導入 (その5)
* フェッチャーからキューにデータを入れようとするが、Azure関数側にストレージを操作する権限が不足していて怒られた...

## 2025/09/26
### openapi-generator導入 (その4)
* Reactivoにモックサーバー(Spring Boot)を立てて、ローカルPCのフェッチャーからコールはできることを確認できた。

## 2025/09/19
### openapi-generator導入 (その3)
* GradleでAPIクライアントでも動作確認はできた (Mainクラスからの呼び出し) 
* springを使ってswaggar モックを作成できた
* これまでローカル環境で作成してきたので、来週からはReactivoにのせてLambdaからリクエストする
* 手順詳細は、[Openapi Generator導入](https://github.com/tmbrms/Malabar/wiki/openapi%E2%80%90generator-setup-in-Reactivo)

## 2025/09/18
### openapi-generator導入 (その2)
* MavenでAPIクライアントの作成は完了した 
* 仮開発機でGradleを使うことを想定して、APIクライアントを作成 (動作確認は未完了)

## 2025/09/12
### openapi-generator導入
* 概念がまだ理解できていないがとりあえずサンプルを作る方針
* [公式のガイド](https://github.com/OpenAPITools/openapi-generator)を参考にセットアップ中

## 2025/09/11
### Application Gateway環境構築 (その2) 
1. Application Gatewayの本体設定
2. クライアント証明書の作成
* 手順詳細は、[Application Gateway 環境構築手順](https://github.com/tmbrms/Malabar/wiki/Application-Gateway)
* 相互認証に課題あり (ログインできるユーザーとログインできないユーザーがある)  
クライアント証明書の作成ミスか？


## 2025/09/10
### Application Gateway環境構築 (その1) 
1. サーバー証明書の作成 
* GW-VMの接続がうまくいかない。何か設定ミスがあるのか？


## 2025/09/09
### Reactivo環境構築 (その3)  
5. JDK インストール  
6. Jenkins インストール  
* 手順詳細は、[Reactivo 環境構築手順](https://github.com/tmbrms/Malabar/wiki/Reactivo-System-Setup)に記載
* セキュリティ面の運用は追加検討が必要？ (HTTPS接続が必要か、認証方法は？)

## 2025/09/08
### Reactivo環境構築 (その2)  
3. ユーザーの切り替え  
4. vuls インストール  
* 個人ユーザーでsudoできない問題は、rootユーザーで個人ユーザーのパスワードを設定すれば解決できた

## 2025/09/05
### Reactivo環境構築 
1. パブリックIPの作成
2. ネットワークセキュリティグループにSSHインバウンドルールを追加
* 手順には起こしていないがユーザーを作成して、SSH接続はできた
* 作成したユーザーでsudo dnfをするとパスワードが求められるが、パスワードは設定していないためdnfできない

## 2025/09/04
### VMを作成
[reactivo3](reactivo3_vm)を作成
* Bastion接続に手こずった原因として、
  1. ARM系のランタイムと相性が悪い？
  2. AlmaLinux 10 の SSH 初期設定による影響？

### malabar1にパブリックIPを追加
LBに結構お金がかかることが分かった。Basic SKUが廃止になるため。なのでIPをVMに直でつける。2個だし、まあいいかな。
* malabar1811_z1 にipconfig2を追加して、そこにIPを追加。
* malabar1-nsg にSSHの許可を追加

## 2025/09/02
* [MalabarKeyVault](MalabarKeyVault)に権限追加

## 2025/08/29
### プレミアムプランの関数アプリ作成ができず、CI/CD Piplineの検証ができない
* プレミアムプランの関数を作成するには、クォータに1以上の空きが必要
* 一方で無料アカウントではクォータが0で、引き上げ申請ができなかった...

## 2025/08/29
### 関数アプリをGitでCI/CDできないかを検証したがうまくいかない
* VSCodeとGitを連携してGitからGit Actionで自動デプロイを試みた
* Flex従量課金プランの関数はKudu(zipデプロイ)に対応しておらず、リモートデプロイを行う必要がある
* 加えてjavaのソースコードはリモートビルドができない (詰んだ)
* 次は関数プランをプレミアムプランに変更して、javaのKuduデプロイを行う 

## 2025/08/28
### 関数アプリを作成
* 躓いた点
  * 関数作成
    * 対応可能なjavaのバージョン：8, 11, 17, 21
    * 無料アカウントではポータルの操作に制限があり、VSCodeで関数を作成・デプロイ ([VSCodeを使った関数作成](https://learn.microsoft.com/ja-jp/azure/azure-functions/functions-develop-vs-code?tabs=node-v4%2Cpython-v2%2Cisolated-process%2Cquick-create&pivots=programming-language-java))
    * コードはアカウントストレージ(BLOB)にビルド後の状態で格納される (ロールを付与しないとBLOBを閲覧できない)
  * 関数実行
    * ポータル上での関数実行には、CORS設定の追加が必要 (「API」メニュー >「CORS」タブ で「許可されたオリジン」にhttps://portal.azure.com を追加)
* 感想
  * AWSのLambdaよりも操作がムズイし、Azure関数はサーバ自体は起動・停止するので完全サーバーレスではない
* 課題
  * CICD
    * Lambdaみたいにコンソール上でバージョン管理できない → Git等で管理しないとチーム開発できない
    * Managed IDって何？

## 2025/08/27
### 無料アカウントで空のAzure関数は作成できたが、そこにコードデプロイができなかった
* 無料アカウントを使ったポータル上での関数作成・デプロイにはいろいろ制限があった
  * 無料アカウントではポータル上で従量課金プラン以外の関数を選択できなかった
  * 東日本リージョンでは従量課金プランの関数は作成できなかった (別リージョンでは作成できた)
* 手動操作でコードデプロイできなかった(VSCodeもしくはCLIでデプロイが必要？)
* Flex従量課金プランやFunctions Premiumではポータル上でコードデプロイできるが、無料アカウントには権限が無かった

## 2025/08/25
### 黒坂無料アカウントにてVM作成
*[VM作成時に参考にしたサイト](https://qiita.com/erio_vallecu/items/e61284dde21c145fb54c)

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
