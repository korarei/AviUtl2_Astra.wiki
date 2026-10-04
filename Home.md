# Astra Wiki

Astra は，AviUtl / 拡張編集向けのスクリプトをビルドし，外部ビルドの成果物をまとめ，AviUtl ExEdit2 での動作確認と ZIP 配布を支援するツールである．

## はじめに

[入門ガイド](Getting-Started)で，初期化からビルド，動作確認，配布までの設定例を紹介する．

## 機能別ガイド

| ページ | 内容 |
| :--- | :--- |
| [設定ファイル](Configuration) | `astra.toml` の構造，変数，環境変数，予約変数 |
| [ビルド設定](Build-Targets) | スクリプトの結合，文字コード，外部コンパイラとの連携 |
| [プリプロセッサ](Preprocessor) | Lua / HLSL / INI の条件分岐，インクルード，変数展開 |
| [プロパティと多言語化](Properties-and-Localization) | GUI プロパティの変換，検証，`.aul2` テンプレート |
| [タスク](Tasks) | コマンド実行，依存関係，後処理，シェル |
| [実行環境と動作確認](Testing-and-Runtime) | AviUtl ExEdit2 の導入，配置，再読み込み |
| [リリースとパッケージ](Releases-and-Packaging) | au2pkg や通常 ZIP，配布内容，リリースノート |
| [キャッシュとクリーン](Cache-and-Cleanup) | キャッシュ更新，未使用データの整理，生成物の削除 |
| [CLI リファレンス](CLI-Reference) | コマンドとオプション |

## 基本の流れ

```powershell
astra init . --name MyEffects
astra build
astra run
astra release
```

`init` の直後は最小限の設定だけが存在する．`build`，`run`，`release` を使う前に，対応する構成と入力ファイルを用意する．

build や release の ID は省略できる．`astra build` は Debug で有効な全ビルド，`astra release` は全リリースを実行する．

AviUtl ExEdit2 の起動は Windows 専用である．Astra 内蔵のビルド処理は Lua / INI の前処理であり，ネイティブプラグインのコンパイルは[外部タスク](Build-Targets)で行う．
