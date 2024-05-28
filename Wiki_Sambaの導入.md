# Sambaの導入

## 参考
+ https://raspida.com/rpi-samba-build/
+ https://qiita.com/leomaro7/items/186ed1f9495233e2c6b9

## Sambaのインストール
+ `sudo apt install samba`

## 共有フォルダの作成
+ `mkdir your/share/path/to/direname`

## 外部ストレージ(USB等)をマウントする場合
+ `lsusb` でストレージ名をチェック
+ `mkfs.vfat {storage_name}` # fatでフォーマット. なくてもいい
+ `mount {storage_name} /your/share/path/to/dirname` # Sambaで共有するファイルシステムにマウント

## /etc/samba/smb.confの設定
### 末尾に下記を明記
```
~
# Samba share configuration
[RaspberryPiShare]
  commment = Raspberry PI Share Folder
  path = your/path/to/SambaSare
  public = yes
  browseable = yes
  writable = yes
  read only = no
  guest ok = yes # パスワードなし
  guest only = yes
  directory mask = 0775  
  create_amsk = 07775
  valid users = {user1}, {user2}, ...
  valid groups = {group1}, {group2},...
```

## Sambaにアクセスできるように{gourps}に{user}を登録する方法
+ `sudo gpasswd -a {user} {group}` # {group}に{user}を追加 
+ `sudo cat /etc/group` # {group}に{user}が登録されたことをチェック

## 共有フォルダSambaShareの接続時にパスワードを要求する設定
+ `sudo smbpasswd`

## Sambaでアクセスできるユーザーを別に作成してIDとパスワードを割り振る
+ `sudo smbpasswd -a {new_user}`

## smb.confファイルの正当性チェック
+ `testparm`

## Sambaサービスの再起動
+ `sudo systemctl restart smbd`
+ `sudo systemctl status smbd`

