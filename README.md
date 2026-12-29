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
pub fun HighlightHtml(lang: String, src: String, opts: HighlightOptions) -> String ! HighlightError
pub fun HighlightAnsi(lang: String, src: String, noColor: Bool) -> String ! HighlightError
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

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` (`Lin 0.20.2`, `aarch64-macos`, `warmup=50ms`):

| Benchmark | Median | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchTokenizeLin2KB` | 532.9 us | 538.1 us | 3.8 MB/s | 87.5 KB | 4 |
| `BenchHighlightHtmlLin` | 998.1 us | 1.1 ms | 2.0 MB/s | 38.8 KB | 4 |
| `BenchHighlightAnsiJson` | 1.2 ms | 1.3 ms | 1.6 MB/s | 43.2 KB | 5 |
| `BenchHighlightPython2KB` | 1.2 ms | 1.3 ms | 1.6 MB/s | 39.6 KB | 4 |

## Known Limitations

- Lexical highlighting only (no TextMate grammars or Tree-sitter AST semantic highlighting).
- Template interpolation inside TypeScript `` `${...}` `` and Bash `"..."` double-quoted strings is tokenized as part of the enclosing string literal rather than recursively re-lexed.
- `Tokenize` and `HighlightAnsi` use the default `HighlightLimits{ maxBytes: 1048576 }` cap; custom limits are currently configurable via `HighlightOptions.limits` on `HighlightHtml`.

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
