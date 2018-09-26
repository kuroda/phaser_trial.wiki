## サーバーの起動方法

ターミナルを開いて、次のコマンドを実行。

```
$ cd projects/phaser_trial
$ bin/webpack-dev-server
```

別のターミナルを開いて、次のコマンドを実行。

```
$ bin/rails s
```

ブラウザで http://localhost:3000 を開く。

## Sprite の作り方

```
$ cd app/javascript/images
$ montage -background transparent -tile 3x3 -geometry +0+0 tiles/*.png tiles-sprite.png
```

## 参考資料

### 日本語

* https://qiita.com/41semicolon/items/0d2f2509d4ac1558badb - Phaser 3
* http://www.iandprogram.net/entry/2015/04/24/235112 - Tiled

### 英語

* https://photonstorm.github.io/phaser3-docs/index.html
* https://www.mapeditor.org/
* https://www.joshmorony.com/how-to-create-an-animated-character-using-sprites-in-phaser/
* https://phaser.io/tutorials/making-your-first-phaser-3-game/index
* https://gamedevacademy.org/phaser-3-tutorial/
* http://www.emanueleferonato.com/2018/03/08/html5-sokoban-prototype-built-with-phaser-3-updated-to-3-2-0-with-improved-undo-double-tap-control-pixel-art-mode-and-flashing-camera/
* http://browsergameshub.com/phaser3-lessons-and-code-pt1/