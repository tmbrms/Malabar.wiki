### 1. 自己証明書（秘密鍵付き）作成 ※ PowerShellを使用
* 参考サイト  
[自己署名公開証明書を作成してアプリケーションを認証する](https://learn.microsoft.com/ja-jp/entra/identity-platform/howto-create-self-signed-certificate#optional-export-your-public-certificate-with-its-private-key)

#### 1.1. 証明書名の定義  
```powershell
$certname = "server_cert"  # 証明書名を定義するが、仮開発環境ではニセモノ感が出る名前にする。 例 Dev_Server_ToBeDeleted
```

#### 1.2. 自己証明書の作成  
```powershell
$cert = New-SelfSignedCertificate `
    -Subject "CN=$certname" `                     # 証明書のサブジェクト名を指定 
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

### 2 Application Gateway 作成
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

##### バックエンド プール

##### ルーティングルール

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



