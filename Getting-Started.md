# 入門ガイド

ここでは，利用可能な `astra` コマンドがある環境で，AviUtl ExEdit2 用のスクリプトを作成する．コマンド例は PowerShell 用である．

## 初期化

```powershell
astra init my-effects --name MyEffects
cd my-effects
```

`astra.toml` には `version = 2` と `[project].name` が生成される．`.gitignore` と `.gitattributes` は存在しない場合だけ生成される．生成される `.gitignore` は出力先やキャッシュと `.env` / `.env.*` を除外し，`.env.example` は除外しない．ソースやビルド・配布構成は自分で追加する．

## 設定ファイル

生成された `astra.toml` を次の内容にする．

```toml
version = 2

[project]
name = "MyEffects"
version = "0.1.0"
authors = ["YourName"]

[builds.main]
suffix = ".anm2"
targets = [{ path = "src/main.lua" }]

[releases.main]
depends = ["build:main"]

[releases.main.package]
id = "my-effects"
name = "MyEffects"

[[releases.main.package.contents]]
dir = "Script/MyEffects"
sources = "build:main"

[astra.run]
release = "main"
```

`builds.main` はスクリプトを生成する構成，`releases.main` はその成果物を配布・配置する構成である．`sources = "build:main"` の参照先は，同じリリースの `depends` でビルドする．

## スクリプト

`src/main.lua` を UTF-8 で作成する．

```lua
local speed = 10 --track@_:速度,1,100,_,1
local reverse = false --check@_:反転,_

-- プロパティの宣言はビルド時にコメント形式へ変換される
local t = obj.time * speed
if reverse then
    t = -t
end
obj.ox = obj.ox + t
```

同一行の `--track@_` などは，変数名と初期値を補完したプロパティコメントに変換される．詳しくは[プロパティと多言語化](Properties-and-Localization)を参照されたい．

## ビルド

```powershell
astra build
astra build --release
```

ID は省略でき，指定モードで有効な全ビルドを実行する．最初は Debug，次は Release である．`main` だけを指定する場合は `astra build main` とする．上の設定では以下のファイルが生成される．

```text
build/main/debug/MyEffects.anm2
build/main/debug/Default.MyEffects.aul2
build/main/release/MyEffects.anm2
build/main/release/Default.MyEffects.aul2
```

多言語化テンプレートは翻訳ファイルを作成するためのひな形として別ファイルに生成される．`sources = "build:main"` にはスクリプト本体だけが含まれる．詳細は[プロパティと多言語化](Properties-and-Localization)を参照されたい．

## 動作確認

```powershell
astra run
```

Windows で AviUtl ExEdit2 の専用環境を `.astra/runtime/aviutl2/` に構築し，Debug ビルドを配置して起動する．初回の導入にはネットワーク接続が必要である．シンボリックリンクの作成に必要な権限も必要である．

スクリプトを変更したら，Astra を実行している端末で `Ctrl+R`，または `r` を入力して Enter を押す．再ビルドして AviUtl ExEdit2 を再起動する．終了操作やエラーからの再試行は[実行環境と動作確認](Testing-and-Runtime)を参照されたい．

## 配布

```powershell
astra release
```

ID を省略すると全リリースを実行する．上の設定では Release ビルドを行い，`dist/main/MyEffects.au2pkg.zip` を生成する．`main` だけを指定する場合は `astra release main` とする．
