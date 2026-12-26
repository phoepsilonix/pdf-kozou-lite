# ライセンス情報

## このプロジェクトのライセンス

PDF小僧ライト (PDF-Kozou-Lite) は、次の **いずれか** を選択して利用できます。

- MIT License ([LICENSE-MIT](LICENSE-MIT))
- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))

SPDX 識別子は `MIT OR Apache-2.0` です。

- **個人・研究・教育・商用:** 無料で利用・改変・再配布できます。
- **再配布するとき:** 著作権表示とライセンス文を残してください。
- **Apache-2.0 を選ぶとき:** 特許ライセンスの条項が付きます。改変したファイルには、変更したことを明示してください。

### 過去の版について

以前の PDF小僧 (MuPDF を処理エンジンとしていた版) は AGPL-3.0 で公開されています。
その版のライセンスは変わりません。PDF小僧ライトは、MuPDF への依存を取り除いたうえで、
上記のライセンスに変更したものです (PDF の処理は lopdf、描画は hayro、
画像・SVG の入力は純 Rust のクレートで行います)。

### 外部エンジン (Ghostscript)

Ghostscript (AGPL-3.0) は、デスクトップ版の「圧縮」で、ユーザーが標準エンジンの代わりに選んだときだけ、
別のプロセスとして呼び出す任意の外部エンジンです。本アプリには含まれず、必須でもありません
(なくても全機能が動作します。モバイル版では呼び出しません)。
同梱・配布する場合は、Ghostscript 側のライセンス条件に従ってください。

---

## 依存クレートのライセンス一覧

### コア依存 (pdf-kozou-core)

| クレート                                          | バージョン | ライセンス       | 説明                                       |
| ------------------------------------------------- | ---------- | ---------------- | ------------------------------------------ |
| [lopdf](https://crates.io/crates/lopdf)           | 0.47       | MIT              | PDF の読み書き・編集                       |
| [hayro](https://crates.io/crates/hayro)           | 0.10       | MIT / Apache-2.0 | PDF の描画・文字の取得 (フォーク版)        |
| [clap](https://crates.io/crates/clap)             | 4          | MIT / Apache-2.0 | CLI 引数パーサー                           |
| [serde](https://crates.io/crates/serde)           | 1          | MIT / Apache-2.0 | シリアライズ・デシリアライズフレームワーク |
| [serde_json](https://crates.io/crates/serde_json) | 1          | MIT / Apache-2.0 | JSON 処理                                  |
| [anyhow](https://crates.io/crates/anyhow)         | 1          | MIT / Apache-2.0 | エラーハンドリングユーティリティ           |
| [thiserror](https://crates.io/crates/thiserror)   | 1          | MIT / Apache-2.0 | カスタムエラー型の derive マクロ           |
| [base64](https://crates.io/crates/base64)         | 0.22       | MIT / Apache-2.0 | Base64 エンコード・デコード                |
| [image](https://crates.io/crates/image)           | 0.25       | MIT              | 画像フォーマット変換 (JPEG/PNG)            |
| [uuid](https://crates.io/crates/uuid)             | 1          | MIT / Apache-2.0 | 一時ファイル名などの UUID 生成             |
| [tempfile](https://crates.io/crates/tempfile)     | 3          | MIT / Apache-2.0 | 一時ファイル・ディレクトリ管理             |
| [tracing](https://crates.io/crates/tracing)       | 0.1        | MIT              | 構造化ロギング                             |
| [tokio](https://crates.io/crates/tokio)           | 1          | MIT              | 非同期ランタイム                           |

### GUI 依存 (src-tauri)

| クレート                                                            | バージョン | ライセンス       | 説明                            |
| ------------------------------------------------------------------- | ---------- | ---------------- | ------------------------------- |
| [tauri](https://crates.io/crates/tauri)                             | 2          | MIT / Apache-2.0 | デスクトップ GUI フレームワーク |
| [tauri-build](https://crates.io/crates/tauri-build)                 | 2          | MIT / Apache-2.0 | Tauri ビルドスクリプト          |
| [tauri-plugin-shell](https://crates.io/crates/tauri-plugin-shell)   | 2          | MIT / Apache-2.0 | sidecar プロセス起動            |
| [tauri-plugin-dialog](https://crates.io/crates/tauri-plugin-dialog) | 2          | MIT / Apache-2.0 | ファイル選択ダイアログ          |
| [tauri-plugin-fs](https://crates.io/crates/tauri-plugin-fs)         | 2          | MIT / Apache-2.0 | ファイルシステムアクセス        |

> 全依存クレートの詳細なライセンス情報は `cargo license` コマンドで確認できます:
>
> ```bash
> cargo install cargo-license
> cargo license
> ```

---

## Tauri について

[Tauri](https://tauri.app/) は Rust 製のクロスプラットフォーム デスクトップアプリケーションフレームワークです。
フロントエンドに Web 技術 (HTML/CSS/JavaScript) を使い、バックエンドを Rust で実装します。
Electron と比較してバイナリサイズが小さく、メモリ消費が少ない傾向があります。

- GitHub: https://github.com/tauri-apps/tauri
- ライセンス: MIT / Apache-2.0
