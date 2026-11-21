# プロパティと多言語化

Astra は Lua のプロパティコメントを検証し，2 系スクリプトから `Default.<ビルド名>.aul2` を生成する．`.tra2` は専用の param 形式で扱う．

## 変数宣言からの変換

`.anm2`，`.obj2`，`.scn2`，`.cam2` では，単一の変数宣言に付けたアノテーションをコメントへ変換する．

```lua
local size = 100 --track@_:サイズ,0,500,_,1
local active = true --check@_:有効,_
local color = 0xffffff --color@_:色,_
local colors = { { pos = 0, col = 0xffffff } } --colorlist@_:色リスト,_,4,position
local blend = 1 --select@_:合成モード=_,通常=1,加算=2
local title = "Default" --string@_:タイトル,_
local description = "Line1\nLine2" --text@_:説明,_
local custom = { 1, 2, 3 } --value@_:カスタム値,_
```

size と active は次のようになる．

```lua
--track@size:サイズ,0,500,100,1
--check@active:有効,true
```

元の `local size = ...` という宣言は出力に残らない．GUI のプロパティから供給される変数を後続のコードで使用する．`@` の後の `_` は変数名へ，初期値の位置にある `_` は代入値へ補完される．

明示した変数名が代入先と異なる場合，明示した初期値が代入値と一致しない場合はエラーである．テーブルフィールドへの代入や，宣言に付与された data / hide アノテーションもエラーとなる．

行頭のインデントや `--` 直後の空白，大文字を含む種別名，`--[[...]]` 形式，単一の `local` 宣言に続かないバインド指定などは警告を出して通常のコメントとして残し，検証および多言語化テンプレート収集の対象外とする．

Astra は認識したプロパティおよびスクリプト情報 (`--require`・`--label` など) を解析結果から自動整形して出力するため，`local` バインディングの有無にかかわらず空白や数値表記など元の記述形式は維持されない．

## 2 系の主な形式

以下は独立した行のコメント形式である．

| 種類 | 例・検証 |
| :--- | :--- |
| track | `--track@size:サイズ,0,500,100`．最小値・最大値・初期値が必要．刻みは省略可能で，既定値は `0.1` |
| check | `--check@active:有効,true`．初期値は `true` / `false` / `0` / `1` |
| checksection | `--checksection@active:詳細,true,false`．引数は真偽値 |
| select | `--select@mode:モード=1,通常=1,加算=2`．項目の整数値は一意で，初期値が含まれる必要がある |
| color | `--color@color:色,0xffffff`．値は `nil` または 16 進整数 (`0x` 小文字 / `0X` 大文字のみ．出力は `0x{:06x}`) |
| colorlist | `--colorlist@list:基準色\|中間色,0xffffff\|0x888888,4,undefined\|position`．初期値・最大数 (`>= 1`)・オプション (`alpha`・`undefined`・`position`・`fixed`) を検証．`.anm2` / `.obj2` / `.cam2` / `.scn2` のみ対応 |
| file / folder | `--file@image:画像` / `--folder@directory:フォルダー`．追加引数なし |
| font / figure / string / text | `--string@title:タイトル,Default`．初期値を 1 つ指定 |
| value | `--value@custom:設定,{1,2,3}`．値の指定が必要 |
| data | `--data@buffer:1024`．サイズは `0` から `16000` |
| group / separator | `--group:詳細,true` / `--group@detail:true` / `--separator:区切り` / `--separator@sep:区切り` |
| script | `--script:LuaJIT`．`Lua` は警告 |

track の数値は有限値で，最小値 ≤ 初期値 ≤ 最大値を満たす必要がある．刻みは `1`，`0.1`，…，`0.000000001` のいずれかである．追加の引数を持つ形式もあるが，引数過多は警告となる．プロパティ名や select の項目名の重複などはエラーである．

file / folder に付けた文字列の代入は検証されるが，その代入値を初期値として補完する処理はない．`color` の `local` 変数代入では通常の Lua 整数リテラルも受け付け，`colorlist` の `local` 変数代入では `{ { col = 0xffffff }, ... }` 形式の配列テーブルを受け付ける (`nil` には `undefined` オプション，`0x00000000` 〜 `0xffffffff` には `alpha` オプションが必要)．

## 1 系の形式

```lua
--track0:サイズ,0,500,100,1
--track1:透明度,0,100,0,1
--check0:反転,0
--color:0xffffff
```

track0 ～ track3，check0，color，file，param，dialog を検証する．`.scn` の track は track0・track1 のみ，旧形式の刻みは `1`・`0.1`・`0.01` に限られる．color は表示名ではなく 16 進整数 (`0x` 小文字 / `0X` 大文字のみ) を指定する．param は Shift_JIS で 255 byte 以下，dialog は最大 16 項目で，`/chk`・`/col`・`/fig` は各 4 項目までである．

2 系 (tra2 を除く) でも従来形式を認識して検証し，使用時には警告する．2 系の color は従来形式でも `nil` を使用できる．

## トラックバースクリプト

`.tra` / `.tra2` では speed と param の検証がある．`.tra2` は変数宣言アノテーションの自動変換を行わない．

```lua
--speed:1,0
--param:強さ,50
--param:反転/check,0
--param:方式/select/通常=0/加算=1,0
```

tra2 の数値 param は数値の初期値，check は `0` / `1`，select は項目に含まれる一意な整数値が必要である．従来の `--param:50` 形式も数値として検証する．

## 多言語化テンプレート

ビルド名 `MyEffects`，単一ターゲット，表示名 `サイズ` の track を持つ場合，生成内容は次の形である．

```ini
[MyEffects]
MyEffects=
サイズ=

[Tips.MyEffects]
effect.name=
サイズ=
```

テンプレートの値は空である．表示名が自動翻訳されることはない．バンドルの場合のセクションは `[Glow@MyEffects]` と `[Tips.Glow@MyEffects]` のようになる．tra2 は表示用のセクションのみを生成し，Tips セクションは生成しない．

生成先は `build/<ID>/<debug|release>/Default.<ビルド名>.aul2` である．このファイルは翻訳ファイルを作成するためのひな形であり，ビルド成果物として自動登録されない．

実装: `src/build/exedit/`，`src/build/script/lua.rs`，`src/build/target.rs`．
