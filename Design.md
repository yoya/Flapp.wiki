[[Home]] > 設計

# 目標

 * SWF を、プラグインなしのブラウザで、実機と同じように再生する
 * 出どころの分からない SWF を、安心して開ける（→ [[安全の方針|Security]]）
 * 依存するパッケージを持たない。束ねずに、ES モジュールのまま動く

# 方針

| 方針 | 中身 |
|---|---|
| 仕様書から書く | 実装のもとは `docs/` の仕様書（SWF File Format Specification v19、AVM2 Overview、Video File Format Specification v10）。コードのコメントに、もとにした章を書く |
| 実機は答え合わせだけに使う | 仕様書に無い挙動は、同じ SWF を実機（Flash Player のデバッガ版）で再生して、`trace()` の出力と画面を突き合わせて決める。実機のコードは解析も移植もしない。確かめた SWF のソースは `test/as/`・`test/as3/` にあり、コメントから引ける |
| 入力を信用しない | 解析は範囲を確かめてから読み、スクリプトは解釈して実行し、すべてに上限を設ける |
| 本体は DOM に依存しない | `src/player/movie.js` は、描画・音・通信・保存・DOM を知らない。それらはホストが `Movie.load` のオプションで渡す |
| 自分では外に出ない | 通信・ページの移動・保存・ファイルの読み込みは、ホストに頼む。ホストが関数を渡さなければ、何も起きない |
| Node.js でも動く | 描画をしなければ Node.js だけで再生できる。テストはこの形で、実機の trace と比べる |
| 機能を外せる | 機能の入り口を境界のモジュールに寄せてあり、差し替えるだけで外せる（→ [機能を絞った版](https://github.com/yoya/Flapp/wiki/Profiles)） |
| LGPL を閉じ込める | 公開された仕様の無い VP6 だけは FFmpeg の移植（LGPL）で、`src/video/vp6.js` 1 つに収める。本体（MIT）はこれを import せず、ホストが `Movie.load` の `vp6` で渡す。VP6 を映すときにだけ読み込む |

# 全体の構成

```
            ┌──────────── web/ ─────────────┐
            │ flapp.js  <flapp-player>・embed │  ← ホスト（ブラウザのページ）
            │   trustedHttp / trustedStorage │     通信・保存の決まり
            │   attachInput / sendKey        │     入力
            └───────┬───────────┬───────────┘
      Movie.load の │ options   │ render(movie)
                    ▼           ▼
┌──────────── src/player/ ────────────┐   ┌──── src/render/ ────┐
│ movie.js  辞書・表示リスト・          │   │ canvas.js  Canvas 2D │
│           タイムライン・実行順・入力   │──▶│ filters.js 画素演算  │
│ drawing / richtext / textedit /     │   └─────────────────────┘
│ sound / video / bitmapops / ...     │   ┌──── src/audio/ ─────┐
└──┬───────────┬───────────┬──────────┘   │ webaudio.js 音の出力 │
   │           │           │              │ decode.js  復号     │
   ▼           ▼           ▼              └─────────────────────┘
src/swf/    src/avm1/   src/avm2/          ┌──── src/video/ ─────┐
解析        AS1/2       AS3                │ flv / h263 / screen │
            (AVM1)      (AVM2)             │ vp6 / webcodecs     │
   │                                       └─────────────────────┘
   ▼
src/shape/paths.js  図形を、塗りごとのパスに組み直す
```

| ディレクトリ | 役目 | DOM |
|---|---|---|
| `src/swf/` | SWF の解析（ヘッダ、圧縮の展開、タグごとの中身） | 使わない |
| `src/shape/` | 図形のレコードを、塗りごと・線ごとのパスに組み直す | 使わない |
| `src/player/` | プレイヤーの本体（辞書、表示リスト、タイムライン、スクリプトの実行順、入力、音とビデオの進行） | 使わない |
| `src/avm1/` | ActionScript 1 / 2 の仮想機械と組み込みのクラス | 使わない |
| `src/avm2/` | ActionScript 3 の仮想機械と組み込みのクラス | 使わない |
| `src/render/` | Canvas 2D による描画と、フィルタの画素演算 | Canvas |
| `src/audio/` | 音の復号と、Web Audio による出力 | Web Audio |
| `src/video/` | FLV の分解と、ビデオの復号（H.263、Screen Video、VP6）。H.264 はブラウザのデコーダ。VP6 の復号器（`vp6.js`）は、本体とは別に読み込む | WebCodecs（H.264 だけ） |
| `src/absent/` | 機能を外した版で、境界のモジュールの代わりに置くもの | |
| `web/` | ページに置く部品（`<flapp-player>`）、再生ページ、解析ページ | 使う |
| `tools/` | 開発用の道具（サーバ、束ねる、テスト用の SWF を作る、実機を動かす、swfdump） | |
| `test/` | テスト、テスト用の SWF、実機の出力 | |
| `docs/` | 仕様書 | |

# データの流れ

1. **読み込み**: `Movie.load(bytes)` → `parseSWF()` がヘッダを読み、CWS / ZWS なら展開して、タグを切り出す（中身はまだ解釈しない）。
   `Movie.stream(source)` では、`readFrames()` が届いた分ずつ同じことを行い、フレームが揃うたびに `Movie` へ渡す。
2. **辞書とタイムライン**: `Movie` がタグを順に見て、定義タグ（DefineShape など）を解釈して辞書に入れ、制御タグ（PlaceObject など）をフレームごとの並びにする。
   ビットマップは非同期で復号する（JPEG / PNG / GIF は、ホストの描画側がブラウザのデコーダで）。
3. **1 フレーム目**: ルートのクリップを作り、1 フレーム目の表示リストを組み、スクリプトを実行する。
4. **進行**: ホストが `movie.advance()` を呼ぶたびに、タイマー・各クリップの再生ヘッド・スクリプト・音・入力の状態を 1 フレーム分進める（→ [[実装|Internals]]）。
5. **描画**: ホストが `renderer.render(movie)` を呼ぶ。描画側は表示リストをたどって描くだけで、プレイヤーの状態を変えない。
6. **入力**: ホストが `movie.mouseMove()`・`keyDown()` などを呼ぶ。ボタンやクリップのイベント、スクリプトが、その場で動く。

スクリプトから見えるオブジェクト（AS2 の `MovieClip`、AS3 の `Sprite` など）は、表示リストの実体を包むだけです。位置やフレームなどの状態は
プレイヤーの側が持ち、スクリプトのクラスはそれを読み書きします（AS3 では `obj.display === d`、`d.as3 === obj` の 1 対 1）。

# 単位と形式

| もの | 形式 |
|---|---|
| 座標 | twips（1 px = 20 twips）。`Movie` の入力も twips |
| 行列 | `{ a, b, c, d, tx, ty }`（tx・ty は twips） |
| 3D の行列 | 16 個の数の配列。並びは `Matrix3D.rawData` と同じ列優先。単位は px |
| ビットマップ | `{ type: 'bitmap', width, height, rgba, version }`（乗算済みでない RGBA。書き換えたら `version` を進め、描画側が画像を作り直す） |
| SWF 5 以前の文字列 | バイト列のまま（JS の文字列の 1 文字 = 1 バイト）。名前の照合や長さはバイト単位で、画面や trace に出すときだけ Unicode に直す |
