[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、プロパティとメソッドの一覧は [[機能|API]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_TIFF` | 入口。入力の種類を見分け、ヘッダを確かめ、IFD を読んで `IFDs` を作る。`parse()`, `dump()`, `build()` |
| `IO_TIFF_IFD` | IFD 1 個。タグの表 (`tagTable`) と、IFD の位置・大きさを持つ |
| `IO_TIFF_Tag` | タグ 1 個。型・個数・値の位置・値を持つ。タグ名と型名の表もここ |
| `IO_TIFF_Bit` | `IO_Bit` の拡張。バイトオーダーに従って TIFF 6.0 の型を読み書きする |
| `IO_Bit` (別パッケージ) | バイト単位の読み書き |

IO_Exif の `IO_Exif_IFD` / `IO_Exif_Tag` / `IO_Exif_Bit` とほぼ同じコードです。

## 入力

`parse()` は先頭のバイトで入力の種類を決めます。

| 先頭 | 種類 | 読む部分 |
|---|---|---|
| `II` / `MM` | TIFF (DNG を含む) | 全体 |
| `Exif\0\0` | Exif | 先頭 6 バイトの後 |
| `FF D8` | JPEG | `Exif\0\0` で始まる最初の APP1 の、`Exif\0\0` の後 |

読んだ TIFF 部分は `tiffData` に入ります。位置 (`baseOffset`、タグの `offset`、StripOffsets の値など) は、どれも `tiffData` の先頭 (TIFF ヘッダ) からです。

## IFDs

`IFDs` は IFD 名 → `IO_TIFF_IFD` の配列で、IFD の位置 (`baseOffset`) の順に並びます。

| IFD 名 | 内容 |
|---|---|
| `0th`, `1th`, `2th`, ... | IFD の連鎖 (TIFF ヘッダから指される IFD と、その次の IFD ...)。複数ページの TIFF では 1 ページ 1 個 |
| `Exif`, `GPSInfo`, `Interoperability` | 0th から 0x8769 / 0x8825 / 0xA005 で指される IFD (Interoperability は Exif から) |
| `SubIFD0`, `SubIFD1`, ... | 0th の SubIFDs (0x014A) が指す IFD。DNG の本画像やプレビューなど |
| `SubIFD0.next1`, `SubIFD0.next2`, ... | SubIFD の後に連なる IFD |
| `1th.Exif`, `1th.SubIFD0`, `SubIFD0.Exif`, ... | 0th 以外から指される IFD には、親の名前を前に付ける |

## IO_TIFF_IFD

| プロパティ | 内容 |
|---|---|
| `ifdName` | IFD 名 |
| `baseOffset` / `baseSize` | IFD 本体 (個数、12 バイトのエントリの列) の位置と大きさ。次の IFD へのポインタ (4 バイト) は含まない |
| `extendOffset` / `extendSize` | IFD の外に置かれた値の範囲 (最小の位置から最大の終わりまで)。外の値が無ければ `null` |
| `tagTable` | タグ番号 → `IO_TIFF_Tag` |

## IO_TIFF_Tag

| プロパティ | 内容 |
|---|---|
| `type` | 型の番号 (1〜13、129) |
| `count` | 個数 |
| `offset` | 値が 4 バイトを超えるときの値の位置。0x8769 / 0x8825 / 0xA005 では指す先の IFD の位置。それ以外は `null` |
| `data` | 値。0x8769 / 0x8825 / 0xA005 では `null` |

| 型 | `data` |
|---|---|
| ASCII (2), UNDEFINED (7), UTF-8 (129) | バイト列のまま。ASCII と UTF-8 は末尾の NUL を含む。UTF-8 の文字コードは確かめず、変換もしない |
| RATIONAL (5), SRATIONAL (10) | `[分子, 分母]` の配列 |
| IFD (13) | IFD の位置 (LONG として読む) の配列 |
| それ以外 (BYTE, SHORT, LONG, SBYTE, SSHORT, SLONG, FLOAT, DOUBLE) | 数値の配列 (個数が 1 でも配列) |

## parse の流れ

1. 入力の種類を見分けて TIFF 部分を取り出し、バイトオーダー (`MM` / `II`) とバージョン (0x2A か JPEG XR の 0x01BC) を確かめる (違えば例外)。
2. TIFF ヘッダが指す IFD を `0th` として読む。各エントリの値が 4 バイト以内ならエントリの中から、超えれば `offset` の位置から読む。
3. IFD の中に 0x8769 / 0x8825 / 0xA005 があればその先の IFD を、SubIFDs (型が LONG か IFD) があればその先の IFD と、その後に連なる IFD を読む。
4. 次の IFD があれば `1th`, `2th`, ... として読む。次の位置が 0、データの外、連鎖の中の IFD のどれかになったら止める。

## build の流れ

`build()` は元のバイト列を写すのではなく、`IFDs` から TIFF を書き直します。入力が Exif や JPEG でも、出力は TIFF です。

1. 0th, 1th, ... の連鎖から、ポインタでたどれる IFD を集める。`addIFDRemoveList()` で指定した IFD と、それからしか指されない IFD は外す。消した IFD を指すタグも書かない (SubIFDs は消した分だけ個数が減る)。
2. 各 IFD のタグを番号順に並べ、個数は `data` から決める (ASCII・UNDEFINED はバイト数、それ以外は配列の要素数)。
3. TIFF ヘッダ (読んだバイトオーダーとバージョン) の後に、`IFDs` の並び順で、IFD 本体とその外の値を詰めて置く。IFD と値は 2 バイト境界に揃える。
4. 最後に、IFD から指される画像データを写し、オフセットを付け直す。SHORT のオフセットが 0xFFFF を超えると LONG にする。

| 写すデータ | 位置のタグ / 長さのタグ |
|---|---|
| ストリップ | StripOffsets (0x0111) / StripByteCounts (0x0117) |
| タイル | TileOffsets (0x0144) / TileByteCounts (0x0145) |
| JPEG サムネイル | JPEGInterchangeFormat (0x0201) / JPEGInterchangeFormatLength (0x0202) |
| JPEG XR の画像・アルファ | 0xBCC0 / 0xBCC1, 0xBCC2 / 0xBCC3 |
| DNG のカメラプロファイル | ExtraCameraProfiles (0xC6F5)。`IIRC` / `MMCR` で始まるブロックを丸ごと |

# 実装詳細

## IFD のループ

- IFD へのポインタが自分か祖先の IFD を指していると、`IFD loop: ...` の例外を投げます。
- IFD の連鎖 (0th, 1th, ... と SubIFD の後の連鎖) が連鎖の中に戻るときは、例外にせずそこで止めます。

## ダンプ

`dump($opts)` は、バイトオーダー、バージョン、IFD ごとの位置と大きさ、タグの一覧を表示します。

| `$opts` のキー | 内容 |
|---|---|
| `name` | タグ名を付ける |
| `omit` | 要素が 34 個以上の値は、先頭 17 個と末尾 16 個だけ出し、間を ` ...` にする |
| `hexdump` | ヘッダと、各 IFD の本体から外の値の終わりまでを 16 進ダンプする。どの IFD にも属さない隙間は `(useless scape)` の後にダンプする |

ASCII と UNDEFINED はバイト列をそのまま出し (NUL や制御文字も含む)、RATIONAL は `分子/分母=値` (分母が 0 なら `=値` は出さない) と表示します。
16 進ダンプは、IFD の外の値が IFD の後ろにあることを前提にしています。外の値が IFD より前や次の IFD の後ろにあると、その部分は隙間として出ます。

# 既知の制限

- IFD 型のタグが指す IFD は (SubIFDs 以外は) 読まない。
- 型は TIFF 6.0 の 1〜12、IFD (13)、Exif 3.0 の UTF-8 (129)。UTF-8 は終端の NUL を含むバイト列のまま読み書きし、文字コードの検証や変換はしない。それ以外の型のタグは、大きさが分からないので値の欄 (4 バイト) を `raw` にそのまま持ち、`dump()` は `Type:(Unknown:型番号)` と表示する。そのタグがあると `build()` は例外になる。
- タグ名の表は TIFF・Exif・GPS で 1 つなので、Interoperability の IFD のタグ (0x0001, 0x0002) には GPS の名前 (`GPSLatitudeRef` など) が付く。
- `build()` は元のバイト列をそのまま再現するのではなく、配置を詰め直す (隙間は無くなり、オフセットは変わる)。
  - MakerNote などはバイト列のまま別の位置へ移るので、ファイル先頭からのオフセットを中に持つものは、中のオフセットが合わなくなる。
  - 次のものは書き出せず例外になる: 読んでいない IFD を指すポインタ (IFD 型のタグなど)、FreeOffsets、旧 JPEG の表 (JPEGQTables など)、データの外を指すオフセット。
  - 0th は消せない (`addIFDRemoveList('0th')` は build で例外)。
- `tiffdump.php` の `-U` は使い方に出るが受け付けず、`-v` は出力を変えない。
