
WSLのUbuntu18.04.1LTSにMySQL5.7を入れたお話

https://qiita.com/nyu___nS/items/1ee02999d2032d81b498



sudo apt install mysql-server

MySQL5.7の場合、初期rootパスが生成されるらしい
/var/log/mysqld.logに書いてあるらしいけど、存在しない。

  インストール時に　mysqld --initialize　が実行されるようだが、
  うまく行ってないらしい・・・
  ので、インストール終了後に

# インストール時（最初のmysqld起動時かも）に作成された mysql のフォルダを削除
sudo rm -rf /var/lib/mysql/

# 初期化をやり直す
sudo mysqld --initialize

# 初期ルートパスを取得
grep 'temporary password' /var/log/mysql/error.log


# 初期設定を行う
sudo mysql_secure_installation

　　ルートのパスワードを聞かれるので↑で見つけた初期ルートパスを入力

