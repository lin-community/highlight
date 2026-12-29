# highlight

[English](README.md) | 简体中文

零依赖纯 Lin 单遍词法语法高亮库，支持 10 种常用语言，内置 XSS 安全 HTML 渲染（`Lin Cyan Editorial` 亮/暗双 CSS 主题）与 24-bit ANSI 终端高亮输出。

## 特性

- **10 种语言（单遍 `O(N)` `@NoGC` 状态机分词，零回溯）**：`lin`、`rust`、`go`、`ts`、`python`、`json`、`toml`、`yaml`、`sql`、`bash`（同时兼容 `rs`、`golang`、`typescript`、`js`、`javascript`、`tsx`、`jsx`、`py`、`sh`、`shell`、`zsh`、`yml` 等常见别名）。
- **XSS 安全 HTML 输出**：对全部字节转义 `&`、`<`、`>`、`"`、`'`（含纯文本、注释、字符串与未知语言回退）。启用 `lineNumbers` 时按行输出 `<span class="hl-ln">`，并正确保持多行注释与多行字符串的高亮状态。
- **内置 `Lin Cyan Editorial` 双主题 CSS**：提供 `HighlightTheme.LinCyanLight`（`#0EA5E9` / `#06B6D4`，底色 `#FFFFFF` / `#F8FAFC`）与 `HighlightTheme.LinCyanDark`（`#38BDF8` / `#22D3EE`，底色 `#0F172A` / `#0B1220`）。
- **24-bit ANSI 终端渲染**：输出 `\x1b[38;2;R;G;Bm...\x1b[0m` 真彩色转义序列；当 `noColor: true` 时原样返回输入且保证零 `\x1b[` 字节。
- **硬上限保护**：在分词与渲染前强制校验 `HighlightLimits.maxBytes`（默认 `1048576` = 1 MiB）。
- **纯 Lin 实现**：零第三方依赖、零 `unsafe`、零 FFI，兼容 [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`。

## 快速上手

```lin
import highlight

let src = "pub fun Add(a: I64, b: I64) -> I64 { a + b }"

// 1. 分词为连续的 [start, end) 字节区间。
let tokens = highlight.Tokenize("lin", src)

// 2. 渲染带行号的 XSS 安全 HTML（配合 Lin Cyan Editorial 亮色主题 CSS）。
let css = highlight.ThemeCss(.LinCyanLight)
let html = highlight.HighlightHtml("lin", src, highlight.HighlightOptions{
	theme: .LinCyanLight
	lineNumbers: true
	limits: highlight.HighlightLimits{}
})

// 3. 渲染 24-bit ANSI 终端高亮（第三个参数为 true 时尊重 NO_COLOR）。
let ansi = highlight.HighlightAnsi("lin", src, false)
```

## 公开 API

```lin
pub enum TokenKind { Plain; Keyword; Type; String; Number; Comment; Operator; Ident; Punct }
pub enum HighlightTheme { LinCyanLight; LinCyanDark }
pub struct HighlightLimits { pub maxBytes: I64 = 1048576 }
pub struct Token { pub kind: TokenKind; pub start: I64; pub end: I64 }
pub struct HighlightOptions {
	pub theme: HighlightTheme = .LinCyanLight
	pub lineNumbers: Bool = false
	pub limits: HighlightLimits = HighlightLimits{}
}

pub enum HighlightErrorKind { InvalidConfig; LimitExceeded }
pub struct HighlightError { pub kind: HighlightErrorKind; pub message: String }

pub fun Tokenize(lang: String, src: String) -> List[Token] ! HighlightError
pub fun TokenizeWithLimits(lang: String, src: String, limits: HighlightLimits) -> List[Token] ! HighlightError
pub fun TokenizeInto(lang: String, src: String, dst: List[Token]) -> I64 ! HighlightError
pub fun TokenizeIntoWithLimits(lang: String, src: String, limits: HighlightLimits, dst: List[Token]) -> I64 ! HighlightError
pub fun HighlightHtml(lang: String, src: String, opts: HighlightOptions) -> String ! HighlightError
pub fun HighlightHtmlInto(lang: String, src: String, opts: HighlightOptions, dst: List[U8]) -> I64 ! HighlightError
pub fun HighlightAnsi(lang: String, src: String, noColor: Bool) -> String ! HighlightError
pub fun HighlightAnsiWithLimits(lang: String, src: String, noColor: Bool, limits: HighlightLimits) -> String ! HighlightError
pub fun HighlightAnsiInto(lang: String, src: String, noColor: Bool, dst: List[U8]) -> I64 ! HighlightError
pub fun HighlightAnsiWithLimitsInto(lang: String, src: String, noColor: Bool, limits: HighlightLimits, dst: List[U8]) -> I64 ! HighlightError
pub fun ThemeCss(theme: HighlightTheme) -> String
```

### HTML CSS 类名

| `TokenKind` | 类名 | 说明 |
| :--- | :--- | :--- |
| `Keyword` | `hl-kw` | 语言关键字、布尔值与空值 |
| `Type` | `hl-ty` | 内置类型 |
| `String` | `hl-str` | 引号、原始、字节、字符与三引号字符串 |
| `Number` | `hl-num` | 十进制、十六进制、二进制、八进制与科学计数数字 |
| `Comment` | `hl-com` | 行注释与块注释（`lin`/`rust` 支持嵌套块注释） |
| `Operator` | `hl-op` | 算术、比较、逻辑与箭头运算符 |
| `Ident` | `hl-id` | 标识符与 Shell 变量 |
| `Punct` | `hl-punc` | 分隔符与标点 |
| `Plain` | _（无）_ | 合并后的空白与纯文本回退 |

## 支持语言

| 标准标签 | 别名 | 词法要点 |
| :--- | :--- | :--- |
| `lin` | — | 嵌套 `/* ... */`、`//`、`b"..."` / `r"..."` |
| `rust` | `rs` | 嵌套 `/* ... */`、`//`、生命周期 `'a`、`r#"..."#`、`b"..."` |
| `go` | `golang` | `//`、`/* ... */`、反引号原始字符串 |
| `ts` | `typescript`, `js`, `javascript`, `tsx`, `jsx` | `//`、`/* ... */`、模板字符串 `` `...` `` |
| `python` | `py` | `#`、三引号 `"""..."""` / `'''...'''` |
| `json` | `jsonc` | 字符串、有符号/科学计数数字、`true`/`false`/`null` |
| `toml` | — | `#`、多行与字面量字符串、带下划线数字、布尔值 |
| `yaml` | `yml` | 空白前导 `#` 注释、短横线键名、布尔值与 `null` |
| `sql` | — | 大小写不敏感关键字/类型、`--` / `/* ... */`、`''` 转义 |
| `bash` | `sh`, `shell`, `zsh` | `#` 注释、POSIX 单引号字面量、`$VAR` / `${VAR}` |

未知或空语言标签自动回退为 `Plain`，确保 `markdown` / `ssg` 等调用方仍能得到经过 HTML 转义的安全输出。

## 性能与基准测试

`0.2.2` 在保持 **100% 纯 Lin 且零 `unsafe`** 的前提下全面优化了分词与渲染热路径：
- **O(1) 打包 `U64` 关键字/类型分类器**：将 2–8 字节标识符直接打包为单个 `U64` 进行单次 `match` 匹配（SQL/YAML 配合 256 字节 `ASCII_LOWER_LUT` 实现零分支大小写折叠）。
- **256 字节 `ASCII_CLASS` + 外层快路径**：消除 `>= 128` 分支，按首字节优先分发空白/标识符/标点；HTML 转义使用安全 `core.simd.U8x16.LoadSlice` 与 256 字节 `HTML_ESC_LUT`，配合 4 KiB 栈上 `StageBuf` 批量聚合输出。
- **零分配 `*Into` API**：新增 `TokenizeInto`、`HighlightHtmlInto`、`HighlightAnsiInto` 等接口，复用调用方缓冲实现 `0 B / 0 allocs/op`。

在 Apple M6（`Lin 0.22.0-rc.1 --opt speed`，`lin bench --opt speed --samples 5 --time 200ms`）下实测：

| 基准用例 | `highlight 0.2.1` | `highlight 0.2.2` | 加速比 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchTokenizeLin2KB` | 88.7 us (22.8 MB/s) | **42.1 us (48.0 MB/s)** | **2.11x** | 50.2 KB | 3 |
| `BenchTokenizeIntoLin2KB` | — | **39.6 us (51.1 MB/s)** | **2.24x** | **0 B** | **0** |
| `BenchHighlightHtmlLin` | 133.8 us (15.0 MB/s) | **44.9 us (44.6 MB/s)** | **2.98x** | 38.8 KB | 4 |
| `BenchHighlightHtmlIntoLin2KB` | — | **41.0 us (48.8 MB/s)** | **3.26x** | **0 B** | **0** |
| `BenchHighlightAnsiJson` | 94.0 us (20.9 MB/s) | **47.2 us (41.6 MB/s)** | **1.99x** | 43.2 KB | 5 |
| `BenchHighlightPython2KB`（带行号） | 138.7 us (14.4 MB/s) | **50.8 us (39.2 MB/s)** | **2.73x** | 39.6 KB | 4 |

256 KiB 跨语言对比（Apple M6，与 `0.2.1` 0 字节差异）：

| 256 KiB 负载 | `highlight 0.2.1` | `highlight 0.2.2`（`*Into`） | 加速比 | 竞品参考 |
| :--- | ---: | ---: | ---: | :--- |
| Python HTML（带行号） | 16.19 ms (15.4 MB/s) | **5.40 ms (46.3 MB/s)** | **3.00x** | Python Pygments: 203.2 ms (1.23 MB/s) — **快 37.6x** |
| Lin 分词（`TokenizeInto`） | 8.82 ms (28.4 MB/s) | **3.98 ms (62.9 MB/s)** | **2.22x** | Go `1.27.5` `go/scanner`: 1.18 ms (212.8 MB/s) |
| Lin HTML（`HighlightHtmlInto`） | 19.08 ms (13.1 MB/s) | **6.21 ms (40.3 MB/s)** | **3.07x** | Go `1.27.5` `go/scanner`+HTML: 1.56 ms (160.8 MB/s) |
| Lin ANSI（`HighlightAnsiInto`） | 14.58 ms (17.2 MB/s) | **5.16 ms (48.5 MB/s)** | **2.82x** | — |

## 已知限制

- 仅提供单遍词法高亮，不含 TextMate 语法或 Tree-sitter 语义高亮。
- TypeScript 模板字符串 `` `${...}` `` 与 Bash 双引号字符串 `"..."` 内部的插值目前作为所在字符串整体着色，不做递归二次分词。

## 本地验证

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## 许可证

[Apache-2.0](LICENSE)
