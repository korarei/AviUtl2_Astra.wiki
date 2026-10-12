# 実行環境と動作確認

タスク名を指定しない `astra run` は，Windows 上でプロジェクト専用の AviUtl ExEdit2 を起動する．自動テストではなく，生成したプラグイン・スクリプトを操作して確認する環境である．

## 必要な設定

```toml
[astra.run]
release = "main"
```

指定した `releases.main` に，filename が `.au2pkg.zip` で終わる package を定義する．通常 ZIP や package のないリリースは使用できない．

package の配置は[リリースとパッケージ](Releases-and-Packaging)，最小構成は[入門ガイド](Getting-Started)を参照されたい．

## バージョンとモード

```powershell
astra run
astra run --release
astra run --aviutl2 2.1.7a
astra run --aviutl2
astra run --refresh
```

| 指定 | 動作 |
| :--- | :--- |
| バージョン指定なし | 導入済み環境を再利用．未導入なら latest を解決して導入 |
| `--aviutl2 VERSION` | 指定バージョンと異なる場合に環境を更新 |
| `--aviutl2` | 毎回 latest を解決し，必要なら更新 |
| モード指定なし / `--debug` | Debug で依存ビルド |
| `--release` | Release で依存ビルド |
| `--refresh` | URL キャッシュを再取得し配置を更新 |

latest は AviUtl2 Catalog の情報から解決し，本体の ZIP は実装で指定された配布元から取得する．`project.requires_aviutl2` は要求値であり，バージョン選択の代わりにはならない．導入時に要求を下回る場合は警告する．

## 環境と配置

```text
.astra/
  cache/
  runtime/
    manifest.json
    aviutl2/
      aviutl2.exe
      data/
        Script/
        Plugin/
        Default/
```

初回に本体を展開し，専用の data に初期設定とレイアウトを作成する．本体のバージョン変更時は既存の data を引き継ぐ．

run はリリースの depends を実行し，package.contents の構成に従って data の下にシンボリックリンクを配置する．ZIP を生成してインストールする処理ではない．配置元はビルド成果物やキャッシュである．

depends が成功した後は，配置の省略時や失敗時にもリリースの finally が実行される．depends が失敗した場合は実行されない．

構成・成果物・パッケージのハッシュとリンク状態を確認し，変更がなければ配置処理を省略する．依存ビルド・タスク自体は実行される．以前に配置した不要なリンクは除去し，実ファイルや実ディレクトリが配置先にある場合は上書きを拒否する．

## 再読み込み

Astra の端末で次のいずれかを操作する．

- `Ctrl+R`
- `r` を入力して Enter

AviUtl ExEdit2 を停止し，`astra.toml` と `.env` を再読み込みし，依存ビルド・配置を実行してから再起動する．ソース変更の自動監視はない．

再読み込み中に設定やビルドが失敗すると，修正後の再読み込み操作を待つ．修正して同じ操作を行うと再試行できる．`--refresh` の再ダウンロードは最初の同期時だけで，再読み込みでは通常のキャッシュを使用する．

VT 対応コンソールでは端末の最下行に操作ガイドを表示する．非対応環境ではログで案内する．AviUtl ExEdit2 のデバッグ出力は標準エラーへ出力される．

## 終了と排他

AviUtl ExEdit2 を閉じると Astra も終了する．`Ctrl+C` / `Ctrl+Break` は監視を中断し，起動したプロセスを停止する．再読み込みも再起動を伴うため，作業内容は事前に保存する．

run の開始時には，同じ専用環境の実行ファイルを使用している既存プロセスに終了を要求する．端末環境では終了待機の残り秒数がカウントダウン表示される．処理中はビルド先・配布先および `.astra` のファイルロック (`.astra-lock`) を保持するため，別の build / release / clean / cache は待機する．

## エラーへの対処

| エラー・状況 | 確認する点 |
| :--- | :--- |
| `astra.run.release is not configured` | astra.run.release を設定する |
| `requires an au2pkg package` | 対象の package.filename を au2pkg 形式にする |
| シンボリックリンク作成，OS Error 1314 | Windows の開発者モード，または管理者権限 |
| `refusing to replace existing file or directory` | 配置先に手動配置のファイル・ディレクトリがないか確認する |
| ロック待機 | 同じプロジェクトの run などが実行中か確認する |
| ダウンロード失敗 | ネットワーク接続，対象バージョンと配布ファイルの取得可否 |

実装: `src/run/mod.rs`，`src/run/runtime.rs`，`src/run/deploy.rs`，`src/run/process.rs`．
