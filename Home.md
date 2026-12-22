# 紹介

Flapp は、Flash の SWF ファイルをブラウザで再生する Flash Player です。JavaScript だけで書かれていて、依存するパッケージはありません。
ページに `<flapp-player>` 要素を置くと、Flash の `<embed>` の代わりに SWF を再生します。

Flapp は、Claude Code に Flash の仕様書（SWF File Format Specification v19、AVM2 Overview、Video File Format Specification v10）を渡して作られました。
仕様書に書かれていない挙動は、同じ SWF を実機（Adobe Animate に付いている Flash Player のデバッガ版）で再生し、`trace()` の出力や画面と突き合わせて合わせています。
実機は挙動を確かめるためだけに使い、そのコードは解析も移植もしていません。

この wiki は、2.2.0（2026 年 12 月）に合わせて書いています。まだリリースしていない変更は、「2.2.0 より後」と書いています（→ [変更履歴](https://github.com/yoya/Flapp/wiki/ChangeLog)）。

# 機能

 * **ファイル**: 無圧縮（FWS）、zlib 圧縮（CWS）、LZMA 圧縮（ZWS）の SWF
 * **表示**: 図形（単色・グラデーション・ビットマップの塗りと線）、ビットマップ、モーフ、文字（静的なテキストとテキストフィールド、`htmlText`、スタイルシート）、
   ボタン、マスク、ブレンド、9 分割拡大、シーン、フィルタ（ぼかし・影・光彩・ベベル・グラデーション光彩・グラデーションベベル・色行列・畳み込み・変位マップ）、3D 変形
 * **スクリプト**: ActionScript 1 / 2（AVM1）と ActionScript 3（AVM2）。命令を 1 つずつ解釈して実行します（`eval` やコード生成はしません）
 * **音**: イベント音とストリーム音（PCM、ADPCM、MP3）
 * **ビデオ**: 埋め込みのビデオと FLV（Sorenson H.263、Screen Video、VP6、アルファ付き VP6。ブラウザでは H.264 も）
 * **入力**: マウス、キーボード、タッチ（スマートフォン）
 * **安全**: SWF は、既定では信用できない入力として扱います。通信もページの移動もしません。→ [[安全の方針|Security]]
 * **機能を絞った版**: 使わない機能を外して、読み込む JavaScript を小さくできます（Flash Lite 1.1 / 2.0 / 4、Flash Player 8 相当など）。→ [[機能を絞った版|Profiles]]
 * **SWF インスペクタ**: SWF の中身を表にするページと、コマンド（`tools/swfdump.js`）。→ [[SWF インスペクタ|Inspector]]

# かんたんな例

```html
<script type="module" src="web/flapp.js"></script>
<flapp-player src="movie.swf"></flapp-player>
```

ES モジュールを読むので、ファイルとしてではなく http で配信してください。手元で試すなら、リポジトリで次を実行して `http://localhost:8123/web/index.html` を開きます。

```
npm run serve
```

# ドキュメント

| ページ | 内容 |
|---|---|
| [インストール](https://github.com/yoya/Flapp/wiki/Install) | 動作環境、入手、手元での実行 |
| [使い方](https://github.com/yoya/Flapp/wiki/Usage) | 再生ページ、`<flapp-player>` の埋め込み、スマートフォン、Flash Lite の FSCommand2 |
| [API](https://github.com/yoya/Flapp/wiki/API) | コードから使う（`Movie.load` のオプション、入力、描画・音・ビデオの出力） |
| [安全の方針](https://github.com/yoya/Flapp/wiki/Security) | 信用しない入力、実行の上限、信用するときの通信の決まり |
| [機能を絞った版](https://github.com/yoya/Flapp/wiki/Profiles) | 構成、大きさ、作り方、しくみ |
| [SWF インスペクタ](https://github.com/yoya/Flapp/wiki/Inspector) | 解析ページ（`web/inspect.html`）と `tools/swfdump.js` |
| [設計](https://github.com/yoya/Flapp/wiki/Design) | 全体の構成、層の分け方、設計の方針 |
| [実装](https://github.com/yoya/Flapp/wiki/Internals) | モジュールごとのしくみ、フレームの進め方、描画 |
| [ActionScript](https://github.com/yoya/Flapp/wiki/ActionScript) | AVM1 / AVM2 の実装と、組み込みのクラス |
| [タグ](https://github.com/yoya/Flapp/wiki/Tags) | SWF のタグごとの対応 |
| [テスト](https://github.com/yoya/Flapp/wiki/Testing) | テストと、実機との照合のしかた |
| [既知の問題](https://github.com/yoya/Flapp/wiki/Known-Issues) | 未対応のもの、実機と違うところ |
| [FAQ](https://github.com/yoya/Flapp/wiki/FAQ) | よくある質問（埋め込み、大きさと全画面、表示、音と入力、警告の意味） |
| [変更履歴](https://github.com/yoya/Flapp/wiki/ChangeLog) | リリースの履歴 |
| [資料](https://github.com/yoya/Flapp/wiki/SWF) | 仕様書、関連プロジェクト |

# 動作環境

 * ブラウザ: ES モジュールと Canvas 2D が使えるもの（Chrome、Safari、Firefox など）。スマートフォンの iPhone（Safari）・Android（Chrome）の画面にも合わせてあります
 * Node.js（22 で確認）: 開発用のサーバ、テスト、道具に使います。描画をしなければ、Node.js だけでも再生できます

詳しくは [[インストール|Install]] を見てください。

# ダウンロード

 * https://github.com/yoya/Flapp （ソースコード）
 * https://github.com/yoya/Flapp/releases （リリース）

# 既知の問題

 * 端末のフォントで決まる文字の寸法など、実機と同じにならないところがあります
 * AVM2 のバイトコードの検証（VerifyError）はしません。定義の無いクラスを参照したときの例外が、実機と違うことがあります
 * スマートフォンへの対応は、パソコンのブラウザをスマートフォンの画面の大きさ・タッチ入力にしたものと、iOS シミュレータで確かめたもので、実機では確かめていません

一覧は [[既知の問題|Known-Issues]] にまとめています。

# ライセンス

Flapp は **MIT ライセンス**です（[LICENSE](https://github.com/yoya/Flapp/blob/main/LICENSE)）。Copyright (c) 2026 Yoshihiro Yamazaki。

ただし、**VP6 の復号器（`src/video/vp6.js`）だけは LGPL 2.1 以降**です。VP6 には公開された仕様が無いので、このファイルだけは FFmpeg の復号器を
JavaScript に移したもので、FFmpeg と同じライセンスになります（`LICENSES/LGPL-2.1-or-later.txt`。著作権の表示は vp6.js の冒頭）。
テスト用の素材を作る `tools/mkvp6.js` も、復号器の内部に寄りかかっているので LGPL です（配布物には入りません）。

| ファイル | ライセンス | 読み込まれるとき |
|---|---|---|
| プレイヤーの本体（`src/`・`web/`。束ねた版では `dist/flapp.<構成>.min.js`） | MIT | いつも |
| VP6 の復号器（`src/video/vp6.js`。束ねた版では `dist/flapp-vp6.js`） | LGPL 2.1 以降 | VP6 のビデオを映すときだけ |

 * 本体は VP6 の復号器を取り込みません。VP6 のビデオを映すときにだけ、別のファイルから読み込みます（→ [VP6 の復号器](https://github.com/yoya/Flapp/wiki/Profiles#vp6-の復号器)）。
   束ねた版は、MIT のコードだけでできています。
 * VP6 の復号器を配るときは、LGPL の本文（`dist/LGPL-2.1-or-later.txt`）を一緒に置いてください。`flapp-vp6.js` は最小化していない、ソースそのままのファイルです。
   利用者は、このファイルを置き換えるだけで、別の VP6 の復号器に差し替えられます。
 * VP6 を配らないときは、`flapp-vp6.js` を置かなければ、MIT のコードだけで動きます（VP6 のビデオだけが映らず、警告が出ます）。
