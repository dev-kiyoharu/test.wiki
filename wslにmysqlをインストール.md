
mysql_secure_installation はrootで行えば以下のようにはならない！！

* SQLのセキュリティ設定
mysql_secure_installation を実行すると
```
Securing the MySQL server deployment.

Enter password for user root:
Error: Access denied for user 'root'@'localhost'
```
と怒られる。

mysql_secure_installation の初期パスワード確認

https://qiita.com/rutko/items/27c0f76cee37260a1cda
