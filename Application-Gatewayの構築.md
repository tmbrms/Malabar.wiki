### 1. 自己証明書（秘密鍵付き）作成 ※ PowerShellを使用
* 参考サイト  
[自己署名公開証明書を作成してアプリケーションを認証する](https://learn.microsoft.com/ja-jp/entra/identity-platform/howto-create-self-signed-certificate#optional-export-your-public-certificate-with-its-private-key)

#### 1.1. 証明書名の定義  
```powershell
$certname = "server_cert"  # 証明書名を定義するが、# 仮開発環境ではニセモノ感が出る名前にする。 例 Dev_Server_ToBeDeleted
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


#### 基本情報

| 項目名                             | 状態                                                   |
|-----------------------------------|--------------------------------------------------------|
|      リソース グループ       | ApplicationGateway                                              |
|        場所      | Japan East                                             |
| 場所 (移動)                       | Japan East                                             |
| サブスクリプション (移動)        | 従量課金                                               |
| サブスクリプション ID            | 5c0de4be-d858-4303-803c-5e610ee7fac1                  |
| SKU                               | Standard                                               |
| レベル                             | Regional                                               |
| IP アドレス                        | 135.149.30.237                                         |
| DNS 名                            | -                                                      |
| 関連付け先                         | app-gw                                                 |
| 仮想マシン                         | -                                                      |
| ドメイン名ラベルのスコープ        | -                                                      |
| ルーティングの優先順位            | Microsoft ネットワーク                                 |




### 2. Application Gatewayの作成

#### 基本情報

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

#### 
バックエンド プール










### 3. クライアント証明書を使った相互認証
2.1. CA証明書 作成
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

2.2. クライアント証明書 作成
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



