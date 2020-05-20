WSLのUbuntu18.04.1LTSにMySQL5.7を入れたときに正常に動作しなかったので、  
MySQLインストール後に次のサイトを参考にして対処した。  
　参考サイト　https://qiita.com/nyu___nS/items/1ee02999d2032d81b498


### MySQLの最初のインストール

```
$ sudo apt install mysql-server
```

MySQL5.7の場合、初期rootパスが生成されるらしい  
/var/log/mysqld.logに書いてあるらしいけど、存在しない。  

インストール時に　mysqld --initialize　が実行されるようだが、うまく行ってないらしい・・・  
ので、インストール終了後に以下を行う。

### インストール時（最初のmysqld起動時かも）に作成された MySQL が使用するディレクトリを削除
```
# MySQLの停止（既に停止しているかもしれませんが）
$ sudo service mysql stop
# MySQLが初期化されたときに作成したディレクトリ以下を削除
$ sudo rm -rf /var/lib/mysql/
```

### 初期化をやり直す
```
$ sudo mysqld --initialize
```

### 後で必要になるので、初期ルートパスを取得
```
$ grep 'temporary password' /var/log/mysql/error.log
```

### 初期設定を行う
```
$ sudo mysql_secure_installation
Securing the MySQL server deployment.

Enter password for user root:　　　◆ルートのパスワードを聞かれるので↑で見つけた初期ルートパスを入力

The existing password for the user account root has expired. Please set a new password.

New password:　　　◆新しいrootのパスワードを入力

Re-enter new password:　　　◆確認のためもう一度新しいパスワードを入力

VALIDATE PASSWORD PLUGIN can be used to test passwords
and improve security. It checks the strength of password
and allows the users to set only those passwords which are
secure enough. Would you like to setup VALIDATE PASSWORD plugin?
　　　　　　　　　　  　　　◆パスワードの強度をチェックしてくれるプラグインを入れるか聞いてくるので
Press y|Y for Yes, any other key for No: n　　　◆n を入力してプラグインは入れないで置く
Using existing password for root.
Change the password for root ? ((Press y|Y for Yes, any other key for No) : Y   ◆

New password:     ◆もう一度新しいrootのパスワードを入力

Re-enter new password:　　　◆確認のためもう一度新しいパスワードを入力
By default, a MySQL installation has an anonymous user,
allowing anyone to log into MySQL without having to have
a user account created for them. This is intended only for
testing, and to make the installation go a bit smoother.
You should remove them before moving into a production
environment.

Remove anonymous users? (Press y|Y for Yes, any other key for No) : Y   ◆匿名ユーザの削除
Success.


Normally, root should only be allowed to connect from
'localhost'. This ensures that someone cannot guess at
the root password from the network.

Disallow root login remotely? (Press y|Y for Yes, any other key for No) : Y　　　◆リモートからの root ユーザでのログイン禁止
Success.

By default, MySQL comes with a database named 'test' that
anyone can access. This is also intended only for testing,
and should be removed before moving into a production
environment.


Remove test database and access to it? (Press y|Y for Yes, any other key for No) : Y   ◆test データベースの削除
 - Dropping test database...
Success.

 - Removing privileges on test database...
Success.

Reloading the privilege tables will ensure that all changes
made so far will take effect immediately.

Reload privilege tables now? (Press y|Y for Yes, any other key for No) : Y   ◆すぐに権限テーブルをリロードして変更を有効にするか
Success.

All done!
```
