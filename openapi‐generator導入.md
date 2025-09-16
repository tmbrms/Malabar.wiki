＜ローカルPoC時のメモ＞

事前準備
* Maven  
Apache Maven 3.9.11 
※MavenはPOMファイルを使ってJavaプロジェクトを管理するツール ([Mavenについて](https://zenn.dev/caunus/books/apache-maven-introduction/viewer/what-is-maven))

* Node.js(npm)  
[インストール手順](https://qiita.com/daichi_pd/items/2c83423cb387dc87df36)

openapi-generator-cliインストール
```bash
npm install @openapitools/openapi-generator-cli -g #npmを使ってOpenAPIインストール
openapi-generator-cli version #バージョン確認 (初回ダウンロード時は7.14.0)
```

以下でバージョンの切り替えもできる (先頭にnpxをつけないと動かない時もある)

```bash
openapi-generator-cli version-manager list
```
出力結果① (バージョンを選択してエンターで確定する)
```bash
> ☒  2025-06-25  7.14.0       yes        7.14.0 stable latest
  ☐  2025-04-27  7.13.0       no         7.13.0 stable
  ☐  2025-02-28  7.12.0       no         7.12.0 stable
  ☐  2025-01-20  7.11.0       no         7.11.0 stable
  ☐  2024-11-18  7.10.0       no         7.10.0 stable
  ☐  2024-10-08  7.9.0        no         7.9.0 stable
　…
```
出力結果② next actionを指定
```bash
　? The following releases are available: 7.15.0
　? Whats next?　(use, download, exitから選択)
```
useを選択すると、指定したバージョンをダウンロードしてアクティブにできる


```bash
git clone https://github.com/openapitools/openapi-generator
cd openapi-generator
./mvnw clean package
```
