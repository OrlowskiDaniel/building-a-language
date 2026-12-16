---
tags: [project, compilers, design]
created: 2026-12-16
status: week-1
---
# Gorol: Design Decisions

Part of [[Programming Language - Intro]] · Plan: [[Getting started]] · Background reading: [[Crafting Interpreters - Ch 1-3 Notes]]

## Summary (week 1 picks)
| Decision | Pick | Why |
|---|---|---|
| Implementation | **Tree-walking interpreter in C#** (phase 1) | Fastest feedback; matches jlox in the book |
| Typing | **Dynamic** | No type checker needed; values carry their type at runtime. Same as Lox, so the book maps 1:1 |
| Syntax | **C-like, curly braces + semicolons** | Easiest to lex (whitespace does not matter, unlike Python-style indentation); familiar from C# |
| Paradigm | **Imperative scripting** (like Lua/JS) | Follows from the v1 scope |
| v1 scope | **numbers, strings, bools, variables, `if`/`while`, functions** | Small enough to finish; everything else waits for v2 |
| Name | **Gorol** | See below |

## Name: Gorol
- **Gorol** is the Silesian word for someone who is *not* from Silesia (the counterpart of *Hanys*, the nickname for Silesians), and it also echoes *Górale*, the highlanders of the Polish mountains.
- Fitting bonus: *Crafting Interpreters* describes a language implementation as **climbing a mountain** (front end up, back end down). Gorol is the one doing the climbing.
- Script file extension: **`.gorol`**. Executable name: **`gorol`**.

### Name check
Using the criteria from the book's design note (chapter 1):
| Criterion | Result |
|---|---|
| Not already in use | ✅ No known programming language called Gorol (re-check before any public release) |
| Easy to pronounce | ✅ GO-rol, two syllables |
| Searchable | ✅ "gorol language" is distinctive |
| No negative connotations | ⚠️ In Silesian it can be mildly teasing toward non-Silesians. Fine for a personal learning project. |

## v1 scope in detail
### In v1
| Feature | Notes |
|---|---|
| Numbers | One number type: `double` (like Lox). `1`, `3.14` |
| Strings | Double quotes: `"hello"`. `+` joins strings |
| Booleans | `true`, `false` |
| Variables | Declare with `let` (as in the week 2 plan: `let x = 42;`), assign with `=` |
| Operators | `+ - * /`, unary `-`, `!`, `< <= > >= == !=`, `and`/`or` (short-circuit) |
| `if` / `else` | C-style with parentheses and braces |
| `while` | C-style |
| Functions | Declaration, call, `return`, parameters, recursion |
| Blocks | `{ }` create a new scope |
| `print` | Built-in, so output works before functions do |

### Not in v1 (later roadmap steps)
- Closures and the resolver pass (step 6)
- Classes / structs (step 7)
- Lists, maps, standard library (step 8)
- `for` loops (`while` covers it; add as sugar later)
- Static types, modules

## Draft syntax (not final)
What a v1 Gorol program could look like. Keywords other than `let` are still open.

```gorol
// comments like C#
let name = "Gorol";
let count = 3;

fn greet(who) {
    return "Hello, " + who + "!";
}

if (count > 0) {
    print greet(name);
} else {
    print "nobody to greet";
}

let i = 0;
while (i < count) {
    print i;
    i = i + 1;
}

fn fib(n) {
    if (n < 2) { return n; }
    return fib(n - 1) + fib(n - 2);
}
print fib(10);   // 55
```

## Open questions
- [ ] Function keyword: `fn`, `fun` (Lox) or `func`?
- [ ] Name for "no value": `nil` (Lox), `null`, or something Silesian-flavoured?
- [ ] `print` as a statement (Lox) or a built-in function `print(...)`?
- [ ] Integer division / ints at all, or only doubles?
- [ ] Do `and`/`or` stay words, or become `&&`/`||` like C#?

## Project setup (done 2026-12-16)
- Project targets **.NET 10 (LTS)**.
- `Gorol.slnx` at the repo root, console app in `src/Gorol/` (assembly name `gorol`, namespace `Gorol`).
- Run it: `dotnet run --project src/Gorol`
