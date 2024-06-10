# curlコマンドの基本
+ HTTPクライアントをCLIで実行できる
+ `$ curl {option} {HOST}`

## 参考
+ https://qiita.com/ryuichi1208/items/e4e1b27ff7d54a66dcd9
+ https://qiita.com/takayukioda/items/edf371b3566bea64d046
+ https://weblabo.oscasierra.net/curl-post/

```
# wgetはデフォルトでファイルに保存する
# `- O -`: ダウンロードしたファイルを標準出力に吐くオプション
$ wget {URL} - O - | tar xvf - -C /your/path/to/dir

# curlはデフォルトで標準出力に吐く
# tar xvfの`-`オプションは, 標準入力から受け取るオプション
# tar xvfの`-C`オプションは, 解凍先ディレクトリを指定するオプション
$ curl {URL} | tar xvf - -C /your/path/to/dir
```

# curlはデフォルトで標準出力に吐く
# tar xvfの`-`オプションは, 標準入力から受け取るオプション
# tar xvfの`-C`オプションは, 解凍先ディレクトリを指定するオプション
$ curl {URL} | tar xvf - -C /your/path/to/dir
"""


## リクエストヘッダ, レスポンスヘッダ, レスポンスボディ(Verpose)
+ `$ curl [-v|--verpose] {Host}`

## レスポンスヘッダのみ
+ `$ curl -I {Host}`

## レスポンスのヘッダとボディ(payload)
+ `$ curl -i {Host}`

## リクエストヘッダの付与
+ `$ curl -H "{Header}" {Host}`

## 終了ステータスのみを表示
+ `$ curl -s {Host} -o /dev/null -w '%{http_code}\n'`

## プログレスバーで進捗を表示
+ `$ curl -# {Host}`

## リダイレクトを有効にする
+ `$ curl -L {Host}`

## 進捗状況やエラーを出力しない(Verposeの逆)
+ `$ curl [-s|--silent] {Host}`

## 進捗状況はいらないけどエラーは出力したい
+ `$ curl -sS {Host}`

## SSL接続で証明書の提示をスキップ
+ `$ curl -k {Host}`

## リクエストヘッダにCookieを設定
+ `$ curl -b '{Key1}={Value1}; {Key2}={Value2}' {Host}`
+ `$ curl -b Cookie.txt {Host}`

## レスポンスヘッダのCookieを保存
+ `$ curl -c Cookie.txt {Host}`

## プロキシー経由でアクセス
+ `$ curl -x {ProxyHost}:{Port} --proxy-user {User}:{Password} {Target_Host}`

## ファイル出力

### ファイル名の指定
+ `$ curl {option} {Host} -o {File}`

### リクエスト先のパスの末尾名でダウンロード
+ `$ curl -O {Host}`
+ `# curl -O {Host1} -O {Host2}`

## メソッド指定
+ `$ curl -X [POST|PUT|DELETE|OPTIONS|HEADER] {Host}`

## POSTによるWebFormの送信(application/x-www-form-urlencoded)
+ `$ curl -X POST --data-urlencode --data[-d] '{Param1}={xxx}' --data[-d] '{Param2}={yyy}' {Host}`

## POSTによるFileの送信(multipart/form-data)
+ `$ curl -X POST -F {file_name}=@/your/path/to/file {Host}`

## POSTによるFile&文字列の送信(multipart/form-data)
+ `$ curl -X POST -F {class_name}="text" -F {file_name}=@/your/path/to/file {Host}`

## XML形式

### コマンドラインにXML文字列を埋め込む方式
```
& curl -X POST \
-H 'Accept: application/xml' \
-H 'Content-Type: application/xml' \
-d '<person><name>太郎</name><age>17</age></person>' \
{Host}
```

### XML文字列をファイルとして管理して指定する方式
```
& curl -X POST \
-H 'Accept: application/xml' \
-H 'Content-Type: application/xml' \
-d '@your/path/to/send.xml' \
{Host}
```

## JSON形式

### コマンドラインにJSON文字列を埋め込む方式
```
$ curl -X POST \
-H 'Accept: application/json' \
-H 'Content-Type: application/json' \
-d '{ "<param1>": "xxx", "<param2>": "yyy" }' \
{Host}
```

### JSON文字列をファイルとして管理して指定する方式
```
$ curl -X POST \
-H 'Accept: application/json' \
-H 'Content-Type: application/json' \
-d '@your/path/to/send.json' \
{Host}
```

### レスポンスボディ(JSON形式データ}を加工して標準出力
+ `$ curl -sS {Host} | jq .`

## ダウンロードを中断したとき再開する
+ `$ curl -C {Host}`

