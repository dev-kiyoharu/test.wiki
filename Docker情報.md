### Editing Docker社の認定Dockerイメージ
https://github.com/docker-library/official-images/tree/master/library

### Docker Desktop をインストールした後、wsl から docker.exe で起動できる

### 認定イメージを持ってくる方法
```
$ docker.exe pull tomcat:9-jdk8-openjdk-slim
```

## docker と docker-compose の初歩
https://qiita.com/hiyuzawa/items/81490020568417d85e86


## .devcontainer/docker-compose.extend.yml

既存の docker-compose.yml の設定には手を加えず、リモート開発用に追加したい設定をこちらに記述します。

## Dockerの公式Tomcatイメージを使う
https://blog.mabushiisign.com/entry/2018/03/17/011829

## WSL の docker client から、Docker for Windows の docker daemon を使う手順
https://laboradian.com/use-docker-on-wsl/

## WSL の C: のマウントポイントを /mnt/c から別のものに変更
### ディストリビューションごとの起動設定を wslconf で構成する
https://docs.microsoft.com/ja-jp/windows/wsl/wsl-config#configure-per-distro-launch-settings-with-wslconf

### wsl.conf 変更後、wslのサービスを再起動する
管理者権限でコマンドプロンプトを起動し、以下のコマンドを実行
```
net stop LxssManager
net start LxssManager
```
