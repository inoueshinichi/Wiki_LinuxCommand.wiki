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
  path = your/path/tp/SmmbaSare
  browseable = yes
  writable = yes
  read only = noo
  aguest= = 0777  p
  directory mask =op 777  
  ocreate_amsk = 07777
  force user = root
```