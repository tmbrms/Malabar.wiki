＜ローカルPoC時のメモ＞
【Maven環境】
### 1. openapi-generator-cliインストール
* 参考サイト  
(公式ガイド)[https://github.com/OpenAPITools/openapi-generator]

#### 事前準備
* Maven  
Apache Maven 3.9.11 
※MavenはPOMファイルを使ってJavaプロジェクトを管理するツール ([Mavenについて](https://zenn.dev/caunus/books/apache-maven-introduction/viewer/what-is-maven))

* Node.js(npm)  
[インストール手順](https://qiita.com/daichi_pd/items/2c83423cb387dc87df36)

#### 1.1.  openapi-generator-cliをインストールする
* インストールコマンド
```bash
npm install @openapitools/openapi-generator-cli -g #npmを使ってOpenAPIインストール
openapi-generator-cli version #バージョン確認 (初回ダウンロード時は7.14.0)
```

* バージョンの切り替えもできる (先頭にnpxをつけないと動かない時もある)
```bash
openapi-generator-cli version-manager list
```
* バージョン切り替え出力結果 (出力結果の中からバージョンを選択してnext actionを指定)
```bash
> ☒  2025-06-25  7.14.0       yes        7.14.0 stable latest
  ☐  2025-04-27  7.13.0       no         7.13.0 stable
  ☐  2025-02-28  7.12.0       no         7.12.0 stable
  ☐  2025-01-20  7.11.0       no         7.11.0 stable
  ☐  2024-11-18  7.10.0       no         7.10.0 stable
  ☐  2024-10-08  7.9.0        no         7.9.0 stable
　…
```
```bash
　? The following releases are available: 7.15.0
　? Whats next?　(use, download, exitから選択)
```
  useを選択すると、指定したバージョンをダウンロードしてアクティブにできる

#### 1.2. 初期設定
```bash
git clone https://github.com/openapitools/openapi-generator
cd openapi-generator
./mvnw clean package
```

#### 1.3. 動作検証
* Javaクライアントコードの生成
```bash
java -jar modules/openapi-generator-cli/target/openapi-generator-cli.jar generate \
  -i https://raw.githubusercontent.com/openapitools/openapi-generator/master/modules/openapi-generator/src/test/resources/3_0/petstore.yaml \
  -g java \
  -t modules/openapi-generator/src/main/resources/Java \
  --additional-properties artifactId=petstore-okhttp-gson,hideGenerationTimestamp=true \
  -o samples/client/petstore/java/okhttp-gson
```
* オプション一覧  

| オプション                 | 説明                                                                                                                           |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| `-i`                       | 入力ファイル（OpenAPI仕様書）を指定します。URL またはローカルファイルパスが使用できます。例：Petstore の YAML               |
| `-g`                       | 生成するコードの言語を指定します。ここでは Java クライアントコードを生成します。                                               |
| `-t`                       | 使用するテンプレートのパスを指定します。テンプレートをカスタマイズしたい場合に使用します。例：Java 用テンプレート。           |
| `--additional-properties` | 生成時の追加設定を指定します。複数のプロパティをカンマ区切りで指定できます。例：`artifactId=petstore-okhttp-gson,hideGenerationTimestamp=true` |
| `-o`                       | 出力先ディレクトリを指定します。生成されたコードがこのフォルダに保存されます。                                                 |

* 動作検証用のコードを作成 (samples/client/petstore/java/okhttp-gson/src/main/java/org/openapitools/client/Example.java)
```java
package org.openapitools.client;

import org.openapitools.client.api.PetApi;
import org.openapitools.client.model.Pet;
import org.openapitools.client.ApiClient;
import org.openapitools.client.Configuration;

public class Example {
    public static void main(String[] args) {
        // APIクライアントの初期化
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://petstore3.swagger.io/api/v3");

        PetApi apiInstance = new PetApi(defaultClient);

        try {
            Pet pet = apiInstance.getPetById(1L);
            System.out.println("Pet name: " + pet.getName());
        } catch (Exception e) {
            System.err.println("API call failed:");
            e.printStackTrace();
        }
    }
}
```

* ビルド
```bash
 mvn compile # コンパイル
 mvn package "-Dmaven.test.skip=true" #パッケージング(テストなし)
```  
"-Dmaven.test.skip=true"を指定するとテストとをスキップしてビルドできる。指定しないと失敗する。  
失敗原因としては、非推奨APIの使用やpluginの設定でエラーが出る(クライアント側への影響はないらしい←本当？)
失敗したときは、"mvn clean"を実施するとクリーニングできる

* 実行
```bash
java -cp "target/petstore-okhttp-gson-1.0.0.jar;target/lib/*" org.openapitools.client.Example
```  
powershellではtarget/petstore-okhttp-gson-1.0.0.jar:target/lib/* ではなく、"target/petstore-okhttp-gson-1.0.0.jar;target/lib/*"で動作する

* 結果
```text
Pet name: Pet1
```