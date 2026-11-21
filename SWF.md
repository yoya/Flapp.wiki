[[Home]] > 資料

# 仕様書

Flapp の実装のもとにした仕様書です。リポジトリの `docs/` にあります。

| ファイル | 中身 | Flapp で使っているところ |
|---|---|---|
| `docs/swf-file-format-spec-v19.pdf` | SWF File Format Specification v19 | `src/swf/`、`src/player/`、`src/avm1/`（5 章）、`src/video/h263.js`・`screen.js`（14 章） |
| `docs/avm2overview.pdf` | ActionScript Virtual Machine 2 (AVM2) Overview | `src/avm2/`（4 章 ABC、5 章 命令） |
| `docs/video_file_format_spec_v10.pdf` | Video File Format Specification v10（FLV・F4V） | `src/video/flv.js` |

仕様書のほかに使ったもの:

 * ITU-T H.263（1996 年版）: Sorenson H.263 のマクロブロック層・ブロック層の可変長符号の表
 * 7-Zip の LZMA 仕様書（lzma-specification、パブリックドメイン）: `src/swf/lzma.js`
 * FFmpeg（libavcodec）の VP6 の復号器: `src/video/vp6.js`（LGPL 2.1 以降。VP6 には公開された仕様が無いため。本体とは別のファイルとして読み込む）

# SWF の構造（あらまし）

```
ヘッダ
  Signature   "FWS"（無圧縮）| "CWS"（zlib）| "ZWS"（LZMA）
  Version     SWF のバージョン
  FileLength  展開後の大きさ
  -- ここから先が圧縮の対象 --
  FrameSize   ステージの大きさ（RECT、twips）
  FrameRate   フレームレート（8.8 固定小数）
  FrameCount  フレーム数
タグの並び
  各タグ: 種類（10 ビット）と長さ（6 ビット。0x3f なら続く 32 ビット）、中身
  定義タグ（DefineShape など）と制御タグ（PlaceObject、ShowFrame など）が並び、End で終わる
```

タグごとの対応は [[タグ|Tags]] にあります。SWF の中身を見るには [[SWF インスペクタ|Inspector]] を使います。

# 関連プロジェクト

| プロジェクト | 中身 |
|---|---|
| [swfed](https://github.com/yoya/swfed) / [wiki](https://github.com/yoya/swfed/wiki) | SWF を書き換える PHP の拡張モジュール（`SWFEditor`。画像・文字・変数の差し替えなど） |
| [IO_SWF](https://github.com/yoya/IO_SWF) / [wiki](https://github.com/yoya/IO_SWF/wiki) | SWF を解釈・編集する PHP のライブラリ（タグ単位の分解と表示、書き換え、古いバージョンへの変換） |
