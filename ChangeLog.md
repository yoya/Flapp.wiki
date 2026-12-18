[[Home]] > 変更履歴

リリースの詳細は https://github.com/yoya/Flapp/releases にあります。

# 1.4.0（2026-12-19）

互換性の変更はありません。1.3.0 と同じに使えます。

 * **テキストの絵文字**: 絵文字のような、UTF-16 で 2 つの単位になる文字（U+10000 以降）を、1 文字として扱うようにしました。HTML を使うテキストに
   絵文字が入るとフィールド全体が空白になり、HTML を使わない端末のフォントのテキストでは「�」になっていたのを直しています。
 * **iOS の日本語**: 再生ページ・埋め込みの例・比較ページ・解析ページで、iOS の Safari では日本語が □ になっていたのを直しました（`<flapp-player>` の描画には関係しません）。
 * **サンプルの選択欄**: 再生ページと解析ページで、同梱の SWF（`web/samples/`、12 個。音・日本語・絵文字を含む）を選んで動かせます。→ [[使い方|Usage]]
 * **解析ページの見本**: 文字・ビデオ・音の行にも見本を出します。ビデオと音は、詳細で再生できます。→ [SWF インスペクタ](https://github.com/yoya/Flapp/wiki/Inspector)

# 1.3.0（2026-11-22）

再生の動きは変わりません。束ねた版で VP6 のビデオを映すには、`dist/flapp-vp6.js` を束の横に置く必要があります。`Movie.load` を直接使うときは `vp6` オプションが要ります。
構成 `flashlite-1.1`・`flashplayer-12` は無くなりました（中身が同じ `flashlite-2`・`full` を使ってください）。

 * **ライセンス**: MIT ライセンスにしました（`LICENSE`）。VP6 の復号器（`src/video/vp6.js`）と `tools/mkvp6.js` は、これまでどおり LGPL 2.1 以降です。
 * **VP6 の復号器を別のファイルに**: 本体は VP6 の復号器を取り込まず、VP6 のビデオを映すときにだけ読み込みます。束ねた版は `dist/flapp-vp6.js` を束の横に置き、
   束は MIT のコードだけになりました（`full` は 539 KB → 510 KB）。コードから使うときは、`Movie.load` の新しいオプション `vp6` で復号器を渡します
   （渡さなければ、VP6 のビデオは映らず、警告が出ます）。→ [[機能を絞った版|Profiles]]、[[API]]
 * **`tools/swfdump.js -D`**（`--full`）: シェイプのレコード、スタイル、行列と色変換、配置、ボタン、フォントの字形と文字コード、テキストのレコード、
   AVM1 のアクションと AVM2 の ABC の逆アセンブル、音とビデオの頭など、入れ子の項目まで出します。→ [SWF インスペクタ](https://github.com/yoya/Flapp/wiki/Inspector)
 * **構成の整理**: 中身が同じ構成を 1 つにしました。`flashlite-1.1` は `flashlite-2`（Flash Lite 1.1 / 2.0）に、`flashplayer-12` は `full` にまとめています。→ [[機能を絞った版|Profiles]]

# 1.2.0（2026-11-21）

機能の追加だけで、既存の属性・オプション・動きは変わりません。

 * **機能を絞った版**: `npm run build` で、構成ごとに 1 ファイルの束（最小化済み）を `dist/` に作れるようになりました（Flash Player 8 / 12、Flash Lite 1.1 / 2 / 4、
   ビデオ抜き、AS3 抜き、アニメーションだけ など 11 構成）。→ [[機能を絞った版|Profiles]]
 * **Flash Lite の FSCommand2**: `<flapp-player flash-lite>`、`Movie.load` の `fscommand2`、`embed()` の `flashLite` で、FSCommand2 を Flash Lite として実行します。
   付けないときは、これまでどおり（デスクトップ版の実機と同じく）読み飛ばします。

# 1.1.0（2026-11-21）

 * **スマートフォン対応**: 再生ページ・埋め込み・解析ページが、iPhone（Safari）と Android（Chrome）の画面で使えるようになりました（タッチ、画面の幅への縮小、
   画面のキーボード）。
 * **解析ページの見本**: 画像・シェイプ・スプライトのサムネイルとプレビュー。
 * **`tools/swfdump.js`**: `-d`（`--detail`）と `--hex`。
 * **英語版の README**（`README.en.md`）。

版番号 1.0.2 は使っていません（機能の追加なので 1.1.0 にしました）。

# 1.0.1（2026-11-21）

 * SWF インスペクタを `www/` から `web/inspect.html` に移しました。再生ページと解析ページを相互にリンクしました。
 * ファイルとして開いた解析ページに SWF を落とすと、ブラウザが SWF を開いていたのを直しました。ページ全体をドロップ先にしました。

# 1.0.0（2026-11-21）

最初のリリースです。

 * FWS・CWS・ZWS の SWF。図形、ビットマップ、モーフ、文字、ボタン、マスク、ブレンド、9 分割拡大、フィルタ、3D 変形
 * ActionScript 1 / 2（AVM1）と ActionScript 3（AVM2）
 * 音（PCM、ADPCM、MP3）とビデオ（Sorenson H.263、Screen Video、VP6、アルファ付きの VP6）
 * `<flapp-player>` による埋め込みと、信用する SWF の通信の決まり（`allow-networking`・`allow-origins`・`credentials`・`allow-navigation`・`redirect-to`）
 * SWF インスペクタ
