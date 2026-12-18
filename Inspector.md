[[Home]] > SWF インスペクタ

SWF の中身を表にする道具です。ブラウザのページ（`web/inspect.html`）と、コマンド（`tools/swfdump.js`）があります。
どちらも SWF を読むだけで、実行はしません。中身の解釈は、どちらも `web/inspect.js` の `inspectSWF()` です
（`tools/swfdump.js` の `-D` の入れ子の項目だけは `web/dump.js`）。

# 解析ページ（web/inspect.html）

```
npm run serve
```

`http://127.0.0.1:8123/web/inspect.html` を開き、SWF をファイルの選択か、ページへのドロップで渡します。
同じサイトの SWF は、`?src=../test/fixtures/button.swf` のように URL でも開けます。再生ページと同じ「サンプル」の選択欄からも選べます。

出すもの:

 * **ヘッダ**: 圧縮（FWS / CWS / ZWS）、バージョン、大きさ、ステージの大きさ、フレームレート、フレーム数
 * **要約**: 背景色、FileAttributes、ScriptLimits、AS3 のクラス、シンボルのクラス（SymbolClass）、フレームラベル、定義の数（種類ごと）、
   書き出し（ExportAssets）と読み込み（ImportAssets）、スプライトの数
 * **タグの一覧**: ファイルの順に、スプライトの中のタグも深さつきで並べます。画像・シェイプ・スプライト・文字・ビデオ・音には、サムネイル（ビデオは最初のフレーム、音は波形）を出します
   （画面に見えてから 1 つずつ描きます）
 * **詳細**: 行をクリックすると、そのタグの中身（解釈した項目）と先頭 256 バイトの 16 進ダンプ、見本のあるタグなら大きなプレビューを出します。ビデオは再生と停止・フレームのスライダー、音は再生と停止ができます

壊れたタグは、その詳細にエラーを書き、ほかのタグは通常どおり出します。
見本のシェイプ・スプライト・文字は、その定義を 1 つだけ置いた最小の SWF（文字なら、使うフォントも入れる）を作って、再生と同じ描画（`CanvasRenderer`）で描きます（`web/preview.js`）。
ビデオはプレイヤーと同じ復号器（VP6 は、VP6 を見るときにだけ読み込む）で、音は ADPCM と PCM をプレイヤーと同じ方法で、MP3 をブラウザで復号します。
Nellymoser と Speex の音は、再生できない形式だと出します。SWF 5 以前の Shift_JIS の文字は、見本で文字化けします（文字コードを選ぶ欄がないため）。

再生ページ（`web/index.html`）と解析ページは、互いにリンクしています。スマートフォンの画面でも使えます。

# tools/swfdump.js

```
node tools/swfdump.js [-d | --detail] [-D | --full] [--hex] file.swf [...]
```

| オプション | 意味 |
|---|---|
| なし | ヘッダとタグの一覧 |
| `-d`、`--detail` | タグの中身も出す（解釈した項目と、要約） |
| `-D`、`--full` | 入れ子の項目まで出す（下の表。`--detail` を含む） |
| `--hex` | 中身の先頭 256 バイトの 16 進ダンプも出す（`--detail` を含む） |

`-D` は、swftools の `swfdump -D` や yoya/IO_SWF、yoya/swfed のダンプにならい、`-d` の出力はそのままに、各タグの下へ次の項目を足します。
項目の名前は仕様書（SWF File Format Specification v19、AVM2 Overview）の名前で、座標と線の幅は twips です。

| タグ | 出すもの |
|---|---|
| DefineShape 1〜4 | 範囲、塗りと線のスタイル（色、グラデーションの行列と色の段、ビットマップの塗り、LINESTYLE2 の端・角・フラグ）、シェイプのレコード（座標は図形の原点からの絶対値） |
| DefineMorphShape 1・2 | 開始と終了の範囲、スタイルの組、開始と終了の辺 |
| PlaceObject 1〜3、RemoveObject 1・2 | 深さ、キャラクタ、クラス名、行列、色変換、ratio、名前、clipDepth、フィルタ、合成、表示、背景色、クリップイベントとそのアクション |
| DefineButton 1・2、DefineButtonCxform、DefineButtonSound | ボタンのレコード（状態、キャラクタ、深さ、行列、色変換、フィルタ、合成）、条件つきのアクション、色変換、音 |
| DefineFont 1〜3、DefineFontInfo 1・2、DefineFontName | 名前、太字・斜体、EM の大きさ、Ascent / Descent / Leading、字形ごとの文字コードと送り幅と輪郭のレコード、文字コードの表 |
| DefineText 1・2、DefineEditText、CSMTextSettings | 範囲、行列、テキストのレコード（フォント、高さ、色、位置、字形と送り幅、フォントの文字コードから戻した文字列）、入力欄の全項目 |
| DoAction、DoInitAction（と、クリップイベント・ボタンのアクション） | AVM1 のアクションの逆アセンブル（定数プール、Push の値と型、分岐先、関数の引数とレジスタ、Try） |
| DoABC 1・2 | AVM2 の ABC: 版、定数プールの数、メタデータ、クラス（親、インタフェース、トレイト）、スクリプト、メソッド（型、本体の命令列、例外、活性化のトレイト） |
| DefineSound、StartSound 1・2、SoundStreamHead 1・2、SoundStreamBlock | 形式・周波数・ビット数・チャンネル・サンプル数、MP3 のフレーム数、鳴らし方（SOUNDINFO） |
| DefineVideoStream、VideoFrame | フレーム数、大きさ、コーデック、フレームの番号、H.263 のピクチャの頭（大きさ、種類、量子化） |
| DefineBits 系、DefineBitsLossless 1・2、JPEGTables | 画像の形式（JPEG / PNG / GIF）と大きさ、アルファのバイト数、可逆形式の形式と大きさ、色表の数 |
| DefineSceneAndFrameLabelData、DefineScalingGrid、SetTabIndex | シーンとフレームラベル、9 分割の範囲、タブ順 |

AVM1 と AVM2 の命令の位置（行の先頭の 16 進）は、アクションの並び・メソッドの本体の先頭からのバイト位置で、分岐先も同じ位置で書きます。
SWF 5 以前の文字列は、バイト列のまま（ASCII の外は `\xHH`）出します。VP6 と Screen Video のフレームの中身、フォントのカーニングは読みません。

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

```
$ node tools/swfdump.js -D test/fixtures/button.swf
  …
     115   34 DefineButton2                      55  ID 4
              ID: 4
              TrackAsMenu: false
              ButtonRecords (4)
                ButtonRecord states=up,hitTest CharacterId=1 Depth=1 Matrix=[a=1 b=0 c=0 d=1 tx=0 ty=0] ColorTransform=[mult=256,256,256,256 add=0,0,0,0]
  …
$ node tools/swfdump.js -D test/fixtures/as-clipevents.swf
  …
      98   26 PlaceObject2                      260  260 バイト
              バイト数: 260
              Depth: 1
              Move: false
              CharacterId: 1
              Name: "mc"
              ClipActions (3)
                ClipActionRecord events=Load
                  0000  ConstantPool count=5
                    [0] "load "
  …
                  0015  Push c0="load "
```

# コードから使う

```js
import { inspectSWF } from './web/inspect.js';
const report = await inspectSWF(bytes);   // { header, summary, tags }
```

`tags` は、スプライトの中のものも、深さ（`depth`）と親のスプライト（`parentSprite`）つきで、ファイルの順に並びます。

`-D` の行は、`web/dump.js` の `dumpTag()` で作れます。フォントの文字コードやストリームの音の形式は、前のタグから引き継ぐので、
1 つの `dumpContext()` で、`tags` を順に渡します。

```js
import { dumpContext, dumpTag } from './web/dump.js';
const ctx = dumpContext(report.header.version);
for (const tag of report.tags) console.log(dumpTag(tag, ctx).join('\n'));   // 字下げは 2 文字ずつ。壊れたタグは例外
```
