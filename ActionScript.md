[[Home]] > ActionScript

Flapp は、ActionScript 1 / 2 を AVM1 で、ActionScript 3 を AVM2 で動かします。どちらを使うかは、FileAttributes タグの ActionScript3 のフラグで決めます
（1 つの SWF で両方を動かすことはありません）。

どちらも、バイトコードを**命令 1 つずつ解釈して実行**します。`eval`・`new Function`・JavaScript へのコード生成は使いません。上限は [[安全の方針|Security]] にあります。

# AVM1（ActionScript 1 / 2）

| モジュール | 中身 |
|---|---|
| `src/avm1/interp.js` | インタプリタ（仕様 5 章）。スタック、レジスタ、`DefineFunction` / `DefineFunction2`、`with`、`try`、タイマー |
| `src/avm1/object.js` | オブジェクト、関数、配列。プロパティは専用の `Map` に持ち、属性（列挙しない・消せない・読むだけ）を付けられる |
| `src/avm1/convert.js` | 型の変換と比較。SWF のバージョンで結果が変わるものがあるので、すべてバージョンを見る |
| `src/avm1/globals.js` | 組み込みのオブジェクトと大域の関数 |
| `src/avm1/clip.js` | スクリプトから見たムービークリップ（表示リストの実体を包む） |
| ほか | `date`・`textfield`・`sound`・`video`・`net`・`xml`・`stage`・`menu`・`geom`・`filters` |

## バージョンによる違い

AVM1 は、SWF のバージョンで挙動が変わります。Flapp は SWF のバージョンを見て、実機に合わせています（例）。

 * SWF 4 では、0 で割ると `#ERROR#`、比較の結果は 1 / 0
 * SWF 7 より前では、名前の大文字・小文字を区別しない
 * SWF 6 以降の文字列は UTF-8。SWF 5 以前はバイト列のまま持ち、画面と trace に出すときだけ指定の文字コードで直す（→ [[実装|Internals]]）

命令は SWF のバージョンで制限しないので、SWF 4 のタグの中で SWF 5 相当の命令を使う SWF（Flash Lite 1.1）もそのまま動きます。

## 組み込み

| 種類 | 名前 |
|---|---|
| 基本 | `Object`、`Function`、`Array`、`String`、`Number`、`Boolean`、`Math`、`Date`、`Error` |
| 大域の関数 | `trace`、`getTimer`、`setInterval`・`clearInterval`、`setTimeout`・`clearTimeout`、`escape`・`unescape`、`parseInt`・`parseFloat`、`isNaN`・`isFinite`、`updateAfterEvent`、`ASSetPropFlags` |
| 表示 | `MovieClip`、`TextField`、`TextFormat`、`TextField.StyleSheet`、`Video`、`Color`、`Stage`、`Selection` |
| 入力 | `Key`、`Mouse`、`ContextMenu`・`ContextMenuItem`（組み立てられるが、表示はしない） |
| 音・ビデオ | `Sound`、`NetConnection`・`NetStream`（FLV の再生。RTMP は無い） |
| データと通信 | `LoadVars`、`XML`・`XMLNode`、`MovieClipLoader`、`SharedObject`、`loadMovie`・`loadVariables`・`getURL`（ホストに任せる） |
| 環境 | `System`（`System.capabilities` は固定の値）、`flash.external.ExternalInterface`（`available` は偽。実機のスタンドアロン版と同じ） |
| Flash 8 | `flash.geom`（`Point`・`Rectangle`・`Matrix`・`ColorTransform`・`Transform`）、`flash.display.BitmapData`、`flash.filters`（9 種）、`MovieClip.filters`・`transform`・`attachBitmap`・`beginBitmapFill` |
| Flash Lite | FSCommand2（ホストが `fscommand2` を渡したときだけ。→ [使い方](https://github.com/yoya/Flapp/wiki/Usage)） |

## イベント

`onClipEvent`、ボタンの `on(…)`、`onEnterFrame`・`onPress` などのメソッド、`Mouse`・`Key` のリスナーを、実機と同じ順に呼びます（→ [[実装|Internals]]）。

# AVM2（ActionScript 3）

| モジュール | 中身 |
|---|---|
| `src/avm2/abc.js` | ABC（バイトコードのファイル）の解析（AVM2 Overview 4 章）。個数は残りのバイト数で頭打ちにする |
| `src/avm2/ops.js` | 命令の名前とオペランドの形（5 章） |
| `src/avm2/interp.js` | 命令の実行。呼び出しごとに、局所変数・演算スタック・スコープスタックを持つ |
| `src/avm2/vm.js` | ABC の読み込み、クラスの組み立て、名前空間つきのプロパティの読み書き、型の変換 |
| `src/avm2/object.js` | オブジェクト、クラス、関数、配列、`Vector`。プロパティは「名前空間のキー\|名前」をキーにした `Map` に持つ |
| `src/avm2/flash.js` | `flash.*` のクラスと、表示リストとの橋渡し（`obj.display === d`、`d.as3 === obj`） |
| ほか | `toplevel`・`regexp`・`json`・`xml`・`xmldoc`・`date`・`vector`・`bytes`・`geom`・`geom3d`・`bitmap`・`filters`・`text`・`media`・`net`・`video`・`displayext`・`stdlib`・`utils` |

 * **遅延の初期化**: DoABC のスクリプトは、その定義（クラスや関数）が最初に参照されたときに初期化します。
 * **例外**: 実機と同じ番号（`errorID`）の `Error` を投げます（`TypeError #1009`、`ReferenceError #1065` など）。
 * **正規表現**: 自前で解析・照合します。文法は実機（JavaScript 互換の設定の PCRE）に合わせます（`$` は末尾の改行の手前にも合う、`[]` は何にも合わない、など）。
 * **E4X**: `XML`・`XMLList` を自前の木で持ちます（`x.item`、`x.@id`、`x..item`、名前空間）。

## 組み込み

| パッケージ | クラス |
|---|---|
| （トップレベル） | `Object`、`Class`、`Function`、`Array`、`String`、`Number`・`int`・`uint`、`Boolean`、`Math`、`Date`、`RegExp`、`JSON`、`XML`・`XMLList`・`QName`・`Namespace`、`Vector.<T>`、`Error` とその派生（`ArgumentError`・`DefinitionError`・`EvalError`・`RangeError`・`ReferenceError`・`SecurityError`・`SyntaxError`・`TypeError`・`URIError`・`VerifyError`・`UninitializedError`）、大域の関数 |
| `flash.display` | `DisplayObject`、`InteractiveObject`、`DisplayObjectContainer`、`Sprite`、`MovieClip`、`Shape`、`SimpleButton`、`MorphShape`、`Bitmap`、`BitmapData`、`Loader`、`LoaderInfo`、`Stage`、`Graphics`、`GraphicsPath`、`FrameLabel`、`Scene`、定数のクラス（`BlendMode` など） |
| `flash.events` | `Event`、`EventDispatcher`、`MouseEvent`、`KeyboardEvent`、`FocusEvent`、`TextEvent`、`TimerEvent`、`ProgressEvent`、`IOErrorEvent`、`SecurityErrorEvent`、`HTTPStatusEvent`、`NetStatusEvent`、`AsyncErrorEvent`、`ErrorEvent`、`DataEvent`、`StatusEvent`、`ContextMenuEvent`、`FullScreenEvent`、`UncaughtErrorEvent` |
| `flash.geom` | `Point`、`Rectangle`、`Matrix`、`ColorTransform`、`Transform`、`Matrix3D`、`Vector3D`、`PerspectiveProjection`、`Utils3D` |
| `flash.filters` | `BlurFilter`、`DropShadowFilter`、`GlowFilter`、`BevelFilter`、`GradientGlowFilter`、`GradientBevelFilter`、`ColorMatrixFilter`、`ConvolutionFilter`、`DisplacementMapFilter` と定数のクラス |
| `flash.text` | `TextField`、`TextFormat`、`StyleSheet`、`StaticText`、`Font`、`TextLineMetrics` と定数のクラス |
| `flash.media` | `Sound`、`SoundChannel`、`SoundTransform`、`SoundMixer`、`SoundLoaderContext`、`ID3Info`、`Video`、`Camera`・`Microphone`（使えない） |
| `flash.net` | `URLLoader`、`URLRequest`、`URLVariables`、`URLRequestHeader`、`URLStream`、`SharedObject`、`NetConnection`、`NetStream`、`LocalConnection`、`FileReference`、`navigateToURL`・`sendToURL` など |
| `flash.utils` | `ByteArray`（zlib / deflate の圧縮・展開。AMF は無い）、`Dictionary`、`Timer`、`Proxy`、`getTimer`・`getQualifiedClassName`・`setTimeout` など |
| `flash.system` | `Capabilities`（固定の値）、`ApplicationDomain`、`LoaderContext`、`Security`、`System`、`IME` |
| `flash.ui` | `Keyboard`、`Mouse`、`MouseCursor`、`ContextMenu`、`ContextMenuItem` |
| `flash.xml` | `XMLDocument`、`XMLNode`、`XMLNodeType` |
| ほか | `flash.external.ExternalInterface`、`flash.desktop.Clipboard`、`flash.printing.PrintJob`、`flash.accessibility` |

値と既定値は、playerglobal の API の一覧と、実機の trace（`test/as3/apiprobe*.as`）に合わせています。
この環境で使えない機能（カメラ、マイク、印刷など）は、動作の無い代用です。

# 実機との違い

 * AVM2 のバイトコードの検証（VerifyError）はしません。定義の無いクラスを参照したときは、実行の途中で見つけるので、実機と違う例外になることがあります
   （実機は、親クラスが無いクラスを定義する段階で #1014。Flapp は、そのクラスの初期化の途中で #1065）。
 * `Loader` で読み込んだ AS1 / AS2 の SWF のスクリプトは動かしません（表示だけします）。
 * AS3 の `ApplicationDomain` は分けません（読み込んだ SWF のクラスは、いつも子のドメインとして扱います）。

ほかは [[既知の問題|Known-Issues]] にあります。
