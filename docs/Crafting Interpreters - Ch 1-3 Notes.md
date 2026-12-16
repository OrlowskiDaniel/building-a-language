---
tags: [project, learning, compilers, crafting-interpreters]
created: 2026-12-16
source: https://craftinginterpreters.com
chapters: 1-3
---
# Crafting Interpreters: Chapters 1–3 Notes

Part of [[Programming Language - Intro]] · Plan: [[Getting started]] · My picks: [[Gorol - Design Decisions]]

Week 1 is reading only. The goal is to understand the pipeline before writing code:

```mermaid
flowchart LR
    A["Source code<br/>(text)"] -->|scanner / lexer| B["Tokens"]
    B -->|parser| C["AST<br/>(syntax tree)"]
    C -->|interpreter| D["Run<br/>(output / side effects)"]
```

**source → tokens → AST → run** is exactly the path Gorol phase 1 will take (a *tree-walking interpreter*).

---

## Chapter 1: Introduction

### Why learn this at all
- **Little languages are everywhere.** Config formats, template languages, query languages, build scripts, game scripting. Most programmers end up writing a parser or a small language at some point.
- **It is great exercise.** Recursion, trees, hash tables, memory management, performance: a language implementation touches all of them.
- **It removes the magic.** Compilers and interpreters are just programs, written by people. After building one, error messages, scopes and closures in every other language make more sense.

### How the book is built
| Part | Interpreter | Written in | Technique |
|---|---|---|---|
| II | **jlox** | Java | Tree-walking interpreter: walks the AST and evaluates it directly |
| III | **clox** | C | Compiles to bytecode and runs it on a stack-based virtual machine, with its own garbage collector |

Both run the same language, **Lox**. My plan mirrors this: phase 1 = jlox translated into C#, phase 2 = clox-style VM in C (or .NET IL).

- Every chapter has **challenges** (optional exercises) and **design notes** (opinions about language design). Both are worth reading.
- The book uses no parser generators (no Lex/Yacc/ANTLR); everything is hand-written. Same rule for Gorol.

### Design note: "What's in a name?"
Criteria for naming a language:
1. **Not already in use** (avoid trademark and confusion problems).
2. **Easy to pronounce.**
3. **Distinct enough to search for** online.
4. **No negative connotations** in the cultures you care about.

→ Applied to Gorol in [[Gorol - Design Decisions#Name check]].

---

## Chapter 2: A Map of the Territory

The big picture: every language implementation is a journey **up a mountain and back down**. Going up (the *front end*) you turn raw text into higher-level, more meaningful representations. At the peak you understand what the program means. Going down (the *back end*) you turn that meaning into something a machine can run.

### The parts of a language
| Stage | Input → Output | What it does | Gorol phase 1? |
|---|---|---|---|
| **Scanning** (lexing) | characters → **tokens** | Groups characters into words: `var`, `x`, `=`, `42`, `;`. Drops whitespace and comments. | ✅ Week 2 |
| **Parsing** | tokens → **syntax tree (AST)** | Uses the grammar to build a tree that shows nesting and precedence. Reports *syntax errors*. | ✅ Week 3 |
| **Static analysis** | AST → annotated AST | *Binding/resolution*: which declaration does each name refer to (scope)? In statically typed languages: *type checking*. Results are stored as attributes on the tree, in a **symbol table**, or in a new IR. | Later (resolver, roadmap step 6) |
| **Intermediate representation (IR)** | AST → IR | A form that sits between source and machine (control flow graphs, SSA, CPS, three-address code). Lets many front ends share one back end (like GCC/LLVM). | ❌ |
| **Optimization** | IR → better IR | Replace code with faster code that means the same thing, e.g. *constant folding* (`1 + 2` → `3` at compile time). | ❌ |
| **Code generation** | IR → **machine code** or **bytecode** | Native code is fast but tied to one CPU. Bytecode is portable, designed for a virtual CPU. | Phase 2 |
| **Virtual machine** | bytecode → execution | A program that emulates a made-up chip and runs bytecode. | Phase 2 |
| **Runtime** | — | Services the program needs while it runs: garbage collector, type info for `instanceof`, etc. | GC phase 2 |

- **Front end** = scanning + parsing + analysis (depends on the source language).
- **Middle end** = IR + optimization.
- **Back end** = code generation (depends on the target machine).

### Shortcuts and alternate routes
| Route | Idea | Example |
|---|---|---|
| **Single-pass compiler** | Parse, analyze and emit code in one go, without building a full tree. Shapes language design (C needs forward declarations because of this). | Early C/Pascal compilers |
| **Tree-walk interpreter** | Build the AST, then run the program by walking the tree node by node. Simple, slow-ish. | **jlox, Gorol phase 1**, early Ruby |
| **Transpiler** | Source-to-source: translate your language into another high-level language and use its compiler. | TypeScript → JS, early C++ → C |
| **Just-in-time (JIT) compilation** | Compile to native code while the program runs, often guided by profiling hot code. | JVM HotSpot, .NET CLR, V8 |

### Compilers vs. interpreters
- **Compiling** = *translating* source into another form (usually lower level) without running it.
- **Interpreting** = taking source and *executing it immediately*.
- They are not opposites. CPython compiles to bytecode internally, then interprets it: it is both. Go's tool both compiles (`go build`) and runs (`go run`). From the user's point of view, if you just run the source, it "is an interpreter".

### Key vocabulary
| Term | Meaning |
|---|---|
| Token / lexeme | Smallest meaningful "word". The *lexeme* is the raw text, the *token* is lexeme + type + line. |
| Grammar | The rules that say which token sequences are valid programs. |
| AST | Abstract Syntax Tree: the program as a tree of nodes, without punctuation like `;` or `( )`. |
| Scope | The region of code where a name refers to a certain declaration. |
| Bytecode | Compact instructions for a virtual machine (one byte per opcode, hence the name). |
| Runtime | Code that supports the program while it runs (GC, built-ins). |

---

## Chapter 3: The Lox Language

Lox is the language built in the book. Gorol starts from the same ideas, so this chapter is basically a template for my v1.

### Overall shape
- **High-level scripting language**, C-like syntax (curly braces, semicolons).
- **Dynamic typing:** variables can hold any type; type errors are found at runtime.
- **Automatic memory management:** a *tracing garbage collector* (the book explains why it prefers this over *reference counting*, which cannot free cycles and is slow in practice).

Hello world:
```lox
print "Hello, world!";
```

### Data types
| Type | Lox details |
|---|---|
| Booleans | `true`, `false` |
| Numbers | Only one kind: double-precision floating point (`1234`, `12.34`). No separate ints. |
| Strings | `"I am a string"`, `""` |
| Nil | `nil`, the "no value" value |

### Expressions
- **Arithmetic:** `+ - * /` (binary, *infix*) and `-x` (unary, *prefix*). `+` also joins strings.
- **Comparison / equality:** `< <= > >=`, `== !=`. Different types are never equal: `123 == "123"` is `false` (no implicit conversions).
- **Logical:** `!` (not), `and`, `or`. `and`/`or` **short-circuit**, so they are really control flow.
- **Precedence and grouping:** C-like precedence, `( )` to group.

### Statements
- An **expression** produces a value; a **statement** produces an *effect*.
- `print` is a built-in statement (not a function) so it works before functions exist.
- Expression statement: `"some expression";`
- Block: `{ ... }` groups statements and creates a scope.

### Variables
```lox
var breakfast = "bagels";
var beverage;            // nil
```

### Control flow
```lox
if (condition) { ... } else { ... }
while (a < 10) { a = a + 1; }
for (var a = 1; a < 10; a = a + 1) { print a; }
```
No `for-in`/`foreach` in Lox.

### Functions
```lox
fun returnSum(a, b) {
  return a + b;
}
```
- Calling needs parentheses: `makeBreakfast()`; without them you refer to the function itself.
- **Arguments** are the values passed; **parameters** are the names inside the function.
- A function with no `return` returns `nil` implicitly.
- **Functions are first-class values** (can be stored in variables and passed around).
- **Local functions + closures:** a function declared inside another keeps access to the outer variables even after the outer function returned. Implementing this needs extra work (environments that outlive the call).

### Classes (Lox has them, Gorol v1 will not)
- Design note on **classes vs. prototypes**: Lox picks classes because they are more familiar.
- `class`, methods without `fun`, constructor `init()`, `this`, single inheritance with `<`, `super.method()`.

### Standard library
Almost nothing: `print` and `clock()` (for benchmarks). A real stdlib is a lot of work and not where the learning is.

### Design note: expressions and statements
Some languages (Lisp, Ruby, Rust...) make *everything* an expression. Lox keeps the split between expressions and statements because it is simpler and familiar from C/Java/JS. Gorol does the same.

---

## What I take away for Gorol
1. **The pipeline is a sequence of small translations.** Each stage has one job, one input type and one output type. I can build and test them one at a time (week 2 lexer, week 3 parser, week 4 evaluator).
2. **Start with a tree-walker.** Phase 1 skips IR, optimization and code generation entirely.
3. **Lox is a near-perfect v1 template.** My decisions (dynamic typing, C-like braces, small scope) match it, which means the book chapters map 1:1 to my roadmap.
4. **Keep the stdlib tiny** (`print` + maybe `clock()`).
5. **Classes and closures are out of v1**; they are later roadmap steps.

## Questions I still have
- [ ] How does the scanner know `>=` is one token and not `>` then `=`? (→ chapter 4, "lookahead")
- [ ] How does the parser make `1 + 2 * 3` group as `1 + (2 * 3)`? (→ chapters 5–6, grammar + precedence)
- [ ] Records + `switch` expressions vs. visitor pattern for walking the AST in C#? (→ week 3)
