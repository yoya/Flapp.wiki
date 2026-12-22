[[Home]] > テスト

Flapp のテストは、**実機の出力を答えにする**のが基本です。同じ SWF を実機（Adobe Animate に付いている Flash Player のデバッガ版 35.0.0.60）で
再生して取った `trace()` の出力を `test/expected/` にコミットしておき、Flapp の出力と比べます（画面は、手元で撮って比べます）。
実機の trace はコミットしてあるので、テストを走らせるだけなら実機は要りません。

# 走らせる

```
npm test          # node --test
```

Node.js だけで動きます（描画はしません。trace、表示リストの状態、復号の結果などを比べます）。2.2.0 の時点で 555 件、今の main で 556 件です。

# 中身

| ファイル | 確かめること |
|---|---|
| `as.test.js` | ActionScript 1 / 2。`test/as/*.as` をコンパイルした SWF の trace を、実機の trace と比べる |
| `as3.test.js` | ActionScript 3。`test/as3/*.as` で同じく |
| `avm1.test.js`・`avm2.test.js` | 実機では確かめられないもの（上限を超えたとき、JS の側に影響しないこと、資料に基づくもの） |
| `button.test.js` | ボタンのイベント。入力の手順を与えて、実機に同じ入力を送って取った trace と比べる |
| `textinput.test.js` | テキストフィールドへの入力（フォーカス、打鍵、選択、`restrict`、`maxChars`） |
| `parse`・`reader`・`shape`・`morph`・`display`・`text`・`bitmap`・`drawing`・`filters`・`filterspec`・`movie` | 解析、図形、描画 API、フィルタ、表示リストなど |
| `stream.test.js` | 届いた分ずつの解析（全部まとめて読んだ結果と同じになること）と、ストリーミング再生（少しずつ送ったときの実機の trace と比べる） |
| `sound.test.js` | 音のタグ、復号（ADPCM は ffmpeg の復号結果と比べる）、鳴らす時機 |
| `video.test.js` | H.263・Screen Video・VP6 の復号（ffmpeg で復号した結果と比べる）、埋め込みのビデオ、FLV |
| `netlocal.test.js` | 通信で送る中身（メソッド、URL、Content-Type、ヘッダ、本文）。実機が送った内容と照らした値 |
| `view.test.js` | ステージの置き方（`scaleMode`・`align`）、枠の大きさと合わせ方、全画面の出入り、全画面でのキーの制限、線の太さの丸め方 |
| `outline.test.js`・`nearest.test.js` | 図形と線の輪郭、補間しないビットマップの色の引き方 |
| `shared.test.js` | SharedObject の保存と読み戻し |
| `web.test.js` | 埋め込み（`web/flapp.js`）の、信用する SWF の通信と保存の決まり、`<flapp-player>` のストリーミング再生、枠の大きさ、全画面 |
| `profiles.test.js` | 機能を絞った版。構成ごとに全部のテスト用の SWF を動かす（→ [機能を絞った版](https://github.com/yoya/Flapp/wiki/Profiles)） |
| `inspect.test.js`・`swfdump.test.js`・`dump.test.js` | SWF インスペクタ |
| `fixtures.test.js` | コミット済みのテスト用の SWF が生成器の出力と一致し、実機の期待値が揃っていること |
| `samples.test.js` | 再生ページと解析ページのサンプル（`web/samples/`）。一覧の形、元の SWF か `tools/mksamples.js` の出力と一致すること、警告なしで読めること |

# テスト用の素材

| 場所 | 中身 | 作り方 |
|---|---|---|
| `test/fixtures/*.swf` | テスト用の SWF（244 本） | 下の 3 つ |
| `test/as/*.as` | ActionScript 1 / 2 のソース（85 本） | `node tools/mkas.js` で `as-*.swf` に |
| `test/as3/*.as` | ActionScript 3 のソース（100 本） | `node tools/mkas3.js` で `as3-*.swf` に |
| `tools/mkfixtures.js` | 図形・表示リスト・アクション・音・ビデオなどの SWF を、仕様書どおりにバイト列で組む | `npm run fixtures` |
| `test/expected/*.trace.txt` | 実機の trace（227） | `npm run oracle` |
| `test/expected/*.drip.txt` | 少しずつ送った SWF の、実機の trace（23） | localhost のサーバから、1 フレームずつ間を空けて送って取る |
| `test/expected/*.png` | 実機の画面（git の対象外。手元で撮る） | `npm run oracle` |
| `tools/assets/` | 音とビデオの素材と、ffmpeg で復号した答え | `tools/mkfixtures.js` と `tools/mksamples.js`、`tools/mkvp6.js` |

 * `mkas.js`・`mkas3.js` は、FFDec（JPEXS Free Flash Decompiler）の取り込み機能でコンパイルします（Java と FFDec が要る。場所は環境変数 `FFDEC_CLI`）。
   ソースの先頭のコメントで、SWF のバージョン・ステージの大きさ・スプライトなどを指定できます（書き方は各ファイルの冒頭）。
 * `mkfixtures.js` の多フレームの SWF は、10 フレーム目までに絵が止まるように作ってあります（実機の画面は再生を始めて数秒後に撮るので）。
 * VP6 には、コミットできる素材が無い（ffmpeg に VP6 のエンコーダは無く、世の中のサンプルは他人の著作物）ので、`tools/mkvp6.js` が作ります。
   復号器のレンジ符号を「読ませたいビットを返す」ものに差し替えて復号器を 1 回走らせ、復号器のいろいろな経路を通る素材を作ります。

# 実機との照合

## trace と画面（tools/oracle.js）

```
node tools/oracle.js [--player <.app>] [--wait <ms>] [--out <dir>] [swf ...]
```

macOS 専用です。実機で SWF を再生し、trace と、ウィンドウの画像を `test/expected/` に保存します。

 * trace は `~/mm.cfg` の `TraceOutputFileEnable=1` が前提です。
 * `flashlog.txt` は全プレイヤーで共有で、起動時に空にされるので、1 本ずつ順に実行します。
 * 終了させるのは自分が起動したプロセスだけです。

## 入力を与える（tools/oracle-input.js）

```
node tools/oracle-input.js <swf> [--out <dir>]
```

SWF と同じ場所の `<名前>.input.json`（`["move", x, y]`、`["down"]`、`["up"]`、`["key", "a"]`、`["shot", "名前"]` の並び）を実機に送って、
trace を `<名前>.input.trace.txt` に保存します。合成した入力を送るので、アクセシビリティの許可が要り、実行中はマウスとキーボードに触れられません。

## 画面を比べる（web/compare.html）

`http://127.0.0.1:8123/web/compare.html` は、テスト用の SWF を Flapp で描いて、実機の画面と並べ、違う画素を数えます。

 * チャンネルの差が 32 を超える画素を「不一致」と数えます。
 * 多フレームの SWF は 10 フレーム目で比べます。
 * `?only=名前の一部` で絞れます。`?list=<JSON の URL>` で、テスト用以外の SWF も比べられます（`[{ name, swf, png, frame }]`）。

## 通信

通信を伴う SWF は、外のネットワークに出られないようにした環境（ループバックだけ）で実機を動かし、`127.0.0.1` の受信サーバで、実機が送った中身を記録して
比べています（`test/netlocal.test.js`）。Flapp の側は、`redirect-to` で宛先を受信サーバに切り替えて、同じように記録できます（→ [[安全の方針|Security]]）。

## 実物の SWF

テスト用の SWF のほかに、手元の SWF 群（2.2.0 の検証では 1,570 本）を前の版と今の版で再生して、trace・警告・エラー・通信の要求が変わっていないかを比べています。
このときも、通信はすべて localhost の受信サーバに閉じています。
