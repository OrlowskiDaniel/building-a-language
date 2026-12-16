# building-a-language: Gorol

Designing a small programming language and writing the program that runs it, as a learning project. The language is called **Gorol** (scripts use `.gorol`).

```sh
dotnet run --project src/Gorol
```

- **Phase 1:** a tree-walking interpreter in C#
- **Phase 2:** a bytecode virtual machine in C (or compiling to .NET IL)

Main guide: [Crafting Interpreters](https://craftinginterpreters.com) by Robert Nystrom.

## Layout

| Folder | Contents |
|---|---|
| `src/` | Interpreter source code |
| `tests/` | Tests (golden files: scripts plus their expected output) |
| `docs/` | Research notes, design decisions and devlog |

## Roadmap

1. REPL + lexer
2. Expression parser + evaluator (calculator)
3. Statements and variables
4. Control flow (`if`, `while`, `for`)
5. Functions and recursion
6. Closures and a resolver pass
7. Classes / structs (optional)
8. Standard library
9. Phase 2: bytecode VM in C, or IL compiler in C#
10. Garbage collector (if VM in C)
