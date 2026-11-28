# C++ interop

Cx code uses C++ declarations directly. Clang does the name lookup, the overload selection, and the template instantiation.

[C++ signature mapping](04-cpp-signature-mapping.md) describes how imported C++ types appear in Cx.

## Headers and names

- `using "Urho3D/Scene/Node.h";` imports a header. Clang compiles each header one time.
- An import is not a text include. The order of imports has no effect.
- A macro with a constant value becomes a constant. Cx does not import other macros.
- `::` becomes `.`. `using Urho3D;` opens a namespace.

## Templates

- A C++ template uses the generic syntax: `std.vector<int>`, `node.GetComponent<StaticModel>()`.
- A constant expression can be a template argument: `std.array<float, 16>`.
- Cx generics are templates. There is one concept, not two. A `where` clause becomes a C++ constraint.

## Operators and functions

- A C++ operator maps to the same C# operator where one exists. `operator[]` is an indexer. `operator()` is a call. An imported `operator->` participates in `.` lookup as described in [member access](03-access-forms.md#Arrow%20forwarding); Cx has no `->` expression.
- C++ conversion operators and converting constructors map to C# implicit and explicit conversions.
- A lambda converts to `std.function<...>` and to a template parameter. A lambda without captures also converts to a function pointer.

## Inheritance

A Cx class can derive from a C++ class and replace its virtual functions. [Inheritance](10-inheritance.md) gives the rules.

## Trust assumptions

The compiler cannot check C++ code. It assumes these six statements for each imported function:

| The compiler assumes | If C++ breaks the assumption | A note gives |
| --- | --- | --- |
| 1. A returned borrow stays valid while its source object stays alive and unchanged | Cx reads freed memory | A call that needs `unsafe` |
| 2. The function does not keep a borrowed argument after it returns | C++ reads freed memory | A call that needs `unsafe`, or an owner parameter |
| 3. A pointer points to one object, not to an array | Cx cannot access the other elements | Nothing. Cx code makes a `Span<T>` explicitly in `unsafe` code |
| 4. A raw pointer does not move ownership | A result that the caller must delete leaks. An argument that the function deletes can cause a crash | `std.unique_ptr<T>` for that result or parameter, with the delete function of the library |
| 5. A class object is on the heap, and only its count deletes it | The last release deletes an object that `new` did not make | A call that needs `unsafe` |
| 6. A pointer or reference to a class object is valid at the moment that C++ gives it to Cx | Cx makes a weak reference from a freed object | A call or a field access that needs unsafe |

Each assumption has the same remedy: a note records the break, and the importer changes the signature or requires `unsafe`.

The importer finds one break without a note. If C++ stores a class object by value in a field or a global, access to it needs `unsafe`. Safe Cx code always makes a class object on the heap, so it cannot break assumption 5.

## Notes file

Each C++ library has one notes file. The headers stay unchanged. A notes file sets:

- the counted base types and their retain, release, and weak reference functions
- null annotations for pointers, and a library default for them
- functions that keep an argument
- results and parameters that move ownership, and their delete function
- results that point to a class object that is not on the heap
- null-test or always-safe contracts for custom pointer and proxy `operator->` and smart-pointer `operator*` overloads
- checked index functions for containers, results that are stable borrows, and C++ enums that are flag enums

The compiler also reads Clang attributes in headers, for example `_Nonnull` and `[[clang::lifetimebound]]`. Cx declarations use the [Cx names for C++ attributes](15-attributes.md#C%2B%2B%20attributes), such as `Clang.LifetimeBound`.

