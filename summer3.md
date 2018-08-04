## 夏合宿第2日の課題

テーマ: GitHub に成果を push する

### GitHub アカウント取得

* （まだ取っていない人は）GitHub にアカウントを取る。
* GitHub にログイン。
* 右上のアイコンをクリックして、settingsを選ぶ。
* 「SSH and GPG keys」→「New SSH key」
* ブラウザをそのままにして次に進む。

### SSH鍵ペアを作成して、公開鍵を登録

ターミナルで次のコマンドを実行してください。質問にはすべて Enter 入力で進みます。

```console
$ ssh-keygen
```

次のコマンドの結果をコピーして、ブラウザで開いてあるページの「Key」に貼り付けてください。「Title」には「Lubuntu」と書き入れて、「Add SSH key」ボタンをクリック。

```console
$ cat ~/.ssh/id_rsa.pub
```

### リポジトリをフォークする

ブラウザで次のページを開く。

> https://github.com/kuroda/phaser_trial

ページ右上の「Fork」ボタンをクリックし、自分のアカウントを選ぶ。

### フォークしたリポジトリにソースコードを push する。

以下のコマンド群を順に実行してください。ただし、`XXXX` は自分の GitHub アカウント名。

```console
$ git remote add shin2018 git@github.com:XXXX/phaser_trial.git
$ git fetch shin2018
$ git checkout -b summer1
$ git commit -m "1st commit"
  247  git config --global user.email "t-kurod@oiax.jp"
  248  git config --global user.name "Tsutomu Kuroda"
  249  git commit -m "Add pond tile"
  250  git status
  251  git checkout -b add-pond
  252  git push -u kuroda add-pond
```