# BarBridge

[English](README.md) | 日本語

**GS1 Sunrise 2027 対応の 1D/2D バーコードペア生成を行う、言語非依存のコア
ライブラリ（Rust製）。C ABI 境界ごしにどの言語からでも利用できます。**

50年前に始まったバーコードは、商品を識別するインフラとして、小売業界は
もとより物流業など様々な業種の発展に尽くしてきた。次の50年は、そこに
商品情報を加えることでインターネットと共有する新たなインフラを構築し、
業務改善を行う。それは最終的に「食の安全・安心」につながることになる。

## お知らせ

- **v0.1.0 をリリースしました。** GS1 General Specifications の小売向け
  2Dシンボル指針に沿ったサイズ・レイアウトで1D/2Dバーコードペアを生成
  できます。詳しくは下記の[コンセプト](#コンセプト)・
  [対応規格](#対応規格)をご覧ください。「GS1 Sunrise 2027」はGS1が
  業界全体に示す1D→1D+2D移行の目標であり、認証制度ではありません。
  本プロジェクトはGS1による認証・承認を受けたものではありません。
- **技術ノート**: [GS1 Sunrise 2027 ― 203/300dpiサーマルラベルでの2次元
  シンボル併記](docs/technical-notes/sunrise2027-ja.md)。1D/2Dペアが203dpi
  ラベルに収まらない理由と、収まるレイアウトの検討です。

## これは何か

2027年、GS1は小売POSのバーコード運用を、1D単体（EAN/UPC等）から2D(GS1 QR
Code / GS1 DataMatrix)とのペア表示へ移行させます ── **GS1 Sunrise 2027**
です。これによりロット番号や賞味期限などの属性データをGTINと一緒に1つの
シンボルに載せられるようになりますが、移行期間中は小売店・メーカー側で
両方のシンボルを正しいサイズ・レイアウトで一緒に印刷する必要があります。

BarBridgeはこの移行のために作られたコアライブラリです。GS1規格に準拠した
1D/2Dバーコードペアを生成し、指定した枠(例: 50mm×50mm)に収まる範囲で
GS1規格内最大のサイズを自動計算して、メモリ上のラスタ・PNG・SVGとして
描画します。

![sample](docs/samples/ean13_gs1qr_horizontal.png)

## POSだけじゃない: 物流・トレーサビリティ

GS1 Sunrise 2027は小売のレジ通過を軸に語られますが、同じ1D/2Dペアは
レジより手前の工程──入荷検品・ピッキング・期限チェック・リコール対応
──でも同じだけ役立ちます。これらの工程ではGTINだけでなく、ロット番号や
賞味期限が必要で、GTIN単体のバーコードでは扱えません。`(01)04901234567894
(10)LOT42(17)271231` のようなGS1 AI要素文字列を2Dシンボルに載せれば、
GTINスキャン後に手作業で照合する代わりに、1回のスキャンでGTIN・ロット・
期限をまとめて読み取れます:

![sample](docs/samples/gs1_datamatrix_lot_expiry.png)

上のPOSサンプルと同じ`barbridge_render_png`呼び出しで、リクエストJSONの
`data`と`matrix`フィールド(ここでは`"matrix": "data_matrix"`、POSサンプル
では`"qr"`)を変えているだけです。生のAI要素文字列をそのまま運ぶのは
GS1 DataMatrixの役目なので([2Dシンボルが実際に何を符号化するか](#2dシンボルが実際に何を符号化するか)
を参照)、こちらはDataMatrixを使っています。SSCC(出荷単位)向けのGS1-128等の
ケース・パレットラベル系シンボルはまだ未対応です。[対応規格](#対応規格)
を参照してください。

## コンセプト

- **GS1準拠のサイズ最適化**: バーコードの印字サイズ(X寸法)をGS1規格の
  範囲内に保ちながら、指定出力サイズに収まる最適倍率を計算します。
- **1D + 2D の組み合わせ描画**: 同一GTINを表す1Dシンボルと2Dシンボルを、
  適切な配置(横並び/縦積み)で自動的にペア描画します。
- **言語非依存のRust製コア**: ロジックは単一の安全でメモリ効率の良い
  Rustコアに集約され、**C ABI境界**ごしに公開されます。C ABIを呼べる
  言語であれば、薄いバインディングを介してどの言語からでも利用でき、
  コア自体にJVM・Node・Pythonインタプリタへの依存はありません。
- **クロスプラットフォーム・多言語対応**: Windows / macOS / Linux 向けの
  単一実装を、Python / C・C++ / C# / VB.NET / PHP / Java / Node.js(後述)
  とブラウザ(WebAssembly)から呼び出せます。
- **すべてメモリ上で完結**: コアはメモリ(ラスタバッファ、またはPNG/SVGの
  バイト列)に直接描画し、呼び出し側プロセスがそのメモリを所有します。
  一時ファイル・サブプロセス・外部CLIツールは一切不要です。

## 対応規格

- 1D: EAN-13 / EAN-8 / UPC-A / UPC-E
- 2D: GS1 QR Code、GS1 DataMatrix
- GS1-128、GS1 DataBar等の物流・ケースラベル系シンボルは今後対応予定です。

### 2Dシンボルが実際に何を符号化するか

既定(`content: "auto"`)では、2つの2Dシンボル種別は実運用での読み取り方に
合わせて異なるペイロードを符号化します。

- **GS1 QR Code** → **GS1 Digital Link** のURI
  (`https://id.gs1.org/01/{GTIN14}/10/{LOT}/17/{EXP}...`)。POS・物流用
  スキャナだけでなく、一般のスマートフォンのカメラでも直接開けます。
- **GS1 DataMatrix** → 生の**GS1要素文字列**(FNC1 + AIペア、例:
  `(01)04901234567894(10)LOT42(17)271231`)。POS・物流用スキャナが
  DataMatrixから読み取る際に想定している形式です。

どちらのシンボル種別でも `content: "digital_link"` または
`content: "element_string"` を指定すれば符号化方式を固定できます。
GS1 Digital Linkは現時点では**出力のみ**対応しており、Digital Link の
URI自体を `data` への入力として渡すことはまだできません(入力として
使えるのはGS1要素文字列、またはGTIN-8/12/13/14の数字のみです)。

## サンプル: 各言語からBarBridgeを呼び出す

`windows-x64/`・`windows-arm64/`・`linux-x64/`・`linux-arm64/`・`macos-arm64/`・
`macos-x64/` にはそれぞれ対応言語ごとの最小サンプルが入っており、すべて同じ
ネイティブライブラリ(Windowsでは`barbridge.dll`、Linuxでは`libbarbridge.so`、
macOSでは`libbarbridge.dylib`)をC ABI経由で呼び出します。

```
barbridge/
├── barbridge.h       # C ABIヘッダ (C/C++, cgo 等)
├── windows-x64/       # Windows (x64)
├── windows-arm64/      # Windows (ARM64)
├── linux-x64/          # Linux (x64)
├── linux-arm64/        # Linux (ARM64)
├── macos-arm64/        # macOS (Apple Silicon)
└── macos-x64/          # macOS (Intel)
    ├── native/barbridge.dll(.lib)、libbarbridge.so、または libbarbridge.dylib
    ├── common/request.json   # サンプル共通のGS1データ
    ├── c/          # C (barbridge.dll.lib / libbarbridge.so / libbarbridge.dylib をリンク)
    ├── python/     # ctypes、標準ライブラリのみ
    ├── csharp/     # P/Invoke、`dotnet run`
    ├── vb/         # P/Invoke、`dotnet run`
    ├── java/       # JNA、`mvn package`
    ├── php/        # 組み込みFFI拡張 (PHP 7.4+)
    └── nodejs/     # koffi (ビルド不要・プリビルド済みFFI)
```

各サンプルは `../common/request.json` を読み込み、`barbridge_render_png`
を呼び出して `output.png` を自分と同じフォルダに書き出します。どの言語でも
パターンは同じです: JSONリクエスト文字列を渡す → PNGバイト列を受け取る →
使い終わったらバッファを解放する。

| 言語 | バインディング方式 | 実行方法 |
|---|---|---|
| Python | `ctypes`(標準ライブラリのみ) | `python render_sample.py` |
| C / C++ | `barbridge.dll.lib` をリンク | `render_sample.c` 冒頭のコメント参照 |
| C# | P/Invoke | `dotnet run` |
| VB.NET | P/Invoke | `dotnet run` |
| Java | JNA | `mvn package && java -jar target/barbridge-sample-jar-with-dependencies.jar` |
| PHP | 組み込み `FFI` 拡張 | `php render_sample.php` |
| Node.js | [`koffi`](https://koffi.dev/)(npm、プリビルド済みバイナリ) | `npm install && node render_sample.js` |

ライブラリを別の場所に置いている場合は、相対パスの代わりに環境変数
`BARBRIDGE_NATIVE_LIB` でそのパスを指定できます。

## 公開しているAPI(上記サンプルで使用)

C宣言の全体は [`barbridge.h`](barbridge.h) を参照してください(生ラスタ
出力、呼び出し側バッファへの`render_into`、SVG、レイアウト情報JSON等)。
サンプルでは次の最小限のパスのみを使用しています。

| 関数 | 説明 |
|---|---|
| `barbridge_render_png(request_json, &out_data, &out_len)` | GS1の1D+2Dペア(または単体シンボル)をメモリ上でPNGバイト列として描画 |
| `barbridge_bytes_free(data, len)` | 上記で返されたバッファを解放(使い終わったら必ず呼ぶこと) |
| `barbridge_last_error()` | 直前の失敗の人間可読な理由 |

### リクエストJSON(抜粋)

```json
{
  "data": "(01)04901234567894(10)LOT42(17)271231",
  "mode": "pair",
  "matrix": "data_matrix",
  "arrangement": "auto",
  "max_width_mm": 50,
  "max_height_mm": 50,
  "dpi": 600
}
```

`data` にはGS1 AI要素文字列(`(01)GTIN(10)LOT…`)、またはGTIN-8/12/13/14
の数字のみを指定できます。`mode` は `pair`(既定)・`linear`(1D単体)・
`matrix`(2D単体)です。全フィールドは [`barbridge.h`](barbridge.h) を
参照してください。

## License

[Apache License, Version 2.0](LICENSE-APACHE) または [MIT license](LICENSE-MIT) のいずれかを選択できます。
