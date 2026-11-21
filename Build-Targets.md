# ビルド設定

`[builds.<ID>]` (別名 `[build.<ID>]`) に構成を定義する．スクリプトや INI は内蔵プリプロセッサで生成し，ネイティブバイナリはタスクで外部コンパイラを呼び出す．

## 出力とターゲット

```toml
[builds.effects]
name = "MyEffects"
suffix = ".anm2"
include_dirs = ["src/include"]
targets = [
    { name = "Glow", path = "src/glow.lua" },
    { name = "Blur", path = "src/blur.lua" }
]
```

```powershell
astra build
astra build --release
astra build effects
astra build effects --release
```

ID は省略できる．`astra build` は Debug，`astra build --release` は Release で，そのモードで有効な全ビルドを設定順に実行する．ID を指定した場合は，その構成だけを実行する．

出力は `build/effects/debug/@MyEffects.anm2` または `build/effects/release/@MyEffects.anm2` である．複数のスクリプトをターゲット順に結合し，各ターゲットの先頭に `@Glow`，`@Blur` のヘッダーを付ける．

単一ターゲットなら通常 `@` は付かず `<ビルド名><suffix>` となるが，`bundled = true` (別名 `bundle`) を指定すると単一ターゲットでも `@<ビルド名><suffix>` として出力し，先頭に `@<ターゲット名>` ヘッダーを付ける．`.aul2` はターゲット数や `bundled` の値にかかわらず `@` やヘッダーを付けず，内容を結合する．

## ビルドのフィールド

| フィールド | 型・既定値 | 内容 | 別名 |
| :--- | :--- | :--- | :--- |
| `name` | 文字列，`project.name` | 出力ファイルの名前部分 | なし |
| `suffix` | 文字列，省略可能 | 空でない targets がある場合は必須．`anm2` も `.anm2` に補完 | なし |
| `targets` | 単一のテーブルまたはテーブル配列 | 入力ターゲット | `target` |
| `bundled` | bool，省略可能 | スクリプトで `true` なら単一でも `@` 形式で出力 | `bundle` |
| `enabled` | bool / 文字列 / テーブル，有効 | 実行するモードを選択 | `enable` |
| `newline` | 文字列，`"crlf"` | `crlf` / `lf` または実際の改行文字 | なし |
| `include_dirs` | 文字列または文字列配列 | 共通の include 検索先 | `include-dirs`，`include_directories`，`include-directories` |
| `vars` | テーブル | ビルドのローカル文字列変数 | `variables` |
| `depends` | タスク指定または配列 | ビルド前に実行 | `dependencies` |
| `finally` | タスク指定または配列 | 内蔵ビルド処理の後に実行 | なし |
| `artifacts` | 文字列または文字列配列 | 自動成果物に追加するパスや Glob | `artifact`，`outputs`，`output` |

`name` はディレクトリを含まない単一のファイル名とする．複数のスクリプトターゲットを指定している場合は `bundled = false` にできない（`.aul2` は `bundled` に `true` / `false` のどちらも指定できる）．

`enabled` は `true` / `false`，`"all"` / `"debug"` / `"release"`，または `{ debug = true, release = false }` である．テーブルで省略されたモードは有効である．

## 各ターゲットのフィールド

| フィールド | 既定値 | 内容 | 別名 |
| :--- | :--- | :--- | :--- |
| `path` | 必須 | 入力ファイル．Glob ではない | なし |
| `name` | 入力ファイルの拡張子を除いた名前 | バンドルのヘッダー・識別名 | なし |
| `encoding` | UTF-8 | 入力の文字コード | なし |
| `include_dirs` | 空 | ターゲット専用の検索先．共通検索先より先に検索 | `include-dirs`，`include_directories`，`include-directories` |
| `vars` | 空 | ターゲットのローカル変数 | `variables` |

入力ファイルが存在しない場合や，指定文字コードで不正なバイト列がある場合はエラーとなる．入力と出力の文字コードは別々に決まる．

## 拡張子と出力文字コード

| suffix | 出力文字コード | 改行 |
| :--- | :--- | :--- |
| `.anm2`，`.tra2`，`.obj2`，`.scn2`，`.cam2` | UTF-8 | 既定 CRLF，LF 指定可能 |
| `.aul2` | UTF-8 | 既定 CRLF，LF 指定可能 |
| `.anm`，`.tra`，`.obj`，`.scn`，`.cam` | Shift_JIS | CRLF のみ |

出力文字コードで表せない文字はエラーとなる．suffix は一覧の拡張子に限られる．記載例のように小文字を使用する．

2 系スクリプトでは同じ出力ディレクトリに多言語化テンプレート `Default.<ビルド名>.aul2` も生成する．テンプレートは翻訳ファイルを作成するためのひな形であり，自動登録される成果物はスクリプト本体のみである．

## モードと予約変数

Debug が既定で，`BUILD_TYPE = "debug"` と `DEBUG = "1"` が定義される．Release は `BUILD_TYPE = "release"` と `NDEBUG = "1"` である．

`BUILD_DIR` は `build/effects` のような ID までのパスである．Debug / Release ディレクトリは含まない．`BUILD_ID`・`BUILD_NAME`・`BUILD_TYPE`・`BUILD_DIR` などの予約変数は，ビルドの `depends` と `finally` の呼び出しにも渡される．`BUILD_TARGET_NAME` は各ターゲット展開時に定義される．

Windows では `BUILD_DIR` / `BUILD_DIRECTORY` の区切り文字は `\` となる．ただし，`artifacts` の展開時は Glob に合わせて `/` となる．

## 外部コンパイラとの連携

targets を省略し，タスクと artifacts を指定できる．次は，既存の外部ビルドスクリプトが指定先へ `.auf2` を生成する場合の例である．

```toml
[tasks.compile_plugin]
shell = "pwsh"
run = '& ./tools/build-plugin.ps1 -Configuration "${{ BUILD_TYPE }}" -OutputDirectory "${{ BUILD_DIR }}/${{ BUILD_TYPE }}"'

[builds.plugin]
depends = ["compile_plugin"]
artifacts = ["${{ BUILD_DIR }}/${{ BUILD_TYPE }}/*.auf2"]

[releases.main]
depends = ["build:plugin"]

[releases.main.package]
filename = "MyPlugin.au2pkg.zip"

[[releases.main.package.contents]]
dir = "Plugin/MyPlugin"
sources = "build:plugin"
```

`tools/build-plugin.ps1` はユーザー側で用意するファイルである．artifacts の Glob はプロジェクトルートを起点に評価され，ファイルやディレクトリを登録できる．

## 依存関係と後処理

ビルドの depends / finally は[タスク呼び出し](Tasks)である．別のビルドを直接呼び出す機能はない．

depends が成功した後は，内蔵処理の成否にかかわらず finally が実行される．depends の失敗時や構成の検証失敗時には finally は実行されない．本処理と finally タスクがともに失敗した場合は本処理のエラーが優先され，finally の失敗は別途ログへ出力される．

実装: `src/build/mod.rs`，`src/build/target.rs`，`src/config.rs`．
