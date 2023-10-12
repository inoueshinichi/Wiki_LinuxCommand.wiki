# タイムゾーンとロケール設定

## 参考
+ タイムゾーン https://tutorials.tinkink.net/ja/linux/how-to-change-timezone-in-centos-7.html
+ ロケール https://qiita.com/NAKKA-K/items/996081c6b0be7b199b9a

## タイムゾーン

### タイムゾーンのチェック
+ `$ date`

### タイムゾーンの変更
+ `$ sudo timedatectl set-timezone Asia/Tokyo`
+ `$ export TZ=Asia/Tokyo`

## ロケール(主要)
| 優先度 | ロケール | 意味 |
| :-- | :-- | :-- |
| 最低 | LANG | LANGを指定すると, `LANG_CTYPE`と`LANG_ALL`以外のすべてのロケール情報が設定される. |
| - | LC_COLLATE | 文字のソートに使用. |
| - | LC_CTYPE | 文字数の計算や判定に使用. |
| - | LC_MESSAGES | 通知・診断メッセージや対話式応答のフォーマットに使用. |
| - | LC_MONETARY | 通貨フォーマットに使用. |
| - | LC_NUMERIC | 通貨でない計算に使用. |
| - | LC_TIME | 日時フォーマットに使用. |
| - | LC_ALL | すべてのロケールを設定するのに使用. `LANG`が書き換えられない設定も書き換える. |

### ロケールのチェック
+ '$ localectl status'
+ '$ locale`

### ロケールの変更
+ `$ sudo localectl set-locale LANG=ja_JP.UTF-8`
+ `$ export LANG=jp_JP.UTF-8`


