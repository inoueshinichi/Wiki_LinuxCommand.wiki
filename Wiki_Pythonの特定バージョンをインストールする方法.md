# Pythonの特定バージョンをインストールする方法

## 参考
+ 
+ 

## インストールコマンド
1. `sudo apt install software-properties-common -y`
2. `sudo add-apt-repository ppa:deadsnakes/ppa`
3. `sudo install python3.11`

## 既存Pythonコマンドの切り替え
```
~/.bashrc or ~/.bash_profile

~ 省略 ~

# Python3.11
alias python="python3.11"
alias pip="python3.11 -m pip"
alias python3="python3.11"
alias pip3="python3.11 -m pip"

```
+ source ~/.bashrc

