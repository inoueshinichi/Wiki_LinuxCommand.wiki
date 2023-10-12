# ユーザーとグループの管理

## 参考
+ 
+ 


## useraddコマンドの初期値を確認
+ `$ sudo useradd -D`
```
GROUP=100 // 指定されていない場合の所属グループ
HOME=/home // ホームディレクトリの場所
INACTIVE=-1 // パスワードの期限が切れてから、アカウントが無効になるまでの期間(-1は無期限)
EXPIRE= // パスワードの有効期限
SHELL=/bin/bash // ログインシェル
SKEL=/etc/skel // skeltonファイルのある場所
CREATE_MAIL_SPOOL=yes // メールスプールを作成するか否かの設定
```

## ユーザーの追加
+ `$ useradd [Option] {user}`

### useraddコマンドのオプション
| オプション | 説明 |
| :-- | :-- |
| `-C {comment}` | コメント |
| `-d {home_dir}` | ホームディレクトリを指定 |
| `-e {expire_date}` | ユーザーアカウントが使用不可になる日付を[YYYY-MM-DD]で指定する |
| `-f {inactive_days}` | 0: パスワード期限切れと同時にアカウントが使用不可になる. -1: 機能無効化(デフォルト) |
| `-g {initial_group}` | グループ名orグループIDでユーザーの所属するグループを指定する. |
| `-G {group1 [,group2,...]}` | カンマ区切りでユーザーの所属するグループを指定する. |
| `-m [-k {skelton}]` | ホームディレクトリが存在しない場合、作成する。-kオプションを同時指定すると{skelton_dir}がひな形となる。指定しない場合、`/etc/skl/`以下のファイル・ディレクトリがコピーされる. |
| `-O` | 重複したUIDでユーザーを作成できる |
| `-p {password}` | パスワードを指定(cryptoでハッシュ化される) |
| `-s {shell}` | ログインシェルを指定 |
| `-u {UID}` | UIDを指定 |

+ 基本: `$ sudo useradd -m -d {home_dir} -p {password} -G {group1},{group2},...,{groupN} {user}`

