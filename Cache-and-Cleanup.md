# キャッシュとクリーン

パッケージの取得・生成に使うキャッシュは `.astra/cache/`，AviUtl ExEdit2 の本体と実行状態は `.astra/runtime/` に保存される．

## 操作と対象

| コマンド | 対象 |
| :--- | :--- |
| `astra clean` | 設定中の `<build_dir>/<ID>/` と `<dist_dir>/<ID>/`，`.astra/cache/` |
| `astra cache clean` | `.astra/cache/` 全体 |
| `astra cache gc` | 現在のランタイムのリンクから参照されないキャッシュ |
| `astra cache refresh` | キャッシュに登録済みの URL を再ダウンロード |
| `astra run --refresh` | 今回配置する package の URL を再取得して再配置 |

clean は build / dist のルート全体を削除しない．構成から削除済みの ID の出力ディレクトリや，ルートの `.astra-lock` / `.gitignore` は残る．`.astra/runtime/` も削除しない．

cache clean や clean を実行すると，既存ランタイムのリンク先が消失する場合がある．次の run で再ビルド・再配置する．実行中の release / run / clean はビルド先・配布先および `.astra` のファイルロックを保持し，cache 操作は `.astra` のロックを使用するため，競合する操作は待機する．

## URL とファイルのキャッシュ

通常の run は URL のキャッシュを再利用する．release は使用する URL を再取得する設定でパッケージを作成する．cache refresh は登録されているすべての URL を更新するが，AviUtl ExEdit2 の本体バージョンの更新や再起動は行わない．

キャッシュはファイル内容のハッシュを使って管理し，ZIP の展開結果や生成ファイルも保存する．gc が参照判定に用いる情報は `.astra/runtime/manifest.json` のリンク情報であり，すべてのリリース定義を参照するわけではない．

## ダウンロード制限

HTTP の接続タイムアウトは 10 秒，リクエスト全体のタイムアウトは 300 秒である．パッケージと AviUtl ExEdit2 本体の取得は 1 GiB，カタログは 16 MiB を上限として検証する．ネットワークエラーやサイズ超過が発生した場合はコマンドの失敗となる．

実装: `src/cache/mod.rs`，`src/clean/mod.rs`，`src/package.rs`，`src/http.rs`．
