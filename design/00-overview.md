# Cx language design

Nov 26, 2026 · @Rokas

## Summary

Cx (working name) is C# syntax on the C++ object model. The compiler uses Clang. Thus each Cx type is a C++ type, and each C++ declaration is available without bindings.

The design has five rules:

1. Each type has one kind: `class` (counted reference) or `struct` (value). The type declaration sets the kind, as in C#.
2. A plain `T` is an owner where it is stored. A field of type `T` keeps its target alive, and you can store a `T` anywhere.
3. `ref T` and `T*` are borrows of a struct. They map to C++ `T&` and `T*`, and they cannot leave the scope that made them. A class has no borrow form: a reference to a class is `T` or `T?` for each C++ pointer form. In a function, a class reference from a raw C++ pointer holds no count, and each use checks that the object is alive.
4. A fault throws an exception. This includes null access, a bad index, a bad cast, and each C++ exception.
5. `unsafe` unlocks the remaining C++ operations, as in C#.

Code that uses only owners behaves as C# code. Borrows appear only where a C++ signature needs them.

