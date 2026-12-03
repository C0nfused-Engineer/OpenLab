# OpenLab

OpenLab is a scripting language for numerical work and data processing, with an interactive console in the spirit of MATLAB. The interpreter is written from scratch in C++17 with no dependencies outside the standard library.

The goal is MATLAB's interactive, matrix-first workflow with syntax that feels familiar to C/C++ programmers: braces for blocks, 0-based square-bracket indexing, `//` comments, `!=`, and C-style functions with explicit return types.

```
>> x = 3
x = 3
>> y = 2.5;
>> x * y
ans = 7.5
>> sqrt(16) + 2^10
ans = 1028.0
```

> **Status:** early development. The core pipeline (lexer → parser → tree-walking interpreter) works for scalar math, variables, built-in functions, `if`/`else`, and `while` loops. Matrices, strings, user functions, and script files are not implemented yet. See [Roadmap](#roadmap).

---

## Building

OpenLab needs any C++17 compiler (it uses `std::variant`).

```sh
g++ -std=c++17 -Wall main.cpp token.cpp lexer.cpp parser.cpp expr.cpp stmt.cpp value.cpp builtins.cpp -o OpenLab
./OpenLab
```

On Windows, change the output to `OpenLab.exe`. A prebuilt Windows executable is on the [Releases](https://github.com/C0nfused-Engineer/OpenLab/releases) page. There is no build system yet, so add any new `.cpp` file to the command by hand.

---

## Using the console

The console reads one statement at a time and runs it right away.

| Input | Effect |
|---|---|
| `expr` | Evaluates and prints `ans = <value>`; stores the result in `ans` |
| `x = expr` | Assigns and prints `x = <value>` |
| `...;` (trailing semicolon) | Suppresses printing, as in MATLAB |
| A line ending in `...` | Continues the statement on the next line |
| An unclosed `{` | Console keeps reading (`..` prompt) until the braces balance |
| `:cancel` | Throws away a partly entered multi-line block |

Errors are reported with line and column where available. Parsing stops at the first error.

---

## The language today

### Types

| Type | Example | Notes |
|---|---|---|
| `int` | `42` | 64-bit signed integer |
| `float` | `3.14`, `.5` | 64-bit double |
| `bool` | `true`, `false` | Conditions must be `bool`; numbers are not truthy |

Mixed `int`/`float` arithmetic promotes to `float`. `/` always returns a float (`7 / 2` gives `3.5`). `^` stays an integer for non-negative integer exponents. Arithmetic on `bool` is an error.

### Operators (highest precedence first)

| Precedence | Operators | Associativity |
|---|---|---|
| Power | `^` | right |
| Unary | `-`, `!` | right |
| Multiplicative | `*`, `/` | left |
| Additive | `+`, `-` | left |
| Comparison | `<`, `<=`, `>`, `>=` | left |
| Equality | `==`, `!=` | left |
| Logical AND | `&&` (short-circuits) | left |
| Logical OR | `\|\|` (short-circuits) | left |
| Assignment | `=` | right |

As in MATLAB, `-2^2` gives `-4`.

### Variables and constants

Variables are created when first assigned and are dynamically typed. `pi` and `e` are predefined. `ans` holds the last unassigned result.

### Control flow

```c
i = 0
while (i < 10) {
    i = i + 1;
    if (i == 3) {
        continue
    } else if (i == 7) {
        break
    }
    i
}
```

- `if` / `else if` / `else` and `while` need parentheses around the condition.
- The opening `{` must be on the same line as `if`, `else` or `while`, and `else` must be on the same line as the closing `}`.
- `break` and `continue` are only allowed inside loops; this is checked when parsing.

### Built-in functions

| Function | Description |
|---|---|
| `sqrt`, `abs`, `exp`, `log`, `log10` | Standard math (one argument) |
| `sin`, `cos`, `tan` | Trigonometry in radians |
| `floor`, `ceil`, `round` | Rounding |
| `atan2(y, x)` | Angle of (x, y) in radians |
| `max(...)`, `min(...)`, `sum(...)` | Any number of arguments, one or more |

Built-ins currently take and return `float` values.

### Comments

```c
x = 5 // everything after // is ignored
```

---

## Architecture

```
source text ──► Lexer ──► tokens ──► Parser ──► AST (Stmt / Expr) ──► execute / eval ──► Value
```

| File | Role |
|---|---|
| `main.cpp` | Console: prompts, multi-line buffering, error reporting |
| `token.h/.cpp` | `TokenType` enum and `Token` struct (type, text, line, column) |
| `lexer.h/.cpp` | Turns source text into tokens; handles keywords, comments, `...` continuation |
| `parser.h/.cpp` | Recursive-descent parser, one method per precedence level |
| `expr.h/.cpp` | Expression nodes: `Literal`, `Variable`, `Unary`, `Binary`, `Assign`, `Call` |
| `stmt.h/.cpp` | Statement nodes: `ExprStmt`, `Block`, `If`, `While`, `Break`, `Continue` |
| `value.h/.cpp` | `Value = std::variant<bool, int64_t, double>`, plus arithmetic, comparison, promotion and formatting |
| `builtins.h/.cpp` | Table of built-in functions with argument limits and help text |

Statements return an `ExecResult` holding a `Flow` value (`NORMAL`, `BREAK`, `CONTINUE`, `RETURN`). This is how `break` and `continue` move up through nested blocks, and `RETURN` is already in place for user functions. Every node has a `toString()` that prints an S-expression, which is handy for debugging the parser.

The environment is currently one global `std::unordered_map<std::string, Value>`.

---

## Roadmap

Roughly in the planned order. The design decisions listed below are settled. The order may change.

### Near term: operators and loops
- [ ] Compound assignment: `+=`, `-=`, `*=`, `/=`
- [ ] Increment and decrement: `++`, `--`
- [ ] Modulo `%` and exclusive or `x||`
- [ ] `for` loops
- [ ] Degree versions of trig functions (`sind`, `cosd`, `tand`)
- [ ] `:funcs` console command that lists built-ins with their help text (the hook is in `main.cpp`)
- [ ] `int x = ...` / `float x = ...` declarations (the `int` and `float` keywords are already lexed)

### Matrices: the core of the language
- [ ] MATLAB-style matrix literals: `[1, 2, 3; 4, 5, 6]`
- [ ] 0-based, C-style indexing: `A[0]`, `A[1, 2]`
- [ ] Matrix operators (`*`, `/`, `^`) separate from element-wise ones (`.*`, `./`, `.^`)
- [ ] Ranges and slicing
- [ ] Built-ins that work on matrices (`sum`, `max`, `size`, `zeros`, `ones`, …)

### Strings and more types
- [ ] String type; a `char` is a string of length 1
- [ ] Complex numbers, which fit the "promote to the more complex type" rule
- [ ] Optional type annotations alongside inferred types

### Functions and scripts
- [ ] User-defined functions in C style, with explicit return types and `return`
- [ ] Scoped environments (call frames) in place of the single global map
- [ ] Running script files: `OpenLab script.ol`
- [ ] MATLAB-style function files, one function per file, found by name

### Tooling and quality
- [ ] CMake build and a `.gitignore` for build output
- [ ] Automated tests covering the lexer, parser and evaluation
- [ ] Better error messages, with runtime errors that report source positions
- [ ] Console history and line editing

### Design principles
- **Familiar to C programmers.** Braces, 0-based indexing, `//`, `!=`, explicit `return`.
- **Matrix-first like MATLAB.** Matrix literals and the split between matrix and element-wise operators come from MATLAB.
- **Strict where it prevents bugs.** Conditions must be `bool`, and `bool` arithmetic is an error.
- **Built to last.** Clean separation between stages, so new features go into the right layer.

---

## License

MIT. See [LICENSE](LICENSE).
