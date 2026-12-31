# STATUS

Last verified: 2026-12-31, Blood 0.0.28, `blood check` clean, `blood test --engine vm` → 8/8 passed.

## Verified
- Literals, unanchored search, `^...$` anchors (only index 0 / end of text).
- `.` `*` `+` `?`; alternation `|`; groups `(...)`; nested quantifier on a group.
- Classes `[a-z]`, `[^0-9]`; builtins `\d \w \s`; escaped literal `\.` `\*`.
- `find("(ab)+", "xxababab!")` → `start 2, end 8` (leftmost-longest).
- `(a+)+b` on 30 a's → false, instantly (NFA simulation, no backtracking).
- `compile` rejects: `*a`, `(ab`, `[abc`, `a\`, `a)`.

## Not done yet
- Capture groups, lazy `*?`, `i` flag, `replace`, multiline anchors, Unicode classes,
  repetition bounds `{m,n}`.

## Pitfalls found (Blood 0.0.28)
- A helper that cannot actually fail must not declare `fails { ... }`: calling it with `?`
  is a type error ("`?` needs a call that can fail").
- `for o in vec` yields a *view*; `outs.push(o)` is rejected (`std.Vec.push` takes `move`).
  Derive `Copy` on the element and push `Slot { st: o.st, which: o.which }`.
- `try { f()? } catch { _ => g()? }` fails if `g` can also fail — use `catch { _ => return }`
  or a separate fallback value.
- Greedy matching is a choice: stopping at the first `Match` state gives shortest match;
  scanning to the last accepting position gives leftmost-longest.
