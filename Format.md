[[Home]] > [[TIFF 形式|Format]]

# TIFF 形式

TIFF ファイルの中身がどう並んでいるかを、段階を追って説明します。Exif や DNG も TIFF の作りを使っているので、ここで説明する読み方がそのまま使えます。
はじめての人は「レベル 1」から、形式を知っていて IO_TIFF で読みたい人は「レベル 3」から読んでください。
IO_TIFF での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | TIFF や Exif を聞いたことがある人 | TIFF とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ヘッダ、IFD、バイト順、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | 型の表、主なタグ、IFD のつながり (Exif, GPS, SubIFDs) |
| 4. 実務 | 実際のファイルを扱う人 | 画像データの置き方、BigTIFF、落とし穴、安全、道具 |

例に使う `test.tif` は、2x2 の RGB 画像 (無圧縮、リトルエンディアン) を Python で合成した 160 バイトのファイルです。Exif の例には、IO_TIFF の `test/IMG_0905.exif` を使います。

# レベル 1: 入門

## TIFF とは

TIFF (Tagged Image File Format) は、Aldus 社が 1986 年に作った画像の形式です。今の仕様は 1992 年の TIFF 6.0 で、Aldus を買収した Adobe が持っています。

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
| 13 | IFD | 4 | IFD の位置 (TIFF 6.0 の後、Adobe の技術ノートで追加) |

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

タグは数が多く、TIFF 6.0 の基礎タグに加えて、Exif・GeoTIFF・DNG などが独自のタグ群を定義します。まず画像を復元するのに関わるタグと、表示・記述用のタグを分けて読むと、番号だけの一覧になりません。下表は代表的な標準タグと、その値が別のタグに依存する関係です。

| 情報の種類 | タグ | 意味・特別な関係 |
|---|---|---|
| IFD の種別 | NewSubfileType (0x00FE), SubfileType (0x00FF) | full-resolution image、縮小画像、ページなど、その IFD が表す画像の役割を示す |
| 画素の符号化 | BitsPerSample (0x0102), SamplesPerPixel (0x0115), SampleFormat (0x0153) | 各サンプルのビット数、画素あたりの成分数、整数/符号付き/浮動小数点の別。BitsPerSample は成分ごとに複数値を持つ |
| 色の解釈 | PhotometricInterpretation (0x0106), ColorMap (0x0140), WhitePoint (0x013E), PrimaryChromaticities (0x013F) | サンプル値を白黒・RGB・パレット等に対応付ける。ColorMap はパレット画像で各成分 16 ビット値を並べる |
| 追加サンプル | ExtraSamples (0x0152) | SamplesPerPixel のうち基本色成分以外が何かを示す。アルファが associated (色に乗算済み) か unassociated (未乗算) かが重要 |
| 画像データの配置 | StripOffsets (0x0111), RowsPerStrip (0x0116), StripByteCounts (0x0117) | ストリップ単位に分割した圧縮データの位置・行数・長さを対応付ける。各配列の要素同士が同じ strip 番号で対応 |
| タイル配置 | TileWidth (0x0142), TileLength (0x0143), TileOffsets (0x0144), TileByteCounts (0x0145) | 画像を矩形タイルに分ける場合の寸法とデータ位置。Strip 系と別方式 |
| 圧縮前の予測 | Predictor (0x013D) | LZW/Deflate 等の前に行う差分予測。1 は無し、2 は水平差分、3 は浮動小数点予測 |
| 成分の並び | PlanarConfiguration (0x011C) | 1 は画素ごとに全成分、2 は成分ごとに別平面。ストリップ/タイル数とデータ順に影響 |
| YCbCr | YCbCrSubSampling (0x0212), YCbCrPositioning (0x0213), ReferenceBlackWhite (0x0214) | 色差の間引き率、色差サンプルの位置、符号化レンジを示す。RGB と同じ並びとして扱えない |
| 表示・ページ | Orientation (0x0112), X/YResolution (0x011A/0x011B), ResolutionUnit (0x0128), PageNumber (0x0129) | 向き、物理解像度、複数ページ中の番号を示す。Orientation は画素配列を回転せず表示時の向きを指定 |
| 付随メタデータ | ImageDescription (0x010E), Make/Model (0x010F/0x0110), DateTime (0x0132), Artist (0x013B), Copyright (0x8298), ICC Profile (0x8773) | 説明、機器、時刻、権利、色プロファイルなど。画像サンプル本体とは独立した値 |
| サムネイル・子画像 | SubIFDs (0x014A), ExifIFDPointer (0x8769), GPSInfoIFDPointer (0x8825) | IFD の位置を指すポインタ。タグ値が単なる数値ではなく、ファイル内の別構造への参照になる |

StripOffsets/TileOffsets の値はファイル先頭からのオフセットで、IFD の外にある圧縮データを指します。したがって IFD のタグだけをコピーしても画像は完結せず、指し先のデータを保ち、移動時にはオフセットを更新する必要があります。Exif の Orientation と ExtraSamples のアルファ関連値も、格納画素を書き換えず表示の解釈を変える代表的な情報です。

この表は形式上のタグの意味を示します。IO_TIFF が実際に型付きで解析するタグ・値は [[設計|Design]] の対応範囲を参照してください。未知のタグを「理解して変換できる」ことを意味しません。

圧縮方式 (Compression)

| 値 | 方式 |
|---|---|
| 1 | 無圧縮 |
| 2, 3, 4 | CCITT (FAX の白黒) |
| 5 | LZW |
| 6 | 古い JPEG (TIFF 6.0 の方式。使わないことになっている) |
| 7 | JPEG (技術ノートで決めた新しい方式) |
| 8 | Deflate (Adobe) |
| 32773 | PackBits |

色の種類 (PhotometricInterpretation)

| 値 | 色 |
|---|---|
| 0 | 白黒 (0 が白) |
| 1 | 白黒 (0 が黒) |
| 2 | RGB |
| 3 | パレット (ColorMap) |
| 4 | 透過マスク |
| 5 | 分版 (普通は CMYK) |
| 6 | YCbCr |
| 8 | CIE L\*a\*b\* |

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

- **ストリップ**: 画像を何行かずつに分け、StripOffsets と StripByteCounts で各ストリップの位置と大きさを持ちます。
- **タイル**: 画像を正方形に近いタイルに分け、TileOffsets と TileByteCounts で持ちます。大きな画像の一部だけを読むのに向きます。
- 圧縮は、ストリップかタイルごとにかけます。
- 画素データやタグの値は、IFD の前にも後ろにも置けます。IFD がファイルの最後にあるファイルもよくあります。

## 版と拡張

| 名前 | 内容 |
|---|---|
| TIFF 6.0 (1992) | 今の基本の仕様。型 1〜12、タイル、YCbCr、CMYK など |
| 技術ノート (Adobe, 1995 ごろ) | IFD 型 (13)、SubIFDs、新しい JPEG (Compression 7) など |
| BigTIFF | 42 の代わりに 43。位置や個数を 8 バイトにして、4 GiB を超えるファイルを扱う |
| Exif (JEITA / CIPA) | Exif・GPS・Interoperability の IFD とそのタグ |
| DNG (Adobe, 2004) | カメラの RAW の形式。SubIFDs に本画像、DNG 独自のタグ |

BigTIFF のエントリは 20 バイト (タグ 2、型 2、個数 8、値 8) で、ヘッダも 16 バイトです。IO_TIFF は BigTIFF を読めません (バージョンの確かめで例外になります)。

## よくある落とし穴

- **位置の起点**: Exif や JPEG の中の TIFF では、位置は TIFF のヘッダから数えます。JPEG のファイル先頭から数えると合いません。
- **値の詰め方**: 4 バイトに収まる値は、エントリの値の欄に前から詰めて入れます。SHORT 1 個をビッグエンディアンのファイルで読むとき、4 バイトの LONG として読んで下位を取ると間違えます。
- **MakerNote**: Exif の MakerNote (0x927C) はメーカー独自のデータで、中にファイル内の位置を持つものがあります。値を別の位置に移すと壊れます (IO_TIFF の `build()` もそうなります。[[設計|Design]] の「既知の制限」)。
- **奇数の位置**: 仕様では値や IFD を偶数の位置に置くことになっていますが、守っていないファイルもあります。読む側は奇数の位置も受け付けるのが無難です。
- **古い JPEG (Compression 6)**: 作り方がはっきりしないので、デコードできないファイルがあります。

## 安全

TIFF は位置をたどって読むので、壊れた・悪意のあるファイルに弱い形式です。libtiff には多くの脆弱性が見つかっています。

- **IFD のループ**: 次の IFD やサブ IFD の位置が、前に読んだ IFD を指すと無限に読み続けます。読んだ位置を覚えて止めます (IO_TIFF は親を指すと例外、連鎖が戻ると止めます)。
- **位置と大きさ**: 位置 + 型の大きさ × 個数が、ファイルの大きさを超えないことを確かめます。個数が巨大だと、掛け算が桁あふれします。
- **画像の大きさ**: 幅 × 高さ × 成分 × ビット数と、ストリップの大きさが合うことを確かめます。小さなファイルが巨大な画像に展開されることもあります。
- **個人情報**: Exif の GPS IFD には撮影場所が入ります。画像を公開する前に消すことがあります (IO_TIFF なら `addIFDRemoveList('GPSInfo')`)。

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
- 型は 1〜13 です。それ以外の型があると全体を読めません。BigTIFF は読めません。
- 画素のデコードはしません。`build()` は配置を詰め直して書き出します。

詳しくは [[設計|Design]] の「既知の制限」にあります。

## 同じ 4 バイト欄が「値」と「値の置き場所」を兼ねる

classic TIFF の IFD エントリでは `型幅 × Count` が 4 以下なら値を欄の先頭から詰める。例として SHORT の `0x1234` が 1 個なら、II の値欄は `34 12 00 00`、MM なら `12 34 00 00`。MM の値欄を丸ごと 32 ビット整数として読むと `0x12340000` になってしまう。SHORT 2 個までは同じ欄に収まり、3 個なら 6 バイトを要するので、欄には配列のオフセットが入る。

さらに、取り出した数値自体が別の IFD を指すタグもある。`all-ii.tif` と `all-mm.tif` の SubIFDs には子 IFD が 2 個ある。配列を探す参照と、配列の各要素から子 IFD を探す参照を一段ずつ追う。

```mermaid
flowchart TD
A{"型幅 × Count"} -->|4 以下| B["値欄から直接読む"]
A -->|5 以上| C["値欄をオフセットとして読む"]
C --> D["指し先で値を読む"]
D --> E["SubIFDs なら各値が子 IFD の位置"]
```

[テストデータ生成コード](https://github.com/yoya/IO_TIFF/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_TIFF/blob/master/tests/run.php)

## 仕様

- [TIFF Revision 6.0](https://www.itu.int/itudoc/itu-t/com16/tiff-fx/docs/tiff6.pdf) (Aldus, 1992 年 6 月 3 日。ITU に置かれた写し)
- [BigTIFF](https://libtiff.gitlab.io/libtiff/specification/bigtiff.html) (libtiff の文書)
- Exif: JEITA CP-3451 / CIPA DC-008 (JEITA と CIPA の共同の規格)
- [Digital Negative (DNG) Specification](https://helpx.adobe.com/camera-raw/digital-negative.html) (Adobe)
