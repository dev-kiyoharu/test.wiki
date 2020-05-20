## MySQLのaptパッケージ情報を取得し、aptリポジトリを更新

### aptリポジトリ追加用ファイル mysql-apt-config_x.x.x-x_all.deb の取得
次のサイトから　mysql-apt-config_x.x.x-x_all.deb　を取得  
（ORACLEのアカウントが必要です）  
http://dev.mysql.com/downloads/repo/apt/

2020/05/20現在、 mysql-apt-config_0.8.15-1_all.deb を取得できました。  

### aptリポジトリにMySQLのパッケージを反映
```
$ sudo dpkg -i mysql-apt-config_0.8.15-1_all.deb
(データベースを読み込んでいます ... 現在 32226 個のファイルとディレクトリがインストールされています。)
mysql-apt-config_0.8.15-1_all.deb を展開する準備をしています ...
mysql-apt-config (0.8.15-1) で (0.8.15-1 に) 上書き展開しています ...
mysql-apt-config (0.8.15-1) を設定しています ...
Warning: apt-key should not be used in scripts (called from postinst maintainerscript of the package mysql-apt-config)
OK
```
### aptリポジトリを更新
```
$ sudo apt-get update
ヒット:1 http://repo.mysql.com/apt/ubuntu bionic InRelease
ヒット:2 http://archive.ubuntu.com/ubuntu bionic InRelease
取得:3 http://archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
取得:4 http://security.ubuntu.com/ubuntu bionic-security InRelease [88.7 kB]
取得:5 http://archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
252 kB を 6秒 で取得しました (39.0 kB/s)
パッケージリストを読み込んでいます... 完了
```

## MySQL5.7のインストール

### aptによりMySQLをインストール
インストール中に MySQLの root のパスワードを聞いてくるので入力してください（後で使います）
```
$ sudo apt-get install mysql-server
パッケージリストを読み込んでいます... 完了
依存関係ツリーを作成しています
状態情報を読み取っています... 完了
以下のパッケージが自動でインストールされましたが、もう必要とされていません:
  libcgi-fast-perl libcgi-pm-perl libencode-locale-perl libevent-core-2.1-6 libfcgi-perl libhtml-parser-perl
  libhtml-tagset-perl libhtml-template-perl libhttp-date-perl libhttp-message-perl libio-html-perl
  liblwp-mediatypes-perl libtimedate-perl liburi-perl
これを削除するには 'sudo apt autoremove' を利用してください。
以下の追加パッケージがインストールされます:
  mysql-client mysql-common mysql-community-client mysql-community-server
以下のパッケージが新たにインストールされます:
  mysql-client mysql-common mysql-community-client mysql-community-server mysql-server
アップグレード: 0 個、新規インストール: 5 個、削除: 0 個、保留: 19 個。
50.8 MB 中 7,308 B のアーカイブを取得する必要があります。
この操作後に追加で 312 MB のディスク容量が消費されます。
続行しますか? [Y/n]Y
取得:1 http://archive.ubuntu.com/ubuntu bionic/main amd64 mysql-common all 5.8+1.0.4 [7,308 B]
7,308 B を 1秒 で取得しました (12.9 kB/s)
パッケージを事前設定しています ...
以前に未選択のパッケージ mysql-common を選択しています。
(データベースを読み込んでいます ... 現在 32226 個のファイルとディレクトリがインストールされています。)
.../mysql-common_5.8+1.0.4_all.deb を展開する準備をしています ...
mysql-common (5.8+1.0.4) を展開しています...
以前に未選択のパッケージ mysql-community-client を選択しています。
.../mysql-community-client_5.7.30-1ubuntu18.04_amd64.deb を展開する準備をしています ...
mysql-community-client (5.7.30-1ubuntu18.04) を展開しています...
以前に未選択のパッケージ mysql-client を選択しています。
.../mysql-client_5.7.30-1ubuntu18.04_amd64.deb を展開する準備をしています ...
mysql-client (5.7.30-1ubuntu18.04) を展開しています...
以前に未選択のパッケージ mysql-community-server を選択しています。
.../mysql-community-server_5.7.30-1ubuntu18.04_amd64.deb を展開する準備をしています ...
mysql-community-server (5.7.30-1ubuntu18.04) を展開しています...
以前に未選択のパッケージ mysql-server を選択しています。
.../mysql-server_5.7.30-1ubuntu18.04_amd64.deb を展開する準備をしています ...
mysql-server (5.7.30-1ubuntu18.04) を展開しています...
mysql-common (5.8+1.0.4) を設定しています ...
update-alternatives: /etc/mysql/my.cnf (my.cnf) を提供するために自動モードで /etc/mysql/my.cnf.fallback を使います
mysql-community-client (5.7.30-1ubuntu18.04) を設定しています ...
mysql-client (5.7.30-1ubuntu18.04) を設定しています ...
mysql-community-server (5.7.30-1ubuntu18.04) を設定しています ...
update-alternatives: /etc/mysql/my.cnf (my.cnf) を提供するために自動モードで /etc/mysql/mysql.cnf を使います
Created symlink /etc/systemd/system/multi-user.target.wants/mysql.service → /lib/systemd/system/mysql.service.
invoke-rc.d: could not determine current runlevel
mysql-server (5.7.30-1ubuntu18.04) を設定しています ...
systemd (237-3ubuntu10.40) のトリガを処理しています ...
man-db (2.8.3-2ubuntu0.1) のトリガを処理しています ...
ureadahead (0.100.0-21) のトリガを処理しています ...
```

### セキュリティ設定
開発用であればやる必要がないかもしれませんが、実運用ではやっといたほうが良いのでやっときます。

```
# MySQLを起動
$ sudo service mysql start
........
 * MySQL Community Server 5.7.30 is started

# セキュリティ設定
$ mysql_secure_installation

Securing the MySQL server deployment.

Enter password for user root:　　　◆rootのパスワードを聞かれるので入力する

VALIDATE PASSWORD PLUGIN can be used to test passwords
and improve security. It checks the strength of password
and allows the users to set only those passwords which are
secure enough. Would you like to setup VALIDATE PASSWORD plugin?
　　　　　　　　　　  　　　◆パスワードの強度をチェックしてくれるプラグインを入れるか聞いてくるので
Press y|Y for Yes, any other key for No: n　　　◆n を入力してプラグインは入れないで置く
Using existing password for root.
Change the password for root ? ((Press y|Y for Yes, any other key for No) : Y　　　◆パスワードを変えるか？

New password:     ◆rootのパスワードを入力

Re-enter new password:　　　◆確認のためもう一度パスワードを入力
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

### 文字コード（UTF-8）の設定とパスワードの有効期限を無くす
/etc/mysql/my.cnf ファイルに以下を追加
```
[mysqld]
character-set-server=utf8
skip-character-set-client-handshake
default_password_lifetime=0
```

### 外部からの接続を可能にする
/etc/mysql/mysql.conf.d/mysqld.cnf ファイルの 以下の行(bind設定)をコメントアウト
```
#bind-address       = 127.0.0.1
```

### MySQLを再起動
```
$ sudo service mysql restart
 * Stopping MySQL Community Server 5.7.30
..
 * MySQL Community Server 5.7.30 is stopped
 * Re-starting MySQL Community Server 5.7.30
......
 * MySQL Community Server 5.7.30 is started
```

### MySQLに接続・設定確認

```
$ mysql -u root -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 2
Server version: 5.7.30 MySQL Community Server (GPL)

Copyright (c) 2000, 2020, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> status
--------------
mysql  Ver 14.14 Distrib 5.7.30, for Linux (x86_64) using  EditLine wrapper

Connection id:          2
Current database:
Current user:           root@localhost
SSL:                    Not in use
Current pager:          stdout
Using outfile:          ''
Using delimiter:        ;
Server version:         5.7.30 MySQL Community Server (GPL)
Protocol version:       10
Connection:             Localhost via UNIX socket
Server characterset:    utf8
Db     characterset:    utf8
Client characterset:    utf8
Conn.  characterset:    utf8
UNIX socket:            /var/run/mysqld/mysqld.sock
Uptime:                 1 min 56 sec

Threads: 1  Questions: 5  Slow queries: 0  Opens: 107  Flush tables: 1  Open tables: 26  Queries per second avg: 0.043
--------------

mysql>
mysql> select host,user from mysql.user;
+-----------+---------------+
| host      | user          |
+-----------+---------------+
| localhost | mysql.session |
| localhost | mysql.sys     |
| localhost | root          |
+-----------+---------------+
3 rows in set (0.00 sec)

```

### 接続できるユーザの登録

rootユーザの127.0.0.1からのアクセスを許可する必要があるのでその設定
```
mysql> grant all privileges on *.* to 'root'@'127.0.0.1' identified by 'root1234';
Query OK, 0 rows affected, 1 warning (0.01 sec)
```

ooshima を登録してみる

```
mysql>
mysql> grant all privileges on *.* to 'ooshima' identified by 'yuki1228';
Query OK, 0 rows affected, 1 warning (0.00 sec)
```

ユーザの登録状況
```
mysql> select host,user from mysql.user;
+-----------+---------------+
| host      | user          |
+-----------+---------------+
| %         | ooshima       |
| 127.0.0.1 | root          |
| localhost | mysql.session |
| localhost | mysql.sys     |
| localhost | root          |
+-----------+---------------+
5 rows in set (0.00 sec)

mysql>
```
