## 夏合宿第1日（前半）の課題

テーマ: プレイヤーを歩かせる

### Step 1: スプライト画像をダウンロード

ダウンロードする画像の URL: https://opengameart.org/sites/default/files/universal-lpc-sprite_male_01_walk-3frame_2.png

![歩く男性の画像](https://opengameart.org/sites/default/files/universal-lpc-sprite_male_01_walk-3frame_2.png)

* ダウンロードした画像を `app/javascript/images` ディレクトリに `playr-sprite2.png` という名前で保存してください。

### Step 2: プレイヤーのスプライト画像を変更する

[ソースコードの変更内容](https://github.com/kuroda/phaser_trial/commit/4737657529d02ec4816224cfcdedbe2e81532b97)

* 上記リンク先を見ながら、テキストエディタで `app/main/preload.js` を書き換えてください。
* `AUTHORS.md` は作らなくても構いません。
* 地面の1枚のタイル画像のサイズは `64x64` （幅64px、高さ64px）です。プレイヤー画像の各フレームのサイズは `48x64` （幅48px、高さ64px）です。そのため、プレイヤーは少し左寄りに表示されます。

![player-00](http://pub.oiax.jp/shin2018/dragon-player-0.png)
