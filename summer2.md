## 夏合宿第1日（後半）の課題

テーマ: 地図の中に「池」を作る

### Step 1: 新しいタイル画像を作る。

* 画像エディタ Gimp を起動して、64x64の新しい画像を作る。

### Step 2: 「池」のように見える色と模様をつける。

### Step 3: 完成した画像を保存・エクスポート

* `app/javascript/images` フォルダに `pond.xcf` という名前で保存。
* `app/javascript/images/tiles` フォルダに `tile-09.png` という名前でエクスポート。

### Step 4: スプライト画像を作る

* ターミナルで次のコマンド群を順に実行する。

```
$ cd 
$ cd projects/phaser_trial
$ cd app/javascript/images/tiles
$ montage *.png -tile 3x4 -geometry 64x64 -background transparent ../tiles-sprite.png
```

### Step 5: メインマップに「池」を配置する。

* Tiled で `public/dragon/main_map.tmx` を開いてマップを編集する。
* `public/dragon/main_map.json` にデータをエクスポートする。 

### Step 6: プレイヤーが「池」に入れないようにする。

[ソースコードの変更内容](https://github.com/kuroda/phaser_trial/commit/b4bc80feebc8109caa488f6b40c8dbfeeb4a5a18)
