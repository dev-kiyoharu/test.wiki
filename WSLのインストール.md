
# 1. WSLの機能の有効化
* コントロール パネル\プログラム\プログラム を開く
* 「Windowsの機能の有効化または無効化」を選択
* Windowsの機能画面で「Windows Subsystem for Linux」をチェックして「OK」ボタンをクリック
* 次の画面で「今すぐ再起動」を選択して再起動

# 2. Microsoft Store で Ubuntu 18.04 LST をインストール
* Microsoft Store を開く
* WSL で検索
* 検索結果から「Ubuntu 18.04 LTS」を選択してインストール

# 3. Ubuntu 18.04 LTS の起動
* スタートメニューから「Ubuntu 18.04 LTS」を選択
* 初めての起動時に以下のようにUNIXユーザ名とパスワード聞いてくるので、任意のユーザ名とパスワードを設定するとbashが使えるようになる
```
Installing, this may take a few minutes...  
Please create a default UNIX user account. The username does not need to match your Windows username.  
For more information visit: https://aka.ms/wslusers  
Enter new UNIX username: ooshima  
Enter new UNIX password:  
Retype new UNIX password:  
passwd: password updated successfully  
Installation successful!  
To run a command as administrator (user "root"), use "sudo <command>".  
See "man sudo_root" for details.  
  
ooshima@DESKTOP-52LCT5G:~$  
```

# 4. ubuntuを最新版に更新
```
sudo apt update
sudo apt upgrade
```

# 5. ubuntu環境を日本語化する
https://www.atmarkit.co.jp/ait/articles/1806/28/news043.html

# 6. 【Remote - WSL】VScodeの新機能でWSL上にローカル開発環境を構築する
https://qiita.com/_masa_u/items/d3c1fa7898b0783bc3ed

# 7. WSL と VSCode を使って Vue の開発環境を整えてみる
https://www.seeds-std.co.jp/blog/creators/2019-11-21-160000/

# 8. Windows10&WSL(Ubuntu)で快適な開発環境を作る
https://xn--fhqq99a3lb.jp/607

# 9. WSLとwindows間のファイル連携
https://qiita.com/quzq/items/1096c638c0d86795be13

# 10. JDK(OpenJDK)のインストール
```
sudo apt install -y openjdk-11-jdk
```

JREをインストールする場合は以下になる
```
sudo apt install default-jre
sudo apt install openjdk-11-jre-headless
sudo apt install openjdk-8-jre-headless
```

# 11. cronサービス をWindows起動時に自動起動する
https://loumo.jp/archives/24595

バッチファイルを作って Windows の起動時に実行する
```
wsl /bin/bash -l -c "sudo service cron start"
```
作成したバッチファイルを shell:startup (C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup) に保存する。

これで自動的に起動すると思う。sudo 実行時にパスワードを求めない設定にするのを忘れずに。

