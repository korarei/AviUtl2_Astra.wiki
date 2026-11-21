# プリプロセッサ

Astra は Lua スクリプト，シェーダーブロック内の HLSL（およびインクルードされたファイル），INI / `.aul2` を前処理する．プロパティやスクリプト情報の変換は[プロパティと多言語化](Properties-and-Localization)を参照されたい．

## 共通ディレクティブ

通常のディレクティブは行頭の空白に続くコメントに記述する．名前は小文字であり，コメント記号と `#` の間や `#` とディレクティブ名の間に空白を入れることもできる．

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
| 重複読み込み防止 | `--#pragma once` | `//#pragma once` | `;#pragma once` |
| 逐語的ブロック開始 | `--#verbatim` | `//#verbatim` | `;#verbatim` |
| 逐語的ブロック終了 | `--#endverbatim` | `//#endverbatim` | `;#endverbatim` |

---

## 各機能の詳細

### 変数定義と展開 (`#define` / `#undef` / `${...}`)

`#define` は文字列変数を登録し，`#undef` で定義を解除する．裸の識別子を自動置換する C 形式のマクロではなく，`${NAME}` または `${{ NAME }}` のプレースホルダーを展開して使用する（設定ファイル内は `${{ NAME }}` のみ対応）．

リテラルとして `${{ NAME }}` を出力したい場合は `$${{ NAME }}` とエスケープすると `${{ NAME }}` へ変換される．

```lua
--#define LIMIT 100
local limit = ${LIMIT}
local script_name = "${{ SCRIPT_NAME }}"
local escaped = "$${{ SCRIPT_NAME }}"
```

- 存在しない変数の参照，および予約変数の `#define` はエラーとなる．
- 文字列リテラルやブロックコメントの境界を壊すような変数展開はエラーとして検出される．

### 条件分岐 (`#if` / `#elif` / `#ifdef` / `#ifndef` / `#else` / `#endif`)

`#if` / `#elif` は CEL で式を評価し，Lua 形式の一部の演算子も変換する．

| 構文 | 意味 |
| :--- | :--- |
| `&&` / `and`，`||` / `or`，`!` / `not` | 論理演算 |
| `==`，`!=` / `~=`，`<`，`<=`，`>`，`>=` | 比較 |
| `defined(NAME)` / `defined NAME` | 変数の存在確認 |
| `nil` | `null` として評価 |

変数の値は `${{ NAME }}`（または `${NAME}`）を展開して式に埋め込む．単独の識別子 `NAME` は変数値に展開されず，未定義識別子としてエラーになる．

- `#if VAR`: 未定義識別子としてエラー
- `#if ${{ VAR }}`: `VAR` が未定義なら変数展開エラー
- `#if defined(VAR)`: `VAR` が未定義なら `false`

定義値は整数（16 進数を含む），真偽値，それ以外は文字列として扱われる．C / HLSL 本来の `#if` のように未定義識別子が `0` になる仕様ではない（HLSL 本来の `#if` は Astra では処理されず HLSL コンパイラへそのまま渡される）．

```lua
--#if defined(DEBUG) and ${{ DEBUG }} == 1
obj.load("text", "Debug")
--#elif defined(NDEBUG)
obj.load("text", "Release")
--#else
obj.load("text", "Other")
--#endif
```

最終結果が数値なら `0` 以外，文字列なら空文字以外を真とする．対応しない `#else` / `#endif`，`#else` 後の `#elif`，閉じられていない条件分岐などはエラーとなる．

### ファイル読み込みと重複防止 (`#include` / `#pragma once`)

- 引用符形式 (`#include "file"`) は現在のファイルがあるディレクトリを先に検索し，見つからなければ `include_dirs` を検索する．
- 山括弧形式 (`#include <file>`) は `include_dirs` のみを検索する．ターゲット固有の `include_dirs` がビルド共通より優先される．
- 循環インクルードおよび深さ上限（64 階層）を超えるネストはエラーとなる．
- `#pragma once` は各前処理インスタンス内で同じファイルの重複読み込みを防ぐ（ファイル内容の共有だけでなく `#ifndef` / `#define` ガードと異なり Lua スコープに依存しない）．

### 値の置換 (`#replace`)

`#replace NAME` は，指定した変数の値で直後の宣言・代入値や設定値を置き換える．前後の空白や区切り文字を保持し，エディタ上の構文チェックを崩さずに初期値を切り替えられる．

- Lua / HLSL:
  - 行コメント (`--#replace NAME` / `//#replace NAME`): 直後の宣言または代入における値を置き換える（複数代入や複数値はエラー）．
  - ブロックコメント (`--[[#replace NAME]]` / `/*#replace NAME*/`): 直後にある単一の式を置き換える．
- INI:
  - 直後の `key = value` 行の値を置き換える．

対象の変数が見つからない場合や置換後の式・値が無効な場合，ディレクティブと対象のあいだに別ディレクティブがある場合はエラーとなる．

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

### 要素の除去 (`#omit`)

`#omit` は後続の要素をビルド出力から除去する．ディレクティブと対象のあいだに別のディレクティブを記述することはできない．

- Lua / HLSL: 直後の 1 文（関数宣言や制御ブロックを含む）を除去する．
- INI: 直後の設定行を除去する．対象がセクション見出し (`[...]`) の場合は，そのセクション全体を除去する．

デバッグ処理の除去に加え，インクルード先で定義される関数・変数のダミー宣言に `--#omit` を付けておくと，LSP の警告を防ぎつつビルド時の二重定義を回避できる．

```lua
-- LSP の型注釈用ダミー宣言（ビルド時は除去）
--#omit
---@type fun(val: number, min: number, max: number): number
local clamp

--#include "math_utils.lua"

-- デバッグ用ブロックの除去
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

### 逐語的ブロック (`#verbatim` / `#endverbatim`)

`#verbatim` 〜 `#endverbatim`（`#verbatim on` / `#verbatim off`，`#verbatim start` / `#verbatim end` およびネストに対応）で囲まれた範囲は，外側のプリプロセッサによるディレクティブ解析や変数展開を行わずそのまま出力する（`#if false` などの非活性分岐内にある場合は通常どおりスキップされる）．

---

## 言語・形式ごとの仕様

### Lua 固有の仕様

#### 展開対象

- 通常のコードと長い文字列 (`[[...]]` / `[=[...]=]`): そのまま展開し，長い文字列では境界 (`]]` 等) を壊す展開をエラーとする．
- 短い文字列 (`"..."` / `'...'`): 制御文字を Lua 文字列向けにエスケープして展開し，引用符や行末を壊す展開をエラーとする．
- 行コメント (`-- ...`): プロパティ・スクリプト情報のアノテーション行のみ展開し，通常のコメント内の `${...}` は展開しない．
- ブロックコメント (`--[[...]]`): `pixelshader@` / `computeshader@` を含む通常のブロックコメント内は Lua 側ではそのままスキップされる．行頭の `--[[#define ...]]` / `--[[#undef ...]]` および文中の `--[[#replace ...]]` のみ Lua ディレクティブとして処理される．

#### モジュール取り込み (`#include` + `require`)

Lua ファイルの `#include` に続けて `local m = require("...")` を書くと，取り込んだコードを関数で包んだ呼び出しへ変換する．

```lua
--#include "utils.lua"
local utils = require("utils")
```

- モジュール名の末尾はファイル名（`utils/init.lua` なら親ディレクトリ名 `utils`）と一致させる必要がある．
- `#include` と `require` のあいだには通常のコメントのみ記述できる（空行や別の文がある場合は通常のインクルードとして展開される）．
- `#pragma once` が指定された Lua モジュールは 2 回目以降の `require` でも初回と同一の結果を再利用する．

`require` によるモジュール展開の仕様は，今後のバージョンで変更される可能性がある．

### HLSL・シェーダーブロック固有の仕様

#### シェーダーブロックの抽出と独立前処理

行頭に単独の `--[[...]]` として書かれた `pixelshader@<name>:` または `computeshader@<name>:` ブロックは，Lua 前処理ではそのまま保持された後，個別のシェーダーブロックとして抽出される．

- ブロック本体内の `--#...` は `//#...` に，`--[[#...]]` は `/*#...*/`（内部に `*/` を含む場合はエラー）に変換したうえで HLSL として前処理する．
- 各シェーダーブロックは Lua 側および他のシェーダーブロックから独立した変数状態・インクルードスタック・`#pragma once` を持つため，ブロック内で `#define` や `#undef` を行っても Lua 側や別ブロックには影響しない．
- ブロック内の Astra 条件分岐はブロック内で閉じる必要がある．
- インデントされた位置や文の途中に書かれたブロック，角括弧レベルが異なる記述 (`--[=[...]=]`)，`:` を欠く記述，未知の `*shader` 種別は警告を出して通常のコメントのまま残す．

```lua
--[[pixelshader@psmain:
//#ifdef DEBUG
//#define FACTOR 1
//#else
//#define FACTOR 2
//#endif
//#include "shader.hlsl"
]]
```

`shader.hlsl` の例:

```hlsl
float4 psmain(float2 uv : TEXCOORD0) : SV_Target
{
    return float4(${FACTOR}, 0, 0, 1);
}
```

#### HLSL 前処理のルール

- 展開対象: コード部と文字列リテラルを展開する（文字列リテラルでは制御文字をエスケープし，境界を壊す展開をエラーとする）．`//` コメントおよび `/* ... */` ブロックコメント内の `${...}` は展開しない（`/*#define ...*/` / `/*#undef ...*/` / `/*#replace ...*/` のディレクティブのみ処理する）．
- インクルード: 外部 HLSL ファイルでは `//#` を使用する．HLSL の `//#include` で読み込んだファイルは拡張子を問わず HLSL として前処理される．
- ネイティブディレクティブ: HLSL 本来の `#if` や `#define` などのプリプロセッサディレクティブは展開・消費せずそのまま残し，HLSL コンパイラに委ねる（ただし Astra の条件分岐や `cbuffer` 解析時には考慮する）．
- 構文認識: キャスト，初期化子，宣言の注釈，D3D11 の Rasterizer Ordered View (ROV) リソース型などを認識する．

#### シェーダー定義と呼び出しの検査

2 系スクリプト（`.tra2` を除く）では，前処理後のシェーダー定義と呼び出しを検査する．

```lua
--[[pixelshader@psmain:
//#include "shader.hlsl"
]]

obj.pixelshader("psmain")
```

- 定義名は `[A-Za-z_][A-Za-z0-9_]*` に一致する必要がある．HLSL のキーワード・予約語・数値型名は使用できず，同じ種類と名前の重複もエラーとなる．
- ブロック本文には定義名と同名の関数定義が必要である（コメント，プロトタイプ宣言，構造体のメソッドは対象外）．
- `obj.pixelshader` / `obj.computeshader` と直接の `pixelshader` / `computeshader` 呼び出しの第 1 引数は文字列リテラルとする．名前に `@` がなければ同じ種類と名前の定義が必要で，`@` があれば照合を省略する．
- 診断位置には元のファイル名・行・列を表示する．未使用の定義は警告しない．HLSL 本来のマクロや `#include` で生成される関数は検出対象外であり，型・セマンティクス・属性の妥当性は HLSL コンパイラで確認する．

#### `cbuffer` の型とパディングの検査

シェーダーブロック本文（インクルードされた HLSL を含む）の `cbuffer` を検査する．

- `float` 系のスカラー・ベクトル・行列と，`vector<float, N>` / `matrix<float, R, C>` に対応する．非 `float` 型や未対応の型は警告する．
- `typedef` による別名，マクロによる型・配列長指定，`packoffset`，HLSL の条件付きコンパイル，行列配置 (`#pragma pack_matrix` および宣言の `row_major` / `column_major`，既定は列優先) を考慮してレイアウトを解析する．
- 16 byte 境界を跨ぐ位置や配列・行列内部にパディングが生じる場合，警告ではなく補足ログ (Info) として必要な `number` と `padding(number)` のスロット並びを表示する（`cbuffer` 末尾の余白は対象外）．
- 未解決の構造体や動的要素などでレイアウトが確定できない場合は詳細ログ (Debug) で報告して当該オフセット計算を中断し，解析可能な宣言や後続の `cbuffer` の検査は継続する．

```hlsl
cbuffer Params
{
    float3 a;
    float3 b;
};
```

この例では `b` の直前に 4 byte (`padding(number)`) の余白が生じるため，スロット配置情報が補足ログとして報告される．

### INI / `.aul2` 固有の仕様

```ini
;#pragma once
;#ifdef DEBUG
[Debug]
enabled=1
;#endif

[Metadata]
version=${{ PROJECT_VERSION }}
```

- 展開対象と改行制約: 通常行およびセクション行のセクション名を展開する．`;` コメント行およびセクション行の `;` コメント以降は展開しない．また，セクション名・キー・`key=value` エントリへ改行 (`\n`) を含む値を展開するとエラーになる．
- `#omit` / `#replace`: `#omit` は直後の行（セクション見出しならセクション全体）を除去し，`#replace` は直後の `key = value` の値部分だけを置換する．
- ターゲット単位の独立性: 複数の `.aul2` ターゲットは個別に前処理してから結合するため，ターゲット間で変数定義や `#pragma once` の状態は共有しない．

実装: `src/build/lang/astra/`，`src/build/script/lua.rs`，`src/build/shader/hlsl.rs`，`src/build/config/ini.rs`，`src/build/exedit/shader/`．
