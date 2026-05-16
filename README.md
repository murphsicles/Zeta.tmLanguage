# Zeta.tmLanguage

TextMate grammar for the [Zeta programming language](https://github.com/murphsicles/zeta).

Provides syntax highlighting for `.z` and `.zeta` files.

## Scope

- `source.zeta`

## Features

- Comments: `//` line and `/* */` block
- Preprocessor: `#if`, `#else`, `#endif`, `#error`, `#warning`
- Attributes: `#[...]`
- Strings: `"..."` with escapes, `'...'` chars, `r#"..."#` raw strings
- Numbers: decimal, hex (`0x`), binary (`0b`), float, with optional type suffixes
- Keywords and control flow: `fn`, `let`, `mut`, `if`, `else`, `while`, `for`, `match`, `return`, etc.
- Types: `i8`-`i64`, `u8`-`u64`, `f32`, `f64`, `bool`, `string`, `char`, `void`, `never`, `usize`, `isize`
- Function and variable declarations
- Module declarations (`use`, `mod`, `pub`, etc.)
- Operators and punctuation

## License

MIT
