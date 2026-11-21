# リリースとパッケージ

`[releases.<ID>]` (別名 `[release.<ID>]`) に配布構成を定義する．`astra release [ID]` は Release モードで依存ビルドを実行し，`dist/<ID>/` に ZIP とリリースノートを生成する．

ID は省略できる．`astra release` は全リリースを設定順に実行し，`astra release main` は `main` だけを実行する．

## 基本構成

```toml
[releases.main]
depends = ["build:effects"]

[releases.main.package]
filename = "MyEffects.au2pkg.zip"
id = "my-effects"
name = "MyEffects"
summary = "効果スクリプト集"
license = "MIT"

[[releases.main.package.contents]]
dir = "Script/MyEffects"
sources = ["build:effects", { path = "LICENSE" }]

[releases.main.notes]
changelog = "CHANGELOG.md"
```

`builds.effects` と入力ファイルは別途定義する．出力は `dist/main/MyEffects.au2pkg.zip` と `dist/main/RELEASE_NOTES.md` である．

実行時に対象の `dist/<ID>/` は作り直される．リリース処理は GitHub への公開やアップロードを行わない．

## リリースのフィールド

| フィールド | 内容 | 別名 |
| :--- | :--- | :--- |
| `depends` | ビルド・タスクを実行順に指定 | `dependencies` |
| `finally` | パッケージ・ノート処理の後のタスク | なし |
| `vars` | ローカル文字列変数 | `variables` |
| `package` | 配布内容．省略可能 | なし |
| `notes` | リリースノート | `release_notes`，`release-notes` |

package と notes はそれぞれ独立している．package を省略したリリースも定義できるが，`astra run` には au2pkg の package が必要である．

depends で `"build:effects"` または `{ build = "effects" }` を指定するとビルドを呼び出す．詳細形式では `{ build = "effects", vars = { ... } }` のように呼び出しごとの変数を渡すことができる (予約変数の上書きは不可)．`"prepare"` / `"task:prepare"` / `{ task = "prepare" }` はタスクである．同じ release コマンド内では，同じビルドの成果物を再利用する．無効なビルドは警告してスキップするため，その成果物を参照すればエラーとなる．

depends が成功した後は，パッケージやノートの処理が失敗しても finally が実行される．depends の失敗時には finally は実行されない．本処理と finally タスクがともに失敗した場合は本処理のエラーが優先され，finally の失敗は別途ログへ出力される．リリースの展開時と `finally` タスクの呼び出しでは，予約変数 `RELEASE_ID`・`RELEASE_DIR`・`RELEASE_DIRECTORY` を利用できる．

## package

| フィールド | 既定値・内容 | 別名 |
| :--- | :--- | :--- |
| `filename` | `<project.name>.au2pkg.zip`．ディレクトリを含まない `.zip` ファイル名 | なし |
| `id` | `project.name` | なし |
| `name` | `project.name` | なし |
| `uninstall_subdirectory_files` | `false`．au2pkg のサブフォルダー削除指定 | `uninstall-subdirectory-files` |
| `information` | au2pkg の通知情報 | なし |
| `summary` / `description` | 概要・説明 | なし |
| `license` | ライセンス表示 | なし |
| `website` | Web サイト | なし |
| `report_issue` | 問い合わせ先 | `report-issue`，`issues` |
| `contents` | 内容のテーブルまたはテーブル配列 | `content` |

version と authors は project から引き継ぐ情報で，package に直接指定する設定フィールドではない．

filename が大文字小文字を問わず `.au2pkg.zip` で終わると au2pkg として扱い，ZIP のルートに `package.ini` と `package.txt` を生成する．それ以外の `.zip` は通常 ZIP となり，この 2 ファイルを生成しない．

au2pkg の contents の先頭ディレクトリは `Plugin`，`Script`，`Language`，`Alias`，`Figure`，`Transition`，`Preset`，`Default` のいずれかである．大文字小文字もこの表記に合わせる．通常 ZIP にこの制限はない．

## contents と sources

各内容の `dir` は配置先の相対ディレクトリ，`sources` は単一のソース指定または配列である．`dir` に絶対パス・ドライブ・`..` は使用できない．`sources` の別名は `source` / `src` である．

| 指定 | 意味 |
| :--- | :--- |
| `"build:effects"` / `{ build = "effects" }` | depends で生成されたビルド成果物 |
| `"README.md"` / `{ path = "assets/**/*.png" }` | プロジェクトルートから評価するローカル Glob |
| `"https://example.com/data.zip"` / `"url:https://example.com/data.zip"` | URL のファイル |
| `{ url = "...", extract = true, picks = ["Plugin/**/*.dll", "data/*.txt"] }` | ZIP を展開し，複数のパターンで内容を選択 |
| `{ filename = "version.txt", content = "${{ PROJECT_VERSION }}" }` | 文字列からファイルを生成 |

`path:README.md` というプレフィックスは解釈されない．ローカルファイルはパスそのもの，または `{ path = ... }` を使用する．

ビルド成果物はファイル・ディレクトリ名を維持して dir の下に配置する．ローカル path は一致したファイルを名前だけで dir の下へ配置し，ディレクトリ自体はスキップする．例えば assets 配下のファイルをまとめるなら `assets/**/*` のようなパターンを使用する．同名ファイルが衝突する構成はエラーである．

URL は HTTP / HTTPS に対応する．ZIP の展開は `extract = true` を明示した場合だけ行う．`picks` (別名 `pick` / `picker` / `pickers`) には `extract = true` が必要で，単一文字列または配列で複数の取り出しパターンを指定できる．選択に一致するファイルがない場合や，ZIP 内の危険なパス・競合するエントリはエラーである．

生成ファイルの encoding は UTF-8 が既定で，newline を `"lf"` / `"crlf"` に指定できる．newline を省略した場合も入力の CRLF / CR は LF に正規化される．filename は単一のファイル名である．

## リリースノート

```toml
[releases.main.notes]
changelog = "CHANGELOG.md"
filename = "RELEASE_NOTES.md"
encoding = "utf-8"
```

encoding は changelog の入力文字コードである．出力は UTF-8 である．ノートは ZIP 内ではなく `dist/<ID>/` に別ファイルとして出力される．

`Changelog` / `Change Log` / `更新履歴` / `改版履歴` の見出し内で，最初のバージョン項目の本文を抽出する．`project.version` と一致する項目を検索する処理ではない．

```markdown
# Changelog

## v1.2.0

- 新しい効果を追加

## v1.1.0

- 過去の変更
```

この例では v1.2.0 の本文を `## What's Changed` の下に出力する．該当するセクションがない場合は警告し，ノートを生成しない．

実装: `src/release/mod.rs`，`src/release/stage.rs`，`src/package.rs`，`src/config.rs`．
