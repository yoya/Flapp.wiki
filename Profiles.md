[[Home]] > 機能を絞った版

使わない機能を外して、読み込む JavaScript を小さくした版（構成）を作れます。構成ごとに、1 つのファイルに束ねて最小化します。

# 構成と大きさ

| 構成 | 外すもの | 何に当たるか | 大きさ | gzip |
|---|---|---|---|---|
| `full` | なし | 最新の Flash Player 相当 | 510 KB | 177 KB |
| `flashplayer-12` | なし | Flash Player 12 相当（Flapp が実装している範囲では `full` と同じ） | 510 KB | 177 KB |
| `flashplayer-8` | ActionScript 3、LZMA、H.264 | Flash Player 8 相当（AS1/2、フィルタ、BitmapData、H.263・VP6） | 286 KB | 102 KB |
| `flashlite-4` | LZMA | Flash Lite 4 相当（Flash Player 10 が元。AS3 あり） | 508 KB | 176 KB |
| `flashlite-2` | ActionScript 3、ビデオ、LZMA、フィルタ・`flash.geom`・`BitmapData` | Flash Lite 2 相当（Flash Player 7 が元。AS1/2） | 229 KB | 81 KB |
| `flashlite-1.1` | `flashlite-2` と同じ | Flash Lite 1.1 相当（SWF 4 のタグと、SWF 5 相当までのスクリプト） | 229 KB | 81 KB |
| `no-video` | ビデオ | | 488 KB | 169 KB |
| `no-avm2` | ActionScript 3 | | 289 KB | 104 KB |
| `no-avm2-no-video` | ActionScript 3、ビデオ | | 267 KB | 95 KB |
| `as3-only` | ActionScript 1 / 2 | | 417 KB | 147 KB |
| `animation-only` | ActionScript 1 / 2 / 3、ビデオ | スクリプトとビデオ抜き（アニメーションだけ） | 154 KB | 57 KB |

大きさは、VP6 の復号器を別のファイルにした後の時点です。束ねない `web/flapp.js` は、74 ファイルで 1,155 KB（gzip で 393 KB）です。

ビデオを含む構成でも、VP6 の復号器は束に入りません。`dist/flapp-vp6.js`（66 KB、gzip で 19 KB）として別に置き、VP6 のビデオを映すときにだけ読み込みます（下の「VP6 の復号器」）。

 * Flash Lite と Flash Player の版ごとの構成は、「その版に無い機能を外したもの」です（Flapp が実装している範囲で）。その版のプレイヤーの細かな挙動まで
   再現するものではありません。Flash Lite の実機とは照合していません。
 * `flashlite-1.1` と `flashlite-2` は、同じモジュールです。Flash Lite 1.1 の SWF は SWF 4 のタグですが、スクリプトは SWF 5 相当の命令まで解釈できる必要があり、
   Flapp の AVM1 は、命令を SWF のバージョンで制限しないので、そのまま動きます。
 * Flash Lite の FSCommand2 は、どの構成でも `flash-lite` 属性で使えます（→ [[使い方|Usage]]）。

# 作る

```
npm run build                    # 全部の構成を dist/ に作る
node tools/build.js flashlite-2  # 構成を選んで作る
```

束ねるのには [bun](https://bun.sh) を使います（`bun build --minify --target=browser --format=esm`）。出力は `dist/flapp.<構成>.min.js` で、
作るたびに大きさと gzip の大きさを表に出します。`dist/` は git の対象外です。

最小化でコメントが消えるので、先頭に版・構成・外した機能・著作権・ライセンスを書きます。ビデオを含む構成には、VP6 の復号器が別のファイル（LGPL）で、
この束には入っていないことも書きます。

```
/* Flapp 1.2.0 (flashlite-2: without avm2, video, lzma, flash8). Copyright (c) 2026 Yoshihiro Yamazaki. MIT License. */
/* Flapp 1.2.0 (full). Copyright (c) 2026 Yoshihiro Yamazaki. MIT License. VP6 video is decoded by flapp-vp6.js, a separate file under LGPL-2.1-or-later (not included in this file). */
```

ビデオを含む構成を作ったときは、束の横に `dist/flapp-vp6.js` と `dist/LGPL-2.1-or-later.txt` も置きます。

# 使う

束ねない版と同じで、読み込むファイルだけを替えます。

```html
<script type="module" src="dist/flapp.flashlite-2.min.js"></script>
<flapp-player src="movie.swf"></flapp-player>
```

外した機能が要る SWF は、警告（`warning` のイベント）を残して、その機能なしで再生します。

| 外したもの | 動き |
|---|---|
| ActionScript 3 | AS3 の SWF は、絵と音だけを再生する（`ActionScript 3 is not included in this build; scripts do not run`） |
| ActionScript 1 / 2 | AS1/2 の SWF は、絵と音だけを再生する（`ActionScript 1 / 2 is not included in this build; scripts do not run`） |
| ビデオ | 埋め込みのビデオは映らず、FLV は見つからない扱い（`NetStream` には `NetStream.Play.StreamNotFound`） |
| H.264 | ブラウザのデコーダを使わない。H.264 の FLV は映らない |
| LZMA | ZWS の SWF は読めない（`error` のイベント） |
| フィルタ・`flash.geom`・`BitmapData` | フィルタは掛からない。AS1/2 の `flash.filters`・`flash.geom`・`flash.display.BitmapData` のクラスが無い |

# VP6 の復号器

VP6 の復号器（`src/video/vp6.js`）は LGPL 2.1 以降なので（→ [[Home]] の「ライセンス」）、プレイヤーの本体とは別のファイルにしてあります。

| 場面 | 読み込むもの |
|---|---|
| 束ねた版（ビデオを含む構成） | 束と同じ場所の `flapp-vp6.js`（`src/video/vp6.js` そのもの。最小化しない） |
| 束ねた版（ビデオを含まない構成） | 何も読み込まない（読み込み先を持たない） |
| 束ねない `web/flapp.js` | `src/video/vp6.js` |
| コードから使う（`Movie`） | `Movie.load` の `vp6` オプションに渡した関数が返すもの（→ [API](https://github.com/yoya/Flapp/wiki/API)） |

 * 読み込むのは、VP6 のビデオ（埋め込みのビデオと FLV）を映すときだけで、ページにつき 1 回です。VP6 を使わない SWF では、通信が増えません。
 * 埋め込みの VP6 は、`Movie.load` の中で読み込みを待つので、最初のフレームから映ります。FLV は再生を始めたときに読み込みを始め、読み込めた時点のフレームから映ります。
 * `flapp-vp6.js` を置かなければ、VP6 のビデオだけが映らず（`VP6 decoder could not be loaded: …` の警告と、そのファイルへの 404 が 1 回）、ほかは同じに動きます。
 * 本体は `vp6.js` を import しないので、束ねても取り込まれません。`vp6.js` も、ほかのモジュールを読み込まない 1 つのファイルです
   （復号の失敗は、例外の名前 `VideoError` で見分けます）。

# しくみ

構成の定義は `tools/profiles.js` にあります。

```js
export const FEATURES = {
  avm2:   ['avm2/vm.js', 'avm2/flash.js'],
  avm1:   ['avm1/interp.js', 'avm1/clip.js', 'avm1/textfield.js', 'avm1/video.js', 'avm1/object.js', 'avm1/convert.js'],
  video:  ['player/video.js', 'video/flv.js', 'video/webcodecs.js'],
  h264:   ['video/webcodecs.js'],
  lzma:   ['swf/lzma.js'],
  flash8: ['render/filters.js', 'avm1/filters.js', 'avm1/geom.js'],   // avm2 も外すときだけ
};
```

 * 機能ごとに、その機能の入り口になる**境界のモジュール**を決めてあります。機能を外すときは、そのモジュールを `src/absent/` の同じパスのファイルに差し替えます。
 * 差し替えのモジュールは、同じ名前を書き出す数行のもので、「その機能が無い」ことだけを表します（例: `src/absent/avm2/vm.js` の中身は
   `export const AVM2 = null;` だけ）。`Movie` は `AVM2` や `AVM1` が `null` なら、スクリプトなしで再生します。
 * 境界のモジュールを差し替えると、その先で読み込まれていたモジュールは束に入らなくなります（例: `avm2/vm.js` を差し替えると、`avm2/` のほかのモジュールも入らない）。
 * 既定の版（`web/flapp.js` を直接読む場合）は、`src/absent/` を読みません。差し替えは、構成のソースの木を作るときだけ行います（`materialize()`）。
 * 束ねる（`tools/build.js`）ときも、確かめる（`test/profiles.test.js`）ときも、同じ木を使います。

`test/profiles.test.js` は、構成ごとの木を読み込んで、テスト用の SWF を全部動かし、次のことを確かめます。

 * どの SWF でも落ちない（入力を与えても）。外した機能が要る SWF は、警告を残して、その機能なしで再生する。
 * 外した機能を使わない SWF の trace は、全部入りの版と同じ。

# 構成を足す

`PROFILES` に `{ without: [外す機能…], note: '説明' }` を足します。`flash8` は、`avm2` と一緒にしか外せません（`tools/profiles.js` の `replaced()` が確かめます。描画のフィルタ `render/filters.js` は AS3 でも使うため）。
