[[Home]] > [[TIFF 形式|Format]]

# TIFF 形式

TIFF ファイルの中身がどう並んでいるかを、段階を追って説明します。Exif や DNG も TIFF の作りを使っているので、ここで説明する読み方がそのまま使えます。
はじめての人は「レベル 1」から、形式を知っていて IO_TIFF で読みたい人は「レベル 3」から読んでください。
IO_TIFF での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | TIFF や Exif を聞いたことがある人 | TIFF とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ヘッダ、IFD、バイト順、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | 型の表、主なタグ、タグの全一覧 (90 件)、圧縮・色などの列挙値、特別な値と決まり、IFD のつながり (Exif, GPS, SubIFDs) |
| 4. 実務 | 実際のファイルを扱う人 | 画像データの置き方、BigTIFF、落とし穴、仕様書と実装の癖、脆弱性の例、安全、道具、うんちく |

例に使う `test.tif` は、2x2 の RGB 画像 (無圧縮、リトルエンディアン) を Python で合成した 160 バイトのファイルです。Exif の例には、IO_TIFF の `test/IMG_0905.exif` を使います。

# レベル 1: 入門

## TIFF とは

TIFF (Tagged Image File Format) は、Aldus 社が 1986 年に作った画像の形式です。今の仕様は 1992 年 6 月 3 日付けの TIFF 6.0 で、今は Adobe が管理しています。

- 画像の情報を「タグ」(番号と値の組) の表で持ちます。タグを足せば何でも入れられるので、多くの形式の土台になりました。
- 印刷・スキャナ・FAX・地図 (GeoTIFF)・医療などで、劣化させずに画像を保存するのに使われます。
- 圧縮しない・LZW・Deflate・JPEG・CCITT (FAX) など、圧縮方式を選べます。1 つのファイルに何ページも入れられます。

TIFF の作り (ヘッダと IFD) を使っている形式がたくさんあります。

| 形式 | TIFF との関係 |
|---|---|
| Exif (JPEG の APP1、PNG の eXIf、WebP の EXIF など) | `Exif\0\0` の後に TIFF の作りで撮影情報を入れる |
| DNG (Adobe), 多くのカメラの RAW (CR2, NEF, ARW など) | TIFF そのもの、または TIFF に近い作り |
| TIFF/EP (ISO 12234-2), TIFF/IT (ISO 12639) | 用途を絞った TIFF |
| JPEG XR | バージョンの欄だけが違う (0x01BC) TIFF に近い作り |

Exif のタグの読み方は [IO_Exif](https://github.com/yoya/IO_Exif) でも扱っています。

## 全体の形

TIFF は、8 バイトのヘッダと、IFD (Image File Directory) と呼ぶタグの表、タグから指されるデータでできています。

![TIFF ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_TIFF/images/tiff-overview.svg)

- ヘッダは、バイト順と、最初の IFD の位置を持ちます。
- IFD は、タグ (幅、高さ、色の種類、画素データの位置など) を並べた表です。
- 画素データやタグの大きな値は、ファイルのどこにあってもよく、IFD から位置 (オフセット) で指します。

ZIP や PNG と違い、部品の並ぶ順番は決まっていません。位置をたどって読みます。

# レベル 2: 基礎

## ヘッダとバイト順

![ヘッダと IFD エントリのバイト配置](https://raw.githubusercontent.com/wiki/yoya/IO_TIFF/images/tiff-entry.svg)

先頭の 2 バイトで、ファイル全体の数の並び (バイト順) が決まります。

| 先頭 | バイト順 | 42 の書き方 |
|---|---|---|
| `49 49` (`II`, Intel) | リトルエンディアン (下の桁が先) | `2a 00` |
| `4d 4d` (`MM`, Motorola) | ビッグエンディアン (上の桁が先) | `00 2a` |

その後の 2 バイトは 42 (TIFF であることの印)、次の 4 バイトが最初の IFD の位置です。

## IFD

IFD は次の 3 つでできています。

1. エントリの個数 (2 バイト)
2. エントリ (12 バイトずつ)。タグ番号の小さい順に並べます。
3. 次の IFD の位置 (4 バイト)。無ければ 0。

エントリは、タグ番号・型・個数・値の 4 つです。値が 4 バイトに収まるならエントリの中に (前に詰めて) 入れ、収まらなければ値の位置を入れます。

## 実際のバイト列

`test.tif` を `xxd` で見ると、こうなっています。

```
00000000: 4949 2a00 0800 0000 0a00 0001 0300 0100  II*.............
00000010: 0000 0200 0000 0101 0300 0100 0000 0200  ................
00000020: 0000 0201 0300 0300 0000 8600 0000 0301  ................
00000030: 0300 0100 0000 0100 0000 0601 0300 0100  ................
00000040: 0000 0200 0000 1101 0400 0100 0000 9400  ................
00000050: 0000 1501 0300 0100 0000 0300 0000 1601  ................
00000060: 0300 0100 0000 0200 0000 1701 0400 0100  ................
00000070: 0000 0c00 0000 3101 0200 0800 0000 8c00  ......1.........
00000080: 0000 0000 0000 0800 0800 0800 494f 5f54  ............IO_T
00000090: 4946 4600 ff00 0000 00ff 00ff 00ff ffff  IFF.............
```

- 0 バイト目: `II` (リトルエンディアン)、`2a 00` (42)、`08 00 00 00` (最初の IFD は 8 バイト目)。
- 8 バイト目: エントリの個数 `0a 00` (10)。その後に 12 バイトのエントリが 10 個。
- 10 バイト目の最初のエントリ: `00 01` (タグ 0x0100 ImageWidth)、`03 00` (SHORT)、`01 00 00 00` (1 個)、`02 00 00 00` (値 2)。
- 130 バイト目: 次の IFD の位置 `00 00 00 00` (無い)。
- 134 バイト目から BitsPerSample の値 (8, 8, 8)、140 バイト目から Software の値 `IO_TIFF\0`、148 バイト目から画素 (赤・青・緑・白)。

Exif では、`Exif\0\0` の 6 バイトの後に TIFF が始まります。`IMG_0905.exif` はビッグエンディアン (`MM`) です。

```
00000000: 4578 6966 0000 4d4d 002a 0000 0008 0009  Exif..MM.*......
00000010: 010f 0002 0000 0006 0000 007a 0110 0002  ...........z....
```

Exif の中の位置は、どれも TIFF のヘッダ (`MM` の位置) から数えます。ファイルの先頭からではありません。

## IO_TIFF で見る

`sample/tiffdump.php` は、IFD ごとにタグを表示します ([[利用方|Usage]])。`-n` でタグ名を付けます。

```
% php sample/tiffdump.php -n -f test.tif
ByteOrder:II(LittleEndian)
TIFFVersion:0x002A
IFD:0th
    BaseOffset:8 BaseSize:122
    ExtendOffset:134 ExtendSize:14
    TagTable:(count=10)
        0x0100(ImageWidth): Type:SHORT Count:1 Data: [0]2
        0x0101(ImageLength): Type:SHORT Count:1 Data: [0]2
        0x0102(BitsPerSample): Type:SHORT Count:3 Offset:134 Data: [0]8 [1]8 [2]8
        0x0103(Compression): Type:SHORT Count:1 Data: [0]1
        0x0106(PhotometricInterpretation): Type:SHORT Count:1 Data: [0]2
        0x0111(StripOffsets): Type:LONG Count:1 Data: [0]148
        0x0115(SamplesPerPixel): Type:SHORT Count:1 Data: [0]3
        0x0116(RowsPerStrip): Type:SHORT Count:1 Data: [0]2
        0x0117(StripByteCounts): Type:LONG Count:1 Data: [0]12
        0x0131(Software): Type:ASCII Count:8 Offset:140 Data:IO_TIFF 
```

- `BaseOffset` / `BaseSize` は IFD 本体 (個数とエントリ) の位置と大きさで、次の IFD の位置の 4 バイトは含みません (2 + 12 × 10 = 122)。
- `ExtendOffset` / `ExtendSize` は、IFD の外に置いた値の範囲です (134〜147)。
- `Offset` は、値を IFD の外に置いたタグにだけ表示されます。

`-h` を付けると 16 進ダンプが付き、どの IFD にも属さない部分 (この例では画素データ) は `(useless scape)` の後に出ます。

# レベル 3: 詳細

## 型

| 番号 | 名前 | 大きさ | 内容 |
|---|---|---|---|
| 1 | BYTE | 1 | 符号なし整数 |
| 2 | ASCII | 1 | 文字。最後は NUL |
| 3 | SHORT | 2 | 符号なし整数 |
| 4 | LONG | 4 | 符号なし整数 |
| 5 | RATIONAL | 8 | LONG 2 つ (分子・分母) |
| 6 | SBYTE | 1 | 符号付き整数 |
| 7 | UNDEFINED | 1 | 任意のバイト |
| 8 | SSHORT | 2 | 符号付き整数 |
| 9 | SLONG | 4 | 符号付き整数 |
| 10 | SRATIONAL | 8 | SLONG 2 つ |
| 11 | FLOAT | 4 | IEEE の単精度 |
| 12 | DOUBLE | 8 | IEEE の倍精度 |
| 13 | IFD | 4 | IFD の位置 (TIFF 6.0 の後、PageMaker 6.0 の技術ノートで追加) |
| 16 | LONG8 | 8 | 符号なし 64 ビット (BigTIFF) |
| 17 | SLONG8 | 8 | 符号付き 64 ビット (BigTIFF) |
| 18 | IFD8 | 8 | 64 ビットの IFD の位置 (BigTIFF) |

0 は libtiff の tiff.h で「型なし」の置き場 (`TIFF_NOTYPE`) です。Exif 3.0 は Exif 専用の型 129 (UTF-8) を足しました ([IO_Exif の Exif 形式](https://github.com/yoya/IO_Exif/wiki/Format))。
TIFF 6.0 は「知らない型のフィールドは読み飛ばす」ように読み手に求めています。IO_TIFF は 129 をバイト列のまま読み書きします (文字コードは確かめません)。1〜13 と 129 以外の型のタグは、値の欄 (4 バイト) を `raw` にそのまま持って読み進めます。そのタグがあると `build()` は例外になります (1.3.0 までは `parse()` が例外になり、ファイル全体を読めませんでした)。

値の大きさは「型の大きさ × 個数」です。これが 4 以下ならエントリの中に入ります。
IO_TIFF は、ASCII と UNDEFINED をバイト列で、RATIONAL を `[分子, 分母]` で、それ以外を数値の配列で `data` に持ちます ([[設計|Design]] の「IO_TIFF_Tag」)。

## 主なタグ

| 番号 | 名前 | 内容 |
|---|---|---|
| 0x0100 | ImageWidth | 幅 |
| 0x0101 | ImageLength | 高さ |
| 0x0102 | BitsPerSample | 1 成分のビット数 (成分の数だけ並ぶ) |
| 0x0103 | Compression | 圧縮方式 (下の表) |
| 0x0106 | PhotometricInterpretation | 色の種類 (下の表) |
| 0x0111 | StripOffsets | 各ストリップの位置 |
| 0x0112 | Orientation | 向き (1 がそのまま。Exif で回転を表す) |
| 0x0115 | SamplesPerPixel | 1 画素の成分の数 |
| 0x0116 | RowsPerStrip | 1 ストリップの行数 |
| 0x0117 | StripByteCounts | 各ストリップのバイト数 |
| 0x011A / 0x011B | XResolution / YResolution | 解像度 (RATIONAL) |
| 0x011C | PlanarConfiguration | 1: 画素ごとに成分を並べる、2: 成分ごとに面を分ける |
| 0x0128 | ResolutionUnit | 1: なし、2: インチ、3: センチ |
| 0x0131 | Software | 作ったソフト |
| 0x0132 | DateTime | 日時 `YYYY:MM:DD HH:MM:SS` |
| 0x0142〜0x0145 | TileWidth, TileLength, TileOffsets, TileByteCounts | タイルで分けるとき |
| 0x014A | SubIFDs | 子の IFD の位置 |
| 0x8769 | ExifIFDPointer | Exif IFD の位置 |
| 0x8825 | GPSInfoIFDPointer | GPS IFD の位置 |

### タグを役割ごとに読む

TIFF 6.0 のタグに加えて、Exif・GeoTIFF・DNG がそれぞれ拡張タグを定義しています。

| 情報の種類 | タグ | 意味・特別な関係 |
|---|---|---|
| IFD の種別 | NewSubfileType (0x00FE), SubfileType (0x00FF) | full-resolution image、縮小画像、ページなど、その IFD が表す画像の役割を示す |
| 画素の符号化 | BitsPerSample (0x0102), SamplesPerPixel (0x0115), SampleFormat (0x0153) | 各サンプルのビット数、画素あたりの成分数、整数/符号付き/浮動小数点の別。BitsPerSample は成分ごとに複数値を持つ |
| 色の解釈 | PhotometricInterpretation (0x0106), ColorMap (0x0140), WhitePoint (0x013E), PrimaryChromaticities (0x013F) | サンプル値を白黒・RGB・パレット等に対応付ける。ColorMap はパレット画像で各成分 16 ビット値を並べる |
| 追加サンプル | ExtraSamples (0x0152) | SamplesPerPixel のうち基本色成分以外が何かを示す。アルファが associated (色に乗算済み) か unassociated (未乗算) かもここで区別する |
| 画像データの配置 | StripOffsets (0x0111), RowsPerStrip (0x0116), StripByteCounts (0x0117) | ストリップ単位に分割した圧縮データの位置・行数・長さを対応付ける。各配列の要素同士が同じ strip 番号で対応 |
| タイル配置 | TileWidth (0x0142), TileLength (0x0143), TileOffsets (0x0144), TileByteCounts (0x0145) | 画像を矩形タイルに分ける場合の寸法とデータ位置。Strip 系と別方式 |
| 圧縮前の予測 | Predictor (0x013D) | LZW/Deflate 等の前に行う差分予測。1 は無し、2 は水平差分、3 は浮動小数点予測 |
| 成分の並び | PlanarConfiguration (0x011C) | 1 は画素ごとに全成分、2 は成分ごとに別平面。ストリップ/タイル数とデータ順に影響 |
| YCbCr | YCbCrSubSampling (0x0212), YCbCrPositioning (0x0213), ReferenceBlackWhite (0x0214) | 色差の間引き率、色差サンプルの位置、符号化レンジを示す。RGB と同じ並びとして扱えない |
| 表示・ページ | Orientation (0x0112), X/YResolution (0x011A/0x011B), ResolutionUnit (0x0128), PageNumber (0x0129) | 向き、物理解像度、複数ページ中の番号を示す。Orientation は画素配列を回転せず表示時の向きを指定 |
| 付随メタデータ | ImageDescription (0x010E), Make/Model (0x010F/0x0110), DateTime (0x0132), Artist (0x013B), Copyright (0x8298), ICC Profile (0x8773) | 説明、機器、時刻、権利、色プロファイルなど。画像サンプル本体とは独立した値 |
| サムネイル・子画像 | SubIFDs (0x014A), ExifIFDPointer (0x8769), GPSInfoIFDPointer (0x8825) | IFD の位置を指すポインタ。タグ値が単なる数値ではなく、ファイル内の別構造への参照になる |

StripOffsets/TileOffsets の値はファイル先頭からのオフセットで、IFD の外にある圧縮データを指します。IFD のタグだけをコピーしても画像は完結しません。指し先のデータも運び、動かしたらオフセットを書き直します。Exif の Orientation と ExtraSamples のアルファ関連値も、格納画素を書き換えず表示の解釈を変える代表的な情報です。

IO_TIFF のタグ値の表現は [[設計|Design]] を参照。

圧縮方式 (Compression)。TIFF 6.0 は 32768 以上の値を private 用に空けています。

| 値 | 方式 | 定義 |
|---|---|---|
| 1 | 無圧縮。行の終わりはバイト境界まで詰める | TIFF 6.0 |
| 2 | CCITT Group 3 の 1 次元 Modified Huffman (ランレングス) | TIFF 6.0 |
| 3 | CCITT T.4 (Group 3 FAX) | TIFF 6.0 |
| 4 | CCITT T.6 (Group 4 FAX) | TIFF 6.0 |
| 5 | LZW | TIFF 6.0 (5.0 で追加) |
| 6 | 旧 JPEG。作り方に欠陥があり、Compression 7 で置き換えた | TIFF 6.0 |
| 7 | JPEG。ストリップやタイルごとに完結した JPEG のビットストリーム | Photoshop 技術ノート |
| 8 | Deflate (zlib 形式) | Photoshop 技術ノート |
| 9 | JBIG (ITU-T T.85) | TIFF/FX (tiff.h) |
| 10 | ITU-T T.43 (色を層に分けて JBIG で符号化) | TIFF/FX (tiff.h) |
| 32766 | NeXT の 2 ビット RLE | tiff.h |
| 32771 | CCITT の RLE を word 境界に揃えたもの (tiff.h の注記) | tiff.h |
| 32773 | PackBits (Macintosh の RLE) | TIFF 6.0 |
| 32809 | ThunderScan の RLE | tiff.h |
| 32895〜32898 | IT8 (CT、Linework、Monochrome picture、Binary line art) | tiff.h |
| 32908, 32909 | Pixar の companded 10 ビット LZW、11 ビット ZIP | tiff.h |
| 32946 | Deflate の古い番号 (0x80B2)。読めるようにし、書くのは 8 にする | Photoshop 技術ノート |
| 32947 | Kodak DCS | tiff.h |
| 34661 | ISO JBIG | tiff.h |
| 34676, 34677 | SGI LogLuv (RLE、24 ビット) | tiff.h |
| 34712 | Leadtools の JPEG 2000 | tiff.h |
| 34887 | Esri の LERC | tiff.h |
| 34925 | LZMA2 | tiff.h |
| 50000, 50001, 50002 | Zstandard、WebP、JPEG XL。tiff.h に「Adobe の登録簿に未登録」と注記がある | tiff.h |
| 52546 | DNG 1.7 の JPEG XL | tiff.h |

IO_TIFF はどの圧縮もデコードしません。値は数のまま出します。

色の種類 (PhotometricInterpretation)

| 値 | 色 | 定義 |
|---|---|---|
| 0 | WhiteIsZero (0 が白) | TIFF 6.0 |
| 1 | BlackIsZero (0 が黒) | TIFF 6.0 |
| 2 | RGB | TIFF 6.0 |
| 3 | パレット (ColorMap) | TIFF 6.0 |
| 4 | 透過マスク | TIFF 6.0 |
| 5 | 分版 (普通は CMYK。InkSet で決まる) | TIFF 6.0 |
| 6 | YCbCr | TIFF 6.0 |
| 7 | (割り当てなし) | |
| 8 | CIE L\*a\*b\* (a\*, b\* は符号付き) | TIFF 6.0 |
| 9 | ICCLab (a\*, b\* に 128 を足した符号なし。ICC v2 の Lab の符号化に合わせた) | PageMaker 6.0 技術ノート |
| 10 | ITULab | TIFF/FX (tiff.h) |
| 32803 | CFA (カラーフィルタ配列) | tiff.h |
| 32844, 32845 | LogL、LogLuv | tiff.h |

## タグの全一覧

TIFF 6.0 の付録 A にある 74 個と、Adobe の 2 つの技術ノート、Exif、ICC が TIFF に足したタグ、合わせて 90 個です。番号の小さい順で、IFD の中もこの順に並べます。
「IO_TIFF」の列は、IO_TIFF のタグ名の表にあるか (`-n` で名前が出るか) と、特別な扱いです。名前の無いタグも値は読みます。

![タグ番号の空間](https://raw.githubusercontent.com/wiki/yoya/IO_TIFF/images/tiff-tag-ranges.svg)

| 番号 | 10 進 | 名前 | 型 | 個数 | 定義 | 内容 | IO_TIFF |
|---|---|---|---|---|---|---|---|
| 0x00FE | 254 | NewSubfileType | LONG | 1 | TIFF 6.0 | サブファイルの種類のビット (下の列挙値) | 名前あり |
| 0x00FF | 255 | SubfileType | SHORT | 1 | TIFF 6.0 | NewSubfileType の前の形。使わないことになっている | 名前あり |
| 0x0100 | 256 | ImageWidth | SHORT か LONG | 1 | TIFF 6.0 | 幅 (画素) | 名前あり |
| 0x0101 | 257 | ImageLength | SHORT か LONG | 1 | TIFF 6.0 | 高さ (行) | 名前あり |
| 0x0102 | 258 | BitsPerSample | SHORT | SamplesPerPixel | TIFF 6.0 | 成分ごとのビット数 | 名前あり |
| 0x0103 | 259 | Compression | SHORT | 1 | TIFF 6.0 | 圧縮方式 (下の列挙値) | 名前あり |
| 0x0106 | 262 | PhotometricInterpretation | SHORT | 1 | TIFF 6.0 | 色の種類 (下の列挙値) | 名前あり |
| 0x0107 | 263 | Threshholding | SHORT | 1 | TIFF 6.0 | 白黒にした方法 (1 二値、2 ディザ、3 誤差拡散)。綴りは仕様のまま | 名前あり |
| 0x0108 | 264 | CellWidth | SHORT | 1 | TIFF 6.0 | ディザのマトリクスの幅 | 名前あり |
| 0x0109 | 265 | CellLength | SHORT | 1 | TIFF 6.0 | ディザのマトリクスの高さ | 名前あり |
| 0x010A | 266 | FillOrder | SHORT | 1 | TIFF 6.0 | 1 バイト中のビットの並び (1 上位から、2 下位から) | 名前あり |
| 0x010D | 269 | DocumentName | ASCII | 任意 | TIFF 6.0 | 元の文書の名前 | 名前あり |
| 0x010E | 270 | ImageDescription | ASCII | 任意 | TIFF 6.0 | 画像の説明 | 名前あり |
| 0x010F | 271 | Make | ASCII | 任意 | TIFF 6.0 | 機器のメーカー | 名前あり |
| 0x0110 | 272 | Model | ASCII | 任意 | TIFF 6.0 | 機器の機種 | 名前あり |
| 0x0111 | 273 | StripOffsets | SHORT か LONG | ストリップの数 | TIFF 6.0 | 各ストリップの位置 | 名前あり。build で指し先を運ぶ |
| 0x0112 | 274 | Orientation | SHORT | 1 | TIFF 6.0 | 0 行目・0 列目の向き (1〜8) | 名前あり |
| 0x0115 | 277 | SamplesPerPixel | SHORT | 1 | TIFF 6.0 | 1 画素の成分の数 | 名前あり |
| 0x0116 | 278 | RowsPerStrip | SHORT か LONG | 1 | TIFF 6.0 | 1 ストリップの行数 | 名前あり |
| 0x0117 | 279 | StripByteCounts | LONG か SHORT | ストリップの数 | TIFF 6.0 | 各ストリップの圧縮後のバイト数 | 名前あり |
| 0x0118 | 280 | MinSampleValue | SHORT | SamplesPerPixel | TIFF 6.0 | 成分の最小値 | 名前あり |
| 0x0119 | 281 | MaxSampleValue | SHORT | SamplesPerPixel | TIFF 6.0 | 成分の最大値 | 名前あり |
| 0x011A | 282 | XResolution | RATIONAL | 1 | TIFF 6.0 | 横の解像度 | 名前あり |
| 0x011B | 283 | YResolution | RATIONAL | 1 | TIFF 6.0 | 縦の解像度 | 名前あり |
| 0x011C | 284 | PlanarConfiguration | SHORT | 1 | TIFF 6.0 | 1 画素ごと (chunky)、2 成分ごとの面 (planar) | 名前あり |
| 0x011D | 285 | PageName | ASCII | 任意 | TIFF 6.0 | ページの名前 | 名前あり |
| 0x011E | 286 | XPosition | RATIONAL |  | TIFF 6.0 | ページ上の横の位置 | 名前あり |
| 0x011F | 287 | YPosition | RATIONAL |  | TIFF 6.0 | ページ上の縦の位置 | 名前あり |
| 0x0120 | 288 | FreeOffsets | LONG |  | TIFF 6.0 | 使っていない領域の位置 | 名前あり。build で例外 |
| 0x0121 | 289 | FreeByteCounts | LONG |  | TIFF 6.0 | 使っていない領域の大きさ | 名前あり |
| 0x0122 | 290 | GrayResponseUnit | SHORT | 1 | TIFF 6.0 | GrayResponseCurve の単位 (1〜5 で 1/10〜1/100000) | 名前あり |
| 0x0123 | 291 | GrayResponseCurve | SHORT | 2^BitsPerSample | TIFF 6.0 | グレーの光学濃度の表 | 名前あり |
| 0x0124 | 292 | T4Options | LONG | 1 | TIFF 6.0 | CCITT T.4 のフラグ (旧名 Group3Options) | 名前あり |
| 0x0125 | 293 | T6Options | LONG | 1 | TIFF 6.0 | CCITT T.6 のフラグ (旧名 Group4Options) | 名前あり |
| 0x0128 | 296 | ResolutionUnit | SHORT | 1 | TIFF 6.0 | 1 なし、2 インチ、3 センチ | 名前あり |
| 0x0129 | 297 | PageNumber | SHORT | 2 | TIFF 6.0 | ページ番号と総ページ数 | 名前あり |
| 0x012D | 301 | TransferFunction | SHORT | (1 か SamplesPerPixel) × 2^BitsPerSample | TIFF 6.0 | 伝達関数の表 | 名前あり |
| 0x0131 | 305 | Software | ASCII | 任意 | TIFF 6.0 | 作ったソフト | 名前あり |
| 0x0132 | 306 | DateTime | ASCII | 20 | TIFF 6.0 | `YYYY:MM:DD HH:MM:SS` | 名前あり |
| 0x013B | 315 | Artist | ASCII | 任意 | TIFF 6.0 | 作者 | 名前あり |
| 0x013C | 316 | HostComputer | ASCII | 任意 | TIFF 6.0 | 作ったコンピュータ | 名前あり |
| 0x013D | 317 | Predictor | SHORT | 1 | TIFF 6.0 | 圧縮前の予測 (下の列挙値) | 名前あり |
| 0x013E | 318 | WhitePoint | RATIONAL | 2 | TIFF 6.0 | 白色点の色度 | 名前あり |
| 0x013F | 319 | PrimaryChromaticities | RATIONAL | 6 | TIFF 6.0 | 原色の色度 | 名前あり |
| 0x0140 | 320 | ColorMap | SHORT | 3 × 2^BitsPerSample | TIFF 6.0 | パレット。R をすべて、次に G、B の順に 16 ビットで並べる | 名前あり |
| 0x0141 | 321 | HalftoneHints | SHORT | 2 | TIFF 6.0 | ハイライトとシャドウの値 | 名前あり |
| 0x0142 | 322 | TileWidth | SHORT か LONG | 1 | TIFF 6.0 | タイルの幅 | 名前あり |
| 0x0143 | 323 | TileLength | SHORT か LONG | 1 | TIFF 6.0 | タイルの高さ | 名前あり |
| 0x0144 | 324 | TileOffsets | LONG | タイルの数 | TIFF 6.0 | 各タイルの位置 | 名前あり。build で指し先を運ぶ |
| 0x0145 | 325 | TileByteCounts | SHORT か LONG | タイルの数 | TIFF 6.0 | 各タイルのバイト数 | 名前あり |
| 0x014A | 330 | SubIFDs | LONG か IFD | 子 IFD の数 | PageMaker 6.0 技術ノート | 子 IFD の位置 (IFD 型が推奨) | 名前あり。子 IFD をたどる |
| 0x014C | 332 | InkSet | SHORT | 1 | TIFF 6.0 | 1 CMYK、2 CMYK 以外 | 名前あり |
| 0x014D | 333 | InkNames | ASCII | 全インク名の文字数 (NUL 込み) | TIFF 6.0 | インクの名前 | 名前あり |
| 0x014E | 334 | NumberOfInks | SHORT | 1 | TIFF 6.0 | インクの数 | 名前あり |
| 0x0150 | 336 | DotRange | BYTE か SHORT | 2 か 2 × NumberOfInks | TIFF 6.0 | 0% と 100% の網点に当たる値 | 名前あり |
| 0x0151 | 337 | TargetPrinter | ASCII | 任意 | TIFF 6.0 | 分版の対象の印刷条件 | 名前あり |
| 0x0152 | 338 | ExtraSamples | SHORT | 追加成分の数 | TIFF 6.0 | 追加成分の意味 (下の列挙値)。付録 A は型を BYTE と誤記 | 名前あり |
| 0x0153 | 339 | SampleFormat | SHORT | SamplesPerPixel | TIFF 6.0 | 成分の数の形 (下の列挙値) | 名前あり |
| 0x0154 | 340 | SMinSampleValue | 成分の型 | SamplesPerPixel | TIFF 6.0 | 成分の最小値 (SampleFormat の型で) | 名前あり |
| 0x0155 | 341 | SMaxSampleValue | 成分の型 | SamplesPerPixel | TIFF 6.0 | 成分の最大値 (SampleFormat の型で) | 名前あり |
| 0x0156 | 342 | TransferRange | SHORT | 6 | TIFF 6.0 | 伝達関数の範囲 | 名前あり |
| 0x0157 | 343 | ClipPath | BYTE | パスのバイト数 | PageMaker 6.0 技術ノート | クリッピングパス | `(Unknown)` と表示 |
| 0x0158 | 344 | XClipPathUnits | DWORD (技術ノートの表記) | 1 | PageMaker 6.0 技術ノート | パスの横の単位 | `(Unknown)` と表示 |
| 0x0159 | 345 | YClipPathUnits | DWORD (技術ノートの表記) | 1 | PageMaker 6.0 技術ノート | パスの縦の単位 | `(Unknown)` と表示 |
| 0x015A | 346 | Indexed | SHORT | 1 | PageMaker 6.0 技術ノート | 1 なら画素は ColorMap の番号 | `(Unknown)` と表示 |
| 0x015B | 347 | JPEGTables | UNDEFINED | 表のバイト数 | Photoshop 技術ノート | Compression 7 の共通の量子化表とハフマン表 | `(Unknown)` と表示 |
| 0x015F | 351 | OPIProxy | SHORT | 1 | PageMaker 6.0 技術ノート | 1 なら高解像度の元画像がある | `(Unknown)` と表示 |
| 0x0200 | 512 | JPEGProc | SHORT | 1 | TIFF 6.0 | 旧 JPEG の処理 (1 baseline、14 lossless) | 名前あり |
| 0x0201 | 513 | JPEGInterchangeFormat | LONG | 1 | TIFF 6.0 | JPEG の SOI の位置 | 名前あり。build で指し先を運ぶ |
| 0x0202 | 514 | JPEGInterchangeFormatLength | LONG | 1 | TIFF 6.0 | その JPEG のバイト数 (付録 A では `JPEGInterchangeFormatLngth`) | 名前あり |
| 0x0203 | 515 | JPEGRestartInterval | SHORT | 1 | TIFF 6.0 | 旧 JPEG のリスタート間隔 | 名前あり |
| 0x0205 | 517 | JPEGLosslessPredictors | SHORT | SamplesPerPixel | TIFF 6.0 | 旧 JPEG のロスレス予測 | 名前あり |
| 0x0206 | 518 | JPEGPointTransforms | SHORT | SamplesPerPixel | TIFF 6.0 | 旧 JPEG の point transform | 名前あり |
| 0x0207 | 519 | JPEGQTables | LONG | SamplesPerPixel | TIFF 6.0 | 旧 JPEG の量子化表の位置 | 名前あり。build で例外 |
| 0x0208 | 520 | JPEGDCTables | LONG | SamplesPerPixel | TIFF 6.0 | 旧 JPEG の DC ハフマン表の位置 | 名前あり。build で例外 |
| 0x0209 | 521 | JPEGACTables | LONG | SamplesPerPixel | TIFF 6.0 | 旧 JPEG の AC ハフマン表の位置 | 名前あり。build で例外 |
| 0x0211 | 529 | YCbCrCoefficients | RATIONAL | 3 | TIFF 6.0 | RGB から YCbCr への係数 | 名前あり |
| 0x0212 | 530 | YCbCrSubSampling | SHORT | 2 | TIFF 6.0 | 色差の間引き (横、縦) | 名前あり |
| 0x0213 | 531 | YCbCrPositioning | SHORT | 1 | TIFF 6.0 | 1 centered、2 cosited | 名前あり |
| 0x0214 | 532 | ReferenceBlackWhite | RATIONAL | 6 | TIFF 6.0 | 黒と白の基準値 (付録 A は型を LONG と誤記) | 名前あり |
| 0x02BC | 700 | XMLPacket | — | — | XMP (libtiff の tiff.h) | XMP | `(Unknown)` と表示 |
| 0x800D | 32781 | ImageID | ASCII | 任意 | PageMaker 6.0 技術ノート | OPI の元画像のパス名 | `(Unknown)` と表示 |
| 0x8298 | 33432 | Copyright | ASCII | 任意 | TIFF 6.0 | 著作権表示 (Exif では撮影者と編集者を NUL で区切って並べる) | 名前あり |
| 0x83BB | 33723 | IPTC/NAA | — | — | RichTIFF (libtiff の tiff.h) | IPTC のメタデータ | `(Unknown)` と表示 |
| 0x8649 | 34377 | Photoshop | — | — | Adobe (libtiff の tiff.h) | Photoshop の画像リソース | `(Unknown)` と表示 |
| 0x8769 | 34665 | ExifIFDPointer | LONG | 1 | Exif | Exif IFD の位置 | 名前あり。子 IFD をたどる |
| 0x8773 | 34675 | InterColorProfile | UNDEFINED | プロファイルのバイト数 | ICC.1:2001-04 付録 B | ICC プロファイル | `(Unknown)` と表示 |
| 0x8825 | 34853 | GPSInfoIFDPointer | LONG | 1 | Exif | GPS IFD の位置 | 名前あり。子 IFD をたどる |
| 0x935C | 37724 | ImageSourceData | UNDEFINED | 任意 | Photoshop 技術ノート | `Adobe Photoshop Document Data Block` で始まるレイヤの情報 | `(Unknown)` と表示 |
| 0xA005 | 40965 | InteroperabilityIFDPointer | LONG | 1 | Exif (Exif IFD の中) | Interoperability IFD の位置 | 名前あり。子 IFD をたどる |

ここに載せていないものの範囲です。

| 範囲 | 中身 |
|---|---|
| 0x0000〜0x00FD | TIFF 6.0 では使っていない。GPS IFD (0〜31) と Interoperability IFD (1) は別の IFD の中なので、ここの番号と重なっても衝突しない |
| 33434〜42240 の Exif のタグ | Exif IFD の中に置く。一覧は [IO_Exif の Exif 形式](https://github.com/yoya/IO_Exif/wiki/Format) |
| 400〜435, 559 | TIFF/FX (FAX) のタグ (GlobalParametersIFD、FaxProfile など)。tiff.h に定義がある |
| 33421〜37399 の一部 | TIFF/EP のタグ。多くは Exif と同じ番号 (ExposureTime 33434 など) |
| 50706 (0xC612) から | DNG のタグ (DNGVersion から)。DNG の版ごとに増える |
| 32768〜65535 | private タグ。TIFF 6.0 では管理者 (当時は Aldus の Developers Desk) に申し込み、普通は 5 個以下のまとまりで割り当てを受ける |

## 列挙値

| タグ | 値 |
|---|---|
| NewSubfileType | ビット 0: 縮小画像、ビット 1: 複数ページの 1 ページ、ビット 2: 透過マスク。使わないビットは 0 |
| SubfileType | 1: 元の解像度、2: 縮小画像、3: 複数ページの 1 ページ |
| FillOrder | 1: 上位ビットから、2: 下位ビットから |
| PlanarConfiguration | 1: chunky (RGBRGB...)、2: planar (RRR... GGG... BBB...) |
| ResolutionUnit | 1: 単位なし、2: インチ、3: センチ |
| Predictor | 1: なし、2: 水平差分 (TIFF 6.0)、3: 浮動小数点の予測 (tiff.h) |
| ExtraSamples | 0: 不明、1: associated alpha (乗算済み)、2: unassociated alpha |
| SampleFormat | 1: 符号なし整数、2: 2 の補数の符号付き整数、3: IEEE 浮動小数点、4: 不明 (TIFF 6.0)。5, 6: 複素数の整数・浮動小数点 (tiff.h) |
| InkSet | 1: CMYK、2: それ以外 |
| YCbCrPositioning | 1: centered、2: cosited |
| Threshholding | 1: 二値化、2: ディザ・ハーフトーン、3: 誤差拡散 |
| T4Options | ビット 0: 2 次元符号化、ビット 1: 非圧縮モード、ビット 2: fill bits でバイト境界に揃える |
| GrayResponseUnit | 1〜5: 単位が 1/10〜1/100000 |
| Orientation | 1〜8。表は [IO_Exif の Exif 形式](https://github.com/yoya/IO_Exif/wiki/Format) の「Orientation」 |

## 特別な値と決まり

| 項目 | 決まり |
|---|---|
| マジックナンバー | `II` か `MM` の後に 42。BigTIFF は 43、JPEG XR は 0x01BC。libtiff の tiff.h は Microsoft Document Imaging の `EP` / `PE` (0x4550 / 0x5045) も定義している |
| 次の IFD の位置 0 | 連鎖の終わり。最後の IFD の後にも 0 の 4 バイトを必ず書く |
| IFD の数 | ファイルに IFD は 1 つ以上、IFD にエントリは 1 つ以上 |
| 並び順 | エントリはタグ番号の昇順。値の置き場所の順は自由 |
| 境界 | IFD と値は word (2 バイト) 境界から。値の位置は偶数 |
| 値の詰め方 | 4 バイト以下なら値の欄に左詰め (小さいオフセット側) |
| Count | 値の数で、バイト数ではない。古い版の仕様では Length と呼んだ |
| ASCII | Count は NUL を含む。パディングの 1 バイトは含まない。1 つのフィールドに NUL 区切りで複数の文字列を入れてよい |
| 整数の型 | 符号なし整数のフィールドは BYTE・SHORT・LONG のどれで来ても受け付けるよう読み手に求めている |
| 幅・高さ | 64K を超えるなら LONG |
| ファイルの大きさ | 最大 2^32 バイト。超えるなら BigTIFF |
| 子 IFD | SubIFDs の子が複数あるとき、子どうしは「次の IFD の位置」でつなぎ、最後の子は 0 |
| private | 32768 以上のタグ番号と、32768 以上の列挙値 (Compression など) は private 用 |
| JPEGTables | 型は BYTE ではなく UNDEFINED と決められている |

`all-mm.tif` (ビッグエンディアン) で、値が欄に収まる場合と収まらない場合を見ます。

```
% xxd -s 0xee -l 12 tests/data/all-mm.tif
000000ee: c000 0001 0000 0003 007f ff00            ............
% xxd -s 0x172 -l 12 tests/data/all-mm.tif
00000172: c00b 0003 0000 0002 ffff 0000            ............
% xxd -s 0xc6 -l 20 tests/data/all-mm.tif
000000c6: 0002 0000 014a 000d 0000 0002 0000 01dc  .....J..........
000000d6: 8769 0004                                .i..
% xxd -s 0x1dc -l 8 tests/data/all-mm.tif
000001dc: 0000 0218 0000 02ba                      ........
```

- 0xC000 は BYTE 3 個 (`00 7f ff`) で、4 バイト目は詰め物の 0 です。
- 0xC00B は SHORT 2 個 (`ffff`, `0000`) で、ちょうど 4 バイトに収まります。
- SubIFDs (0x014A) は型 `000d` (IFD)、個数 2 で 8 バイト要るので、欄の `00 00 01 dc` は配列の位置です。0x1DC には子 IFD の位置 0x218 (536) と 0x2BA (698) が並びます。IO_TIFF の出力の `SubIFD0` と `SubIFD1` の `BaseOffset` と一致します。

## IFD のつながり

IFD は、「次の IFD の位置」で横につながるほか、タグの値で別の IFD を指して木の形にもなります。

![IFD のつながり](https://raw.githubusercontent.com/wiki/yoya/IO_TIFF/images/tiff-ifdtree.svg)

| つながり | 使われ方 | IO_TIFF の IFD 名 |
|---|---|---|
| 次の IFD の位置 | 複数ページの TIFF、Exif のサムネイル | `0th`, `1th`, `2th`, ... |
| 0x8769 | Exif の撮影情報 (露出、日時など) | `Exif` |
| 0x8825 | GPS の位置情報 | `GPSInfo` |
| 0xA005 (Exif IFD の中) | Exif の互換性の情報 | `Interoperability` |
| 0x014A SubIFDs | DNG の本画像やプレビュー、縮小画像 | `SubIFD0`, `SubIFD1`, ... |

0th 以外から指される IFD には、`1th.Exif` のように親の名前が付きます ([[設計|Design]] の「IFDs」)。

Exif の IFD ではタグの番号の意味が変わります。たとえば同じ 0x0001 でも、GPS IFD では GPSLatitudeRef、Interoperability IFD では InteroperabilityIndex です。

# レベル 4: 実務

## 画像データの置き方

- ストリップ: 画像を何行かずつに分け、StripOffsets と StripByteCounts で各ストリップの位置と大きさを持ちます。
- タイル: 画像を正方形に近いタイルに分け、TileOffsets と TileByteCounts で持ちます。大きな画像の一部だけを読むのに向きます。
- 圧縮は、ストリップかタイルごとにかけます。
- 画素データやタグの値は、IFD の前にも後ろにも置けます。IFD がファイルの最後にあるファイルもよくあります。

## 版と拡張

| 名前 | 内容 |
|---|---|
| TIFF 6.0 (1992) | 今の基本の仕様。型 1〜12、タイル、YCbCr、CMYK など |
| PageMaker 6.0 TIFF Technical Notes (Adobe, 1995 年 9 月の草稿) | IFD 型 (13)、SubIFDs、ClipPath、Indexed、ICCLab (Photometric 9)、OPI のタグ |
| Photoshop TIFF Technical Notes (Adobe, 2002 年 3 月) | JPEG (Compression 7)、Deflate (Compression 8)、JPEGTables、ImageSourceData |
| BigTIFF | 42 の代わりに 43。位置や個数を 8 バイトにして、4 GiB を超えるファイルを扱う |
| Exif (JEITA / CIPA) | Exif・GPS・Interoperability の IFD とそのタグ |
| DNG (Adobe, 2004) | カメラの RAW の形式。SubIFDs に本画像、DNG 独自のタグ |

BigTIFF のエントリは 20 バイト (タグ 2、型 2、個数 8、値 8) で、ヘッダも 16 バイトです。IO_TIFF は BigTIFF を読めません (バージョンの確かめで例外になります)。

![classic TIFF と BigTIFF](https://raw.githubusercontent.com/wiki/yoya/IO_TIFF/images/tiff-bigtiff.svg)

- ヘッダの 4 バイト目はオフセットの大きさで 8、6 バイト目は予約で 0 です。違えば読むのをやめるよう libtiff の文書は書いています。
- IFD のエントリの数は 8 バイトなので、エントリが 8 バイト境界に揃います。値もすべて 8 バイト境界に置きます。
- 8 バイト以下の値は値の欄に入れます (classic TIFF の 4 バイトに当たる決まり)。
- 設計は Adobe の Steve Carlsen の案を元にしたと libtiff の文書にあります。

## よくある落とし穴

- 位置の起点: Exif や JPEG の中の TIFF では、位置は TIFF のヘッダから数えます。JPEG のファイル先頭から数えると合いません。
- 値の詰め方: 4 バイトに収まる値は、エントリの値の欄に前から詰めて入れます。SHORT 1 個をビッグエンディアンのファイルで読むとき、4 バイトの LONG として読んで下位を取ると間違えます。
- MakerNote: Exif の MakerNote (0x927C) はメーカー独自のデータで、中にファイル内の位置を持つものがあります。値を別の位置に移すと壊れます (IO_TIFF の `build()` もそうなります。[[設計|Design]] の「既知の制限」)。
- 奇数の位置: 仕様では値や IFD を偶数の位置に置くことになっていますが、守っていないファイルもあります。読む側は奇数の位置も受け付けるのが無難です。
- 古い JPEG (Compression 6): 作り方がはっきりしないので、デコードできないファイルがあります。

## 安全

TIFF は位置をたどって読むので、壊れた・悪意のあるファイルに弱い形式です。libtiff には多くの脆弱性が見つかっています。

- IFD のループ: 次の IFD やサブ IFD の位置が、前に読んだ IFD を指すと無限に読み続けます。読んだ位置を覚えて止めます (IO_TIFF は親を指すと例外、連鎖が戻ると止めます)。
- 位置と大きさ: 位置 + 型の大きさ × 個数が、ファイルの大きさを超えないことを確かめます。個数が巨大だと、掛け算が桁あふれします。
- 画像の大きさ: 幅 × 高さ × 成分 × ビット数と、ストリップの大きさが合うことを確かめます。小さなファイルが巨大な画像に展開されることもあります。
- 個人情報: Exif の GPS IFD には撮影場所が入ります。画像を公開する前に消すことがあります (IO_TIFF なら `addIFDRemoveList('GPSInfo')`)。

## 仕様書と実装の癖

- TIFF 6.0 の付録 A (タグの一覧) と本文で、型が食い違うものがあります。ReferenceBlackWhite は付録 A で LONG、本文で RATIONAL です。ExtraSamples は付録 A で BYTE、本文で SHORT です。実際のファイルは本文に従います。
- 付録 A では JPEGInterchangeFormatLength が `JPEGInterchangeFormatLngth` と縮めて書かれています。
- Threshholding (263) は h が 2 つの綴りで定義され、libtiff も `TIFFTAG_THRESHHOLDING` とそのまま使っています。
- libtiff は 65536 以上の番号を「pseudo tag」として使います (`TIFFTAG_FAXMODE` 65536、`TIFFTAG_JPEGQUALITY` 65537 など)。タグ番号は 16 ビットなのでファイルに出ることはなく、コーデックの設定を渡すためだけの番号です。
- Photoshop の技術ノートには、SubIFDs (330) を持ち、ビット深度が 8 以外のファイルでは SubIFD を無視せよという警告があります。
- Deflate には 8 と 32946 の 2 つの番号があります。どちらも同じ zlib 形式で、Adobe は読むときは両方、書くときは 8 を勧めています。
- 同じ 33723 を、libtiff は RichTIFF の IPTC と TIFF/EP の IPTC/NAA の両方の名前で定義しています。

## 脆弱性の例

TIFF はオフセットと個数をそのまま信じると壊れる形式なので、パーサの脆弱性が多く見つかっています。

| CVE | 中身 |
|---|---|
| CVE-2006-3459 | libtiff 3.8.2 より前の `tif_dirread.c` の `TIFFFetchShortPair` で、大きな `tdir_count` (IFD のエントリの個数) によりスタックのバッファがあふれる。Google の Tavis Ormandy が報告 |

Apple は iPhone 1.1.2 (2007 年 11 月) で、ImageIO に入っていた libtiff のこの問題 (CVE-2006-3459, 3461, 3462, 3465) を直しました。影響は iPhone 1.0〜1.1.1 で、細工した TIFF 画像を見るだけでコードを実行される恐れがありました。

## 道具

| 道具 | 使い方 |
|---|---|
| `tiffdump file.tif` (libtiff) | IFD とタグを、型と個数付きでそのまま出す |
| `tiffinfo file.tif` (libtiff) | タグを人が読める形で出す |
| `exiftool -v3 file.jpg` | Exif を含め、IFD とタグとバイト列を出す |
| `xxd file.tif` | バイト列をそのまま見る |
| `php sample/tiffdump.php -n -f file.tif` | IO_TIFF で IFD とタグを出す (`-h` で 16 進ダンプ)。TIFF・Exif・JPEG・DNG を渡せる |

`tiffdump` の出力の例です。

```
% tiffdump test.tif
test.tif:
Magic: 0x4949 <little-endian> Version: 0x2a <ClassicTIFF>
Directory 0: offset 8 (0x8) next 0 (0)
ImageWidth (256) SHORT (3) 1<2>
ImageLength (257) SHORT (3) 1<2>
BitsPerSample (258) SHORT (3) 3<8 8 8>
(略)
Software (305) ASCII (2) 8<IO_TIFF\0>
```

## IO_TIFF でどこまで読めるか

- TIFF・Exif・JPEG (APP1 の Exif)・DNG・JPEG XR の IFD とタグを読みます。IFD の連鎖、Exif・GPS・Interoperability、SubIFDs をたどります。
- 型は 1〜13 と 129 です。それ以外の型のタグは値の欄をそのまま持ち、`build()` で例外になります。BigTIFF は読めません。
- 画素のデコードはしません。`build()` は配置を詰め直して書き出します。

詳しくは [[設計|Design]] の「既知の制限」にあります。

## 同じ 4 バイト欄が「値」と「値の置き場所」を兼ねる

classic TIFF の IFD エントリでは、`型の大きさ × Count` が 4 以下なら値を欄の先頭から詰めます。SHORT の `0x1234` が 1 個なら、II の値欄は `34 12 00 00`、MM なら `12 34 00 00` です。MM の値欄を丸ごと 32 ビット整数として読むと `0x12340000` になります。SHORT は 2 個まで欄に収まり、3 個なら 6 バイト要るので、欄には配列のオフセットが入ります。

取り出した数値そのものが別の IFD を指すタグもあります。`all-ii.tif` と `all-mm.tif` の SubIFDs には子 IFD が 2 個あります。配列の位置をたどり、次に配列の各要素から子 IFD をたどります。

```mermaid
flowchart TD
A{"型幅 × Count"} -->|4 以下| B["値欄から直接読む"]
A -->|5 以上| C["値欄をオフセットとして読む"]
C --> D["指し先で値を読む"]
D --> E["SubIFDs なら各値が子 IFD の位置"]
```

[テストデータ生成コード](https://github.com/yoya/IO_TIFF/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_TIFF/blob/master/tests/run.php)

## うんちく

![TIFF の年表](https://raw.githubusercontent.com/wiki/yoya/IO_TIFF/images/tiff-history.svg)

- 42: TIFF 6.0 は、ヘッダの 42 を「任意だが注意深く選んだ数」(an arbitrary but carefully chosen number) とだけ説明しています。選んだ理由は書かれていません。
- 版の番号: 1986 年秋に Aldus が出した最初の仕様には版の番号がありません。TIFF 6.0 の History は、その前に大きな草稿が 2 つあったので本来は 3.0 と呼ぶべきだったと書いています。4.0 は 1987 年 4 月、パレットと LZW を加えた 5.0 は 1988 年 10 月です。
- 生まれ: Aldus はスキャナのメーカーやソフトの開発者との会合を重ねてから TIFF を作りました。目的は、スキャナなどが出す画像を交換することです。
- 65,000 個の private タグ: TIFF 6.0 は、5〜10 個より多くのタグが要るなら private タグを 1 つだけもらい、それを LONG にして自前の IFD を指せと勧めています。その IFD の中ではどの番号を使ってもよい、という考え方です。Exif IFD (34665) と GPS IFD (34853) はこのやり方で、Exif の何十ものタグを TIFF の番号の空間の外に置いています。
- Count は昔 Length と呼ばれていました。TIFF 6.0 が「バイト数ではない」とわざわざ書くのはこのためです。
- 拡張子とファイルタイプ: TIFF 6.0 は MS-DOS・UNIX・OS/2 の拡張子を `.TIF`、Macintosh のファイルタイプを `TIFF` と勧めています。

## 仕様

- [TIFF Revision 6.0](https://www.itu.int/itudoc/itu-t/com16/tiff-fx/docs/tiff6.pdf) (Aldus, 1992 年 6 月 3 日。ITU に置かれた写し)
- [BigTIFF](https://libtiff.gitlab.io/libtiff/specification/bigtiff.html) (libtiff の文書)
- Exif: JEITA CP-3451 / CIPA DC-008 (JEITA と CIPA の共同の規格)
- [Adobe PageMaker 6.0 TIFF Technical Notes](https://www.alternatiff.com/resources/TIFFPM6.pdf) (1995 年 9 月 14 日の草稿。SubIFDs、ClipPath、Indexed、ICCLab、OPI。写し)
- [Adobe Photoshop TIFF Technical Notes](https://www.alternatiff.com/resources/TIFFphotoshop.pdf) (2002 年 3 月 22 日。Compression 7 と 8、JPEGTables、ImageSourceData。写し)
- [TIFF の形式の説明 (米国議会図書館)](https://www.loc.gov/preservation/digital/formats/fdd/fdd000022.shtml) (版と補遺の一覧、Adobe の文書の置き場所)
- [libtiff の tiff.h](https://gitlab.com/libtiff/libtiff/-/blob/master/libtiff/tiff.h) (型 16〜18、圧縮方式と色の種類の番号、private タグ、pseudo tag)
- ICC.1:2001-04 の付録 B (TIFF のタグ 34675 で ICC プロファイルを埋め込む決まり)
- [CVE-2006-3459](https://www.cve.org/CVERecord?id=CVE-2006-3459)、[iPhone 1.1.2 のセキュリティ情報 (Apple)](https://support.apple.com/en-us/HT2170)
- [Digital Negative (DNG) Specification](https://helpx.adobe.com/camera-raw/digital-negative.html) (Adobe)
