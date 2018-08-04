## 夏合宿第1日（前半）の課題

テーマ: プレイヤーを歩かせる

### Step 1: スプライト画像をダウンロード

* https://opengameart.org/sites/default/files/universal-lpc-sprite_male_01_walk-3frame_2.png から画像をダウンロードしてください。

![歩く男性の画像](https://opengameart.org/sites/default/files/universal-lpc-sprite_male_01_walk-3frame_2.png)

* ちなみに、各フレームには次のような番号が振られていますので、覚えておいてください。

```
[ 0] [ 1] [ 2]
[ 3] [ 4] [ 5]
[ 6] [ 7] [ 8]
[ 9] [10] [11]
```

* ダウンロードした画像を `app/javascript/images` ディレクトリに `player-sprite2.png` という名前で保存してください。

### Step 2: プレイヤーのスプライト画像を変更する

[ソースコードの変更内容](https://github.com/kuroda/phaser_trial/commit/4737657529d02ec4816224cfcdedbe2e81532b97)

* 上記リンク先を見ながら、テキストエディタで `app/main/preload.js` を書き換えてください。
* `AUTHORS.md` は作らなくても構いません。
* 地面の1枚のタイル画像のサイズは `64x64` （幅64px、高さ64px）です。プレイヤー画像の各フレームのサイズは `48x64` （幅48px、高さ64px）です。そのため、プレイヤーは少し左寄りに表示されます。

![player-00](http://pub.oiax.jp/shin2018/dragon-player-0.png)

### Step 3: プレイヤーの表示位置の調整

[ソースコードの変更内容](https://github.com/kuroda/phaser_trial/commit/2fbe69d1656380bfe53c5fd3c921f3f4d412d5b1)

> `player.setOrigin(-0.2, 0.1)`

* `-0.2`: 20%右に寄せる
* `0.1`: 10%上に寄せる

※　後で気が付いたけれど、`-0.2` よりも `-0.166` の方がよい。

### Step 4: 上下左右に向かせる

[ソースコードの変更内容](https://github.com/kuroda/phaser_trial/commit/e64abce503601d2f38fe1d55f175fa956038c42f)

### Step 5: 歩かせる

[ソースコードの変更内容](https://github.com/kuroda/phaser_trial/commit/4b6a5dd00f43424e80a88826cd68a12523f7c557)

### Step 6: 壁に当たったら立ち止まらせる

[ソースコードの変更内容](https://github.com/kuroda/phaser_trial/commit/e85478e0a536d56514e2e5a306455ca71798812f)