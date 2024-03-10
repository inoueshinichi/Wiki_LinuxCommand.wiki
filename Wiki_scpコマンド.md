# Unix scpコマンドの基本

## 参照
+ https://qiita.com/chihiro/items/142ebe6980a498b5d4a7


## 基本
+ `$ scp [option] {copy_src_path}:{copy_dst_path}`

### オプション
| オプション | 説明 |
| :-- | :-- |
| -i 公開鍵ファイル | ssh接続時の鍵 |
| -P ポート番号 | sshのデフォルトは, 22番ポート |
| -p | コピー元のタイムスタンプやパーミッションを保持したままコピーする |
| -r | ディレクトリ指定時に再帰的にコピーする |


### パス
+ {ユーザ名}@{ホスト名(Domain or IP)}/your/path/to

```
$ scp -P 2022 -r my/host/path/to/dir inoueshinichi@{ホスト名}:/your/remote/host/path/to
```


