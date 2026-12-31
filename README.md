# bloodregex

[![Written in Blood](https://raw.githubusercontent.com/build-on-blood/brand-kit/main/bob-brand-kit/badges/written-in-blood.svg)](https://github.com/build-on-blood/awesome-blood)

A small regular-expression engine in pure Blood: recursive-descent parse → Thompson NFA
→ lock-step NFA simulation. **No backtracking**, so `(a+)+b` on 30 a's returns instantly
instead of hanging.

Zero dependencies, no FFI.

## Syntax

| Feature | Supported |
|---|---|
| literals, `.` | ✓ |
| `*` `+` `?` | ✓ (greedy longest match) |
| `|`, `(...)` groups | ✓ |
| classes `[a-z]`, `[^0-9]`, ranges | ✓ (byte classes) |
| builtins `\d \w \s \D \W \S` | ✓ |
| escapes `\. \* \\` | ✓ |
| anchors `^` `$` | ✓ — `^` only at index 0, `$` only at end of text |

Semantics: `find` returns the **leftmost-longest** match (POSIX style); `is_match` is an
unanchored search.

## API

```blood
let p = bloodregex.compile("(ab)+")?
bloodregex.is_match(p, "xxabab")        // true
let m = bloodregex.find(p, "xxababab!") // Match { start: 2, end: 8 }
bloodregex.matches("[a-z]+\\d", "abc123")  // true
```

- `compile(pattern) fails { RegexError } -> Prog`
- `is_match(prog, text) -> bool`
- `find(prog, text) -> Match` (`start`, `end`; both `-1` when no match)
- `matches(pattern, text) fails { RegexError } -> bool` — compile + search in one call
- `RegexError`: `UnexpectedParen`, `UnclosedParen`, `UnclosedClass`, `TrailingBackslash`, `BadRepeat`

## How it works

- `parse_atom` / `parse_concat` / `parse_alt` build NFA states as they parse; fragments
  carry a list of dangling `Slot { st, which }` out-pointers that `patch` wires up
- quantifiers add a `Split` state; groups and alternation reuse the same machinery
- matching keeps a set of active states per input byte and expands epsilon closure
  through `Jmp`, `Split`, `Bol`, `Eol`; the last accepting position is the match end

## Commands

```sh
blood check
blood test --engine vm
```

8 tests: anchors, dot/star/plus/question, alternation + groups, classes + builtins,
escaped literals, `find` span (2..8), no catastrophic backtracking on `(a+)+b`,
rejection of five malformed patterns.

## Layout

- `regex.blood` — parser/NFA compiler, simulation, API
- `tests.blood`, `main.blood`

## Not yet

- Capture groups, lazy quantifiers, case-insensitive flag, replacement (`replace_all`),
  multiline `^ $`, Unicode classes.

## License

MIT
