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
| 初期値の置換 | `--#replace NAME` | `//#replace NAME` | `;#replace NAME` |
| 次の要素の除去 | `--#omit` | `//#omit` | `;#omit` |
| 条件開始 | `--#if EXPR` | `//#if EXPR` | `;#if EXPR` |
| 次の条件 | `--#elif EXPR` | `//#elif EXPR` | `;#elif EXPR` |
| 定義済み条件 | `--#ifdef KEY` | `//#ifdef KEY` | `;#ifdef KEY` |
| 未定義条件 | `--#ifndef KEY` | `//#ifndef KEY` | `;#ifndef KEY` |
| その他の分岐 | `--#else` | `//#else` | `;#else` |
| 条件終了 | `--#endif` | `//#endif` | `;#endif` |
| 重複読み込み防止 | 提供しない (下記参照) | `//#pragma once` | `;#pragma once` |

Lua の `--#pragma once` は行を除去するだけで，重複読み込みを防止しない．ローカル定義は include したスコープに属するため，別スコープでも必要なら再度 include する．HLSL / INI の once は各前処理インスタンス内で機能する．

Lua のブロックコメントによる `--[[#define KEY VALUE]]` / `--[[#undef KEY]]` も処理される．`pixelshader@` または `computeshader@` で始まるブロックコメント内では，行コメント形式の `--#` ディレクティブを処理する．通常のブロックコメントや長い文字列の内部に記述したディレクティブは処理しない．

## 変数置換

ソースでは `${NAME}` と `${{ NAME }}` の両方を使用できる．設定ファイルは `${{ NAME }}` だけに対応する．

リテラルとして `${{ NAME }}` を出力したい場合は，エスケープ構文 `$${{ NAME }}` を使用する．展開処理により `${{ NAME }}` へ変換される．

```lua
--#define LIMIT 100
local limit = ${LIMIT}
local script_name = "${{ SCRIPT_NAME }}"
local escaped = "$${{ SCRIPT_NAME }}"
```

`#define` は文字列変数を登録する．裸の識別子 `LIMIT` を通常のコード内で自動置換する C 形式のマクロではない．明示的なプレースホルダーを使用する．

Lua では文字列・コメント内のプレースホルダーも置換する．引用符や改行のエスケープを自動で行う処理ではないため，代入先の構文に適した値を指定する．見つからない変数の参照はエラーである．予約変数の `#define` は禁止されている．インクルードの深さには上限が設けられており，過度な入れ子によるスタックオーバーフローを防ぐ．

## 値の置換

`#replace NAME` は，指定した変数の値で直後の宣言・代入値や設定値を置き換える．前後の空白や区切り文字を保持し，エディタ上の構文チェックや静的解析を崩さずに初期値を切り替えることができる．

- Lua / HLSL:
  - 行コメント (`--#replace NAME` / `//#replace NAME`): 直後の宣言または代入における値を置き換える．代入先や代入値が複数ある場合はエラーとなる．
  - ブロックコメント (`--[[#replace NAME]]` / `/*#replace NAME*/`): 直後にある単一の式を置き換える．
- INI:
  - 直後の設定行の値を置き換える．

対象の変数が見つからない場合や，置換後の式が無効な場合はエラーとなる．ディレクティブと対象文の間に別のディレクティブを記述することはできない．

```lua
-- 行コメント: 代入値を置換
--#replace INITIAL_WIDTH
local width = 640

-- ブロックコメント: 直後の式を置換
local size = --[[#replace DEFAULT_SIZE]] 100
```

```ini
;#replace LOG_LEVEL
level = debug
```

## 要素の除去

`#omit` は後続の要素をビルド出力から除去する．

- Lua / HLSL: 直後の文 (関数宣言や制御ブロックを含む 1 文) を除去する．
- INI: 直後の設定行を除去する．対象がセクション見出し (`[...]`) の場合は，そのセクション全体を除去する．

ディレクティブと対象文の間に別のディレクティブを記述することはできない．

単体テスト用・デバッグ用コードの除去に加え，`#include` と組み合わせることで言語サーバー (LSP) による型注釈・未定義警告の解決にも役立つ．インクルード先で定義されている関数や変数のダミー宣言を `--#omit` で記述しておけば，エディタ上の静的解析を有効化しつつ，ビルド時の二重定義を防ぐことができる．

```lua
-- インクルード先で定義される関数のダミー宣言（LSPのエラー防止）
--#omit
---@type fun(val: number, min: number, max: number): number
local clamp

--#include "math_utils.lua"
```

```lua
-- デバッグ用処理の除去
--#omit
local debug_helper = function() end

--#omit
if not obj then
    error("obj is not defined")
end
```

```ini
;#omit
[DebugSection]
debug_mode = 1

;#omit
temporary_flag = 0
```

## 条件式

CEL で式を評価し，Lua 形式の一部の演算子も変換する．

| 構文 | 意味 |
| :--- | :--- |
| `&&` / `and`，`||` / `or`，`!` / `not` | 論理演算 |
| `==`，`!=` / `~=`，`<`，`<=`，`>`，`>=` | 比較 |
| `defined(NAME)` / `defined NAME` | 変数の存在確認 |
| `nil` | `null` として評価 |

変数の値は `${{ NAME }}` (または `${NAME}`) のプレースホルダーを展開して式に埋め込む．単独の識別子 `NAME` は自動で変数値に展開されず，CEL の未定義識別子としてエラーになる．

- `#if VAR`: 未定義識別子としてエラー
- `#if ${{ VAR }}`: `VAR` が未定義なら変数展開エラー
- `#if defined(VAR)`: `VAR` が未定義なら `false`

定義値は整数 (十六進数を含む)，真偽値，それ以外は文字列として扱われる．C プリプロセッサや HLSL 本来の `#if` のように「未定義識別子が 0 になる」仕様ではない点に留意されたい (HLSL 本来の `#if` は Astra では展開されず HLSL コンパイラへ渡される)．

```lua
--#if defined(DEBUG) and ${{ DEBUG }} == 1
obj.load("text", "Debug")
--#elif defined(NDEBUG)
obj.load("text", "Release")
--#else
obj.load("text", "Other")
--#endif
```

最終結果が数値ならゼロ以外，文字列なら空文字以外を真とする．対応しない else / endif，else 後の elif，閉じられていない条件分岐などはエラーである．

## インクルードの検索

引用符で囲まれた形式は現在のファイルが存在するディレクトリを先に検索し，その後 include_dirs を検索する．`<file>` は include_dirs のみを検索する．ターゲット固有の include_dirs がビルド共通の include_dirs より優先される．

循環 include はエラーとなる．`#ifndef` / `#define` のガードは Lua のスコープを判定しないため，別スコープで必要なローカル定義まで省略しないようにする．

## Lua モジュールの取り込み

Lua ファイルの include に続く，実装が認識する `require` は，取り込んだコードを関数で包んだ呼び出しへ変換される．

```lua
--#include "utils.lua"
local utils = require("utils")
```

モジュール名の末尾は読み込みファイルの名前と一致させる．`utils/init.lua` の場合は親ディレクトリ名 `utils` と一致させる．不一致はエラーである．include と require の間には通常のコメントを記述できるが，空行や別の文がある場合は対応付けられず，通常のインクルードとして扱われる．すべての動的な require を自動でバンドルする機能ではない．

## HLSL

Lua から `.hlsl` を include すると HLSL 用の前処理が実行される．`pixelshader@` または `computeshader@` で始まるブロックコメントはシェーダーブロックとして扱い，内部の `--#include`，条件分岐，変数定義などを処理する．キャスト，初期化子，宣言の注釈，D3D11 の Rasterizer Ordered View (ROV) リソース型などの構文も認識する．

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

HLSL の `//#include` で読み込めるのは `.hlsl` ファイルだけである．HLSL の前処理で変更した変数は，呼び出し元 Lua の変数を変更しない．

### シェーダー定義と呼び出しの検査

2 系スクリプト (`.tra2` を除く) では，前処理後のシェーダー定義と呼び出しを検査する．

```lua
--[[pixelshader@psmain:
--#include "shader.hlsl"
]]

obj.pixelshader("psmain")
```

- 定義名は `[A-Za-z_][A-Za-z0-9_]*` に一致する必要がある．HLSL のキーワード・予約語・数値型名は使用できず，同じ種類と名前の重複もエラーとなる．
- ブロック本文には定義名と同名の関数定義が必要である．コメント，プロトタイプ宣言，構造体のメソッドは対象外となる．
- `obj.pixelshader` / `obj.computeshader` と，直接の `pixelshader` / `computeshader` 呼び出しの第 1 引数は文字列リテラルとする．名前に `@` がなければ，同じ種類と名前の定義が必要である．`@` があれば定義との照合を省略する．

エラーメッセージには元のファイル名・行・列を表示する．未使用の定義は警告しない．通常の HLSL マクロや `#include` は展開しないため，それらで生成される関数は検出できない．型・セマンティクス・属性の妥当性は HLSL コンパイラで確認する．

### cbuffer の型とパディングの検査

上記のシェーダーブロック本文を検査する．直接記述した HLSL と，Astra の include で取り込んだ HLSL の両方が対象となる．

- `float` 系のスカラー・ベクトル・行列と，`vector<float, N>` / `matrix<float, R, C>` に対応する．非 `float` 型や未対応の型は警告する．
- `typedef` による型の別名，マクロによる型や配列長の指定，`packoffset` による明示的なオフセット指定を考慮してレイアウトを解析する．HLSL の条件付きコンパイルや行列配置の指定も追跡し，無効な分岐の宣言は除外される．
- 16 byte 境界を考慮し，変数間や配列・行列内部にパディングが生じる場合は，警告ではなく補足ログ (Info) として必要な `number` と `padding(number)` のスロット並びを表示する．`cbuffer` 末尾の余白は対象外となる．
- レイアウトが確定できない場合 (未解決の構造体や動的要素など) は詳細ログ (Debug) で報告し，以降のオフセット計算を中断するが，解析可能な宣言の検査や後続の `cbuffer` の検査は継続する．
- 行列は既定で列優先となる．`#pragma pack_matrix` の指定を展開順に反映し，宣言の `row_major` / `column_major` を優先する．

```hlsl
cbuffer Params
{
    float3 a;
    float3 b;
};
```

この例では `b` の直前に 4 byte (`padding(number)`) の余白が生じるため，スロット配置情報が補足ログとして報告される．

コメントや Astra の条件分岐で除外された宣言は検査しない．HLSL のブロックコメント内にある `//#` や `#pragma` も処理しないが，プレースホルダーは展開する．通常の HLSL ディレクティブは出力に残し，その展開・評価は HLSL コンパイラに委ねる．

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
