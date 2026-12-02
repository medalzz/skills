# Baseline Standards

The baseline layer: applies to every project. The repo's own docs and the project's `.agents/review.md` are layered on top and override anything here they conflict with.

Only add rules that hold in any codebase. A rule that's true for one project belongs in that project's docs or its `.agents/review.md`.

## Part 1 — Baseline rules

Each rule notes its usual severity. Use the project's own tools and names where it has them (its query helper, its escaping function); the rule is about the practice, not a specific API.

### Leftovers and errors
- **No debug leftovers in the diff** (usually **Important**). Temporary output (`console.log`, `print`/`var_dump`/`print_r`/`dd()`, `debugger`), logging added only to trace a problem, `die`/`exit` added for testing, and blocks of commented-out code. Permanent, intentional logging is fine: errors logged in a `catch`, audit trails, logs behind a debug flag. Judge by intent and permanence, not by the function name.
- **Errors are never silently swallowed** (usually **Important**). No empty `catch`, no `.catch(() => {})`, no `except: pass`, no error-suppression operators (`@` in PHP) hiding a failure. Every failure path either reaches the user in a sensible form or is logged — including failures inside callbacks and async code.

### Security
- **Input never goes into a query by concatenation** (usually **Critical**). Values from the request, files, or other systems reach SQL — and shell commands, LDAP, etc. — only through the project's placeholders or bindings, never by building the string. New code must not copy concatenation from legacy code around it.
- **Output is escaped for where it lands** (usually **Important**; **Critical** when the data comes straight from the request). Request or database data written into HTML goes through the project's escaping (`htmlspecialchars`, template auto-escaping); no raw `innerHTML`/`document.write` with such data; data embedded in JS, URLs or attributes is encoded for that context.

### Structure
- **Reuse before writing** (usually **Minor**, **Important** if the new code diverges from the existing helper's behaviour). Before adding a helper, check whether the project already has one that does the job. A new function duplicating an existing one is a finding — name the existing one.
- **Early returns over deep nesting** (**Minor**). Handle invalid cases and errors first and return, instead of wrapping the main path in nested `if`s. Flag new code nested three or more levels deep where guard clauses would flatten it.
- **No unexplained magic values** (**Minor**). A literal whose meaning isn't obvious (`status != 13`, `type == 'X2'`, `* 86400`) gets a named constant, or a short comment if the codebase has no place for constants. Obvious literals (`0`, `1`, `''`, loop bounds) are fine.

### JavaScript / TypeScript only
This rule applies to `.js`/`.ts` files and JS inside `<script>` blocks. It doesn't apply to any other language.
- **New variables use `const`, or `let` if reassigned. Never `var`.** Keep an existing `var` only when changing it could break the flow (hoisting or function-scope reliance, reuse across closures). Legacy code may be full of `var`; new code must not copy that.

## Part 2 — Code smells (heuristics, always judgement calls)

Any rule — baseline, repo docs, or project notes — overrides a smell. Each reads: *what it is* → *how to fix*.

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together. → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same value recurs across the change. → one map or function both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one place.
- **Divergent Change**: one file is edited for several unrelated reasons. → split so each file changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs nobody has yet. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target directly.
- **Refused Bequest**: a subclass that ignores or overrides most of what it inherits. → drop the inheritance, use composition.
