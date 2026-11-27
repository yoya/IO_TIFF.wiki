[[Home]] > [[利用方|Usage]]

# 利用方

プロパティとメソッドの一覧は [[機能|API]]、IFD の名前やタグの値の持ち方は [[設計|Design]] にあります。
例は IO_TIFF のディレクトリで、`test/` のファイルを使って動かしたものです。

## tiffdump.php

IFD とタグをダンプします。TIFF・Exif・JPEG・DNG を渡せます。

```
% php sample/tiffdump.php
Usage: php tiffdump.php -f <tiff_file> [-n] [-h] [-v] [-O] [-U] 
ex) php tiffdump.php -f test.tiff -hnv 
```

| オプション | 内容 |
|---|---|
| `-n` | タグ名を付ける |
| `-h` | 16 進ダンプを付ける。どの IFD にも属さない隙間も `(useless scape)` の後に出す |
| `-O` | 要素の多い値 (StripOffsets など) を省略せずに全部出す (付けないと先頭 17 個と末尾 16 個だけ) |

```
% php sample/tiffdump.php -n -f test/IMG_1474.jpg
JPEG Format:
Exif Format:
ByteOrder:MM:(BigEndian)
TIFFVersion:0x002A
IFD:0th
    BaseOffset:8 BaseSize:122
    ExtendOffset:134 ExtendSize:70
    TagTable:(count=10)
        0x010F(Make): Type:ASCII Count:6 Offset:134 Data:Apple
        0x0110(Model): Type:ASCII Count:14 Offset:140 Data:iPhone 6 Plus
        0x0112(Orientation): Type:SHORT Count:1 Data: [0]1
(omit)
        0x8769(Exif IFD Pointer): Type:LONG Count:1 Offset:204
        0x8825(GPSInfo IFD Pointer): Type:LONG Count:1 Offset:358
IFD:Exif
    BaseOffset:204 BaseSize:110
    ExtendOffset:318 ExtendSize:40
    TagTable:(count=9)
(omit)
IFD:GPSInfo
    BaseOffset:358 BaseSize:62
    ExtendOffset:424 ExtendSize:56
    TagTable:(count=5)
        0x0001(GPSLatitudeRef): Type:ASCII Count:2 Data:N
        0x0002(GPSLatitude): Type:RATIONAL Count:3 Offset:424 Data: [0]36/1=36 [1]45/1=45 [2]2177/100=21.77
        0x0003(GPSLongitudeRef): Type:ASCII Count:2 Data:E
        0x0004(GPSLongitude): Type:RATIONAL Count:3 Offset:448 Data: [0]139/1=139 [1]36/1=36 [2]101/100=1.01
        0x0006(GPSAltitude): Type:RATIONAL Count:1 Offset:472 Data: [0]0/1=0
```

ASCII の値は末尾の NUL もそのまま出力されます。

`-h` では、IFD の外の値が次の IFD より後ろにあると、その部分が隙間として出ます。

```
% php sample/tiffdump.php -h -f test/CA3G0035.EXIF
(omit)
(useless scape)
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000470                    00 00  0c c0 00 00 0c c0 50 72                Pr
0x00000480  69 6e 74 49 4d 00 30 33  30 30 00 00 00 0a 00 01  intIM 0300      
(omit)
```

## IFD の一覧

DNG は 0th がサムネイル、SubIFDs の IFD が本画像やプレビューです。

```php
require_once 'IO/TIFF.php';

$tiff = new IO_TIFF();
$tiff->parse(file_get_contents('test/APC_0025.dng'));
foreach ($tiff->IFDs as $ifdName => $ifd) {
    $t = $ifd->tagTable;
    if (isset($t[0x0100])) {
        echo "$ifdName ", $t[0x0100]->data[0], "x", $t[0x0101]->data[0],
             " Compression:", $t[0x0103]->data[0], PHP_EOL;
    } else {
        echo "$ifdName (", count($t), " tags)", PHP_EOL;
    }
}
```

```
0th 256x192 Compression:1
SubIFD0 4032x3024 Compression:7
SubIFD1 1024x768 Compression:7
SubIFD2 2048x1536 Compression:34892
SubIFD3 256x192 Compression:34892
Exif (25 tags)
GPSInfo (12 tags)
```

## 入力の種類

TIFF・Exif・JPEG のどれを渡しても、`tiffData` には TIFF 部分が入り、`IFDs` は同じ形になります。

```php
require_once 'IO/TIFF.php';

foreach (['test/IMG_1474.tiff', 'test/IMG_1474.exif', 'test/IMG_1474.jpg'] as $file) {
    $tiff = new IO_TIFF();
    $tiff->parse(file_get_contents($file));  // TIFF, "Exif\0\0" + TIFF, JPEG
    echo $file, " ", substr($tiff->tiffData, 0, 2), " ", strlen($tiff->tiffData), " ",
         implode(",", array_keys($tiff->IFDs)), PHP_EOL;
}
```

```
test/IMG_1474.tiff II 5775805 0th
test/IMG_1474.exif MM 480 0th,Exif,GPSInfo
test/IMG_1474.jpg MM 480 0th,Exif,GPSInfo
```

## 画像データを取り出す

StripOffsets と StripByteCounts の値は `tiffData` の中の位置と長さです。
非圧縮 (Compression:1) の RGB 8 ビット (BitsPerSample:8,8,8) の TIFF を PPM にする例です。

```php
require_once 'IO/TIFF.php';

$tiff = new IO_TIFF();
$tiff->parse(file_get_contents('test/IMG_1474.tiff'));
$t = $tiff->IFDs['0th']->tagTable;
$width  = $t[0x0100]->data[0];  // ImageWidth
$height = $t[0x0101]->data[0];  // ImageLength
$pixels = '';
foreach ($t[0x0111]->data as $i => $offset) {                           // StripOffsets
    $pixels .= substr($tiff->tiffData, $offset, $t[0x0117]->data[$i]);  // StripByteCounts
}
file_put_contents('out.ppm', "P6\n$width $height\n255\n".$pixels);
echo $t[0x0103]->data[0], " ", implode(",", $t[0x0102]->data), " ", strlen($pixels), PHP_EOL;
```

```
1 8,8,8 5760000
```

## 書き換えて書き出す

`data` を書き換えて `build()` すると、その値で TIFF を書き出します。個数は `data` から決まります。
`addIFDRemoveList()` で指定した IFD は、それを指すタグと一緒に書き出しません。

```php
require_once 'IO/TIFF.php';

$tiff = new IO_TIFF();
$tiff->parse(file_get_contents('test/IMG_1474.jpg'));
$tiff->IFDs['0th']->tagTable[0x0112]->data = [6];  // Orientation
$tiff->addIFDRemoveList('GPSInfo');                // GPS の IFD と 0x8825 を消す
$out = $tiff->build();                             // TIFF (Exif の中身) になる

$tiff2 = new IO_TIFF();
$tiff2->parse($out);
echo substr($out, 0, 2), " ", implode(",", array_keys($tiff2->IFDs)), " ",
     $tiff2->IFDs['0th']->tagTable[0x0112]->data[0], PHP_EOL;
file_put_contents('out.exif', "Exif\0\0".$out);   // Exif として使うなら前に付ける
```

```
MM 0th,Exif 6
```

`test/` の IMG_0905 と IMG_1474 の Exif・JPEG は、何も変えずに `build()` すると `tiffData` と同じバイト列になります。
DNG や TIFF は配置が詰め直されるので、バイト列は変わります (画像データとタグの値は同じ)。
