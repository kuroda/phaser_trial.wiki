## 冬合宿第1日の課題

テーマ: プレイヤーをハートマークにぶつけると、3秒間「ストロング」フラグが立ってモンスターを倒せる。

### Step 1: ソースコードをリセットする

```
$ cd ~/projects
$ git clone https://github.com/kuroda/phaser_trial.git winter
$ cd winter
$ git checkout -b winter winter-0
$ bundle
$ yarn
```

### Step 2: サーバーを起動し、動作確認

* ターミナルで `bin/webpack-dev-server` を実行。
* もう一つターミナルを開いて、 `bin/rails s` を実行。
* ブラウザで http://localhost:3000 を開く。

### Step 3: 「ストロングプレイヤー」のスプライト画像を作る

Gimp で `app/javascripts/images/player-sprite2.png` を開き、「色」→「明度の反転」で画像を変換し、同じフォルダーに　`player-sprite3.png` という名前でエクスポートする。

### Step 4: ハートマークの画像を作る

Gimp で64x64の新規画像（背景は透明）を作り、ハートマークの画像を適当に作る。図柄はハートマーク以外でもよい。

さきほどと同じフォルダーに　`heart.png` という名前でエクスポートする。

### Step 5: ソースコードを書き換える

1. [cdbfd6d](https://github.com/kuroda/phaser_trial/commit/cdbfd6d332b03e2c9746eeba9a44845f3f3f3bc5) 画像の配置
1. [1e2c3df](https://github.com/kuroda/phaser_trial/commit/1e2c3df133c78d58b197b2f2b0d44744698cb2d7) ストロングプレイヤーを隠す（alphaの値を0.0に）
1. [e75d594](https://github.com/kuroda/phaser_trial/commit/e75d594d7ec11b0a7998fb35aaacab85ff7d21ab) ハートマークに当たるとプレイヤーをストロングに
1. [862ed8e](https://github.com/kuroda/phaser_trial/commit/862ed8e2fe086e566d414df8e4cf471cdd39ebf2) ストロングプレイヤーはモンスターを倒す
1. [5e5115f](https://github.com/kuroda/phaser_trial/commit/5e5115fb3c10b2f7091e9a48ab3368b2c5f4d2e4) 3秒でストロング状態を元に戻す
