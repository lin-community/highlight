# highlight

English | [简体中文](README.zh-CN.md)

Zero-dependency pure-Lin single-pass lexical syntax highlighter for 10 languages, featuring XSS-safe HTML output (`Lin Cyan Editorial` light/dark CSS themes) and 24-bit ANSI terminal output.

## Features

- **10 languages (single-pass `O(N)` `@NoGC` scanner, zero backtracking)**: `lin`, `rust`, `go`, `ts`, `python`, `json`, `toml`, `yaml`, `sql`, `bash` (plus common aliases such as `rs`, `golang`, `typescript`, `js`, `javascript`, `tsx`, `jsx`, `py`, `sh`, `shell`, `zsh`, `yml`).
- **XSS-safe HTML renderer**: Escapes `&`, `<`, `>`, `"`, and `'` for every byte (including plain text, comments, strings, and unknown language fallbacks). Optional per-line `<span class="hl-ln">` numbers properly track multiline comments and strings.
- **Built-in `Lin Cyan Editorial` CSS themes**: `HighlightTheme.LinCyanLight` (`#0EA5E9` / `#06B6D4` on `#FFFFFF` / `#F8FAFC`) and `HighlightTheme.LinCyanDark` (`#38BDF8` / `#22D3EE` on `#0F172A` / `#0B1220`).
- **24-bit ANSI renderer**: Emits truecolor `\x1b[38;2;R;G;Bm...\x1b[0m` sequences; setting `noColor: true` returns the exact input with zero `\x1b[` escapes.
- **Hard byte budget**: `HighlightLimits.maxBytes` (default `1048576` = 1 MiB) is enforced before tokenization or rendering.
- **Pure Lin**: Zero dependencies, zero `unsafe`, zero FFI; built for [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`.

## Quick Start

```lin
import highlight

let src = "pub fun Add(a: I64, b: I64) -> I64 { a + b }"

// 1. Tokenize into contiguous [start, end) byte spans.
let tokens = highlight.Tokenize("lin", src)

// 2. Render XSS-safe HTML with Lin Cyan Editorial light theme and line numbers.
let css = highlight.ThemeCss(.LinCyanLight)
let html = highlight.HighlightHtml("lin", src, highlight.HighlightOptions{
	theme: .LinCyanLight
	lineNumbers: true
	limits: highlight.HighlightLimits{}
})

// 3. Render 24-bit ANSI output (pass true to honor NO_COLOR).
let ansi = highlight.HighlightAnsi("lin", src, false)
```

## Public API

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

### HTML CSS Classes

| `TokenKind` | Class | Description |
| :--- | :--- | :--- |
| `Keyword` | `hl-kw` | Language keywords and booleans/null |
| `Type` | `hl-ty` | Built-in types |
| `String` | `hl-str` | Quoted, raw, byte, char, and triple-quoted strings |
| `Number` | `hl-num` | Decimal, hex, binary, octal, and scientific numbers |
| `Comment` | `hl-com` | Line comments and block comments (nested for `lin`/`rust`) |
| `Operator` | `hl-op` | Arithmetic, comparison, logical, and arrow operators |
| `Ident` | `hl-id` | Identifiers and shell variables |
| `Punct` | `hl-punc` | Delimiters and punctuation |
| `Plain` | _(none)_ | Coalesced whitespace and fallback text |

## Supported Languages

| Canonical Tag | Aliases | Notes |
| :--- | :--- | :--- |
| `lin` | — | Nested `/* ... */`, `//`, `b"..."` / `r"..."` |
| `rust` | `rs` | Nested `/* ... */`, `//`, lifetimes `'a`, `r#"..."#`, `b"..."` |
| `go` | `golang` | `//`, `/* ... */`, backtick raw strings |
| `ts` | `typescript`, `js`, `javascript`, `tsx`, `jsx` | `//`, `/* ... */`, template strings `` `...` `` |
| `python` | `py` | `#`, triple-quoted `"""..."""` / `'''...'''` |
| `json` | `jsonc` | Strings, signed/scientific numbers, `true`/`false`/`null` |
| `toml` | — | `#`, multiline/literal strings, `_` numbers, booleans |
| `yaml` | `yml` | Whitespace-delimited `#` comments, kebab-case keys, booleans/null |
| `sql` | — | Case-insensitive keywords/types, `--` / `/* ... */`, `''` escapes |
| `bash` | `sh`, `shell`, `zsh` | `#` comments, POSIX `'...'` literals, `$VAR` / `${VAR}` |

Unknown or empty language tags fall back to `Plain` so callers (e.g. Markdown/SSG pipelines) still receive properly escaped HTML.

## Performance & Benchmarks

`0.2.2` optimizes scanning and rendering while remaining **100% pure Lin with zero `unsafe`**:
- **O(1) Packed-`U64` Keyword/Type Classifiers**: Packs 2–8 byte words into a single `U64` `match` across all 10 languages (with 256-entry `ASCII_LOWER_LUT` for case-insensitive SQL/YAML).
- **256-Byte `ASCII_CLASS` + Outer Fast Paths**: Eliminates `>= 128` branches, dispatches whitespace/identifiers/punctuation byte-first, and uses safe `core.simd.U8x16.LoadSlice` + 256-byte `HTML_ESC_LUT` for HTML escaping and a 4 KiB stack `StageBuf` for zero-`unsafe` batched output.
- **Zero-Alloc `*Into` APIs**: `TokenizeInto`, `HighlightHtmlInto`, and `HighlightAnsiInto` reuse caller buffers (`0 B / 0 allocs/op`).

Measured on Apple M6 (`Lin 0.22.0-rc.1 --opt speed`, `lin bench --opt speed --samples 5 --time 200ms`):

| Benchmark | `highlight 0.2.1` | `highlight 0.2.2` | Speedup | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchTokenizeLin2KB` | 88.7 us (22.8 MB/s) | **42.1 us (48.0 MB/s)** | **2.11x** | 50.2 KB | 3 |
| `BenchTokenizeIntoLin2KB` | — | **39.6 us (51.1 MB/s)** | **2.24x** | **0 B** | **0** |
| `BenchHighlightHtmlLin` | 133.8 us (15.0 MB/s) | **44.9 us (44.6 MB/s)** | **2.98x** | 38.8 KB | 4 |
| `BenchHighlightHtmlIntoLin2KB` | — | **41.0 us (48.8 MB/s)** | **3.26x** | **0 B** | **0** |
| `BenchHighlightAnsiJson` | 94.0 us (20.9 MB/s) | **47.2 us (41.6 MB/s)** | **1.99x** | 43.2 KB | 5 |
| `BenchHighlightPython2KB` (`lineNumbers`) | 138.7 us (14.4 MB/s) | **50.8 us (39.2 MB/s)** | **2.73x** | 39.6 KB | 4 |

256 KiB cross-language comparison (Apple M6, 0-byte diff vs `0.2.1`):

| Workload (256 KiB) | `highlight 0.2.1` | `highlight 0.2.2` (`*Into`) | Speedup | Competitor |
| :--- | ---: | ---: | ---: | :--- |
| Python HTML (`lineNumbers`) | 16.19 ms (15.4 MB/s) | **5.40 ms (46.3 MB/s)** | **3.00x** | Python Pygments: 203.2 ms (1.23 MB/s) — **37.6x faster** |
| Lin Tokenize (`TokenizeInto`) | 8.82 ms (28.4 MB/s) | **3.98 ms (62.9 MB/s)** | **2.22x** | Go `1.27.5` `go/scanner` (Go): 1.18 ms (212.8 MB/s) |
| Lin HTML (`HighlightHtmlInto`) | 19.08 ms (13.1 MB/s) | **6.21 ms (40.3 MB/s)** | **3.07x** | Go `1.27.5` `go/scanner`+HTML: 1.56 ms (160.8 MB/s) |
| Lin ANSI (`HighlightAnsiInto`) | 14.58 ms (17.2 MB/s) | **5.16 ms (48.5 MB/s)** | **2.82x** | — |

## Known Limitations

- Lexical highlighting only (no TextMate grammars or Tree-sitter AST semantic highlighting).
- Template interpolation inside TypeScript `` `${...}` `` and Bash `"..."` double-quoted strings is tokenized as part of the enclosing string literal rather than recursively re-lexed.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)
