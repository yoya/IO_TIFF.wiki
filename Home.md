# 紹介

IO_TIFF は、TIFF の構造 (IFD とタグ) を解釈・ダンプ・書き出しする PHP ライブラリです。
TIFF と、TIFF を中に持つ Exif (`Exif\0\0` + TIFF)・JPEG (APP1 の Exif)・DNG を読めます。JPEG XR (バージョン 0x01BC の TIFF 構造) も読めます。
バイナリの読み書きに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

[IO_Exif](https://github.com/yoya/IO_Exif) と同じ作りで、複数ページ、SubIFDs、TIFF・JPEG の入力、ダンプの省略と 16 進ダンプ、画像データの書き出しが加わっています。

ライセンスは MIT です。

# 概要

## インストール

```
% composer require yoya/io_tiff
```

`vendor/autoload.php` を読み込めば使えます。PHP 5.4 以上と IO_Bit (`~2.3 || ~3.0 || ^4.0`) が必要です。

Composer を使わない場合は、IO_TIFF と IO_Bit のディレクトリを include_path に入れます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_TIFF.git
% php -d include_path=.:IO_TIFF:IO_Bit IO_TIFF/sample/tiffdump.php -f IO_TIFF/test/IMG_0905.exif
```

## できること

- TIFF・Exif・JPEG・DNG・JPEG XR を読み、IFD とタグを取り出す
  - IFD の連鎖 (0th, 1th, 2th, ... 複数ページ)
  - Exif・GPS・Interoperability の IFD (0x8769, 0x8825, 0xA005)
  - SubIFDs (0x014A) の IFD と、その後に連なる IFD
- TIFF 6.0 の型 (BYTE〜DOUBLE) と IFD 型を値に直す。Exif 3.0 の UTF-8 (129) はバイト列のまま扱う。バイトオーダーは MM (ビッグエンディアン) と II (リトルエンディアン)
- タグ名の表 (TIFF・Exif・GPS)
- 構造のダンプ (`sample/tiffdump.php`)。要素の多い値の省略、16 進ダンプ、どの IFD にも属さない隙間の表示
- 書き出し (`build()`): 値の書き換え、IFD の削除、画像データ (ストリップ、タイル、JPEG サムネイル) と DNG のカメラプロファイルの引き継ぎ

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_TIFF/wiki/Design) | クラスの構成、IFD の名前、タグの値の持ち方、parse / build の流れ、既知の制限 |
| [利用方](https://github.com/yoya/IO_TIFF/wiki/Usage) | tiffdump.php、IFD の一覧・入力の種類・画像データを取り出す・書き換えて書き出すコード例 |
| [機能](https://github.com/yoya/IO_TIFF/wiki/API) | クラスごとのプロパティとメソッドの一覧 |
| [TIFF 形式](https://github.com/yoya/IO_TIFF/wiki/Format) | TIFF の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_Exif](https://github.com/yoya/IO_Exif/wiki) | Exif は TIFF と同じ IFD の構造 |
| [IO_JPEGXR](https://github.com/yoya/IO_JPEGXR/wiki) | IO_TIFF を継承して .jxr の IFD を読む |

ほかの画像の形式: [IO_PNG](https://github.com/yoya/IO_PNG/wiki), [IO_JPEG](https://github.com/yoya/IO_JPEG/wiki), [IO_JPEG2000](https://github.com/yoya/IO_JPEG2000/wiki), [IO_GIF](https://github.com/yoya/IO_GIF/wiki), [IO_WebP](https://github.com/yoya/IO_WebP/wiki), [IO_HEIF](https://github.com/yoya/IO_HEIF/wiki), [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki), [IO_ICC](https://github.com/yoya/IO_ICC/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

依存の無い回帰テストです。IO_Bit は `vendor/` (composer install した場合) か include_path から読みます。失敗すると終了コード 1 を返します。
