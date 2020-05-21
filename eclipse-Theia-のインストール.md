以下を参考にインストールしました。

https://qiita.com/woolk23/items/0ed23957f0b6cdc1321b  
https://theia-ide.org/docs/composing_applications

実際に行った手順

## nodejsのインストール
以下を参考にしました。
```
https://qiita.com/seibe/items/36cef7df85fe2cefa3ea
```

### まず普通に nodejs, npm をインストールします。
```
$ sudo apt install -y nodejs npm
```

### 次に n package を導入します。
```
$ sudo npm install n -g
```

### n package を使って node の安定版をインストールします。
```
$ sudo n stable
```
PATHや環境変数を再読み込みするためにシェルを実行し直します。
```
$ exec $SHELL -l
```

### n package を使って node の v10.11 をインストールします。
eclipse Theia のインストール・ビルドには nodejs のバージョンが 10 < x < 12 なので、  
今回は、v10.11.0 にします。
```
$ sudo n 10.11  
```
