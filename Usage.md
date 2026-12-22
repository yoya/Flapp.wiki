[[Home]] > 使い方

Flapp の使い方は 3 つあります。

 * **再生ページ**（`web/index.html`）: SWF や FLV のファイルを選んで再生する
 * **埋め込み**（`<flapp-player>` 要素、`embed()`）: 自分のページに SWF を置く
 * **コードから使う**（`Movie`）: 描画や入力を自分でつなぐ → [[API]]

# 再生ページ

```
npm run serve
```

`http://127.0.0.1:8123/web/index.html` を開いて、SWF ファイル（または FLV ファイル）を選ぶか、ページにドロップします。
ファイルが無くても、「サンプル」の選択欄から、同梱の SWF（`web/samples/`。一覧は `web/samples/samples.json`）を選んで動かせます。

 * `trace()` の出力、スクリプトが要求した URL、警告は、ステージの下に出ます。
 * 音は、ページを最初にクリックするかキーを押した後から鳴ります（ブラウザの制限）。
 * SWF 5 以前のファイルは、文字列の文字コードをページの一覧から選べます（ファイルからは判別できないため）。初期値はブラウザの言語から決めます
   （日本語なら Shift_JIS、韓国語なら EUC-KR、繁体字なら Big5、簡体字なら GBK、ほかは Windows-1252）。
 * 「この SWF を信用する」をオンにすると、スクリプトによるページの移動と読み込みを行います（→ [[安全の方針|Security]]）。
   切り替えると、最初から読み直します。
 * 「全画面」のボタンで画面いっぱいに映せます。縦横の比が合わないときの合わせ方は、一覧か、全画面の中のボタンで選べます（FLV は、いつも全体を収めます）。
   SWF 自身が全画面にするのは、「allowFullScreen」をオンにしたときだけです。携帯の SWF では、「携帯の SWF」もオンにします。
 * 「ブラウザの枠いっぱい」のボタンでは、端末の全画面にせずに、ブラウザの表示領域いっぱいに映します（2.2.0 より後）。Esc か右上の × で戻ります。
   合わせ方も、右上のボタンで選べます（FLV は、いつも全体を収めます）。ボタンは、操作が 3 秒なければ隠れます。全画面と違って、キーは制限しません。

URL のパラメータ:

| パラメータ | 意味 |
|---|---|
| `?swf=<URL>` | 同じサーバの SWF を開く（例: `?swf=../test/fixtures/button.swf`） |
| `?trust`（`?trust=1`） | 信用する SWF として動かす。無いか `?trust=0` なら信用しない |
| `?encoding=<名前>` | SWF 5 以前の文字コード（`shift_jis` など） |
| `?matchPlayer` | 実機が映さないもの（インターレースの VP6、回転した端末のフォントの文字欄）を映さない。埋め込みの H.263 / VP6 を実機と同じに混ぜて描く |

# ページに埋め込む（`<flapp-player>`）

```html
<script type="module" src="flapp/web/flapp.js"></script>
<flapp-player src="movie.swf"></flapp-player>
```

Flash の `<embed>` の代わりです。大きさは SWF のステージの大きさで、CSS で幅と高さの両方を決めると、その枠いっぱいに映します（`width: 100%; height: 100vh` なら、ブラウザの枠いっぱい）。動く例は `web/embed-demo.html`
（`?swf=` で別の SWF、`&trust` で信用する SWF として動かす、`&streaming` で届いた分から再生する、`&fullscreen` で SWF の全画面を許す、`&fit=cover` などで全画面での合わせ方を選ぶ）です。

## 属性

| 属性 | 意味 |
|---|---|
| `src` | SWF の URL |
| `trust` | 付けると、信用する SWF として動かす。付けなければ（または `trust="0"`）、通信もページの移動もしない |
| `allow-networking` | 信用するときの通信の段階。`all`（既定）、`internal`（読み込みだけで、ページの移動をしない）、`none`（どちらもしない）。実機の `allowNetworking` と同じ段階 |
| `allow-origins` | 信用するときに通信してよいオリジンを、空白で区切って並べる。`*` か省略なら、どこでも |
| `credentials` | 信用するときの読み込みで、クッキーなどを送るか。`same-origin`（既定）、`omit`、`include` |
| `allow-navigation` | `gesture`（既定。このページそのものの移動は、クリックやキーの直後 1 秒の間だけ）、`always` |
| `redirect-to` | 試験用。localhost の起点（`http://127.0.0.1:18124` など）。→ [安全の方針](https://github.com/yoya/Flapp/wiki/Security) |
| `encoding` | SWF 5 以前の文字コード。省略すると、ブラウザの言語から決める |
| `match-player` | 実機と同じに映さないものを映さない（`?matchPlayer` と同じ） |
| `streaming` | 全部届くのを待たずに、届いた分から再生する（下の「届いた分からの再生」） |
| `allowFullScreen` | `"true"` なら、SWF のスクリプトが、利用者の操作の直後に全画面にするのを許す（下の「全画面」） |
| `allowFullScreenInteractive` | `allowFullScreen` に加えて `"true"` にすると、文字も打てる全画面（`fullScreenInteractive`）も許す |
| `scale`、`salign` | CSS で決めた枠への、ステージの置き方。`scale` は `showall`（既定）、`noborder`、`exactfit`、`noscale`。`salign` は寄せる辺で、`t`・`b`・`l`・`r` の組み合わせ（下の「枠いっぱいの表示」） |
| `box-fit` | CSS で決めた枠での合わせ方を、SWF に任せずに決める。値は `fullscreen-fit` と同じ（2.2.0 より後） |
| `fullscreen-fit` | 全画面で縦横の比が合わないときの合わせ方。`contain`、`cover`、`fill`（下の「全画面」） |
| `flash-lite` | FSCommand2 を Flash Lite として実行する（下の「Flash Lite の FSCommand2」） |

`src` を変えると読み直します。ほかの属性を変えると、同じ SWF を最初から読み直します（`streaming` のときは、サーバから取り直します）。
全画面の 3 つの属性と `box-fit` は、読み直さずに効きます。

## プロパティ・メソッド

| 名前 | 意味 |
|---|---|
| `movie` | 再生中の `Movie`（→ [API](https://github.com/yoya/Flapp/wiki/API)）。読み込む前と止めた後は `null` |
| `load(url か bytes, { label })` | SWF を読んで、最初から再生する。文字列なら `src` に入れる |
| `enterFullscreen()` / `exitFullscreen()` | ページの側から全画面に出入りする。`enterFullscreen()` は、クリックなどの処理の中で呼ぶ。属性は要らない |
| `stop()` | 再生を止めて、ムービーを捨てる（SharedObject は保存する） |

## イベント

| イベント | `event.detail` |
|---|---|
| `loaded` | `{ version, frameRate }`。再生を始めたとき（`streaming` では、まだ全部は届いていないことがある） |
| `trace` | `trace()` の文字列。信用しないときは、スクリプトが要求した URL も（`[getURL] …（信用していないので、開きも読みもしません）`） |
| `warning` | 警告の文字列（未対応の機能など） |
| `error` | 読めなかった理由の文字列（HTTP のエラー、壊れた SWF など） |
| `fullscreen` | 全画面に入ったら `true`、出たら `false` |
| `fscommand2` | `{ command, args, result, setVariable }`（`flash-lite` を付けたときだけ） |

```js
const player = document.querySelector('flapp-player');
player.addEventListener('trace', (e) => console.log(e.detail));
player.addEventListener('error', (e) => console.error(e.detail));
```

## スクリプトから置く（`embed()`）

```js
import { embed } from './flapp/web/flapp.js';
const player = embed(document.body, 'movie.swf', { trust: false });
```

`embed(target, src, { trust, encoding, matchPlayer, flashLite, streaming, allowFullScreen, allowFullScreenInteractive, fullscreenFit, scale, salign })` は、`target` の中に `<flapp-player>` を作って返します
（`target` が `<flapp-player>` なら、それを使います）。

## 届いた分からの再生（`streaming`）

```html
<flapp-player src="movie.swf" streaming></flapp-player>
```

 * まだ届いていないフレームの手前では、実機と同じく、届くまで待ちます。読み込みの進み具合を見るスクリプト（`getBytesLoaded()`、`ifFrameLoaded`、AS3 の `progress` など）も、
   届いた分に合わせて動きます。
 * メインのタイムラインにストリーム音がある SWF で、受信が音に追いつかなくなると、音と再生ヘッドを止めて、続きを 5 秒ぶんためてから再開します。
   ためる秒数は、スクリプトの `_soundbuftime`（AS3 は `SoundMixer.bufferTime`）で変えられます。
 * 途中で通信が切れると、`warning` のイベントを残して止まります。
 * `stop()`、要素の取り外し、別の SWF への切り替えでは、受信も止めます。
 * スクリプトが読み込む SWF（`loadMovie`、`MovieClipLoader`、`Loader`）は、`streaming` を付けなくても、届いた分から再生します（`trust` を付けたとき）。
   画像は、全部届いてから表示します。

## 枠いっぱいの表示

```html
<flapp-player src="movie.swf" style="display: block; width: 100%; height: 100vh"></flapp-player>
```

 * 幅と高さの**両方**を CSS で決めると、その枠がステージの表示領域になります。片方だけのときは、ステージの大きさのまま映します。
 * 全画面とは別のものです。`displayState` は `normal` のままで、許可の属性は要らず、キーも制限しません。
 * `scale` と `salign` は、置き方の初期値です。SWF のスクリプトが、`Stage.scaleMode` と `Stage.align` で変えられます。
 * `box-fit`（`contain`・`cover`・`fill`）を付けると、SWF の指定より優先し、いつも中央に置きます。このとき `noScale` の SWF にも、`stageWidth` などは
   元のステージの大きさを返します。
 * 枠の大きさが変わると、`noScale` の SWF には `resize`（AS2 は `onResize`）が届きます（`box-fit` を付けたときを除く）。

## 全画面

```html
<flapp-player src="movie.swf" allowFullScreen="true" fullscreen-fit="contain"></flapp-player>
```

 * **ページから**: `enterFullscreen()` を、ボタンのクリックなどの処理の中で呼びます。属性は要りません。
 * **SWF から**: `allowFullScreen="true"` のとき、AS3 の `stage.displayState`、AS2 の `Stage.displayState`、`fscommand("fullscreen", "true")` が、
   プレイヤーをクリックするかキーを押してから 1 秒以内だけ効きます。
 * **合わせ方**: `fullscreen-fit` は、`contain`（全体を収める。余白が出る）、`cover`（余白なしで、はみ出しは切る）、`fill`（比を無視して引き伸ばす）です。
   付けると、全画面の右上に切り替えのボタンが出ます。付けなければ、SWF の `scaleMode` に従います。
 * **キー**: 偽の画面にパスワードなどを打たせないように、全画面では、矢印・空白・Tab・Shift のほかのキーと、文字の入力を渡しません。
   `flash-lite` のときは、Enter・0〜9・`*`・`#` も渡します（暗証番号のような数字は防げません。信用できない SWF には `allowFullScreen` を付けないでください）。
 * **文字も打てる全画面**: `allowFullScreenInteractive="true"` も付けると、`fullScreenInteractive` に入れます。利用者が「許可」を押すと、文字も届きます。
 * iPhone の Safari のように、要素の全画面が無いブラウザでは、ページの表示領域いっぱいに広げます。右上の × で戻ります。

## 動き

 * 入力: マウスの動きとボタンを伝えます。キーは、要素をクリックして選んでいる間だけ伝えます。マウスのボタンを押したまま要素の外へ出ても、
   離すまで動きを伝えます。ホイールは、ポインタの下のテキストフィールドをスクロールできたときだけ SWF に使い、それ以外はページのスクロールになります。
 * 文字の入力: 要素の横に置いた見えない `textarea` で受けるので、IME（日本語の変換）、コピー・切り取り・貼り付けも使えます。
 * 音: ページを最初にクリックするかキーを押した後から鳴ります。
 * 画面の外に出ている間は、1 秒に 2 回だけ進めます（実機のプラグインと同じ）。
 * フレームレートは、スクリプトが途中で変えることがあるので、毎フレーム読み直します。
 * SharedObject: 信用するときは、ブラウザの localStorage に、SWF ごと（URL から読んだときはその URL、ファイルを選んだときはファイル名）に
   分けて保存します。`flush()` と、ページを閉じるときに書き、次に開いたときに読みます。保存できるのは数値・文字列・真偽値・null・undefined・
   Date・配列・普通のオブジェクトで、SWF ごとに合わせて 100 KB（実機の既定）までです。信用しないときは、再生中だけ値を持ちます。
 * `NetStream.play` の FLV: 信用しないときも、URL から読んだ SWF なら、同じオリジンの FLV だけは読みます。

ページを完全に分けたいときは、別のオリジンの `<iframe sandbox>` の中に置いてください（スクリプトは、そのページのオリジンで動きます）。

# スマートフォン（iPhone・Android）

再生ページ・埋め込み・解析ページは、iPhone（Safari）と Android（Chrome）の画面でも使えるようにしてあります。

 * **タッチ**: タップはクリック、指でなぞるとドラッグになります（マウスと同じ入力として SWF に伝えます）。SWF の上では、指の動きを SWF に
   渡すので、ページのスクロールや拡大はしません（`touch-action: none`）。ページを動かすときは、SWF の外を触ってください。
 * **表示**: ステージが画面より広いときは、縦横の比を保ったまま、画面の幅に収まるように縮めます。触った位置は、ステージの座標に直して伝えます。
 * **文字の入力**: 入力フィールドをタップすると、画面のキーボードが出ます。ほかの所をタップすると閉じます。
 * **音**: 最初にタップした後から鳴ります。

できないこと: マウスを乗せるだけの動き（ホバー）、2 本以上の指での操作（最初の 1 本だけを使います）、右クリックのメニュー。
キーで操作する SWF には、外付けのキーボードが要ります。

確認は、パソコンのブラウザをスマートフォンの画面の大きさ・タッチ入力にしたものと、iOS シミュレータで行いました。実機では、まだ確かめていません。

# Flash Lite の FSCommand2

デスクトップ版の実機は、FSCommand2（アクション 0x2D）を読み飛ばします（SWF 4・5・7 で確認）。Flapp の既定も同じです。
Flash Lite の SWF を動かすときは、`flash-lite` を付けると、FSCommand2 を Flash Lite として実行します（スタックから引数を取り出して、結果を積みます）。

```html
<flapp-player src="lite.swf" flash-lite></flapp-player>
<script>
  document.querySelector('flapp-player').addEventListener('fscommand2', (e) => {
    const { command, args, setVariable } = e.detail;
    if (command === 'FullScreen') e.detail.result = 0;   // 結果を入れる。入れなければ -1（対応していない）
    if (command === 'GetLanguage') { setVariable(args[0], 'ja'); e.detail.result = 0; } // 変数に書く命令
  });
</script>
```

 * `FullScreen` は、ページが結果を入れなければ、`allowFullScreen="true"` のときに Flapp が全画面にして 0 を返します（許していなければ -1）。
   ブラウザの制限のため、次にクリックするかキーを押したときに切り替わります。利用者が抜けた後は、読み直すまで従いません。
   Flapp に処理させたくなければ、イベントで `preventDefault()` を呼びます。
 * ほかのコマンドの中身は、ページの側で決めます。
 * `setVariable(name, value)` は、FSCommand2 を呼んだタイムラインの変数へ書きます。
 * 結果が数値でも文字列でもなければ -1 を積みます。
 * コードからは `Movie.load` の `fscommand2` オプション、`embed()` では `flashLite: true` で使います。

Flash Lite 1.1 / 2 向けに小さくした版は [[機能を絞った版|Profiles]] にあります。
