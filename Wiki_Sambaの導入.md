# Sambaの導入

## 参考
+ https://raspida.com/rpi-samba-build/

## Sambaのインストール
+ `sudo apt install samba`

## 共有フォルダの作成
+ `mkdir your/share/path/to/direname`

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
  directory mask = 0777  
  ocreate_amsk = 07777
  force user = root
# avairable = yes
# valid users = {user1} {user2} ...

```

## 共有フォルダSambaShareの接続時にパスワードを要求する設定
+ `sudo smbpasswd`

## Sambaでアクセスできるユーザーを別に作成してIDとパスワードを割り振る
+ `sudo smbpasswd -a {new_user}`

## smb.confファイルの正当性チェック
+ `testparm`

## Sambaサービスの再起動
+ `sudo systemctl restart smbd`
+ `sudo systemctl status smbd`

