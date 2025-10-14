## サンプルシステム構築

以下のタスクの手順を作成

### Reactivo

* openapi-generator導入
* Jenkins導入
* JUnit+Spockテストランナー導入

### Asturias

#### ASTERIA

* ASTERIA Warp導入
* ASTERIA Developer導入
* Workflowサンプル作成
* コンポーネントサンプル作成
* デプロイスクリプトサンプル作成

### Lambda

* Function構築
* 単体テスト構築
* 自動デプロイ構築

### SQS

* Queue構築
* Trigger動作確認
* Queue PUT サンプルプログラム作成

## 共通機能開発タスク

以下のサンプルおよび設計標準を作成

複数開発が必要なもの＝設計標準が必要なものであり、
対象に☆を付ける

### IFRequestAccepter

* Swagger Specification(SFのモック)
* IFRequestAccepter(Java Function)

### Fetcher

* ☆Swagger Specifications(SFのモック)
* ☆Fetcher(Java Function)
* ☆ResponseSplitter(Java Template)
* ☆Test Class(Spock Groovy)

### History Composition

* History Composition(Java Class)
* Test Class(Spock Groovy)

### InfoTypeCreater

* ☆InfoTypeCreater(Java Class)
* ☆Test Class(Spock Groovy)

### Constructor

* ☆Workflow Configuration(ASTERIA)
* ☆Test Script(Spock Groovy)

### Distributer

* ☆Distributer(Single Executable Java)
* ☆Test Class(Spock)

### Sender

* ☆Sender(Java Function)
* ☆Test Class(Spock Groovy)

### HULFT

* ☆HULFT Configuration

### Subscriber

* ☆Subscriber(Java Function)
* ☆Test Class
