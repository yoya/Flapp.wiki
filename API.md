[[Home]] > API

`<flapp-player>` を使わず、コードから再生するときの API です。プレイヤーの本体（`src/player/movie.js` の `Movie`）は、描画・音・DOM に依存しません。
描画（`CanvasRenderer`）、音（`WebAudioOutput`）、H.264（`WebCodecsVideo`）、通信と保存（`network`・`storage`）は、ホストが外から渡します。
描画をしなければ Node.js だけでも動きます（テストはこの形で動かしています）。

# 最小の例

```js
import { Movie } from './src/player/movie.js';
import { CanvasRenderer, decodeImage } from './src/render/canvas.js';
import { WebAudioOutput } from './src/audio/webaudio.js';

const renderer = new CanvasRenderer(canvas);
const audio = new WebAudioOutput();
const movie = await Movie.load(bytes, {
  trace: console.log,
  audio,
  rasterize: renderer.rasterizer(),
  decodeImage,
  vp6: () => import('./src/video/vp6.js').then((m) => m.VP6Decoder), // VP6 の復号器（LGPL。VP6 を映すときだけ読み込む）
});
await renderer.prepare(movie);           // JPEG などのビットマップを復号する
canvas.addEventListener('pointerdown', () => audio.resume()); // ブラウザは利用者の操作があるまで音を出さない
const tick = () => {
  movie.advance();                       // 1 フレーム進める
  renderer.render(movie, devicePixelRatio);
  setTimeout(tick, 1000 / movie.frameRate);
};
tick();
```

Node.js で、描かずに trace だけを見る例:

```js
import { readFileSync } from 'node:fs';
import { Movie } from './src/player/movie.js';

const movie = await Movie.load(readFileSync('movie.swf'), { trace: (t) => console.log(t) });
for (let i = 0; i < 100; i++) movie.advance();
```

# `Movie.load(bytes, options)`

`bytes` は `Uint8Array` か `ArrayBuffer`。読み込んで、1 フレーム目まで進めた `Movie` を返します（`new Movie` は直接使いません）。
壊れた SWF は例外（`SWFError`）になります。

| オプション | 既定 | 意味 |
|---|---|---|
| `maxLength` | 256 MB | 受け付ける展開後の大きさ（ヘッダの FileLength）の上限 |
| `maxInstances` | 100000 | 表示リストに同時に置ける表示オブジェクトの数の上限 |
| `maxBitmapPixels` | 2^26 | 全ビットマップの画素数の合計の上限 |
| `avm` | | スクリプトの上限 `{ maxSteps, maxAllocations, maxDepth }`。→ [安全の方針](https://github.com/yoya/Flapp/wiki/Security) |
| `trace` | | `(text) => void`。`trace()` の出力先。省略すると `movie.traces` に溜める |
| `now` | 実時間 | `() => number`。`getTimer()` の経過ミリ秒 |
| `random` | `Math.random` | 乱数 |
| `onRequest` | | `({ kind, url, target, method }) => void`。スクリプトが URL を要求したときの通知（要求は `movie.requests` にも残る） |
| `network` | なし | 移動と読み込みを任せる関数 `{ navigate, load }`。省略すると、どちらも行わない |
| `storage` | なし | SharedObject の保存先 `{ load, save }`。省略すると、再生中だけ値を持つ |
| `media` | なし | `(url) => Uint8Array \| Promise \| null`。`NetStream.play(url)` の FLV を返す。省略すると、どの URL も見つからない扱い |
| `audio` | なし | 音の出力（`WebAudioOutput` など）。省略すると音は出ない（鳴っている位置や終わりの通知は動く） |
| `video` | なし | H.264 の復号（`WebCodecsVideo`）。省略すると H.264 の FLV は映らない |
| `vp6` | なし | `() => VP6Decoder \| Promise<VP6Decoder> \| null`。VP6 の復号器のクラスを返す関数。VP6 のビデオを映すときに 1 回だけ呼ぶ。省略すると VP6 は映らない（警告を残す） |
| `rasterize` | なし | 表示オブジェクトを画像にする関数（`CanvasRenderer.rasterizer()`）。AS3 の `BitmapData.draw` に使う |
| `decodeImage` | なし | `({ bytes, type }) => Promise<{ width, height, rgba }>`。スクリプトが画素を読む JPEG / PNG / GIF に使う |
| `language` | `'en'` | `System.capabilities.language` の値 |
| `encoding` | `'windows-1252'` | SWF 5 以前の文字列の文字コード（`TextDecoder` が受け付ける名前） |
| `viewport` | `null` | ステージを映す枠の大きさ `{ width, height, ratio }`（px）。`null` ならステージと同じ。`fit`（`setFullscreenFit` と同じ値）も入れると、全画面でない間の合わせ方を、スクリプトの `scaleMode` より優先して決める（2.2.0 より後）。後から変えるときは `setViewport` |
| `scaleMode` | `'showAll'` | 枠への合わせ方の初期値（`'showAll'`・`'noBorder'`・`'exactFit'`・`'noScale'`）。スクリプトが変えられる |
| `align` | `''` | 揃える辺の初期値（`T`・`B`・`L`・`R` の組み合わせ。省略すると中央）。スクリプトが変えられる |
| `matchPlayer` | `false` | 見た目を実機に寄せる（回転・傾き・裏返しをした端末のフォントの文字欄と、インターレースの VP6 を映さない。整数倍に置いた埋め込みの H.263 / VP6 を、横方向に右隣の画素と混ぜる） |
| `fscommand2` | なし | `(command, args, { setVariable }) => number \| string`。Flash Lite の FSCommand2 を実行する。省略すると読み飛ばす |
| `fullscreen` | なし | スクリプトによる全画面を任せる `{ allowed, screen, enter, exit, allowedInteractive, restrictKeys }`。書き方は `src/player/movie.js` の `load` の説明。省略すると、何も起きない |

## `Movie.stream(source, options)`

SWF を受け取りながら再生します。`source` は、バイト列を少しずつ返すもの（`fetch` の応答の `body` などの `ReadableStream` か、非同期の反復）です。

```js
const abort = new AbortController();
const res = await fetch('movie.swf', { signal: abort.signal });
const movie = await Movie.stream(res.body, { size: Number(res.headers.get('Content-Length')) || undefined });
```

 * オプションは `Movie.load` と同じものと、`size`（全体のバイト数。圧縮されたままの大きさ）です。`size` は AS3 の `bytesTotal` になります。省略すると、全部届くまで 0 です。
   HTTP の圧縮（`Content-Encoding`）があると、`Content-Length` は SWF の大きさと合わないので、渡さないでください。
 * 最初のフレームが届くと `Movie` を返します。残りは、`advance()` を呼ぶたびに、届いた分を足します。
 * `movie.loading` は、全部届いて足し終わるまで真です。
 * 途中で切れると、警告（`loading stopped: …`）を残します。ムービーを捨てるときは、`source` の方を止めてください（`fetch` なら `AbortController`）。

## `network`

プレイヤーは自分では通信しません。渡したときだけ、移動と読み込みをこの関数に任せます。どの URL を許すかは、ホストが決めます。

```js
network: {
  navigate: ({ url, target, method, data }) => { /* getURL・navigateToURL などによる移動 */ },
  load: async ({ url, method, data, contentType, headers, stream }) => bytes, // 読めなければ null
}
```

 * `load` が受け持つのは、`LoadVars`・`XML`・`loadVariables`・`URLLoader` のデータ、`loadMovie`・`MovieClipLoader`・`loadMovieNum`・`Loader` の
   画像（JPEG・PNG・GIF）と SWF、`loadSound`・`Sound.load` の MP3、テキストフィールドの `<img>` の画像です。
 * `stream` が真なら（SWF の読み込み）、バイト列の代わりに `{ body, size, status }`（`body` は `fetch` の応答の `body`）を返すと、届いた分から再生します。
 * `data` は送る本文（`Uint8Array` か `null`）、`headers` はスクリプトが足したヘッダ（`{ 名前: 値 }`）。
 * AS3 の URL は、実機と同じ規則で escape して渡します。
 * 返すのは `Uint8Array`・`ArrayBuffer`、またはその Promise。`null` を返すと、スクリプトには読み込みの失敗として伝わります。
   その場で返せば次のフレームで、Promise なら解決した後のフレームで届きます。受け取る大きさの上限は 64 MB です。
 * fscommand の呼び出し（`FSCommand:…`）と、レベルへの読み込み（target が `_level1` など）は、`navigate` には渡しません。

ブラウザ用の実装は `web/flapp.js` の `trustedHttp(base, trace, policy)` です（→ [[安全の方針|Security]]）。

## `storage`

```js
storage: {
  load: (name) => text | null,          // getLocal したときに、保存してある文字列を返す
  save: (name, text | null) => boolean, // flush() と saveSharedObjects() で書く。null はその名前を消す（clear()）
}
```

`name` は、スクリプトが `getLocal` に渡した名前です。SWF ごとの区別はホストが付けます（実機は SWF の URL で分けます）。
文字列は 100 KB まで、形式は `src/player/sharedstore.js` の冒頭にあります。ブラウザ用の実装は `web/flapp.js` の `trustedStorage(id)` です
（localStorage に、`flapp:so:<id>:<名前>` のキーで書きます）。

## 音の出力（`audio`）

```
prepare(sounds): Promise             再生前の準備（復号など）。sounds はこのムービーの全サウンド
play(sound, options): handle         options = { offset, inPoint, outPoint, loops, envelope, volume }
stop(handle)
setVolume(handle, volume)            volume は { ll, lr, rl, rr }（0〜1 を基準とする倍率）
append(handle, sound, options)       省略できる。options = { time, inPoint }。鳴っているストリーム音に、続きをつなぐ（Movie.stream のとき）
```

ブラウザ用の実装は `src/audio/webaudio.js` の `WebAudioOutput`（`resume()` で、利用者の操作の後に鳴らし始めます）。
PCM と ADPCM は Flapp が復号し、MP3 と AAC（FLV の音声）はブラウザの `decodeAudioData` に任せます。

## H.264 の復号（`video`）

```
open({ codec, description, width, height }): handle | null
handle.ready / handle.push({ key, time, data }) / handle.image(time) / handle.reset() / handle.close()
```

ブラウザ用の実装は `src/video/webcodecs.js` の `WebCodecsVideo`（`WebCodecsVideo.supported` で使えるかが分かります）。
H.263・Screen Video・VP6 は Flapp が自分で復号するので、これは要りません。

## VP6 の復号器（`vp6`）

VP6 の復号器（`src/video/vp6.js` の `VP6Decoder`）は LGPL なので、プレイヤーの本体は取り込みません。ホストが、読み込む関数を渡します。

```js
const movie = await Movie.load(bytes, {
  vp6: () => import('./src/video/vp6.js').then((m) => m.VP6Decoder),
});
```

 * プレイヤーがこの関数を呼ぶのは、VP6 のビデオを映すときに 1 回だけです（VP6 を使わない SWF では呼びません）。
 * クラスをそのまま返しても、Promise で返してもかまいません。Node.js なら `vp6: () => VP6Decoder` でも動きます。
 * 埋め込みの VP6 があれば、`Movie.load` はこの読み込みを待ってから返します。
 * 渡さない、`null` を返す、読み込みに失敗する、のどれでも、VP6 のビデオだけを映さずに再生を続けます（警告を 1 回残します）。

ブラウザ用には、`web/flapp.js` の `loadVP6`（VP6 を置かない構成では `null`）があります。

# `Movie` のメンバー

| 名前 | 意味 |
|---|---|
| `advance()` | 1 フレーム進める（→ [実装](https://github.com/yoya/Flapp/wiki/Internals) の「フレームの進め方」） |
| `frameRate` | フレームレート（スクリプトが変えることがある。0 は止まっている） |
| `frameSize` | ステージの大きさ `{ xmin, xmax, ymin, ymax }`（twips。1 px = 20 twips） |
| `version` | SWF のバージョン |
| `isAS3` | ActionScript 3 の SWF か（FileAttributes の ActionScript3 フラグ） |
| `backgroundColor` | 背景色（SetBackgroundColor が無ければ `null`） |
| `loading` | `Movie.stream` で、まだ全部は届いていないか |
| `warnings` | 警告の配列（取り出したら空にしてよい） |
| `traces` | `trace` オプションが無いときの `trace()` の出力 |
| `requests` | スクリプトが要求した URL `{ kind, url, target, method }` |
| `hoverButton` | マウスがボタンの上にあるか（カーソルの形に使う） |
| `displayState` | `'normal'`、`'fullScreen'`、`'fullScreenInteractive'` |
| `setFullscreen(on, viewport)` | 全画面に入った（`viewport` は `{ width, height, ratio }`、px）か、出たことを伝える |
| `setViewport(viewport)` | 表示領域の大きさ `{ width, height, ratio, fit }` を伝える（`null` ならステージと同じ。`fit` は省略できる） |
| `setFullscreenFit(fit)` | 全画面での合わせ方。`'showAll'`、`'noBorder'`、`'exactFit'`、`null`（SWF に任せる） |
| `acceptInteractive()` | `fullScreenInteractive` で、利用者がキー入力を許したことを伝える |
| `toStage(x, y)` | 表示領域の位置（px）を、ステージの座標（twips）にする |
| `stopLoading()` | スクリプトによる読み込みの、途中の受信を止める |
| `saveSharedObjects()` | SharedObject を保存する（ページを閉じるときに呼ぶ） |

## 入力

| メソッド | 意味 |
|---|---|
| `mouseMove(x, y)` | マウスの位置（ステージの座標、twips） |
| `mouseLeave()` | マウスがステージの外へ出た |
| `mouseDown()` / `mouseUp()` | ボタンを押した / 離した |
| `mouseWheel(lines)` | ホイール。ポインタの下のスクロールできるフィールドを動かす。動かせたら `true` |
| `keyDown(code, ascii, { shift, ctrl, alt })` | キーを押した。`code` は仮想キーコード（`Key.getCode()` の値）、`ascii` は文字コード（`Key.getAscii()`） |
| `keyUp(code)` | キーを離した |
| `textInput(text)` | 打ち込まれた文字（フォーカスのある入力フィールドへ入る） |
| `compose(text)` | IME の変換中の文字列 |
| `copySelection()` / `cutSelection()` / `paste(text)` | コピー・切り取り・貼り付け |

文字の入力は、キーが押されたこと（`keyDown`）とは別に `textInput` で渡します。クリックでフォーカスが移り、Tab で次の入力フィールドへ移ります。
キャレットの点滅とスクロールは、プレイヤーが持ちます。ブラウザでのつなぎ方は `web/flapp.js` の `attachInput(canvas, getMovie, after)` と
`sendKey(movie, event)` にあります。

# `CanvasRenderer`

| メソッド | 意味 |
|---|---|
| `new CanvasRenderer(canvas)` | `HTMLCanvasElement` か `OffscreenCanvas` |
| `prepare(movie)` | JPEG / PNG / GIF のビットマップを復号する（`Movie.stream` では、後から届く画像も、使うフレームより先に復号するようになる）。文字の幅を測る関数を `movie.measureText` に入れる。待たずに描くと、それらの塗りは描かれない |
| `render(movie, scale)` | 今の表示リストを描く。`scale` はステージ 1 px あたりのデバイスピクセル数。キャンバスの大きさは、これが合わせる |
| `rasterizer()` | `Movie.load` の `rasterize` に渡す関数 |
| `decoded()` | 描く途中で始めた画像の復号（読み込んだ画像など）が済むのを待つ |

`decodeImage({ bytes, type })` は、`Movie.load` の `decodeImage` に渡す、ブラウザの画像デコーダを使う関数です。

# web/flapp.js の書き出し

| 名前 | 意味 |
|---|---|
| `FlappPlayer` | `<flapp-player>` 要素のクラス（→ [使い方](https://github.com/yoya/Flapp/wiki/Usage)） |
| `embed(target, src, options)` | `<flapp-player>` を作って置く |
| `trustedHttp(base, trace, policy)` | 信用する SWF の `network` と `media` を作る |
| `trustedStorage(id, limit)` | 信用する SWF の `storage`（localStorage）を作る |
| `loadVP6` | VP6 の復号器を読み込む関数（`vp6` オプション）。VP6 を置かない構成の束では `null` |
| `loopbackOrigin(text)` | localhost の http の起点なら、その origin（`redirect-to` の判定） |
| `attachInput(canvas, getMovie, after)` | キー・IME・クリップボード・ホイールを、ムービーへつなぐ |
| `sendKey(movie, event)` | `keydown` をムービーへ伝える |
