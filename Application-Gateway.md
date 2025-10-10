## 起動停止方法

Application Gatewayは1時間43円もかかる(1日1000円！)。テスト中以外は停止させたい。

ただし、Azure Portalからは起動・停止できないので、Azure Shellから実施する。PortalのCopilotボタンの右にあるCloud Shellから実施するのがラクチン。

状態の確認
```
PS /home/tmbrms> az network application-gateway show --name app-gw --resource-group ApplicationGateway | Select-String -Pattern "operationalState"                   
                       
  "operationalState": "Stopped",

```

起動

```
az network application-gateway start --name app-gw --resource-group ApplicationGateway
```

停止

```
az network application-gateway stop --name app-gw --resource-group ApplicationGateway
```

## 構築
### 1. 自己証明書（秘密鍵付き）作成 ※ PowerShellを使用
* 参考サイト  
[自己署名公開証明書を作成してアプリケーションを認証する](https://learn.microsoft.com/ja-jp/entra/identity-platform/howto-create-self-signed-certificate#optional-export-your-public-certificate-with-its-private-key)

#### 1.1. 証明書名の定義  
```powershell
$certname = "server_cert"  # 証明書名を定義するが、仮開発環境ではニセモノ感が出る名前にする。 例 Dev_Server_ToBeDeleted
```

#### 1.2. 自己署名証明書(サーバー証明書として働く)の作成  
* 自分のサーバーで自分のサーバーが安全であることを証明するための、証明書
* 本当は認証局(CA)が認証先のサーバーを承認することでサーバー証明書が発行される流れ

```powershell
$cert = New-SelfSignedCertificate `
    -Subject "CN=$certname" `                     # 証明書のオブジェクト名を指定 
    -CertStoreLocation "Cert:\CurrentUser\My" `   # ユーザー証明書ストアに保存
    -KeyExportPolicy Exportable `                 # 秘密鍵をエクスポート可能に設定
    -KeySpec Signature `                          # 署名専用の鍵仕様
    -KeyLength 2048 `                             # 鍵長を2048bitに設定
    -KeyAlgorithm RSA `                           # RSAアルゴリズムを使用
    -HashAlgorithm SHA256                         # SHA256で署名
```

#### 1.3. パスワードの定義  
```powershell
$mypwd = ConvertTo-SecureString -String "<PFX用パスワード>" -Force -AsPlainText  # PFX用パスワードを定義
```

#### 1.4. PFXファイルのエクスポート  
```powershell
Export-PfxCertificate -Cert $cert -FilePath "出力先のフォルダ\$certname.pfx" -Password $mypwd  # PFXファイルをエクスポート
```

出力例：

```text
出力先のパス\server_cert.pfx
サイズ: 約2.6KB
```

### 2 Application Gateway本体の作成
#### 2.1. パブリックIPの作成
* Application Gatewayを作成する際に、パブリックIPを作成する必要がある
* パブリックIPのリソース情報は基本的にはReactivoの[パブリックIPアドレス](https://github.com/tmbrms/Malabar/wiki/Reactivo%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)と同じ
* リソース情報の中で異なる点だけ記載する

##### 基本情報
| 項目名                     | 状態                                 |
|---------------------------|--------------------------------------|
| リソース名 | pip-operation-japaneast-app-gw |
| リソース グループ | ApplicationGateway |
| IP アドレス | 135.149.30.237 |

##### パブリック IP アドレス
| 項目名                     | 状態                                 |
|---------------------------|--------------------------------------|
| リソースの GUID           | 2bc5c459-c3de-4f19-9219-bd6fc17ca494 |
| 関連付け先                 | app-gw                     |
| 仮想マシン                 | -                            |

##### DDoS 保護  
[パブリックIPアドレス](https://github.com/tmbrms/Malabar/wiki/Reactivo%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)と同一

#### 2.2. Application Gateway本体

##### 基本情報

| 項目名                             | 状態                                                   |
|-----------------------------------|--------------------------------------------------------|
|リソース グループ|ApplicationGateway|
| 場所                | Japan East (ゾーン 1, 2, 3)                            |
| サブスクリプション         | 従量課金                                               |
| サブスクリプション ID            | 5c0de4be-d858-4303-803c-5e610ee7fac1                  |
| 仮想ネットワーク/サブネット      | Operation/gw                                           |
| フロントエンド パブリック IP アドレス | 135.149.30.237 (pip-operation-japaneast-app-gw)   |
| フロントエンド プライベート IP アドレス | -                                                  |
| レベル                             | Standard V2                                            |
| 可用性ゾーン                       | 1,2,3                                               |

##### リスナー
| 項目名                             | 状態                                                   |
|-----------------------------------|--------------------------------------------------------|
| リスナー名                    | https-listener                                             |
| フロントエンド IP                | パブリック                                             |
| プロトコル                         | HTTPS                                           |
| ポート                             | 443                                                    |
| 証明書の選択                       | 既存のものを選択                           |
| 証明書                             | server_cert2                                           |
| SSL プロファイル                   | ClientCA1                                              |
| 関連付けられているルール           | app-gw-routing-rule                                    |
| リスナーの種類                     | Basic / マルチサイト                                   |

##### フロントエンドIP構成
| 項目名                         | 状態                                                   |
|--------------------------------|--------------------------------------------------------|
| 種類                           | パブリック                                             |
| 名前                           | appGwPublicFrontendIpIPv4                              |
| パブリック IP アドレス         | 135.149.30.237 (pip-operation-japaneast-app-gw)       |
| 関連付けられているリスナー     | https-listener                                         |
* プライベートIPは作成しない

##### バックエンドプール reactivo-backend
| 項目名                             | 状態                                                   |
|-----------------------------------|--------------------------------------------------------|
| バックエンド設定名                | reactivo-backend                                       |
| バックエンド プロトコル           | HTTP                                                   |
| バックエンド ポート               | 8080                                                   |
| Cookie ベースのアフィニティ       | 無効化                                                 |
| 接続のドレイン                     | 無効化                                                 |
| 専用バックエンド接続               | 無効化                                                 |
| 要求のタイムアウト (秒)           | 20                                                     |
| バックエンド パスのオーバーライド |                                                        |
| 新しいホスト名でオーバーライドする | はい                                                  |
| ホスト名をオーバーライドする       | バックエンド ターゲットからホスト名を選択する         |

##### バックエンドプール 404-backend
| 項目名                             | 状態                                                   |
|-----------------------------------|--------------------------------------------------------|
| バックエンド設定名                | 404-backend                                            |
| バックエンド プロトコル           | HTTP                                                   |
| バックエンド ポート               | 8080                                                   |
| Cookie ベースのアフィニティ       | 無効化                                                 |
| 接続のドレイン                     | 無効化                                                 |
| 専用バックエンド接続               | 無効化                                                 |
| 要求のタイムアウト (秒)           | 20                                                     |
| バックエンド パスのオーバーライド |                                                        |
| 新しいホスト名でオーバーライドする | はい                                                  |
| ホスト名をオーバーライドする       | バックエンド ターゲットからホスト名を選択する         |

##### ルーティングルール app-gw-routing-rule
| 項目名                 | 状態                 |
|------------------------|----------------------|
| ルール名               | app-gw-routing-rule  |
| 優先度                 | 100                  |
| リスナー               | https-listener       |
| ターゲットの種類       | バックエンド プール  |
| バックエンド ターゲット | vacant-pool          |
| バックエンド設定       | reactivo-backend     |
| パス                   | /jenkins/*           |
| ターゲット名           | reactivo             |
| バックエンド設定名     | reactivo-backend     |
| バックエンド プール     | reactivo-pool        |


##### 正常性プローブ jenkins_image
| 項目名                             | 状態                                                   |
|-----------------------------------|--------------------------------------------------------|
| 名前                               | jenkins_image                                          |
| プロトコル                         | HTTP                                                   |
| バックエンド設定からホスト名を選択する | はい                                                |
| ポートをバックエンド設定から選択する | はい                                                |
| パス                               | /jenkins/static/95565c24/images/svgs/logo.svg         |
| 間隔 (秒)                          | 30                                                     |
| タイムアウト (秒)                  | 30                                                     |
| 異常しきい値                       | 3                                                      |
| プローブの一致条件を使用           | はい                                                   |
| HTTP 応答の状態コードの一致        | 200-399                                                |
| HTTP 応答本文の一致                |                                                        |
| バックエンド設定                   | reactivo-backend                                       |
* 正常性プローブを設定しないと、うまくGWが動作しない。

2.3. jenkins側の設定変更
* jenkinsの設定ファイルを編集モードで開く
```bash
sudo systemctl edit jenkins
```

* 設定ファイルの先頭部分を【編集前】の状態から【編集後】の状態に編集して、編集モードから離れる
【編集前】
```bash
### Editing /etc/systemd/system/jenkins.service.d/override.conf
### Anything between here and the comment below will become the new contents of the file


### Lines below this comment will be discarded

### /usr/lib/systemd/system/jenkins.service
…
```

【編集後】
```bash
### Editing /etc/systemd/system/jenkins.service.d/override.conf
### Anything between here and the comment below will become the new contents of the file

[Service]
Environment="JENKINS_PREFIX=/jenkins"

### Lines below this comment will be discarded

### /usr/lib/systemd/system/jenkins.service
…
```
*設定ファイルに「var/lib/jenkins/config.yaml」のようなものもがあるが、こちらを編集しても特にjenkinsに何も影響を与えなかった



2.4. 動作検証
* ブラウザの検索窓に「https:<GWのIPアドレス>/jenkins/」を入力して検索
* Reactivoにルーティングされてjenkinsのログイン画面が表示される  
ログイン画面が表示されたとき、ブラウザの検索窓では「https://<GWのIPアドレス>/jenkins/login?from=%2Fjenkins%2F」が表示される


### 3. クライアント証明書を使った相互認証 ※ PowerShellを使用
* 参考サイト  
[クライアント証明書認証を行う (自己署名証明書、失効手順)](https://qiita.com/Isato-Hiyama/items/d2ca61a243cafbf9b84f)

3.1. CA証明書 作成
```powershell
$cert = New-SelfSignedCertificate -Type Custom -KeySpec Signature `
-Subject "CAName"   # 仮開発環境ではニセモノ感が出る名前にする。例 Dev_CA_ToBeDeleted
-KeyExportPolicy Exportable `
-HashAlgorithm sha256 
-KeyLength 2048 `
-TextExtension @("2.5.29.19={text}CA=true") `
-CertStoreLocation "Cert:\CurrentUser\My" 
-KeyUsageProperty Sign 
-KeyUsage CertSign
```

3.2. クライアント証明書 作成
```powershell
New-SelfSignedCertificate 
-Type Custom -KeySpec Signature `
-Subject "ClientName"  # 仮開発環境ではニセモノ感が出る名前にする。例 Dev_Client_ToBeDeleted
-KeyExportPolicy Exportable `
-HashAlgorithm sha256 
-KeyLength 2048 `
-CertStoreLocation "Cert:\CurrentUser\My" `
-Signer $cert -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.2")
```

3.3. クライアント証明書をApplication Gatewayにアップロード
* Application Gatewayのホーム画面の左側メニューの中で、「SSL設定」メニューをクリック
* SSL設定画面にて「＋SSLプロファイル」タブを押下して、「新しい証明書をアップロード」をクリック
* clientca1という名前でアップロード

3.4. Application GatewayでSSL認証を有効化
* Application Gatewayのホーム画面の左側メニューの中で、「リスナー」メニューをクリック
* 「https-listener」をクリックして、S「SLプロファイルを有効化」に✓
* リスナーの情報に以下を追加

##### リスナー
| 項目名                             | 状態                                                   |
|-----------------------------------|--------------------------------------------------------|
| SSL プロファイル                   | ClientCA1                                              |
