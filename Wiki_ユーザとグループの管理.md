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

## ユーザー

### ユーザーの追加
+ `$ useradd [Option] {user}`

#### useraddコマンドのオプション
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

### ユーザーの削除
+ `$ userdel [-r] {user}`
+ オプションは`-r`のみ. ユーザー削除時にホームディレクトリも削除

下記3つの設定ファイルから指定ユーザーに該当する行を削除する</br>
+ /etc/passwd
+ /etc/shadow
+ /etc/group

### ユーザーパスワードの指定
+ `$ sudo passwd {user}`

#### ユーザー一覧を確認
+ `$ sudo cat /etc/passwd`
+ フォーマット: `{username}:X:{user_id}:{group_id}:{comment}:{home_dir}:{login_shell}`

#### ハッシュ暗号化されたパスワード一覧を確認
+ `$ sudo cat /etc/shadow`
+ フォーマット: `{username}:{hashed_password}:{最終パスワード更新日}:{パスワード変更可能日数}:{パスワード有効期限}:{何日前からパスワード変更通知を送るか}:{有効期限経過後にパスワードを変更しなかった場合に、アカウントが使用不可になるまでの日数}:{アカウント有効期限}:{予約フィールド}`

#### ユーザー情報(UIDとGID)を確認
+ `$ sudo id -a {user}`

### ユーザーにグループを追加する
+ 一括追加 `$ sudo usermod -aG {group1}[,{group2},...{groupN}] {user}`
+ 逐次追加 `$ sudo gpasswd -a {user} {group}`

## グループ

### グループの追加
+ `$ sudo groupadd [-g {GID}] [-o] {group}`
+ `-g` GIDを指定する
+ `-o` GIDの重複を許可する

### グループ情報の変更
+ `$ sudo groupmod [-g {GID} [-o]] [-n {group_rename}] {group}`
+ `-g` GIDを変更
+ `-o` GIDの重複を許可
+ `-n {group_rename}` グループ名を{group_rename}に変更

### グループの削除(オプションなし)
+ `$ sudo groupdel {group}`

#### グループ一覧の確認
+ `$ sudo cat /etc/group`
+ フォーマット: `{userename}:{dammy_password}:{group_id}:{サブグループとして所属しているユーザー(複数の場合カンマ[,]区切り)`

## ユーザーをsudoグループに追加する
+ root権限を与える
+ `$ sudo visudo` viで特定の設定ファイルを変更


