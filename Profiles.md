[[Home]] > 機能を絞った版

使わない機能を外して、読み込む JavaScript を小さくした版（構成）を作れます。構成ごとに、1 つのファイルに束ねて最小化します。

# 構成と大きさ

| 構成 | 外すもの | 何に当たるか | 大きさ | gzip |
|---|---|---|---|---|
| `full` | なし | 最新の Flash Player 相当 | 539 KB | 187 KB |
| `flashplayer-12` | なし | Flash Player 12 相当（Flapp が実装している範囲では `full` と同じ） | 539 KB | 187 KB |
| `flashplayer-8` | ActionScript 3、LZMA、H.264 | Flash Player 8 相当（AS1/2、フィルタ、BitmapData、H.263・VP6） | 315 KB | 112 KB |
| `flashlite-4` | LZMA | Flash Lite 4 相当（Flash Player 10 が元。AS3 あり） | 537 KB | 186 KB |
| `flashlite-2` | ActionScript 3、ビデオ、LZMA、フィルタ・`flash.geom`・`BitmapData` | Flash Lite 2 相当（Flash Player 7 が元。AS1/2） | 229 KB | 81 KB |
| `flashlite-1.1` | `flashlite-2` と同じ | Flash Lite 1.1 相当（SWF 4 のタグと、SWF 5 相当までのスクリプト） | 229 KB | 81 KB |
| `no-video` | ビデオ | | 487 KB | 169 KB |
| `no-avm2` | ActionScript 3 | | 318 KB | 114 KB |
| `no-avm2-no-video` | ActionScript 3、ビデオ | | 267 KB | 95 KB |
| `as3-only` | ActionScript 1 / 2 | | 446 KB | 157 KB |
| `animation-only` | ActionScript 1 / 2 / 3、ビデオ | スクリプトとビデオ抜き（アニメーションだけ） | 154 KB | 57 KB |

大きさは 1.2.0 の時点です。束ねない `web/flapp.js` は、75 ファイルで 1,215 KB（gzip で 410 KB）です。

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

最小化でコメントが消えるので、先頭に版・構成・外した機能・著作権を書きます。ビデオを含む構成には、VP6 の復号（LGPL 2.1 以降）を含むことも書きます。

```
/* Flapp 1.2.0 (flashlite-2: without avm2, video, lzma, flash8). Copyright (c) 2026 Yoshihiro Yamazaki. */
```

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
