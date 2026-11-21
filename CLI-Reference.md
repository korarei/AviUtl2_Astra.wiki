# CLI リファレンス

## 共通オプション

```text
astra [OPTIONS] [COMMAND]
```

コマンドを省略すると `no command specified` エラーとなる．

| オプション | 意味 |
| :--- | :--- |
| `-v, --verbose` | Debug ログを有効化 |
| `--config-path <PATH>` | 設定ファイル (`astra.toml`) のパスを指定 |
| `--project-version <VERSION>` | 今回の読み込みで `project.version` を上書き |
| `-d, --define <KEY> <VALUE>` | 設定変数の定義・上書き．繰り返し指定可能 |
| `-h, --help` | ヘルプ |
| `-V, --version` | Astra 自体のバージョン |

`--define` の同一キーの重複，空のキー，予約変数の指定はエラーである．`--project-version` は設定ファイルを書き換えない．ロギングは `RUST_LOG` が有効ならその指定を優先し，ログは標準エラーへ出力する．

`init` と `schema` は `--config-path`・`--define`・`--project-version` が指定されても警告を出して無視する．それ以外のコマンドは `--config-path` で指定されたパス（省略時は現在のディレクトリから親へ `astra.toml` を探索）のディレクトリへ移動して処理する．`set-version` は `--define`・`--project-version` を警告して無視したうえで TOML を直接編集し，他のコマンドは設定を読み込んで検証する．

## コマンド一覧

| コマンド | 引数・オプション | 動作 |
| :--- | :--- | :--- |
| `astra init [PATH]` | `--name <NAME>` | プロジェクト初期化．PATH の既定値は `.` |
| `astra build [ID]` | `--debug` / `--release` | 指定 ID，または有効な全ビルド |
| `astra run [TASK]` | 下記参照 | 指定タスク，または AviUtl ExEdit2 の起動 |
| `astra release [ID]` | なし | 指定 ID，または全リリース．ビルドは Release |
| `astra clean` | なし | 設定中のビルド・リリースの出力とパッケージキャッシュを削除 |
| `astra cache clean` | なし | パッケージキャッシュ全体を削除 |
| `astra cache gc` | なし | 現在のランタイムから参照されないキャッシュを整理 |
| `astra cache refresh` | なし | キャッシュ済み URL を再ダウンロード |
| `astra schema` | `--output <PATH>` | JSON Schema を出力．省略時は標準出力 |
| `astra set-version <VERSION>` | なし | `project.version` を更新 |

build や release の ID は省略できる．`astra build` は Debug，`astra build --release` は Release で有効な全ビルドを実行し，`astra release` は全リリースを実行する．どちらも設定順に処理し，失敗すると残りを実行せず終了する．構成が未定義の場合はエラーとなる．

`--debug` と `--release` は同時指定できない．指定モードで無効なビルドは，ID の明示時はエラー，省略時はスキップとなる．

## run のオプション

| オプション | 動作 |
| :--- | :--- |
| `--aviutl2 [VERSION]` | 使用バージョンを指定．値を省略すると `latest` |
| `--debug` | Debug ビルドを使用．既定値 |
| `--release` | Release ビルドを使用 |
| `--refresh` | 配置するパッケージの URL を再ダウンロード |

これらのオプションはタスク名との同時指定が禁止されている．`run TASK` では AviUtl ExEdit2 を起動しない．`run` は `[astra.run].release` と au2pkg 構成が必要である．

```powershell
astra build
astra build --release
astra release
astra build main -d FEATURE enabled
astra run prepare
astra run --aviutl2 2.1.7a --release
astra release main --project-version 1.2.0
astra schema --output schema.json
astra set-version 1.2.0
```

## 書き込みと既存ファイル

`init` は既存の `astra.toml` を上書きしない．`schema --output` も出力先が既にある場合はエラーである．親ディレクトリはあらかじめ用意する．

`set-version` は前後の空白を除いた空でない文字列を受け付ける．既存の書式・コメントを保持して更新し，Semantic Versioning 形式には限定しない．

`release` は対象の `dist/<ID>/` を再生成する．`clean` とキャッシュ操作の削除範囲は[キャッシュとクリーン](Cache-and-Cleanup)を参照されたい．

実装: `src/cli.rs`，`src/lib.rs`，各コマンドの `mod.rs`．
