# curlコマンドの基本
+ HTTPクライアントをCLIで実行できる

## リクエストヘッダ, レスポンスヘッダ, レスポンスボディ
+ `$ curl -v {Host}`

## レスポンスヘッダのみ
+ `$ curl -I {Host}`

## レスポンスのヘッダとボディ(payload)
+ `$ curl -I {Host}`

## ファイル出力
+ `$ curl {option} {Host} -o {File}`

## メソッド指定
+ `$ curl -X PUT {URL}`

## POSTフォーム送信
+ `$ curl -X POST -d {param1}={xxx} -d {param2}={yyy} {URL}`

## JSON形式のリクエスト(リクエストボディにJSONデータを含める)
```
$ curl -X POST \
-H 'Content-Type:application/json' \
-d '{"<param1>": "xxx", "<param2>": "yyy"}' \
{URL}
```

## ResponseHeader+ResponseBodyの表示
+ `$ curl -i {URL}`

## ResponseHeaderのみ表示
+ `$ curl -I {URL}`

## RequestHeader+ResponseHeader+ResponseBodyの表示
+ `$ curl -v {URL}`

## RequestHeaderにCookieを設定
+ `$ curl -b '{key1}={value1}; {key2}={value2}' {URL}`


