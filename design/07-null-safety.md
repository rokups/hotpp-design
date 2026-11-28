# Null safety

`T` never holds null. Only `T?` and `T*` can hold null. A use of a null value never causes a crash. It throws an exception. These checks cannot prevent invalid accesses inside imported C++ code.

- A use of a null `T?` or `T*` throws `NullReferenceException`. The null check is implicit, and no syntax can skip it.
- A `T?` converts implicitly to `T`. The conversion does the check. Thus the exception occurs at the assignment or at the call, before a use.
- The compiler removes a check only when it can prove that the value is not null: after a null test, and for each `T`.
- `?.` and `??` select a result for null. They do not throw.
- Cx has no `!` operator. In C#, `!` only stops a warning, and Cx has no such warning.
- Member access through a C++ `operator->` chain checks each receiver with its contracted null-test facility before calling an operator that needs the check, then checks the final raw pointer. An empty smart pointer thus throws before an asserting `operator->` runs. A member of the wrapper itself does not need the target check. The [member access rules](03-access-forms.md#Arrow%20forwarding) give the lookup order and contract requirements.
- A constructor must assign each field of a non-null class type that has no initializer.
- A C++ function that returns `T*` gives a nullable result. A header can mark the result as not null with the Clang `_Nonnull` or `returns_nonnull` annotations. The notes file can do the same, for one function or for a full library.

In a function, a class reference that came from a raw C++ pointer also has an alive check at each use. An object that is gone reads as null. This applies to `T` and to `T?`.

