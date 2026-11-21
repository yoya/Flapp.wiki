[[Home]] > SWF インスペクタ

SWF の中身を表にする道具です。ブラウザのページ（`web/inspect.html`）と、コマンド（`tools/swfdump.js`）があります。
どちらも SWF を読むだけで、実行はしません。中身の解釈は、どちらも `web/inspect.js` の `inspectSWF()` です。

# 解析ページ（web/inspect.html）

```
npm run serve
```

`http://127.0.0.1:8123/web/inspect.html` を開き、SWF をファイルの選択か、ページへのドロップで渡します。
同じサイトの SWF は、`?src=../test/fixtures/button.swf` のように URL でも開けます。

出すもの:

 * **ヘッダ**: 圧縮（FWS / CWS / ZWS）、バージョン、大きさ、ステージの大きさ、フレームレート、フレーム数
 * **要約**: 背景色、FileAttributes、ScriptLimits、AS3 のクラス、シンボルのクラス（SymbolClass）、フレームラベル、定義の数（種類ごと）、
   書き出し（ExportAssets）と読み込み（ImportAssets）、スプライトの数
 * **タグの一覧**: ファイルの順に、スプライトの中のタグも深さつきで並べます。画像・シェイプ・スプライトには、サムネイルを出します
   （画面に見えてから 1 つずつ描きます）
 * **詳細**: 行をクリックすると、そのタグの中身（解釈した項目）と先頭 256 バイトの 16 進ダンプ、画像・シェイプ・スプライトなら大きなプレビューを出します

壊れたタグは、その詳細にエラーを書き、ほかのタグは通常どおり出します。
見本のシェイプとスプライトは、その定義を 1 つだけ置いた最小の SWF を作って、再生と同じ描画（`CanvasRenderer`）で描きます（`web/preview.js`）。

再生ページ（`web/index.html`）と解析ページは、互いにリンクしています。スマートフォンの画面でも使えます。

# tools/swfdump.js

```
node tools/swfdump.js [-d | --detail] [--hex] file.swf [...]
```

| オプション | 意味 |
|---|---|
| なし | ヘッダとタグの一覧 |
| `-d`、`--detail` | タグの中身も出す（解釈した項目と、要約） |
| `--hex` | 中身の先頭 256 バイトの 16 進ダンプも出す（`--detail` を含む） |

```
$ node tools/swfdump.js test/fixtures/button.swf
test/fixtures/button.swf: FWS version 8, length 246, 240x160 px, 12 fps, 1 frames
  offset  tag name                           length
      20    9 SetBackgroundColor                  3
      25    2 DefineShape                        28
      55    2 DefineShape                        28
      85    2 DefineShape                        28
     115   34 DefineButton2                      55
     172    7 DefineButton                       15
     189   39 DefineSprite                       19  id=6 frames=1
     195     26 PlaceObject2                        9
     206      1 ShowFrame                           0
     208      0 End                                 0
     210   26 PlaceObject2                        9
     221   26 PlaceObject2                       19
     242    1 ShowFrame                           0
     244    0 End                                 0
```

# コードから使う

```js
import { inspectSWF } from './web/inspect.js';
const report = await inspectSWF(bytes);   // { header, summary, tags }
```

`tags` は、スプライトの中のものも、深さ（`depth`）と親のスプライト（`parentSprite`）つきで、ファイルの順に並びます。
