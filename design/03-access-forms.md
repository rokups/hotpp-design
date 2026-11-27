# Access forms

A type expression has one of four forms. Each form has one meaning for all types.

| Form | Meaning | Can be null | Storage | C++ equivalent |
| --- | --- | --- | --- | --- |
| `T` | Owner | No | Anywhere | `T` for a struct, counted pointer for a class |
| `T?` | Owner or nothing | Yes | Anywhere | `std::optional<T>` for a struct, counted pointer for a class |
| `ref T` | Borrow that you use as the value | No | Locals, parameters, return values | `T&` |
| `T*` | Pointer that does not own. For a struct, a borrow. For a class, the raw C++ form, which Cx code rarely needs | Yes | Locals, parameters, return values | `T*` |

## Readonly access

`readonly` is the one word for C++ `const`:

- The readonly borrow maps to `const T&`. Its word gives the direction of the data. On a parameter it is `in T`: the callee can only read. On a result or a local it is `out T`: the reader can only read. A `ref T` permits writes in each position. Cx has no `ref readonly`.
- `readonly T*` maps to `const T*`.
- A `readonly` method maps to a `const` member function.

## Member access

Member access has one operator: `.`. It applies to owners, `ref` borrows, pointers, namespaces, and static members. Cx has no `->` and no `::`.

- On a `ref` or a pointer, `.` accesses the member of the target.
- On a nullable form (`T?` or `T*`), `.` does an implicit null check. It throws `NullReferenceException` if the value is null. `?.` gives null and does not throw.
- `.` goes through one pointer level. For a `T**`, write `(*pp).m`.
- `*p` gives the target as a full value, for a copy or an assignment.
- On a C++ smart pointer, `.` looks in the pointer type first and then in the target type. `sp.reset()` is thus the member of the pointer.
- If the pointer type and the target type have a member with the same name, the compiler gives a warning. `(*sp).name` selects the member of the target.

## Pointer and class reference forms

Cx keeps two borrow forms because they are two concepts. A `ref` is an alias: it is never null and you cannot change its target. A pointer is a value: it can be null, and you can compare it and assign it. C++ makes the same division, and C# has syntax for the two.

In safe code, you can copy a pointer, compare it, and access members through it. Pointer arithmetic, pointer index, and pointer casts need `unsafe`.

For a class `T`, Cx code uses `T` and `T?` for each C++ form: a raw pointer, a reference, and a counted pointer. `T*` of a class is the raw C++ pointer type. Cx code needs it only in a template argument, to select an override, and in `unsafe` code. To store a reference, use `T`, `T?`, or `Weak<T>`.

