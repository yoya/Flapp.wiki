[[Home]] > インストール

# 動作環境

| 用途 | 要るもの |
|---|---|
| ブラウザで再生する | ES モジュールと Canvas 2D が使えるブラウザ（Chrome、Safari、Firefox など）。H.264 の FLV は、WebCodecs の `VideoDecoder` があるブラウザだけ |
| 手元で配信・テストする | Node.js（22 で動作を確認） |
| 機能を絞った版を束ねる | [bun](https://bun.sh)（再生するだけなら不要） |
| テスト用の SWF を作り直す | Java と FFDec（JPEXS Free Flash Decompiler）。コミット済みなので、テストを走らせるだけなら不要 |
| 実機の出力を取り直す | macOS と Flash Player のデバッガ版。コミット済みなので、テストを走らせるだけなら不要 |

依存する npm のパッケージはありません。`npm install` は要りません。

# 入手

```
git clone https://github.com/yoya/Flapp.git
cd Flapp
```

リリースごとのソースは https://github.com/yoya/Flapp/releases にあります。

# 手元で動かす

```
npm run serve          # node tools/serve.js [port]
```

リポジトリ直下を、`http://127.0.0.1:8123/` で、このマシンにだけ公開します（ほかのマシンからは見えません）。
ブラウザが古いモジュールを使い続けないよう、キャッシュさせません。

| URL | ページ |
|---|---|
| `http://127.0.0.1:8123/web/index.html` | 再生ページ（SWF・FLV を選ぶかドロップする）→ [使い方](https://github.com/yoya/Flapp/wiki/Usage) |
| `http://127.0.0.1:8123/web/embed-demo.html` | `<flapp-player>` の埋め込みの例 |
| `http://127.0.0.1:8123/web/inspect.html` | SWF インスペクタ → [SWF インスペクタ](https://github.com/yoya/Flapp/wiki/Inspector) |
| `http://127.0.0.1:8123/web/compare.html` | テスト用の SWF の、実機の画面との比較 → [テスト](https://github.com/yoya/Flapp/wiki/Testing) |

ES モジュールを読むので、ページをファイルとして（`file://`）開いても動きません。

# 自分のサイトに置く

`web/flapp.js` は `../src/` のモジュールを読むので、`src/` と `web/` を同じ並びで置きます。

```
flapp/
  src/
  web/flapp.js
```

```html
<script type="module" src="flapp/web/flapp.js"></script>
<flapp-player src="movie.swf"></flapp-player>
```

VP6 のビデオは、`src/video/vp6.js` を読み込んで映します（VP6 のビデオを映すときだけ）。VP6 を配らないときは、このファイルを置かなくてもかまいません。

1 つのファイルにまとめたいときは、[[機能を絞った版|Profiles]] の `npm run build` で作る束（`dist/flapp.<構成>.min.js`）を置きます。
全部入りは `dist/flapp.full.min.js` です。ビデオを含む構成では、VP6 の復号器 `dist/flapp-vp6.js` と、その LGPL の本文
`dist/LGPL-2.1-or-later.txt` も、束と同じ場所に置きます（VP6 を配らないときは、どちらも置かなくてかまいません）。

```
flapp/
  flapp.full.min.js        MIT
  flapp-vp6.js             LGPL 2.1 以降（VP6 を映すときだけ読み込む）
  LGPL-2.1-or-later.txt
```

# テスト

```
npm test               # node --test
```

詳しくは [[テスト|Testing]] を見てください。

# npm のスクリプト

| スクリプト | 中身 |
|---|---|
| `npm run serve` | `node tools/serve.js`。開発用のサーバ |
| `npm test` | `node --test`。テスト |
| `npm run build` | `node tools/build.js`。機能を絞った版の束を `dist/` に作る |
| `npm run fixtures` | `node tools/mkfixtures.js`。テスト用の SWF を作り直す |
| `npm run oracle` | `node tools/oracle.js`。実機の trace と画面を取り直す（macOS と実機が要る） |
