# Programming Language: Getting Started

Part of [[Build From Scratch - Overview]]. Main note: [[Programming Language - Intro]]

*(Starting next week)
## Week 1: Set up and get oriented
- [ ] Install the .NET SDK and make a console app: `dotnet new console -n MyLang`
- [ ] Read *Crafting Interpreters*, chapters 1–3 (intro, "A Map of the Territory", the Lox language). Don't write code yet; just learn the pipeline: **source → tokens → AST → run**
- [ ] 3 quick decisions:
  - [ ] Dynamic typing 
  - [ ] C-like braces syntax 
  - [ ] v1 scope: numbers, strings, bools, variables, `if`/`while`, functions
- [ ] Pick a working name

## Week 2: Lexer (chapter 4)
- [ ] Learn what a token is (type, text, line number)
- [ ] Build a REPL that reads a line and prints its tokens
- [ ] Handle numbers, strings, identifiers, keywords, comments
- [ ] ✅ Done when `let x = 42;` prints a list of tokens

## Week 3: Grammar + parser (chapters 5–6)
- [ ] Read about BNF: how to write the rules for expressions
- [ ] Write the AST as C# `record`s
- [ ] Write a recursive descent parser for expressions
- [ ] (Optional) Read matklad's *Simple but Powerful Pratt Parsing*
- [ ] ✅ Done when `1 + 2 * 3` prints a tree that shows the right precedence

## Week 4: Evaluator (chapter 7)
- [ ] Walk the AST with a C# `switch` expression and compute the result
- [ ] Add runtime errors with line numbers
- [ ] ✅ Done when you have a working calculator 

## How to work
- Translate the book's Java into C# yourself. Don't copy and paste; the translating is where I learn.
- Every step ends with something that runs.
- Start a `tests/` folder early: `.mylang` scripts plus their expected output.
- Write short notes in the devlog.

## Devlog
- 