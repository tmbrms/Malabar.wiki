### 前提. Reactivo仮想マシンにSSH接続でログインできていること

Gradleでプラグインを使用する場合、1. Node.jsと2. Openapi Generator CLI の個別インストールは不要では？

### 1. Node.js 
#### 1.1. インストール（AlmaLinux 9）
* 参考サイト (ここでは手順①で実施)  
[手順①](https://qiita.com/daichi_pd/items/2c83423cb387dc87df36)  
[手順②](https://mseeeen.msen.jp/install-nodejs-16-in-almalinux-8/)

* デフォルトのNode.jsとnpmのパッケージを確認 (一応確認した)

```bash
sudo dnf list nodejs npm  # Node.jsとnpmの利用可能なパッケージを確認
```

* 利用可能なモジュールストリームの確認  
```bash
sudo dnf module list nodejs  # 利用可能なNode.jsモジュールストリームを確認
```

* 最新モジュールの有効化（ここでは22）

```bash
sudo dnf module -y enable nodejs:22  # Node.js 22 モジュールを有効化
```

* Node.jsとnpmのインストール  

```bash
sudo dnf install nodejs npm -y  # Node.jsとnpmをインストール
```

インストールされる主なパッケージ：
- nodejs-22.19.0
- npm-10.9.3
- nodejs-libs
- nodejs-docs
- nodejs-full-i18n

* インストール確認  
```bash
node -v  # Node.jsのバージョンを確認
npm -v   # npmのバージョンを確認
```

出力例：
```text
v22.19.0
10.9.3
```

### 2. Openapi Generator CLI 
#### 2.1. インストール
* 参考サイト  
[公式](https://openapi-generator.tech/docs/installation/)

#### 2.1. OpenAPI Generator CLI のインストール  
```bash
sudo npm install -g @openapitools/openapi-generator-cli  # OpenAPI Generator CLI をインストール
```

インストール後の出力例：

```text
added 173 packages in 3s
47 packages are looking for funding
```

#### 2.2. 動作確認 (バージョン取得)
* sudo の次に、npxを記載しないとコマンドが動作しない
```bash
sudo npx @openapitools/openapi-generator-cli version  # OpenAPI Generator CLI のバージョン確認
```

出力例：

```text
Download 7.14.0 ...
Downloaded 7.14.0 
7.14.0 #2回目以降のバージョン確認はこの行のみ出力される
```

### 3. Gradle
#### 3.1. Gradle インストール （dnfコマンドで実行できなかったため、ZIPアーカイブ使用）
* 参考サイト  
[手順](https://ja.unixlinux.online/zh/1007017157.html)

* ダウンロード
```bash
wget https://services.gradle.org/distributions/gradle-9.1.0-bin.zip  # Gradle 9.1.0 のZIPファイルをダウンロード
```

* 展開 ※ unzipコマンドが見つからない場合は、` sudo dnf install unzip`でインストールする
```bash
sudo unzip -d /opt/gradle gradle-9.1.0-bin.zip  # ZIPファイルを /opt/gradle に展開
```

* 環境変数
```bash
sudo vi /etc/profile.d/gradle.sh  # 環境変数設定ファイルを作成・編集
```

設定内容（ファイル内に以下を記述）：
```bash
export GRADLE_HOME=/opt/gradle/gradle-9.1.0  # Gradleのインストールパスを指定
export PATH=${GRADLE_HOME}/bin:${PATH}       # PATHにGradleのbinディレクトリを追加
```

* 環境変数の反映 ※ `sudo source` は使用できないため、通常ユーザーで `source` を実行
```bash
sudo chmod +x /etc/profile.d/gradle.sh  # スクリプトに実行権限を付与
source /etc/profile.d/gradle.sh  # 環境変数を反映
```  

* 動作確認(バージョン確認)
```bash
gradle -v  # Gradleのバージョンを確認
```

出力例：

```text
Welcome to Gradle 9.1.0!

Here are the highlights of this release:
 - Full Java 25 support
 - Native task graph visualization
 - Enhanced console output

Gradle 9.1.0
Build time:    2025-09-18 13:05:56 UTC
Kotlin:        2.2.0
Groovy:        4.0.28
Ant:           Apache Ant(TM) version 1.10.15
Launcher JVM:  21.0.8 (Microsoft 21.0.8+9-LTS)
OS:            Linux 5.14.0-570.44.1.el9_6.x86_64 amd64
```

### 4. APIサーバー作成
#### 4.1. 作成準備 
* 作業ディレクトリでプロジェクト作成 ([<ローカル検証時の> 3.2.を参照)

```bash 
mkdir openapi-generator/one-api-kotlin
cd openapi-generator/one-api-kotlin
gradle init # プロジェクト作成
```
* gradle init オプション

| 項目名                         | 選択した値                     |
|------------------------------|------------------------------|
| ビルドタイプ                  | Application                 |
| 実装言語                      | Java                        |
| ターゲットJavaバージョン      | 21                          |
| プロジェクト名                | openapi-java-sample（デフォルト） |
| アプリケーション構成          | Single application project  |
| ビルドスクリプトDSL           | Kotlin                      |
| テストフレームワーク          | JUnit Jupiter（デフォルト） |
* [参考サイト](https://qiita.com/ykdevs/items/5bcd5140e863c8fefb45)


* specs/petstore-v0.0.yamlを作成する ([<ローカル検証時の> 3.2.を参照)


* "app/build.gradle.ktl"を修正 ([<ローカル検証時の> 3.2.を参照)

#### 4.2. APIクライアントの作成
* [<ローカル検証時の> 3.3.](https://github.com/tmbrms/Malabar/wiki/openapi%E2%80%90generator%E5%B0%8E%E5%85%A5-@Reactivo#33-%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D)記載のコマンド(ビルドまで)を順に実施

* 8080ポートは予約済みなので、以下のようにポートを指定するとうまく起動する
```bash
./gradlew bootRun --args='--server.port=8081' # 8081を指定した
```

```bash
> Task :app:bootRun
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v3.5.5)
```
* swagger uiで[POST]`/v1/pet`を実行 (Request bodyは以下の通り)
```json
{
  "id": 1,
  "category": {
    "id": 0,
    "name": "dog"
  },
  "name": "dogtest",
  "photoUrls": [
    "string"
  ],
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "status": "available"
}
```

### 5. Fetcher作成
* 前提  
 * vscodeを使用する (Azure Portalからコードデプロイができなかったため)
 * vscodeの拡張機能「[Azure Functions](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions)」をインストールしておくこと 
 * python 3.11で作成
 * [参考サイト](https://learn.microsoft.com/ja-jp/azure/azure-functions/functions-develop-vs-code?tabs=node-v4%2Cpython-v2%2Cisolated-process%2Cquick-create&pivots=programming-language-python)

5.1. ローカルVSCode上にプロジェクトを作成
* コマンドパレットで「Azure Functions: Create New Project...」を実行して以下を入力 → テンプレートプロジェクトが生成される

| 項目名                         | 選択した値                     |
|------------------------------|------------------------------|
| フォルダパス                | func_fetcher_pet_test                 |
| 実装言語                      | Python                        |
| テンプレート                      | HTTP trigger                   |
| ハンドラーメソッド名                      | httptrigger                   |
| 認証レベル                      | FUNCTION                   |

* 依存関係の設定 (requirements.txt)
外部からインポートするモジュールを記載しない場合、Azure関数が関数アプリと認識されない
```txt
# Azure関係
azure-functions==1.16.0
azure.identity==1.25.0
azure.storage.queue==12.13.0

# その他
requests
```
* 「function_app.py」に以下のソースコードを作成する

```python
import azure.functions as func
import logging
import requests
import os,json
from azure.identity import DefaultAzureCredential
from azure.storage.queue import QueueClient

app = func.FunctionApp(http_auth_level=func.AuthLevel.FUNCTION)

@app.route(route="httptrigger")
def httptrigger(req: func.HttpRequest) -> func.HttpResponse:
    logging.info('Python HTTP trigger function processed a request.')

    # URL取得
    logging.info("URL取得")
    url = os.environ.get("MOCK_API_URL")
    if not url:
        logging.error("MOCK_API_URL is not set in environment variables.")
        return func.HttpResponse("Server configuration error.", status_code=400)
    logging.info("URL取得に成功")
    try:
        # リクエストボディを取得
        logging.info("リクエストボディを取得")
        payload = req.get_json()
        logging.info("ペイロード取得に成功")
        # getbyID用にデータ加工
        pet_id = payload["petId"] 
        url =f"{url}/{pet_id}"
    except ValueError:
        logging.error("Invalid JSON in request body.")
        return func.HttpResponse("Invalid JSON payload.", status_code=400)

    # ヘッダー設定
    logging.info("ヘッダーを取得")
    header_value = os.environ.get("HEADER_VALUE")
    if not header_value:
        logging.error("HEADER_VALUE is not set in environment variables.")
        return func.HttpResponse("Server configuration error.", status_code=400)
    else:
        logging.info("ヘッダー取得に成功")
        headers = {
        "Content-Type": header_value
        }

    try:
        # 外部APIにGETリクエスト送信
        response = requests.get(url)
        response.raise_for_status()
    except requests.exceptions.RequestException as e:
        logging.error(f"Request failed: {e}")
        return func.HttpResponse("Failed to send data to external API.", status_code=502)

    # キュー
    try:
        # キュー名・キューURLの取得
        queue_name = os.environ.get("QUEUE_NAME")
        queue_url =  os.environ.get("QUEUE_URL")

        # 認証情報を取得
        default_credential = DefaultAzureCredential()

        # キュークライアントの作成
        queue_client = QueueClient(queue_url, queue_name=queue_name ,credential=default_credential)

        # キュー挿入
        queue_client.send_message("First message")
        queue_client.send_message(response.json())
        queue_client.send_message("Message ended")
        logging.info("キューに格納成功")

    except Exception as e:
        logging.error(f"Creating Que failed{e}")
        return func.HttpResponse("Failed to insert data to Queue.", status_code=400)

    # キューを閲覧
    try:
        # 取得数
        max_messages = int(os.environ.get("MAX_MESSAGES"))

        # 指定したメッセージを元にキューを取得
        peeked_messages = queue_client.peek_messages(max_messages=max_messages)

        # キューを出力
        logging.info("キュー出力開始(指定した数のみ)")
        for peeked_message in peeked_messages:
            logging.info(peeked_message.content)


    except Exception as e:
        logging.info("キューメッセージに取得失敗")
        return func.HttpResponse("Failed to extract data from queue", status_code=400)
    
    # 関数実行終了
    logging.info("Fetch関数の実行終了")
    return func.HttpResponse(
        json.dumps({
        "status_code": 200,
    }),
    mimetype=header_value,
    status_code=200)
```

5.2. 関数の作成

* コマンドパレットで「Azure Functions: Create Function App in Azure...」を実行して以下を入力

| 項目名                         | 選択した値                     |
|------------------------------|------------------------------|
| サブスクリプション               | 従量課金                 |
| 関数名                      | func-fetcher-test-001                     |
| 地域                     | Japan East                     |
| ランタイム                      | python 3.11                   |
| リソース認証                     | Secrets                    |

5.3. コードデプロイ
* コマンドパレットで「Deploy to Azure ...」を実行して以下を入力
* 実行前にコードデプロイ先のAzure関数の状態を「実行」にしないとデプロイに失敗する

| 項目名                         | 選択した値                     |
|------------------------------|------------------------------|
| サブスクリプション               | 従量課金                 |
| 関数名                      | func-fetcher-test-001     |                

5.4. 環境変数の設定

| 項目名                         | 値                     |
|------------------------------|------------------------------|
| HEADER_VALUE                 | application/json               |
| MAX_MESSAGES                      | 3                   |
| MOCK_API_URL     | http://<Reactivo VMパブリックIP>/v1/pet  |
| QUEUE_NAME              | sbq-pet-test |
| QUEUE_URL         | https://malabarsa.queue.core.windows.net |

5.5. Managed IDの作成
* 「設定」メニューの「ID」にて、「オフ」→「オン」に切り替える

### 6. Que作成
#### 6.1. ストレージアカウントの作成  

* Blob service

| 項目名 | 状態 |
|------|-------------|
| 階層型名前空間 | 無効 |
| 既定のアクセス層 | Hot |
| BLOB 匿名アクセス | 無効 |
| BLOB の論理的な削除 | 無効 |
| コンテナーの論理的な削除 | 無効 |
| バージョン管理 | 無効 |
| 変更フィード | 無効 |
| NFS v3 | 無効 |
| クロステナント レプリケーションを許可する | 無効 |
| ストレージ タスクの割り当て | なし |


* File サービス

| 項目名 | 状態 |
|----------------|------|
| 大きなファイルの共有 | 有効 | 
| ID ベースのアクセス | 未構成 |
| 既定の共有レベルのアクセス許可 | 無効 |
| 論理的な削除 | 有効 (7 日) |

*  Queue サービス

| 項目名 | 状態 |
|----------------|------|
| CMK サポート | 無効 |


* Table service

| 項目名 | 状態 |
|----------------|------|
| CMK サポート | 無効 |


* セキュリティ

| 項目名 | 状態 | 
|----------------|------|
| REST API 操作の安全な転送を必須にする | 有効 | 
| ストレージ アカウント キーへのアクセス | 有効|
| TLS の最小バージョン | バージョン 1.0 |
| インフラストラクチャ暗号化 | 無効 |


* ネットワーク

| 項目名 | 状態 |
|----------------|------|
| パブリック ネットワーク アクセス | 有効 |
| プライベート エンドポイント接続 | 0 |
| ネットワーク ルーティング | Microsoft ネットワーク ルーティング |
| エンドポイントの種類 | Standard |


6.2. キューの作成
* 「データストレージ」メニューから「キュー」をクリックする
* 「sbq-pet-test」を作成する

6.3. IAMロールの付与
* ロールを割り当てないと、キューのクライアントを作れない。[参考サイト](https://learn.microsoft.com/en-us/azure/storage/queues/assign-azure-role-data-access?tabs=portal)
* IAM制御で以下のリソースにロールを付与 (リソースにはマネージドIDを使う)

| リソース名 | ロール |
|----------------|------|
| func-fetcher-test-001 | ストレージ キュー データ共同作成者 |

### 7. Fetcher実行

7.1. 実行準備
* クロスオリジン リソース共有 (CORS)  
Azure Portalで関数「 func-fetcher-test-001」へ移動  
許可される元のドメインに、「https://portal.azure.com」を追加

7.2. 実行
* Azure Portalで関数「func-fetcher-test-001」へ移動  
* 「httptrigger」を押下して「テスト/実行」をクリック
* 以下のリクエストを入力して、「実行」をクリック  

| 項目名                         | 値                     |
|------------------------------|------------------------------|
| HTTP メソッド             | POST            |
|             キー       |    _master(ホストキー)                |
|  本文 | {"PetId":1}  |

* トラブルシューティング

| エラーコード | 内容 | 対応方法 |
|----------------|------|------|
| 500 | 内部サーバーエラー | ソースコードが不正 |
| 502 | ゲートアクセスエラー | APIリクエスト先のIPアドレスが不正・VM停止している |

### 8. 残課題の検討
#### 8.1. マルチAPIの運用  
[運用案](https://github.com/tmbrms/Malabar/issues/1?issue=tmbrms%7CMalabar%7C13)

#### 8.2. SF API 処理ロジックの実現
* 処理ロジックの実装方針
* 異常系の検討

＜ローカルPoC時のメモ＞  
【Maven環境】
### 1. openapi-generator-cliインストール ( 7.14.0 )
* 参考サイト  
[公式ガイド](https://github.com/OpenAPITools/openapi-generator)

#### 事前準備
* Maven  
Apache Maven 3.9.11 
※MavenはPOMファイルを使ってJavaプロジェクトを管理するツール [インストール手順](https://zenn.dev/caunus/books/apache-maven-introduction/viewer/what-is-maven)

* Node.js(npm)  v22.18.0 (10.9.3)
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
  
【Gradle環境】
#### 事前準備
* gradle 9.0.0  
[Windows 11でのインストール](https://qiita.com/kaminanoaniki/items/8d3ea86c3e7bc8d5ecaa)  

### 2. openapi-generator-cli によるAPIクライアントの作成
* 参考サイト  
[Gradleを使ってAPIクライアントを生成](https://github.com/OpenAPITools/openapi-generator/tree/master/modules/openapi-generator-gradle-plugin)


#### 2.1.  openapi-generator-cliをインストールする
*【Maven編】1.1.を実施

#### 2.2. APIクラス作成の準備
* プロジェクト作成
```shell
mkdir openapi-java-sample
cd openapi-java-sample
gradle init
```  
* gradle init オプション

| 項目名                         | 選択した値                     |
|------------------------------|------------------------------|
| ビルドタイプ                  | Application                 |
| 実装言語                      | Java                        |
| ターゲットJavaバージョン      | 24                          |
| プロジェクト名                | openapi-java-sample（デフォルト） |
| アプリケーション構成          | Single application project  |
| ビルドスクリプトDSL           | Kotlin                      |
| テストフレームワーク          | JUnit Jupiter（デフォルト） |
* [参考サイト](https://qiita.com/ykdevs/items/5bcd5140e863c8fefb45)

* API定義ファイルの作成
　ルート/specs/petstore-v0.0.yamlを作成する 

```yaml
openapi: 3.0.0
servers:
  - url: 'http://petstore.swagger.io/v2'
info:
  description: >-
    This is a sample server Petstore server.
  version: 1.0.0
  title: OpenAPI Petstore
  license:
    name: Apache-2.0
    url: 'https://www.apache.org/licenses/LICENSE-2.0.html'
tags:
  - name: pet
    description: Everything about your Pets
paths:
  /pet:
    post:
      tags:
        - pet
      summary: Add a new pet to the store
      description: ''
      operationId: addPet
      responses:
        '200':
          description: successful operation
          content:
            application/xml:
              schema:
                $ref: '#/components/schemas/Pet'
            application/json:
              schema:
                $ref: '#/components/schemas/Pet'
        '400':
          description: Bad Request - Invalid input
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '401':
          description: Unauthorized - Authentication required
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '403':
          description: Forbidden - Access denied
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '405':
          description: Method Not Allowed
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'

      security:
        - petstore_auth:
            - 'write:pets'
            - 'read:pets'
      requestBody:
        $ref: '#/components/requestBodies/Pet'
    put:
      tags:
        - pet
      summary: Update an existing pet
      description: ''
      operationId: updatePet
      externalDocs:
        url: 'http://petstore.swagger.io/v2/doc/updatePet'
        description: 'API documentation for the updatePet operation'
      responses:
        '200':
          description: successful operation
          content:
            application/xml:
              schema:
                $ref: '#/components/schemas/Pet'
            application/json:
              schema:
                $ref: '#/components/schemas/Pet'
        '400':
          description: Invalid ID supplied
        '404':
          description: Pet not found
        '405':
          description: Validation exception
      security:
        - petstore_auth:
            - 'write:pets'
            - 'read:pets'
      requestBody:
        $ref: '#/components/requestBodies/Pet'
  /pet/findByTags:
    get:
      tags:
        - pet
      summary: Finds Pets by tags
      description: >-
        Multiple tags can be provided with comma separated strings. Use tag1,
        tag2, tag3 for testing.
      operationId: findPetsByTags
      parameters:
        - name: tags
          in: query
          description: Tags to filter by
          required: true
          style: form
          explode: false
          schema:
            type: array
            items:
              type: string
      responses:
        '200':
          description: successful operation
          content:
            application/xml:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Pet'
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Pet'
        '400':
          description: Invalid tag value
      security:
        - petstore_auth:
            - 'read:pets'
  '/pet/{petId}':
    get:
      tags:
        - pet
      summary: Find pet by ID
      description: Returns a single pet
      operationId: getPetById
      parameters:
        - name: petId
          in: path
          description: ID of pet to return
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: successful operation
          content:
            application/xml:
              schema:
                $ref: '#/components/schemas/Pet'
            application/json:
              schema:
                $ref: '#/components/schemas/Pet'
        '400':
          description: Invalid ID supplied
        '404':
          description: Pet not found
      security:
        - api_key: []
    post:
      tags:
        - pet
      summary: Updates a pet in the store with form data
      description: ''
      operationId: updatePetWithForm
      parameters:
        - name: petId
          in: path
          description: ID of pet that needs to be updated
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '405':
          description: Invalid input
      security:
        - petstore_auth:
            - 'write:pets'
            - 'read:pets'
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  description: Updated name of the pet
                  type: string
                status:
                  description: Updated status of the pet
                  type: string
    delete:
      tags:
        - pet
      summary: Deletes a pet
      description: ''
      operationId: deletePet
      parameters:
        - name: api_key
          in: header
          required: false
          schema:
            type: string
        - name: petId
          in: path
          description: Pet id to delete
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '400':
          description: Invalid pet value
      security:
        - petstore_auth:
            - 'write:pets'
            - 'read:pets'
externalDocs:
  description: Find out more about Swagger
  url: 'http://swagger.io'
components:
  requestBodies:
    Pet:
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Pet'
        application/xml:
          schema:
            $ref: '#/components/schemas/Pet'
      description: Pet object that needs to be added to the store
      required: true
  securitySchemes:
    petstore_auth:
      type: oauth2
      flows:
        implicit:
          authorizationUrl: 'http://petstore.swagger.io/api/oauth/dialog'
          scopes:
            'write:pets': modify pets in your account
            'read:pets': read your pets
    api_key:
      type: apiKey
      name: api_key
      in: header
  schemas:
    Category:
      title: Pet category
      description: A category for a pet
      type: object
      properties:
        id:
          type: integer
          format: int64
        name:
          type: string
          pattern: '^[a-zA-Z0-9]+[a-zA-Z0-9\.\-_]*[a-zA-Z0-9]+$'
      xml:
        name: Category
    Tag:
      title: Pet Tag
      description: A tag for a pet
      type: object
      properties:
        id:
          type: integer
          format: int64
        name:
          type: string
      xml:
        name: Tag
    Pet:
      title: a Pet
      description: A pet for sale in the pet store
      type: object
      required:
        - name
        - id
      properties:
        id:
          type: integer
          format: int64

        category:
          $ref: '#/components/schemas/Category'
        name:
          type: string
          minLength: 1
          example: doggie
        photoUrls:
          type: array
          xml:
            name: photoUrl
            wrapped: true
          items:
            type: string
        tags:
          type: array
          xml:
            name: tag
            wrapped: true
          items:
            $ref: '#/components/schemas/Tag'
        status:
          type: string
          description: pet status in the store
          enum:
            - available
            - pending
            - sold
      xml:
        name: Pet
    ApiResponse:
      title: An uploaded response
      description: Describes the result of uploading an image resource
      type: object
      properties:
        code:
          type: integer
          format: int32
        type:
          type: string
        message:
          type: string
    ErrorResponse:
      title: Error
      description: Error
      type: object
      properties:
        errorCode:
          type: integer
          format: int64
        message:
          type: string
        timestamp:
          type: string
          format: date-time
}
```
* ビルドファイルを編集
　ルート/app/build.gradle.ktsを以下のように編集
```kts
/*
 * This file was generated by the Gradle 'init' task.
 *
 * This generated file contains a sample Java application project to get you started.
 * For more details on building Java & JVM projects, please refer to https://docs.gradle.org/9.0.0/userguide/building_java_projects.html in the Gradle documentation.
 */

plugins {
    // Apply the application plugin to add support for building a CLI application in Java.
    application
    id ("org.openapi.generator") version "7.14.0"
    id("base") 

}

repositories {
    // Use Maven Central for resolving dependencies.
    mavenCentral()
}

dependencies {
    // Use JUnit Jupiter for testing.
    testImplementation(libs.junit.jupiter)

    testRuntimeOnly("org.junit.platform:junit-platform-launcher")

    // This dependency is used by the application.
    implementation(libs.guava)
}

// Apply a specific Java toolchain to ease working on different environments.
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(24)
    }
}

application {
    // Define the main class for the application.
    mainClass = "org.example.App"
}

tasks.named<Test>("test") {
    // Use JUnit Platform for unit tests.
    useJUnitPlatform()
}

openApiGenerate {
    generatorName.set("java")
    inputSpec.set("$rootDir/specs/petstore-v0.0.yaml")
    outputDir.set("$buildDir/generated")
    apiPackage.set("org.openapi.example.api")
    invokerPackage.set("org.openapi.example.invoker")
    modelPackage.set("org.openapi.example.model")
    configOptions.put("dateLibrary", "java8")
}

```


* [参考サイト](https://qiita.com/Kohei_2424/items/dd45ffad84cc2ada1376)

2.3. APIコードの生成
* ビルド (実行前に1.2.で触ったファイルを保存しないとビルドに失敗する)
```shell
./gradlew openApiGenerate
```
* 成功時の出力
```text
BUILD SUCCESSFUL in 4s
1 actionable task: 1 executed
Configuration cache entry reused.
```

* 成功時はルート\app\build\generated\src\main\java\org\openapi\example\apiにAPIコードが生成される

* 失敗時はクリーンする
```shell
./gradlew clean
```

2.4. 動作確認
* build.gradle.ktsに以下を追記する。
```kts
sourceSets {
    main {
        java {
            srcDir("$buildDir/generated/src/main/java")
        }
    }
}
```
```kts
dependencies {
    // OpenAPI Generatorが使用するライブラリ ← 追加する 
    implementation("com.google.code.gson:gson:2.10.1")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
    implementation("com.squareup.okio:okio:3.9.0")
    implementation("io.gsonfire:gson-fire:1.8.5")

    // javax.annotation のサポート ← 追加する 
    implementation("javax.annotation:javax.annotation-api:1.3.2")
    implementation ("com.google.code.findbugs:jsr305:3.0.2")

    // その他の既存の依存関係
    implementation(libs.guava)
    testImplementation(libs.junit.jupiter)
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}
```
* "ルート\app\src\main\java\org\example\App.java"を実行
* App.javaのソースコード

```java
package org.example;

import org.openapi.example.api.PetApi;
import org.openapi.example.model.Pet;
import org.openapi.example.invoker.ApiClient;

public class App {
    public static void main(String[] args) {
        ApiClient client = new ApiClient();
        client.setBasePath("https://petstore3.swagger.io/api/v3");

        PetApi api = new PetApi(client);

        try {
            Pet pet = api.getPetById(1L);
            System.out.println("Pet name: " + pet.getName());
        } catch (Exception e) {
            System.err.println("API呼び出しに失敗しました: " + e.getMessage());
        }
    }
}
```

* 実行結果
```text
Pet name: Toqui
```

### 3. openapi-generator-cli によるAPIクライアントの作成
#### 事前準備
* gradle 9.0.0  
[Windows 11でのインストール](https://qiita.com/kaminanoaniki/items/8d3ea86c3e7bc8d5ecaa)  

#### 参考サイト  
[Gradleを使ってAPIクライアントを生成](https://github.com/OpenAPITools/openapi-generator/tree/master/modules/openapi-generator-gradle-plugin)

#### 3.1.  openapi-generator-cliをインストール＆Gradle初期化
*【Maven編】1.1.と【Gradle編】2.2.を実施

#### 3.2. APIクライアントコードの作成
* build.gradle.ktlを以下のように修正する。

```
/*
 * This file was generated by the Gradle 'init' task.
 *
 * This generated file contains a sample Java application project to get you started.
 * For more details on building Java & JVM projects, please refer to https://docs.gradle.org/9.0.0/userguide/building_java_projects.html in the Gradle documentation.
 */

plugins {
    // Apply the application plugin to add support for building a CLI application in Java.
    id ("org.openapi.generator") version "7.14.0"
    id("org.springframework.boot") version "3.5.5"
    id("io.spring.dependency-management") version "1.1.4"
    id ("base") 
}

repositories {
    // Use Maven Central for resolving dependencies.
    mavenCentral()
}

dependencies {
    // OpenAPI Generatorが使用するライブラリ
    implementation("com.google.code.gson:gson:2.10.1")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
    implementation("com.squareup.okio:okio:3.9.0")
    implementation("io.gsonfire:gson-fire:1.8.5")
    implementation("org.apache.oltu.oauth2:org.apache.oltu.oauth2.client:1.0.2")

// spring　//追加
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    implementation("org.springdoc:springdoc-openapi-starter-webmvc-ui:2.5.0")
    implementation("org.openapitools:jackson-databind-nullable:0.2.4")

    // javax.annotation のサポート
    implementation("javax.annotation:javax.annotation-api:1.3.2")
    implementation ("com.google.code.findbugs:jsr305:3.0.2")

    // その他の既存の依存関係
    implementation(libs.guava)
    testImplementation(libs.junit.jupiter)
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}


// Apply a specific Java toolchain to ease working on different environments.
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(24)
    }
}

tasks.named<Test>("test") {
    useJUnitPlatform()
}

openApiGenerate {
    generatorName.set("spring")
    inputSpec.set("$rootDir/specs/petstore-v0.0.yaml")
    outputDir.set("$buildDir/generated")
    apiPackage.set("org.openapi.example.api")
    invokerPackage.set("org.openapi.example.invoker")
    modelPackage.set("org.openapi.example.model")
    configOptions.put("dateLibrary", "java8")
    configOptions.put("useSpringBoot3", "true") // Spring Boot 3対応
}

sourceSets {
    main {
        java {
            srcDir("$buildDir/generated/src/main/java")
        }
    }
}
```

* Controller 修正(ルート\app\build\generated\src\main\java\org\openapi\example\api\PetApiController.java)

```
package org.openapi.example.api;

import org.openapi.example.model.ErrorResponse;
import org.openapi.example.model.Pet;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.context.request.NativeWebRequest;

import jakarta.validation.Valid;
import jakarta.annotation.Generated;

import java.time.LocalDateTime;
import java.util.List;
import java.util.Optional;

// ロガー
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;


@Generated(value = "org.openapitools.codegen.languages.SpringCodegen", date = "2025-09-24T13:03:30.964932400+09:00[Asia/Tokyo]", comments = "Generator version: 7.14.0")
@RestController
@RequestMapping(
    value = "${openapi.openAPIPetstore.base-path:/v1}"
)

public class PetApiController implements PetApi {

    private final NativeWebRequest request;
    private static final Logger logger = LoggerFactory.getLogger(PetApiController.class);

    @Autowired
    public PetApiController(NativeWebRequest request) {
        this.request = request;
    }

    @Override
    public Optional<NativeWebRequest> getRequest() {
        return Optional.ofNullable(request);
    }

    // 返却ロジックの追加
    @Override
    public ResponseEntity<Pet> addPet(@RequestBody @Valid Pet pet) {
        try{           
            // 正常系返却
            return ResponseEntity
                .ok()
                .contentType(MediaType.APPLICATION_JSON)
                .body(pet);
        }catch(Exception e){
            // 例外発生時
            logger.error("例外発生", e);
            return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .contentType(MediaType.APPLICATION_JSON)
                .body(pet);
        }
    }

    
    @Override
    public ResponseEntity<Pet> getPetById(@PathVariable("petId") Long petId) {
        // テスト用のPedID定義
        final int testPedId = 1;

        try{
            // テスト用のペットIDと一致しない場合は、400を返却する
            if (petId != testPedId) {
                logger.error("入力されたPetIDと一致していません。");
                
                // return ResponseEntity                
                //     .status(HttpStatus.BAD_REQUEST)
                //     .contentType(MediaType.APPLICATION_JSON)
                //     .body("Pet ID Not Found ");
            }

            // 正常系
            Pet pet = new Pet();
            pet.setId(petId);
            pet.setName("MockPet");
            return ResponseEntity
                    .ok()
                    .contentType(MediaType.APPLICATION_JSON)
                    .body(pet); 
        }catch(Exception e){
            logger.error("例外発生");
            Pet pet = new Pet();
            return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .contentType(MediaType.APPLICATION_JSON)
                .body(pet);
                
        }
    }
}
```

#### 3.3. 動作確認
* コード生成
```shell
./gradlew openApiGenerate
```

* ビルド
```shell
./gradlew build
```

* run
```shell
./gradlew bootRun
```

* 出力結果
```text
> Task :app:bootRun

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v3.5.5)

```

* URLにアクセス
```
http://localhost:8080 
```





