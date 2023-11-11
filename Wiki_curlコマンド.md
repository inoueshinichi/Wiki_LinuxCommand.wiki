# curlコマンドの基本
+ HTTPクライアントをCLIで実行できる

## リクエストヘッダ, レスポンスヘッダ, レスポンスボディ
+ `$ curl -v {HOST}`

## レスポンスヘッダのみ
+ `$ curl -I {HOST}`

## レスポンスのヘッダとボディ(payload)
+ `$ curl -i {HOST}`

## リクエストヘッダにCookieを設定
+ `$ curl {option} -b '{key1}={value1}; {key2}={value2}' {HOST}`

## ファイル出力

### ファイル名の指定
+ `$ curl {option} {HOST} -o {FILE}`

### リクエスト先のパスの末尾名でファイル保存
+ `$ curl {option} {HOST} -O`

## メソッド指定
+ `$ curl -X PUT {URL}`

## POSTフォーム送信
+ `$ curl -X POST -d {param1}={xxx} -d {param2}={yyy} {URL}`

## JSON形式

### リクエスト(リクエストボディにJSONデータを含める)
```
$ curl -X POST \
-H 'Content-Type:application/json' \
-d '{"<param1>": "xxx", "<param2>": "yyy"}' \
{URL}
```

### レスポンスボディ(JSON形式データ}を加工して標準出力
+ `$ curl -sS {HOST} | jq .`


