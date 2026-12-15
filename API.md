[[Home]] > [[機能|API]]

# 機能

クラスごとのプロパティとメソッドの一覧です。IFD の名前やタグの値の持ち方は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_TIFF

| メソッド | 内容 |
|---|---|
| `parse($tiffData)` | TIFF・Exif・JPEG のデータを読む。種類が分からない、Exif の APP1 が無い、ヘッダが違うときは例外 |
| `build()` | `IFDs` から TIFF を作って返す。書き出せないものがあると例外 ([設計](https://github.com/yoya/IO_TIFF/wiki/Design) の「既知の制限」) |
| `dump($opts = array())` | 構造を表示する。`$opts` のキーは `name`, `omit`, `hexdump` ([設計](https://github.com/yoya/IO_TIFF/wiki/Design) の「ダンプ」) |
| `addIFDRemoveList($ifdName)` | `build()` で書き出さない IFD を足す (`'GPSInfo'`, `'1th'`, `'SubIFD1'` など) |

| プロパティ | 内容 |
|---|---|
| `tiffData` | TIFF 部分のデータ (Exif・JPEG の入力では中から取り出したもの) |
| `byteOrder` | 1: MM (ビッグエンディアン), 2: II (リトルエンディアン) |
| `tiffVersion` | TIFF のバージョン (0x2A。JPEG XR は 0x01BC) |
| `IFDs` | IFD 名 → `IO_TIFF_IFD` |
| `IFDRemoveList` | `addIFDRemoveList()` で足した IFD 名 → `true` |

## IO_TIFF_IFD

| プロパティ | 内容 |
|---|---|
| `ifdName` | IFD 名 |
| `baseOffset` / `baseSize` | IFD 本体の位置 (TIFF ヘッダから) と大きさ |
| `extendOffset` / `extendSize` | IFD の外に置かれた値の範囲 (TIFF ヘッダから)。無ければ `null` |
| `tagTable` | タグ番号 → `IO_TIFF_Tag` |

| メソッド | 内容 |
|---|---|
| `dump($opts)` | IFD を表示する。`$opts['indent']` が必要 (`IO_TIFF::dump()` が入れる) |
| `IO_TIFF_IFD::getIFDNameTable()` | IFD へのポインタのタグ → IFD 名 (`0x8769 => 'Exif'`, `0x8825 => 'GPSInfo'`, `0xA005 => 'Interoperability'`) |
| `IO_TIFF_IFD::Factory($bit, $baseOffset, $ifdName, $parentOffsets = [])` | IFD とその先の IFD を読み、IFD 名 → `IO_TIFF_IFD` の配列を返す (`parse()` の中で使う) |
| `makeTagTable($bit, $baseOffset, $parentOffsets = [])` | タグの表を読む (`Factory()` の中で使う) |
| `IO_TIFF_IFD::sortIFDsByBaseOffset(&$IFDs)` | IFD の配列を `baseOffset` の順に並べる |

## IO_TIFF_Tag

| プロパティ | 内容 |
|---|---|
| `type` | 型の番号 (1〜13、129) |
| `count` | 個数 |
| `offset` | 値の位置 (TIFF ヘッダから)、または IFD へのポインタ。無ければ `null` |
| `data` | 値 ([設計](https://github.com/yoya/IO_TIFF/wiki/Design) の「IO_TIFF_Tag」) |

| メソッド | 内容 |
|---|---|
| `IO_TIFF_Tag::getTagName($id)` | タグ名。表に無ければ `(Unknown)` |
| `IO_TIFF_Tag::getTagNameTable()` | タグ番号 → タグ名 |
| `IO_TIFF_Tag::getTypeNameTable()` | 型の番号 → 型名 (`BYTE` 〜 `IFD`、`UTF-8`) |
| `IO_TIFF_Tag::getElementSizeTable()` | 型の番号 → 1 個のバイト数 |
| `IO_TIFF_Tag::getDataSize($type, $count)` | 値のバイト数。知らない型は例外 (`parse()` は知らない型のタグを `raw` に持つので、ここを通らない) |
| `IO_TIFF_Tag::Factory($tagType, $tagCount, $tagOffset, $tagData, $byteOrder)` | タグを作る。`$tagData` (値のバイト列) を `data` に直す |
| `buildData($byteOrder)` | `data` を値のバイト列にする (詰め物なし) |
| `dump($opts)` | 型・個数・位置・値を 1 行で表示する (`$opts['omit']` で要素の多い値を省略) |

## IO_TIFF_Bit

`IO_Bit` のメソッドに加えて、次のものがあります。

| メソッド | 内容 |
|---|---|
| `setByteOrder($byteOrder)` / `getByteOrder()` | バイトオーダー (1: MM, 2: II) |
| `getByteOffset()` | バイト単位の位置 |
| `setByteOffset($offset, $writeMode = false)` | 読み込みでは位置を移す。`$writeMode` が `true` なら、足りない分を NUL で埋めて伸ばす (戻る位置は例外) |
| `getBYTE()` `getSHORT()` `getLONG()` `getRATIONAL()` `getSBYTE()` `getSSHORT()` `getSLONG()` `getSRATIONAL()` `getFLOAT()` `getDOUBLE()` | 型ごとの読み込み (RATIONAL は `[分子, 分母]`) |
| `getASCII($len)` `getUNDEFINED($len)` | バイト列の読み込み |
| `putBYTE($v)` `putSHORT($v)` `putLONG($v)` `putRATIONAL($v)` `putSBYTE($v)` `putSSHORT($v)` `putSLONG($v)` `putSRATIONAL($v)` `putFLOAT($v)` `putDOUBLE($v)` | 型ごとの書き込み |
| `putASCII($v, $len)` `putUNDEFINED($v, $len)` | バイト列の書き込み |
| `alignNBytes($nBytes)` | 位置が `$nBytes` の倍数になるまで NUL を書く |
