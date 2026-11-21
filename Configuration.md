# 設定ファイル

`astra.toml` は TOML 形式である．未定義のフィールドはエラーとなる．ここでは実装上のフィールド名を使用する．`build` / `release` などの別名も受け付ける．

## 基本構造

```toml
version = 2

[project]
name = "MyEffects"
version = "1.0.0"
authors = ["Alice", "Bob"]
requires_aviutl2 = "2.1.7a"

[astra]
build_dir = "build"
dist_dir = "dist"

[astra.run]
release = "main"

[vars]
ASSETS = "assets"
LANGUAGE = "${{ ASSETS }}/lang"

[env]
MY_SETTING = "${{ ASSETS }}"

[defaults.run]
shell = "pwsh"
```

`version` と `project` は必須である．実装は設定バージョンが `2` 未満の場合に拒否する．`version = 2` を使用する．

| セクション | 内容 | 別名 |
| :--- | :--- | :--- |
| `project` | プロジェクト情報 | なし |
| `astra` | 出力先，要求バージョン，実行構成 | なし |
| `defaults` | タスクの既定シェル | `default` |
| `vars` | 共通の文字列変数 | `variables` |
| `env` | タスクへ渡す環境変数 | `environment` |
| `tasks.<ID>` | [タスク](Tasks) | `task.<ID>` |
| `builds.<ID>` | [ビルド](Build-Targets) | `build.<ID>` |
| `releases.<ID>` | [配布](Releases-and-Packaging) | `release.<ID>` |

ルートの `version` には `config_version` / `config-version` という別名もある．

## project

| フィールド | 型 | 内容 | 別名 |
| :--- | :--- | :--- | :--- |
| `name` | 文字列，必須 | プロジェクト名．空文字は禁止 | なし |
| `version` | 文字列，省略可能 | バージョン．指定時は空文字禁止 | なし |
| `authors` | 文字列または文字列配列 | 作者 | `author` |
| `requires_aviutl2` | 文字列または整数 | AviUtl ExEdit2 の要求バージョン | `requires-aviutl2` |

`requires_aviutl2` はランタイム導入時に下回ると警告を出す値であり，起動バージョンを自動選択する指定ではない．

バージョン文字列は `2.1.7a`，`v2.1.8`，`beta53a`，数値文字列，`latest` を受け付ける．正式版表記は `2.0.54` 以上，beta 表記は `beta53a` 以下を受け付ける．`latest` はカタログへの問い合わせが発生する．整数 `2010701` は `2.1.7a` に相当する．

## astra と defaults

| フィールド | 既定値 | 内容 | 別名 |
| :--- | :--- | :--- | :--- |
| `astra.build_dir` | `"build"` | ビルドの出力ルート | `build-dir`，`build_directory`，`build-directory` |
| `astra.dist_dir` | `"dist"` | リリースの出力ルート | `dist-dir`，`dist_directory`，`dist-directory`，`distribution_dir`，`distribution-dir`，`distribution_directory`，`distribution-directory` |
| `astra.requires_astra` | なし | SemVer の要求式．例: `">=0.7.0"` | `requires-astra` |
| `astra.run.release` | なし | 動作確認に使うリリース ID | なし |
| `defaults.run.shell` | OS の既定処理 | タスクの既定シェル | なし |

出力先にはプロジェクトルートやその親，または `.astra` とその配下を指定することはできない．また，`build_dir` と `dist_dir` が同じパスであったり互いを包含する設定は拒否される．

## 設定の変数展開

設定内では `${{ NAME }}` を使用する．`${NAME}` は設定の展開構文として認識されない．リテラルとして `${{ NAME }}` を出力したい場合は `$${{ NAME }}` とエスケープする．Lua / HLSL / INI のソース側の構文は[プリプロセッサ](Preprocessor)を参照されたい．

`vars` の値は文字列である．同じテーブル内で先に定義された変数を参照できる．前方参照はできない．展開後に `${{` が残る場合や，存在しない変数を参照する場合はエラーである．

CLI の `-d KEY VALUE` は，共通変数やローカル変数より優先される．ローカル変数はタスク・ビルド・ターゲット・リリースの各 `vars` で定義できる．

```powershell
astra build -d ASSETS special-assets
```

共通の `vars`，`env`，`defaults`，`astra`，`project` の展開時点では，`PROJECT_NAME` などの予約変数はまだ設定されていない．予約変数を使用するのはビルド・タスク・リリースなど，後から展開される構成である．

## 予約変数

予約名を `vars` や `--define`，プリプロセッサの `#define` で定義することは禁止されている．省略可能な情報の変数は，値がある場合だけ定義される．

| 変数 | 定義される値・場面 |
| :--- | :--- |
| `PROJECT_NAME` | プロジェクト名 |
| `PROJECT_VERSION` | 指定されたプロジェクトバージョン |
| `PROJECT_AUTHOR` / `PROJECT_AUTHORS` | 作者を `, ` で結合．作者がある場合 |
| `AVIUTL2_VERSION` | 要求バージョンの数値．要求がある場合 |
| `BUILD_ID` | ビルド ID．ビルド設定と `depends` / `finally` タスク |
| `BUILD_NAME` | ビルド名．ビルド設定 (`enabled` 等) と `depends` / `finally` タスク |
| `BUILD_TARGET_NAME` | ターゲット名．ターゲット設定 (`include_dirs` 等) とソース内 |
| `BUILD_TYPE` | `debug` または `release`．ビルドとその呼び出しタスク |
| `BUILD_DIR` / `BUILD_DIRECTORY` | `<build_dir>/<ビルド ID>`．モード名は含まない |
| `RELEASE_ID` | リリース ID．リリース設定と `finally` タスク |
| `RELEASE_DIR` / `RELEASE_DIRECTORY` | `<dist_dir>/<リリース ID>`．リリース設定と `finally` タスク |
| `DEBUG` | Debug ビルド時に `"1"` |
| `NDEBUG` | Release ビルド時に `"1"` |
| `SCRIPT_NAME` | ソース前処理時の識別名．単一ならビルド名，複数または `bundled = true` なら `<ターゲット名>@<ビルド名>` |

`SCRIPT_NAME` は `.aul2` ターゲットには自動定義されない．`BUILD_TARGET_NAME` と `SCRIPT_NAME` はターゲットの `name` 展開後に追加されるため，ターゲット自身の `include_dirs` / `encoding` やソースコード内で利用できる．`AVIUTL2_VERSION` は実際に起動中のランタイムのバージョンではない．

## 環境変数と .env

`env` はタスクプロセスへ渡す環境変数である．Astra の設定変数とは異なる．OS の環境変数や `.env` が自動的に `vars` になることはない．

タスクは親プロセスの環境変数を継承し，同名の変数は以下の順で後から指定されたものが優先される．

1. 共通 `env`
2. タスク自身の `env`
3. タスク呼び出しの `env`
4. `astra.toml` と同じディレクトリの `.env`

Windows では環境変数のキーが大文字に正規化される．`.env` が存在しない場合は許容されるが，読み込みや解析に失敗した場合はエラーとなる．`astra run` の再読み込み操作では，`astra.toml` とともに `.env` も読み直す．

## ID とスキーマ

タスク・ビルド・リリースの ID は空にできず，`.astra` / `.git` で始まる名前は予約されている．ビルド・リリース ID は単一の相対パス要素である必要がある．

```powershell
astra schema --output schema.json
```

設定型から JSON Schema を生成する．既存ファイルは上書きしない．エディタのスキーマ設定で生成したファイルを指定して利用する．スキーマだけでは，展開後の検証や実行時の制約をすべて判定できない．

実装: `src/config.rs`，`src/vars.rs`，`src/aviutl2_version.rs`．
