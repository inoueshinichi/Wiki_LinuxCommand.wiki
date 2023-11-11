# curlコマンドの基本
+ HTTPクライアントをCLIで実行できる
+ `$ curl {option} {HOST}`

## リクエストヘッダ, レスポンスヘッダ, レスポンスボディ
+ `$ curl -v {Host}`

## レスポンスヘッダのみ
+ `$ curl -I {Host}`

## レスポンスのヘッダとボディ(payload)
+ `$ curl -i {Host}`

## プログレスバーで進捗を表示
+ `$ curl -# {Host}`

## リダイレクトを有効にする
+ `$ curl -L {Host}`

## SSL接続で証明書の提示をスキップ
+ `$ curl -k {Host}`

## リクエストヘッダにCookieを設定
+ `$ curl {option} -b '{Key1}={Value1}; {Key2}={
Value2}' {Host}`

## プロキシー経由でアクセス
+ `$ curl -x {ProxyHost}:{Port} --proxy-user {User}:{Password} {Target_Host}`

## ファイル出力

### ファイル名の指定
+ `$ curl {option} {Host} -o {File}`

### リクエスト先のパスの末尾名でファイル保存
+ `$ curl {option} {Host} -O`

## メソッド指定
+ `$ curl -X PUT {Host}`

## POSTフォーム送信
+ `$ curl -X POST -d {Param1}={xxx} -d {Param2}={yyy} {Host}`

## JSON形式

### リクエスト(リクエストボディにJSONデータを含める)
```
$ curl -X POST \
-H 'Content-Type:application/json' \
-d '{"<param1>": "xxx", "<param2>": "yyy"}' \
{Host}
```

### レスポンスボディ(JSON形式データ}を加工して標準出力
+ `$ curl -sS {Host} | jq .`

## ダウンロードを中断したとき再開する
+ `$ curl -C {Host}`

