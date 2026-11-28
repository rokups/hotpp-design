# Type kinds

A type is a `class` or a `struct`. No third kind exists.

| Kind | A variable holds | A copy | The lifetime ends |
| --- | --- | --- | --- |
| `class` | A counted reference to a heap object | Shares the object | When the last reference goes away |
| `struct` | The value itself, inline | Copies the value | When its owner ends (scope, object, or container) |

Cx declarations use the `class` and `struct` keywords of C#. A Cx class without a base derives from `Object`. `Object` holds an intrusive reference count.

## C++ type kinds

The importer gives a kind to each C++ type:

- A C++ type is a class if it derives from a registered counted base. You register a base one time, with its retain and release functions and its smart pointer templates. A codebase can register many bases. Example: `Urho3D::RefCounted`.
- A type that derives from `std::enable_shared_from_this` is also a class.
- All other C++ types are structs. The C++ keyword does not decide the kind: a C++ `class` without a count is a struct in Cx. Examples: `Vector3`, `std::string`, `std::vector<T>`, `std::unique_ptr<T>`.

The reason for this rule: a counted object can make a strong reference from a raw pointer. Thus Cx can keep alive each class object that C++ gives to it. A type without a count cannot do this, so it stays a value.

One test thus decides the kind for each C++ ownership scheme: can Cx find the count from a raw pointer to the object? A codebase can mix all schemes.

| C++ ownership scheme | Count from a raw pointer | Kind of `T` | Owner form in Cx | A raw `T*` from C++ is |
| --- | --- | --- | --- | --- |
| Intrusive smart pointer, standard or custom | Yes | class | `T`, `T?` | A `T?` with an alive check |
| `std::shared_ptr<T>` with `enable_shared_from_this` | Yes | class | `T`, `T?` | A `T?` with an alive check |
| `std::shared_ptr<T>` without it | No | struct | `std.shared_ptr<T>` | A borrow |
| `std::unique_ptr<T>` | No | struct | `std.unique_ptr<T>` | A borrow |
| Array smart pointer | No | The kind of the element | The pointer type | A borrow |
| No smart pointer | No | struct | `T` | A borrow |

## Smart pointer owners

An owner that keeps its C++ type is a struct value. A copy of it shares the target, as in C++. You access the members of the target with `.`, and this access does a null check at run time. The [member access rules](03-access-forms.md#Arrow%20forwarding) look for a member on the pointer type first.

An array smart pointer owns many elements. If the pointer type holds a length, a note names it, and index access has a check. If it holds no length, index access needs `unsafe`.

## Creating and sharing values

More rules:

- `new T(...)` makes a heap object for a class and a value for a struct, as in C#. There is no `delete`.
- A struct can be non-copyable. Then an assignment is a compile error, and you must move the value.
- `Box<T>` is a library class that holds one struct value. Use it when a struct must have shared ownership.

