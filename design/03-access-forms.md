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

### Arrow forwarding

For an imported C++ type that keeps its type in Cx, `.` supports an overloaded `operator->`. This applies to any such type, not only registered smart pointers.

1. Look up the name on the wrapper type first, including its inherited members. If the name is found, use that lookup. Access checks and overload selection happen on those members; an inaccessible member or a call with no matching overload is an error, not a reason to try the target. Thus `sp.reset()` calls the smart pointer's member, even when it is empty.
2. If the name is not found on the wrapper, follow the C++ `operator->` chain until it gives a raw pointer. Look up the name on that pointer's target, not on intermediate proxies. An invalid or inaccessible chain, or a missing target member, is an error. The final raw pointer goes through one pointer level.
3. Evaluate the receiver and each selected `operator->` once. Keep intermediate temporaries alive through the member access or call. Check the final raw pointer for null before accessing the target; a null pointer throws `NullReferenceException`. The check does not use the wrapper's `operator bool`. The operators run before that check and must themselves be safe to call.

If the wrapper and target have a member with the same name, the wrapper wins and the compiler warns when it can resolve the target. If `operator*` exposes the desired target, `(*sp).name` selects that target's member. `operator->` need not have an `operator*`, or the two operators can expose different targets; in those cases a hidden target member can be inaccessible through this syntax.

```csharp
// sp has reset and operator*; its target has Draw.
sp.reset();       // wrapper member, even if sp is empty
sp.Draw();        // target member, with a null check
(*sp).Draw();     // member of the target returned by operator*
```

A borrow from the target follows the [borrow rules](06-memory-model.md#Borrow%20rules). In particular, it cannot outlive an intermediate temporary on which its validity depends.

## Pointer and class reference forms

Cx keeps two borrow forms because they are two concepts. A `ref` is an alias: it is never null and you cannot change its target. A pointer is a value: it can be null, and you can compare it and assign it. C++ makes the same division, and C# has syntax for the two.

In safe code, you can copy a pointer, compare it, and access members through it. Pointer arithmetic, pointer index, and pointer casts need `unsafe`.

For a class `T`, Cx code uses `T` and `T?` for each C++ form: a raw pointer, a reference, and a counted pointer. `T*` of a class is the raw C++ pointer type. Cx code needs it only in a template argument, to select an override, and in `unsafe` code. To store a reference, use `T`, `T?`, or `Weak<T>`.

