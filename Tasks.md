# タスク

`[tasks.<ID>]` (別名 `[task.<ID>]`) に外部コマンドを定義し，`astra run <ID>` で実行する．作業ディレクトリは `astra.toml` があるプロジェクトルートである．

```toml
[defaults.run]
shell = "pwsh"

[tasks.prepare]
run = "Write-Host '準備しています'"

[tasks.finish]
run = "Write-Host '処理が完了しました'"

[tasks.inspect]
depends = ["prepare"]
finally = ["finish"]
run = [
    "Write-Host 'ファイルを確認します'",
    "Get-ChildItem -LiteralPath ./src"
]
```

```powershell
astra run inspect
```

## フィールド

| フィールド | 型・既定値 | 内容 | 別名 |
| :--- | :--- | :--- | :--- |
| `run` | 文字列または文字列配列，必須 | コマンド．空配列・空文字は禁止 | なし |
| `shell` | 文字列，省略可能 | タスク固有のシェル | なし |
| `depends` | タスク指定または配列，空 | 先に実行するタスク | `dependencies` |
| `finally` | タスク指定または配列，空 | 本体の後に実行するタスク | なし |
| `vars` | テーブル，空 | ローカル文字列変数 | `variables` |
| `env` | テーブル，空 | 子プロセスの環境変数 | `environment` |
| `hidden` | bool，`false` | CLI から直接実行できないタスクにする | `hide` |

`hidden = true` でも依存関係や finally からは実行できる．

## タスク呼び出し

文字列の `"prepare"` と `"task:prepare"` は同じタスクを指定する．詳細形式では変数と環境変数を渡せる．

```toml
[tasks.worker]
vars = { MESSAGE = "既定のメッセージ" }
shell = "pwsh"
run = 'Write-Host "${{ TARGET }}: ${{ MESSAGE }}"'

[tasks.dispatch]
depends = [
    { task = "worker", vars = { TARGET = "x64" }, env = { DETAIL = "1" } }
]
shell = "pwsh"
run = "Write-Host '完了'"
```

詳細形式の `task` には ID を直接指定する．渡された vars は呼び出し先の親スコープとなり，呼び出し先自身の vars が同名ならそちらが優先される．ただし CLI の `--define` は最優先である．env の優先順位は[設定ファイル](Configuration)を参照されたい．

タスクの depends / finally で呼び出せるのはタスクのみである．`build:main` をビルド呼び出しとして解釈するのはリリースの depends だけである．

## 実行順序と失敗

depends を順番に実行し，その後 run を順番に実行する．run の各要素は別のプロセスで実行されるため，前の要素で設定したシェル変数や移動先は次の要素へ引き継がれない．状態を共有したい場合は，1 つの文字列に複数行を記述する．

```toml
[tasks.multiline]
shell = "pwsh"
run = """
$message = '同じプロセス内の変数'
Write-Host $message
"""
```

run が失敗した場合は後続の run の実行を中断するが，finally は実行される．finally の各呼び出しも，1 つが失敗しても残りの呼び出しを継続する．depends が失敗した場合は本体および finally は実行されない．循環依存はエラーである．依存タスクは呼ばれるたびに実行され，共通依存の自動的な実行省略はない．

## シェル

タスクの shell，`defaults.run.shell` の順に優先して使用される．どちらも指定されていない場合は，Windows では `cmd /d /s /c`，それ以外では `sh -e -c` で実行される．

明示指定に対応するシェルは `pwsh`，Windows の `powershell` / `cmd`，`bash`，`zsh`，`fish`，`csh` / `tcsh`，`nu`，`sh` / `dash` / `ash` / `ksh` である．各シェルの実行ファイルが必要である．

明示指定時はシステムの一時ディレクトリへスクリプトを作成して実行する．PowerShell 系は厳格モードと `$ErrorActionPreference = 'Stop'` を設定し，pwsh では `$PSNativeCommandUseErrorActionPreference = $true` も設定する．コマンド失敗や非ゼロの終了コードはタスクのエラーとして扱われる．

実装: `src/task.rs`，`src/config.rs`．
