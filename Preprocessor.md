# プリプロセッサ

Astra は Lua スクリプト，インクルードされた HLSL，INI / `.aul2` を前処理する．プロパティの変換は[プロパティと多言語化](Properties-and-Localization)を参照されたい．

## ディレクティブ

通常のディレクティブは行頭の空白に続くコメントに記述する．名前は小文字である．

| 処理 | Lua | HLSL | INI |
| :--- | :--- | :--- | :--- |
| ファイル読み込み | `--#include "file"` | `//#include "file"` | `;#include "file"` |
| 検索先から読み込み | `--#include <file>` | `//#include <file>` | `;#include <file>` |
| 変数定義 | `--#define KEY VALUE` | `//#define KEY VALUE` | `;#define KEY VALUE` |
| 定義解除 | `--#undef KEY` | `//#undef KEY` | `;#undef KEY` |
| 条件開始 | `--#if EXPR` | `//#if EXPR` | `;#if EXPR` |
| 次の条件 | `--#elif EXPR` | `//#elif EXPR` | `;#elif EXPR` |
| 定義済み条件 | `--#ifdef KEY` | `//#ifdef KEY` | `;#ifdef KEY` |
| 未定義条件 | `--#ifndef KEY` | `//#ifndef KEY` | `;#ifndef KEY` |
| その他の分岐 | `--#else` | `//#else` | `;#else` |
| 条件終了 | `--#endif` | `//#endif` | `;#endif` |
| 重複読み込み防止 | 提供しない ( 下記参照 ) | `//#pragma once` | `;#pragma once` |

Lua には，スコープごとの定義を維持するため，`#pragma once` による重複読み込み防止を提供しない．`do ... end` 内で include されたローカル定義は，そのスコープの外から参照できない．後続の別スコープで同じファイルの読み込みを省略すると，必要な定義が展開されず，参照が成立しなくなる．なお，Lua に記述した `--#pragma once` の行は除去される．HLSL / INI の once は各前処理インスタンス内で機能する．

Lua のブロックコメントによる `--[[#define KEY VALUE]]` / `--[[#undef KEY]]` も処理される．`pixelshader@` または `computeshader@` で始まるブロックコメント内では，行コメント形式の `--#` ディレクティブを処理する．通常のブロックコメントや長い文字列の内部に記述したディレクティブは処理しない．

## 変数置換

ソースでは `${NAME}` と `${{ NAME }}` の両方を使用できる．設定ファイルは `${{ NAME }}` だけに対応する．

```lua
--#define LIMIT 100
local limit = ${LIMIT}
local script_name = "${{ SCRIPT_NAME }}"
```

`#define` は文字列変数を登録する．裸の識別子 `LIMIT` を通常のコード内で自動置換する C 形式のマクロではない．明示的なプレースホルダーを使用する．

Lua では文字列・コメント内のプレースホルダーも置換する．引用符や改行のエスケープを自動で行う処理ではないため，代入先の構文に適した値を指定する．見つからない変数の参照はエラーである．予約変数の `#define` は禁止されている．

## 条件式

CEL で式を評価し，Lua 形式の一部の演算子も変換する．

| 構文 | 意味 |
| :--- | :--- |
| `&&` / `and`，`||` / `or`，`!` / `not` | 論理演算 |
| `==`，`!=` / `~=`，`<`，`<=`，`>`，`>=` | 比較 |
| `defined(NAME)` / `defined NAME` | 変数の存在確認 |
| `nil` | `null` として評価 |

定義値は整数 ( 十六進数を含む ) ，真偽値，それ以外は文字列として扱われる．未定義の識別子は整数 `0` である．`DEBUG` の値 `"1"` は式中では整数 `1` になるため，文字列 `"1"` との比較は使用しない．

```lua
--#if defined(DEBUG) and DEBUG == 1
obj.load("text", "Debug")
--#elif defined(NDEBUG)
obj.load("text", "Release")
--#else
obj.load("text", "Other")
--#endif
```

最終結果が数値ならゼロ以外，文字列なら空文字以外を真とする．対応しない else / endif，else 後の elif，未閉鎖の条件などはエラーである．

## インクルードの検索

引用符付きは現在のファイルのディレクトリを先に探し，その後 include_dirs を探す．`<file>` は include_dirs だけを探す．ターゲット固有の include_dirs がビルド共通の include_dirs より優先される．

循環 include はエラーとなる．同じ Lua ファイルを異なるスコープで使用する場合は，各スコープで include する．例えば，`common.lua` に次のローカル関数を定義する．

```lua
-- 共通処理
local function clamp(value, minimum, maximum)
    return math.max(minimum, math.min(maximum, value))
end
```

読み込み側では，それぞれの `do ... end` 内に定義を展開する．

```lua
do
    --#include "common.lua"
    local value = clamp(10, 0, 100)
end

do
    --#include "common.lua"
    local value = clamp(20, 0, 100)
end
```

`#ifndef` と `#define` によるガードも，Lua のスコープを判定するものではない．上記のファイルに共通のガードを設けると，2 回目の include が省略され，後半のスコープにローカル関数が定義されない．そのため，ローカル定義を含む Lua ファイルに一律のガードを設けるべきではない．

## Lua モジュールの取り込み

Lua ファイルの include に続く，実装が認識する `require` は，取り込んだコードを関数で包んだ呼び出しへ変換される．

```lua
--#include "utils.lua"
local utils = require("utils")
```

モジュール名の末尾は読み込みファイルの名前と一致させる．`utils/init.lua` の場合は親ディレクトリ名 `utils` と一致させる．不一致はエラーである．すべての動的な require を自動でバンドルする機能ではない．

## HLSL

Lua から `.hlsl` を include すると HLSL 用の前処理が実行される．`pixelshader@` または `computeshader@` で始まるブロックコメントはシェーダーブロックとして扱い，内部の `--#include`，条件分岐，変数定義などを処理する．

```lua
--[[pixelshader@psmain:
--#ifdef DEBUG
--#define FACTOR 1
--#else
--#define FACTOR 2
--#endif
--#include "shader.hlsl"
]]
```

`shader.hlsl` の例である．

```hlsl
float4 psmain(float2 uv : TEXCOORD0) : SV_Target
{
    return float4(${FACTOR}, 0, 0, 1);
}
```

`computeshader@` で始まるブロックも同様に処理する．シェーダーブロックの条件分岐は，ブロック内で閉じる必要がある．外部の HLSL ファイルでは `//#` を使用する．

HLSL の `//#include` から Lua ファイルは読み込めない．HLSL の前処理で変更した変数は，呼び出し元 Lua の変数を変更しない．

### シェーダー定義と呼び出しの検査

`.anm2` などの新形式のスクリプトでは，前処理後の Lua に含まれる `--[[pixelshader@名前: ... ]]` および `--[[computeshader@名前: ... ]]` の定義と，シェーダー呼び出しを照合する．`.tra2` と旧形式のスクリプトは，この検査の対象外である．

```lua
--[[pixelshader@psmain:
--#include "shader.hlsl"
]]

obj.pixelshader("psmain")
```

`obj.pixelshader`，`obj.computeshader` と，直接の `pixelshader`，`computeshader` 呼び出しを検査する．第 1 引数は文字列リテラルである必要があり，変数や式による指定はエラーとなる．名前に `@` を含まない場合は，同じ種類と名前の定義が必要である．例えば，`obj.pixelshader("missing")` に対応する `pixelshader@missing:` が存在しなければ，元のファイル名・行・列を付けて未定義のエラーを報告する．名前に `@` を含む呼び出しは，定義との照合を行わない．

`@` と `:` の間の定義名は，HLSL の関数名として使う識別子である．`[A-Za-z_][A-Za-z0-9_]*` に一致する必要があり，空名，数字始まり，空白・記号・日本語を含む名前はエラーとなる．HLSL のキーワード・予約語と，`float4`，`float2x2` などの数値型名も使用できない．例えば，`psmain` と `_cs_main2` は使用できるが，`123main`，`ps-main`，`return`，`float4` は使用できない．

各シェーダーブロックの本文には，定義名と一致する名前の関数定義が必要である．例えば，`pixelshader@psmain:` には `psmain`，`computeshader@csmain:` には `csmain` の関数定義が必要である．同じ本文に他の関数が存在してもよく，引数の内容は照合しない．戻り値のセマンティクスや関数属性を伴う次の形式も認識する．

```lua
--[[pixelshader@psmain:
float4 helper() { return float4(1, 1, 1, 1); }
float4 psmain(float2 uv : TEXCOORD0) : SV_Target {
    return helper();
}
]]

--[[computeshader@csmain:
[numthreads(1, 1, 1)]
void csmain(uint2 id : SV_DispatchThreadID) {
}
]]
```

検査対象は，Astra の include と変数展開を適用した後の本文である．HLSL のコメント，関数呼び出し，本文を持たないプロトタイプ宣言，構造体内のメソッドは，エントリーポイントの定義として数えない．一致する関数定義がなければ，シェーダーブロックの元のファイル名・行・列を付けてエラーを報告する．通常の HLSL プリプロセッサによるマクロ展開や条件分岐の評価は行わないため，そこで生成される関数や，通常の HLSL `#include` 先だけに存在する関数は検出できない．関数の型，セマンティクス，属性の妥当性や，他のシンボルとの衝突は HLSL コンパイラによる検証の対象である．

同じ種類と名前の定義が重複した場合もエラーとなる．定義名に制御文字や `@` を含めることはできない．未使用のシェーダー定義に対する警告は行わない．

### cbuffer の型とパディングの検査

Lua から include された `.hlsl` と，そこから HLSL の `//#include` で読み込まれたコードでは，`cbuffer` の型と配置を検査する．Lua のシェーダーブロックに直接記述した HLSL は，この検査の対象外である．

`float`，`float1`～`float4`，`float2x2` などの `float` 系を許可する．`vector<float, N>` と `matrix<float, R, C>` にも対応する．`int`，`uint`，`bool`，`double` などの型と，未対応の型は警告対象となる．警告はビルドを停止しない．

配置の計算では 16 byte 境界を考慮し，変数間と配列・行列内部のパディングを警告する．行列は既定で列優先として扱う．`#pragma pack_matrix(row_major)` または `#pragma pack_matrix(column_major)` があれば，出現位置以降の行列の既定配置に反映する．宣言に付けた `row_major` と `column_major` は，この既定配置より優先される．Astra の include に含まれる配置指定も，展開順に反映する．警告には元のファイル名・行・列，`cbuffer` 名，メンバー名，余白の byte 数と `float` 換算を表示する．`float` 1 個を 4 byte として換算し，`cbuffer` 末尾を 16 byte に揃える余白は警告しない．

```hlsl
cbuffer Params
{
    float3 a;
    float3 b;
};
```

この例では `a` が先頭の 12 byte を占める．`b` は同じ 16 byte 区画の残りに収まらないため，次の区画から配置される．`b` の直前に生じる 4 byte の余白について，次の警告を出す．

```text
shader.hlsl:4:12: cbuffer 'Params' member 'b' introduces 4 bytes of padding (1 float)
```

`b` の後ろに残る末尾の 4 byte は，警告対象から除外される．`float a[2]` の要素間には 12 byte ( `float` 3 個分 ) ，`float2x2` の列間には 8 byte ( `float` 2 個分 ) の余白が生じる．これらは内部のパディングとして警告する．

コメント内の宣言と，Astra の `//#if` などで除外された宣言は検査しない．HLSL の `/* ... */` 内にある `//#` ディレクティブや `#pragma` も処理しない．ただし，コメント内の `${NAME}` と `${{ NAME }}` は展開する．変数展開と include によってソースが変化しても，警告位置は元のソースに対応付ける．

構造体，型の別名，`packoffset`，整数リテラルで確定できない配列長などは，配置を解析できない旨を警告し，その宣言以降のオフセット計算を停止する．通常の HLSL `#define` などがあっても，無関係な宣言の検査は継続する．これらのディレクティブは出力に残し，マクロの展開や条件式の評価は HLSL コンパイラに委ねる．

通常の HLSL `#if`，`#ifdef`，`#ifndef` 内にある `cbuffer` は，採用されるか未確定であるため，解析不能を警告する．条件分岐が `cbuffer` 内にある場合は，条件内の宣言を検査せず，その分岐以降のオフセット計算を停止する．条件外の型検査と，後続の別の `cbuffer` の検査は継続する．条件付きの `pack_matrix` や，Astra が展開しない通常の HLSL `#include` によって行列の既定配置が未確定となる場合は，配置を推測しない．この場合も，宣言に配置を明示した行列と，行優先・列優先でサイズと配置が一致する型は検査できる．

## INI / .aul2

```ini
;#pragma once
;#ifdef DEBUG
[Debug]
enabled=1
;#endif

[Metadata]
version=${{ PROJECT_VERSION }}
```

INI は通常行とコメント内のプレースホルダーも展開する．複数の `.aul2` ターゲットは個別に前処理してから結合するため，ターゲット間のマクロや once の状態は共有しない．

実装: `src/build/preprocess.rs`，`src/build/script.rs`，`src/build/shader.rs`，`src/build/ini.rs`．
