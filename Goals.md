# Main project goal

The focus of qore-llvm is to provide native code generation for the Qore programming language. This is achieved using [LLVM](http://llvm.org/) as the backend for the Qore compiler/interpreter.

## Additional goals:
- provide better diagnostics (error/warning messages)
- use classic compiler design with separate (and reusable) scanner/parser/code generator/preprocessor
- improved memory management (per-Program thresholds, warning threshold, error threshold)
- debugging support
- provide API/ABI for using Qore with other languages (eg. Java)
- reflection API
- metaprogramming support
