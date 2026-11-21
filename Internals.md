[[Home]] > 実装

モジュールごとのしくみです。全体の構成は [[設計|Design]]、スクリプトの仮想機械は [[ActionScript]] を見てください。

# 解析（src/swf/）

| モジュール | 中身 |
|---|---|
| `reader.js` | 基本のデータ型（仕様 1 章）。整数、固定小数、ビット単位の値、矩形・行列・色変換。範囲の外を読むと、必ず `SWFError` |
| `parse.js` | ヘッダとタグの切り出し（仕様 2 章）。FWS / CWS / ZWS を見分けて展開し、タグをバイト列のビューとして返す（中身は解釈しない） |
| `inflate.js` | zlib の展開。出力は上限で打ち切る（展開爆弾への備え）。AS3 の `ByteArray.uncompress` 用に同期版もある |
| `lzma.js` | LZMA の展開（ZWS）。7-Zip の LZMA 仕様書の参照デコーダと同じ手順。出力の長さが分かっているので、辞書は出力のバッファをそのまま使う |
| `shape.js` | DefineShape 1〜4（仕様 6〜7 章） |
| `morph.js` | DefineMorphShape 1・2 と、比率に応じた中間の図形（仕様 9 章） |
| `bitmap.js` | ビットマップ（仕様 8 章）。可逆形式は RGBA に展開する。JPEG / PNG / GIF は復号器を持たず、正規化したバイト列と寸法を返す |
| `text.js` | フォントとテキスト（仕様 10 章）。字形を図形に、端末のフォントの寸法 |
| `display.js` | PlaceObject 1〜3、RemoveObject、ボタン、フィルタの並び、ブレンドモード（仕様 3 章） |
| `sound.js` | 音のタグ（仕様 11 章） |
| `video.js` | ビデオのタグ（仕様 14 章） |
| `legacy.js` | SWF 5 以前の文字列（文字コードの指定が無いので、バイト列のまま持つ） |
| `tagnames.js` | タグの番号と名前（仕様 付録 B） |

# 図形（src/shape/paths.js）

SWF の辺は「左右どちらにどの塗りがあるか」（fill0 / fill1）を持つだけで、塗りごとの輪郭になっていません。そこで辺を塗りごとに集め（fill0 の側は向きを反転）、
端点をつないで閉じた輪郭にします。途中でスタイルの表が差し替わる（NewStyles）と層が変わり、後の層が上に描かれます。
描画 API（`lineTo` など）の図形（`src/player/drawing.js`）も同じ形式にして、同じ描画で描きます。

# プレイヤー（src/player/movie.js）

## 辞書とタイムライン

`Movie` はタグを順に見て、定義を辞書（キャラクタ ID → 定義）に、制御タグをフレームごとの操作の並びにします。スプライト（DefineSprite）も、同じ形の
タイムラインを持ちます。フレームラベル、シーン（DefineSceneAndFrameLabelData）、書き出し名（ExportAssets）、AS3 のクラス名（SymbolClass）も、ここで集めます。
共有ライブラリを読み込む SWF（ImportAssets）は、取り込んでからルートを作ります。

## 表示リスト

| クラス | 中身 |
|---|---|
| `DisplayObject` | 表示オブジェクトの基本（深度、行列、色変換、比率、名前、マスク、フィルタ、ブレンド） |
| `MovieClip` | ムービークリップ（ルート、スプライト、ボタン、AS3 の `Sprite`）。子を深度の順に持つ |
| `TextField` | テキストフィールド（DefineEditText と、スクリプトが作るもの） |
| `VideoObject` | ビデオ（DefineVideoStream と、スクリプトが作る `Video`） |

 * 先へ進むときは、そのフレームの操作（PlaceObject・RemoveObject）を順に当てます。
 * 前のフレームへ戻るときは、1 フレーム目から戻り先までの操作を仮にたどって「あるべき表示リスト」を求め、深度とキャラクタが同じ子はそのまま残し
   （子のタイムラインは続きから進む）、それ以外を入れ替えます。
 * スクリプトが作ったクリップ（深度 16384 以上）は、タイムラインの管理の外です。
 * AS1 / AS2 のレベル（`_level0` がルート。`loadMovieNum` などで上に重ねる）と、AS3 のステージ（ルートを子に持つ入れ物）を持ちます。

## フレームの進め方

`advance()` は 1 フレームを次の順に進めます。

1. タイマー（`setInterval`、AS3 の `Timer`）と、最後まで再生した `NetStream` の通知
2. 各クリップの再生ヘッドを進める（**新しく作られたクリップから、ルートが最後**）。AS1 / AS2 の `onEnterFrame`・`onClipEvent(enterFrame)` と、
   フレームのアクションを、ここで待ち行列に積む
3. AS3: `enterFrame` を配る（再生ヘッドが進んだ後。実機で確認）
4. AS3: フレームの後半（`frameConstructed` → フレームスクリプト → `exitFrame`）
5. 待ち行列のアクションを実行する（AS1 / AS2）
6. このフレームのアクションが全部済んだ後に行う処理（`loadMovie` の `onLoadInit` など）、前のフレームまでに予約された処理（読み込みの失敗の通知など）
7. 音: ストリーム音を各クリップの今のフレームに合わせ、鳴り終わった音を片付ける（`onSoundComplete`）
8. 変数と結び付いたテキストフィールドに、変数の値を写す
9. キャレットの点滅
10. ボタンの状態（マウスが動かなくても、ボタンの方が現れたり消えたりする）

各段階は例外を閉じ込めて（`#guard`）、ひとつのスクリプトの失敗でフレーム全体が止まらないようにしています。

## スクリプトの実行順（AS1 / AS2）

 * DoInitAction は、通常のアクションより先に、スプライトごとに 1 回だけ実行します。
 * 待ち行列（アクション、`onClipEvent`、`onEnterFrame` などのメソッド）は、実行中に積まれたものも含めて空になるまで実行します。
 * 取り除かれたクリップのアクションは実行しません（`unload` だけは実行します）。
 * マウスを押したとき: 全クリップの `mouseDown`（新しいクリップから、ルートが最後）→ `Mouse` のリスナー → 押されたものの `press`。

## スクリプトの実行順（AS3）

 * フレームスクリプトの順は、そのフレームで取り除かれたクリップが先で、あとは表示リストの順（親が先、子は下から上）。
 * `gotoAndPlay` などでフレームを移すと、移した先のフレームの後半（`frameConstructed`・フレームスクリプト・`exitFrame`）が、その場で行われます。
   自分のフレームスクリプトの中で頼まれた移動は、スクリプトが終わってから行います（最後に頼まれたものだけ）。
 * 最終フレームより先を指定すると、最終フレームへ移りますが、そのフレームのスクリプトは実行しません（実機で確認）。
 * 表示リストに入ったが、まだコンストラクタを呼んでいないクリップを覚えておき、フレームの後半の最初にまとめて作ります。

## 入力

 * **マウス**: いちばん手前で当たったものを探します（図形の塗りの内側の判定、マスク、`hitArea`、ボタンの当たり判定の状態）。
   ボタンとボタンのイベントを持つクリップは、押してから離すまで、ほかのものに反応させません（`press`・`release`・`releaseOutside`・
   `rollOver`・`rollOut`・`dragOver`・`dragOut`）。`startDrag` もここで動かします。
 * **キー**: ボタンの `keyPress`、`Key` のリスナー、AS3 の `KeyboardEvent`。Tab は、入力フィールドの間を表示の順に移ります。
 * **テキスト**: フォーカス、キャレット、選択、`restrict`・`maxChars`、IME の変換中の文字列、コピー・切り取り・貼り付け、
   ホイールのスクロール（`src/player/textedit.js`）。

## 読み込み

`loadMovie`・`Loader` などの読み込みは、ホストの `network.load` に頼みます（→ [[API]]）。読めた中身が SWF なら、それ用のライブラリ（辞書）を作って
クリップに読み込みます。AS3 の SWF のクラスは、このムービーの仮想機械に足して動かします（子のアプリケーションドメインと同じく、同じ名前のクラスは
読み込んだ側のものを使います）。AS1 / AS2 の SWF を AS3 から読み込んだときは、表示はしますが、スクリプトは動かしません。

# テキスト

| モジュール | 中身 |
|---|---|
| `swf/text.js` | DefineFont 1〜3・DefineText・DefineEditText。埋め込みのフォントは字形を図形にして描く。端末のフォントは、行の高さと基準線の位置に、実機（mac の日本語の環境）でフォントの名前ごとに測った値を使う |
| `player/richtext.js` | 文字ごとの書式と HTML の変換（`htmlText`、`<p>`・`<font>`・`<b>`・`<li>`・`<a>`・`<img>` など、`StyleSheet`） |
| `player/textedit.js` | 入力の編集（`restrict`、クリックの位置からキャレットへ、上下の移動） |

`_sans`・`_serif`・`_typewriter` は Helvetica・Times・Courier で描きます。文字の幅はブラウザのフォントで測ります（`CanvasRenderer.prepare` が
`movie.measureText` に入れる）。SWF 5 以前の文字列は、指定された文字コードで Unicode に直してから描きます。

# 描画（src/render/）

`canvas.js` の `CanvasRenderer` は、表示リストをたどって Canvas 2D で描くだけで、状態は持ちません（画像のキャッシュを除く）。

 * **マスク・ブレンド・フィルタ**: 対象を別のキャンバス（レイヤー）に描いてから合成します。
 * **フィルタ**（`filters.js`）: ぼかし・影・光彩・ベベル・グラデーション光彩・グラデーションベベル・色行列・畳み込み・変位マップを、DOM を使わない
   画素演算で行います。ベベル系とグラデーション光彩の向きと合成は、実機の画面から求めた規則によります。
 * **9 分割拡大**（DefineScalingGrid）: 実機の画面から求めた規則で描きます。四隅は拡大せず、辺は一方向、中央は両方向に伸ばします。線幅は拡大しません。
   回転や傾きがあるときは、9 分割せず普通に拡大します。
 * **グラデーション**: 範囲の外（reflect / repeat）は、描く範囲を覆う数だけ周期を並べた色の指定で描きます。linearRGB は、色の指定の間に、
   線形の色空間で補間した色を足して近づけます。
 * **古い SWF のビットマップ塗り**: SWF 8 未満は、実機の画面から求めた規則で、色を引く位置と補間を変えます（メインのタイムラインが 2 フレーム以上だと
   補間しない、など）。
 * **3D**: AS3 の `z`・`rotationX` / `rotationY`・`Matrix3D` を、透視投影して描きます（計算は `src/player/matrix3d.js`）。
 * **ビデオ**: `matchPlayer` のとき、整数倍に置いた埋め込みの H.263 / VP6 を、実機と同じに横方向だけ右隣の画素と混ぜて描きます。

# 音（src/player/sound.js、src/audio/）

 * `SoundMixer` が、どの音がいつまで鳴っているかを追います。出力が無くても（Node.js でも）、スクリプトから見える再生位置や、鳴り終わりの通知は動きます。
 * イベント音（StartSound、`Sound.start`）、ストリーム音（SoundStreamBlock。クリップのフレームに合わせる）、ボタンの音、エンベロープ、音量・パン。
 * 復号: PCM と ADPCM は `src/audio/decode.js` が行います。MP3 はフレームの見出しだけを読み、復号はブラウザ（`decodeAudioData`）に任せます。

# ビデオ（src/player/video.js、src/video/）

| モジュール | 中身 |
|---|---|
| `video/flv.js` | FLV の分解（Video File Format Specification v10） |
| `video/h263.js` | Sorenson H.263（SWF 仕様 14 章と ITU-T H.263） |
| `video/screen.js` | Screen Video 1・2（SWF 仕様 14 章、付録 C） |
| `video/vp6.js` | VP6（VP6F）とアルファ付きの VP6（VP6A）。FFmpeg の移植（LGPL 2.1 以降）。ほかのモジュールを読み込まない 1 つのファイルで、本体は import しない |
| `video/webcodecs.js` | H.264。ブラウザのデコーダ（WebCodecs）に任せる |
| `player/video.js` | フレームを順に復号して、描画が使える画像にする。埋め込みのビデオ（DefineVideoStream / VideoFrame）と FLV の再生（`NetStream`） |

復号に失敗したフレームは捨てて、前の絵を出し続けます。

VP6 の復号器は、`player/video.js` の `vp6Source` が、ホストが `Movie.load` の `vp6` で渡した関数を、VP6 のビデオを映すときに 1 回だけ呼んで用意します
（読み込み中は絵を出さず、読み込めたら、その時点のフレームから映します）。埋め込みの VP6 があれば、`Movie.load` が読み込みを待ちます。
VP6 の復号器は別のファイルなので、復号の失敗は、例外のクラスではなく名前（`VideoError`）で見分けます。

# ビットマップの操作（src/player/bitmapops.js）

AS3 と AS2 の `BitmapData` で共通の画素の操作です（`copyPixels`、`copyChannel`、`colorTransform`、`threshold`、`floodFill`、`paletteMap`、`merge`、`compare`、`noise`、`scroll` など）。
表示オブジェクトを描き込む `draw` は、描画側（`Movie.load` の `rasterize`）に頼みます。
実機はアルファを掛けた値（乗算済み）で持つので、半透明の画素は書き込んだ色と少し違う色が読めます。ここでは書き込むときにその往復を行って、同じ値にします。
規則は、実機の AS3 の `BitmapData` で確かめました。
