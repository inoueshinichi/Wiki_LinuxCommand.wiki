# タイムゾーンの設定

## 参考
+ datetimectl https://tutorials.tinkink.net/ja/linux/how-to-change-timezone-in-centos-7.html
+ 

## タイムゾーンの確認
+ `$ date`

| タイムゾーンの種類 | シンボル |
| :-- | :-- |
| 日本標準時 | JST |
| 協定世界時 | UTC |
| 国際原子時 | TAI |

## 設定ファイル
+ `$ cat /etc/localetime`
+ ほとんどシンボリックリンク.


### 専用コマンドで設定
+ `$ sudo timedatectl set-timezone Asia/Tokyo`


### 直接、環境変数を変更する
+ ``