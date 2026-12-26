# BigTiffBerth 1.0

[配布ZIPをダウンロード](./BigTiffBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**小容量のBigTIFFをClassic TIFFへ変換。ストリップ・タイルの元圧縮画像データは1バイトも再エンコードしません。**

English（配布ZIP内: README.en.md） · 実画像見本（配布ZIP内: examples/contact-sheet.png） · 検証記録（配布ZIP内: docs/VERIFICATION.md）

アプリによっては、小さな画像も64bitオフセットのBigTIFFとして出力します。BigTIFF非対応の画像ライブラリで読みたいだけなのに画像を再保存すると、圧縮ストリーム、メタデータ、タイル境界、縮小画像のリンクが変わる場合があります。

BigTiffBerthは、信頼できる小容量BigTIFFについて、Classic TIFFの32bitオフセット/IFDで表現できることを確認して構造だけを再配置します。画像の圧縮方式、元ストリップ/タイルのバイト、byte order、サンプルと各ページ/SubIFDの順番を維持。処理後に実libtiffとImageMagickで比較してから出力します。

## 使う

Python 3.10以降。本体は標準ライブラリ。通常モードにはシステム共有ライブラリlibtiff、ImageMagickのmagickコマンド、Pillowが必要（Linuxで実検証）。ネット、アカウント、有料API不要、依存ソフトは同梱なし。

    python -B bigtiff.py examples/rgb-deflate-be/source.tif my-output

新しいフォルダーを指定。元データは変更しません。

- PASS：classic.tif、report.json。元/候補の全IFD対応、型変更、元/結果のstrileオフセットと圧縮バイトSHA-256、実読込結果を保存。
- HOLD：report.jsonのみ。未対応タグ・オフセット構造、壊れた圧縮データ、実デコーダ不一致/不足など。候補は出力しません。
- `--spec-only`：実デコーダを明示的に省略（SPEC_PASS）。壊れた圧縮データの構造もコピーできるため、厳密なPASSではありません。

## 実際の互換改善

合成例では、Pillow 13.0.0 が8件のbig-endian BigTIFF（MM）を識別できず、Classic出力はすべて読み込めました。これは「元もPillowで読めた」という主張ではありません。Pillowのreportはsource_readable=false・candidate_readable=true・before_after_pixel_equivalence=nullと明記。**元と候補の厳密保持は別の実libtiff raw/復号比較とImageMagick画素比較**が証明します。Pillowが両方を読める11件はPillow画素も一致しています。

## 見本

- rgb-deflate-be：big-endian RGB、Deflate＋横差分予測。
- tile-gray16：16bitグレースケール、PackBits、端タイルの格納済みパディングを含む。
- subifd-tree / subifd-tree-le：主ページと配列型のSubIFD、ネストした縮小画像リンクを維持。
- alias-strips：同じ格納範囲を共有するストリップの参照関係を維持。
- native-lzw / native-lzw16-be / native-tile：実libtiffで生成したBigTIFFを変換。
- corrupt-deflate：構造的にはコピー可能だが実libtiff/Pillow/ImageMagickが復号失敗、HOLD。

すべて無音のオリジナル合成画像です。PASS例だけresult/classic.tifがあります。

## 対応範囲

- 64 MiB以下、各辺2,048以下、32 IFD、総800万画素、総4,096 strile、最大SubIFD深さ4。実際に4 GiB級ファイルを変換する製品ではありません。
- Little/big endianを維持。8/16bit unsignedのグレー/RGB(A)/グレー＋alpha、8bitパレット。未圧縮、LZW、Deflate/AdobeDeflate、PackBits、横差分predictor 1/2、contiguous/planar separate、strip/tile。タイル端の格納パディングも元圧縮byteのまま。
- Classic IFDは16bit entry count、32bit count/offset。元のLONG8・IFD8を、表現可能なLONG・IFDに変換。非ポインタの許容値の生byte（RATIONAL含む）は保持、LONG8の数値は幅のみ変更。ポインター値・IFD配置・未参照のパディングは当然変化します。
- 主IFD chainと、親のSubIFD配列で参照される子のツリーに限定。循環、共有IFD、子next-IFD連鎖、部分的な格納範囲重複、ゼロbyteストリップはHOLD。完全一致する元の画像格納範囲の共有は維持。
- 標準の画像解釈・解像度・位置・ページ番号・色マップ等の明示allowlistのみ。ImageDescription、任意/privateタグ、Exif/GPS/XMP/ICC、GeoTIFF、JPEG/CCITT、float/複雑な色形式、サイドカーは対象外。未知のポインタを推測しません。
- 実検証はlibtiffで全IFD（子を含む）と標準メタデータ・raw/復号strile、ImageMagickで主ページのRGBA16、Pillowで主ページの読み込み。Pillow表示モードが16bit多チャネルを8bit化する場合があり、その部分の元精度はlibtiffの復号値で確認。全端末・全画像ソフトや任意TIFFの互換性を保証しません。

## 既存との差

[tiffcp](https://libtiff.gitlab.io/libtiff/tools/tiffcp.html)は既存の汎用TIFF変換ツールで、Classic TIFF/BigTIFF出力、圧縮/配置変更を提供します。そのソースには復号したストリップを書き直す経路があります。本作は画像符号化を一切行わず、許容IFD参照の再配置と元圧縮byteの完全比較に限定した互換・監査ツール。既存TiffMeasureBerth/Receiptの物理寸法・回転修正とは目的が異なります。既存ツールより優れているという主張ではなく、ソースと仕様を比較した限定的な差分です（tiffcp実行比較なし）。

一次資料：[BigTIFF設計](https://libtiff.gitlab.io/libtiff/specification/bigtiff.html)、[Multi Page/SubIFD](https://libtiff.gitlab.io/libtiff/multi_page.html)、[libtiffの読み込み仕様](https://libtiff.gitlab.io/libtiff/functions/TIFFReadEncodedStrip.html)。

再検証：

    python -B tests/oracle.py
    python -B tests/native_cases.py replay

前者は独立生成器・Classicパーサー・復号オラクル、6実例の原画素照合。後者は実CLI・実画像ソフトを含む全例再作成。MITと依存につきましてはLICENSEおよびlicenses参照。
