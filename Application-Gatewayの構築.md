1. 自己証明書（秘密鍵付き）※ PowerShellを使用
* 参考サイト  
[自己署名公開証明書を作成してアプリケーションを認証する](https://learn.microsoft.com/ja-jp/entra/identity-platform/howto-create-self-signed-certificate#optional-export-your-public-certificate-with-its-private-key)

1.1. 証明書名の定義  
```powershell
$certname = "server_cert"  # 証明書名を定義
```

1.2. 自己証明書の作成  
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

1.3. パスワードの定義  
```powershell
$mypwd = ConvertTo-SecureString -String "<PFX用パスワード>" -Force -AsPlainText  # PFX用パスワードを定義
```

1.4. PFXファイルのエクスポート  
```powershell
Export-PfxCertificate -Cert $cert -FilePath "出力先のフォルダ\$certname.pfx" -Password $mypwd  # PFXファイルをエクスポート
```

出力例：

```text
出力先のパス\server_cert.pfx
サイズ: 約2.6KB
```
