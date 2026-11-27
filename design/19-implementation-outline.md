# Implementation outline

The compiler is a new front end on the Clang libraries. It has five stages:

1. The Cx parser reads the C# grammar and makes a syntax tree.
2. Semantic analysis calls Clang for C++ name lookup, overload selection, and template instantiation.
3. The Cx checks run: type kinds, null state, definite assignment, and the four borrow rules.
4. Code generation uses the Clang code generator. Thus Cx has the C++ binary interface, name encoding, virtual tables, and exceptions.
5. The output is object files, or code for the LLVM just-in-time engine when a script must reload.

The compiler can also write a C++ header for each Cx module. C++ code then uses Cx classes directly.

The runtime library is small: `Object`, `Weak<T>`, `Box<T>`, arrays, `Span<T>`, the exception types, and `Attribute`, `Type`, and `Types` for user attributes.

