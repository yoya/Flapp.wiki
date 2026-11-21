[[Home]] > タグ

SWF のタグごとの対応です。番号と名前は SWF File Format Specification v19 の付録 B によります。
「再生」は `src/player/movie.js` が使うもの、「解析」は SWF インスペクタ（`web/inspect.js`）が中身を出すものです。
再生で使わないタグは、読み飛ばします（再生は止めません）。

# 表示リストと制御

| 番号 | 名前 | 再生 | 備考 |
|---|---|---|---|
| 0 | End | ○ | |
| 1 | ShowFrame | ○ | |
| 4 | PlaceObject | ○ | |
| 26 | PlaceObject2 | ○ | クリップイベント（`onClipEvent`）を含む |
| 70 | PlaceObject3 | ○ | フィルタ、ブレンドモード、クラス名、`visible`、`opaqueBackground` |
| 5 | RemoveObject | ○ | |
| 28 | RemoveObject2 | ○ | |
| 9 | SetBackgroundColor | ○ | |
| 43 | FrameLabel | ○ | |
| 86 | DefineSceneAndFrameLabelData | ○ | シーン |
| 39 | DefineSprite | ○ | 入れ子は 255 段まで |
| 69 | FileAttributes | ○ | ActionScript 3 のフラグで AVM2 を使う |
| 56 | ExportAssets | ○ | 書き出し名（`attachMovie` など） |
| 57 | ImportAssets | ○ | 共有ライブラリ（ホストの `network.load` で読む） |
| 71 | ImportAssets2 | ○ | 同上 |
| 76 | SymbolClass | ○ | AS3 のクラスとキャラクタの結び付け |
| 78 | DefineScalingGrid | ○ | 9 分割拡大 |
| 24 | Protect | － | 再生には関係しない |
| 58 | EnableDebugger | － | |
| 64 | EnableDebugger2 | － | |
| 65 | ScriptLimits | － | Flapp は自分の上限を使う（→ [安全の方針](https://github.com/yoya/Flapp/wiki/Security)）。インスペクタは値を出す |
| 66 | SetTabIndex | － | |
| 77 | Metadata | － | インスペクタは中身を出す |
| 93 | EnableTelemetry | － | |

# スクリプト

| 番号 | 名前 | 再生 | 備考 |
|---|---|---|---|
| 12 | DoAction | ○ | AVM1 |
| 59 | DoInitAction | ○ | AVM1。スプライトごとに 1 回、通常のアクションより先に |
| 72 | DoABC（旗なし） | ○ | AVM2 |
| 82 | DoABC | ○ | AVM2。遅延の初期化の旗を見る |
| 87 | DefineBinaryData | ○ | AS3 の `ByteArray` の派生のクラス |

# 図形とビットマップ

| 番号 | 名前 | 再生 | 備考 |
|---|---|---|---|
| 2 | DefineShape | ○ | |
| 22 | DefineShape2 | ○ | |
| 32 | DefineShape3 | ○ | アルファ |
| 83 | DefineShape4 | ○ | 線の太さの拡大のしかた、線端・角、塗りのある線 |
| 46 | DefineMorphShape | ○ | |
| 84 | DefineMorphShape2 | ○ | |
| 6 | DefineBits | ○ | JPEGTables と組み合わせる |
| 8 | JPEGTables | ○ | |
| 21 | DefineBitsJPEG2 | ○ | JPEG・PNG・GIF |
| 35 | DefineBitsJPEG3 | ○ | アルファつき |
| 90 | DefineBitsJPEG4 | ○ | アルファつき。デブロッキングの値は使わない |
| 20 | DefineBitsLossless | ○ | |
| 36 | DefineBitsLossless2 | ○ | アルファつき |

# ボタン

| 番号 | 名前 | 再生 | 備考 |
|---|---|---|---|
| 7 | DefineButton | ○ | |
| 34 | DefineButton2 | ○ | 状態ごとの色変換・フィルタ・ブレンド、条件つきのアクション（キーを含む） |
| 23 | DefineButtonCxform | ○ | |
| 17 | DefineButtonSound | ○ | |

# 文字

| 番号 | 名前 | 再生 | 備考 |
|---|---|---|---|
| 10 | DefineFont | ○ | |
| 48 | DefineFont2 | ○ | |
| 75 | DefineFont3 | ○ | |
| 13 | DefineFontInfo | ○ | |
| 62 | DefineFontInfo2 | ○ | |
| 11 | DefineText | ○ | |
| 33 | DefineText2 | ○ | |
| 37 | DefineEditText | ○ | テキストフィールド、`htmlText` |
| 73 | DefineFontAlignZones | － | |
| 74 | CSMTextSettings | － | |
| 88 | DefineFontName | － | |
| 91 | DefineFont4 | － | TLF 用（TLF は未対応） |

# 音

| 番号 | 名前 | 再生 | 備考 |
|---|---|---|---|
| 14 | DefineSound | ○ | PCM、ADPCM、MP3（Nellymoser・Speex は未対応） |
| 15 | StartSound | ○ | |
| 89 | StartSound2 | ○ | AS3 のクラス名で音を指す |
| 18 | SoundStreamHead | ○ | |
| 45 | SoundStreamHead2 | ○ | |
| 19 | SoundStreamBlock | ○ | |

# ビデオ

| 番号 | 名前 | 再生 | 備考 |
|---|---|---|---|
| 60 | DefineVideoStream | ○ | Sorenson H.263、Screen Video、VP6、アルファ付きの VP6 |
| 61 | VideoFrame | ○ | |

FLV の中のビデオは、これに加えて Screen Video 2 と H.264（ブラウザのデコーダ）、音声は AAC（ブラウザのデコーダ）にも対応します。
