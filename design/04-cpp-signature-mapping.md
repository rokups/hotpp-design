# C++ signature mapping

The importer follows one rule: a reference to a counted class shows as `T` or `T?`, for each C++ form. A pointer or a reference to a type without a count keeps its C++ form, and it is a borrow. A type without a count is a struct in Cx, also when C++ declares it with `class`. The table has three cases, because a type without a count can be a value that you copy or an object that you cannot copy.

## The rule

| Question | Counted class | Value without a count, for example `Vector3` | C++ class without a count that you cannot copy |
| --- | --- | --- | --- |
| Kind in Cx | class | struct | struct |
| How does a raw `T*` show? | `T?` | `T*`, a borrow | `T*`, a borrow |
| How does a `T&` show? | `T` | `ref T`, a borrow | `ref T`, a borrow |
| How does a `T` by value show? | `T`. The object goes into a new heap object for a result. A parameter of an override is allowed only in unsafe code | `T`, a copy | `T`, moved into a local or a field |
| How does a counted pointer show? | `T?` | Not applicable | Not applicable |
| How does a weak pointer show? | `Weak<T>` | Not applicable | Not applicable |
| What does Cx check at each use? | Null, and that the object is alive | Null only | Null only |
| How does Cx code keep it? | It stores the reference. A stored reference is an owner | It copies the value | It owns the object through `std.unique_ptr<T>`, `std.shared_ptr<T>`, or `Box<T>`, or it derives a Cx class |
| How does Cx code make one? | `new T(...)`, on the heap | `T x = new(...)`, inline | `T x = new(...)`, inline, or a C++ function that gives a smart pointer |
| Who is responsible for the lifetime of a pointer? | The compiler | The developer. The pointer must stay valid for the call | The developer. The pointer must stay valid for the call |

Cx code thus uses one form for a counted class. The C++ functions `Foo(Context*)` and `Foo(SharedPtr<Context>)` show as `Foo(Context? context)`, and `Foo(Context&)` shows as `Foo(Context context)`.

## What a class reference holds

The form is the same in all places. The internal form depends on the place of the reference and on the source of its value. This is an implementation detail, but it decides if the reference keeps the object alive.

| Reference | Internal form | Keeps the object alive | Check |
| --- | --- | --- | --- |
| A field, an array element, or a captured variable | Counted pointer | Yes | Null, at each use |
| A local with a value from an owner: `new`, a counted pointer, a field, or `Weak<T>.Target` | Counted pointer | Yes | Null, at each use |
| A local with a value from a raw C++ pointer or reference | Weak pointer in the function scope | No | Null and alive, at each use |
| A parameter | Raw pointer in the call, then a weak pointer in the function scope | No | Null and alive, at each use |
| A variable that code passes as `ref T?` | Counted pointer | Yes | Null, at each use |
| The result of a Cx function | Counted pointer | Yes | None |
| The result of an override, when the C++ function returns a raw pointer | Raw pointer | No | Alive, at the return |

In C++, a raw pointer to a counted object is a weak reference without a check. Cx plans for the worst case: it trusts the raw pointer only at the moment of receipt. At that moment, the compiler makes a weak pointer of the counted base. If the object goes away later, the reference reads as null, and a use throws `NullReferenceException`.

More statements complete the rule:

- **Static choice.** The compiler selects the internal form of each local at compile time, from all assignments to it. If a local gets values from an owner and from a raw pointer, it holds a count. No form information exists at run time.
- **One call form.** A parameter always arrives as a raw pointer, from Cx code and from C++ code. One compiled function thus serves the two callers, and the function treats each parameter as a value from a raw pointer.
- **Use.** During a member call through a reference that holds no count, the compiler holds a count. The object stays alive until the call ends. The compiler can hold this count for a longer time, but not for a shorter time.
- **Keep.** To keep an object alive, store the reference in a field or a container. The assignment takes a count. If the object is gone, a `T?` field gets null and a `T` field throws.
- **Raw result.** An override that returns a class reference through a raw C++ pointer cannot return the last owner of the object. If no other owner keeps the object alive after the return, the function throws `InvalidOperationException`. It does not return a pointer to a freed object.
- **Call to C++.** A `T` and a `T?` convert implicitly to a raw pointer parameter and to a counted pointer parameter.
- **Exact type.** The compiler emits the exact C++ signature for each call and each override. Two C++ overloads that are different only in the pointer form show the same in Cx. An override with `Context?` then replaces the counted overload, and an override with the raw form `Context*` replaces the raw overload.
- **Requirement.** The counted base must have weak references. If it has none, a reference from a raw pointer holds a count.

```csharp
// C++, Node is counted:      Node* Find();    Node& Root();    SharedPtr<Node> Create();    virtual void Visit(Node*);
// C++, Foo is not counted:   Foo*  TryGet();  Foo&  Config();                               virtual void Apply(Foo*);

Node? n = Find();                    // from a raw pointer: no count, a check at each use
n.SetEnabled(true);                  // throws if the node is null or gone
Node r = Root();                     // from a reference: not null at receipt, the same checks
Node made = Create();                // from a counted pointer: holds a count

Foo* p = TryGet();                   // borrow that can be null
ref Foo cfg = Config();              // borrow that can write
out Foo view = Config();             // borrow that cannot write
Foo copy = Config();                 // copy: now an owner

Weak<Node> parent;                   // field: explicit weak reference
Node? saved;                         // field: owner

public override void Visit(Node? node)
{
    parent = node;                   // does not keep the node alive
    saved = node;                    // takes a count: keeps the node alive
}

public override void Apply(Foo* foo)
{
    if (foo != null) foo.Reset();    // borrow: you cannot store it
}
```

## Internal form

Each Cx form has these internal C++ types.

| Cx form | `T` is a struct | `T` is a class |
| --- | --- | --- |
| `T` | `T`, stored inline | Counted pointer or weak pointer. It is not null at the assignment |
| `T?` | `std::optional<T>` | Counted pointer or weak pointer |
| `ref T` | `T&` | Reference to the variable |
| `T*` | `T*` | The raw C++ pointer. Only for template arguments, override selection, and `unsafe` code |
| `Weak<T>` | Not applicable | Weak pointer of the counted base |
| `Box<T>` | Counted heap object with the `T` inline | Not applicable |

A struct `T` is not a `std::shared_ptr<T>` internally. You cannot make a `shared_ptr` from a `T*` or `T&` that C++ gives you. C++ also needs the inline layout for `T` parameters and for `std::vector<T>`.

Two conditions stay that Cx cannot check. They are trust assumptions 5 and 6:

- The raw pointer is valid at the moment that C++ gives it to Cx.
- C++ does not delete a counted object while a count exists.

## From a borrow to an owner

A borrow of a struct ends with its scope. The type decides how you get an owner.

| `T` is | How you get an owner |
| --- | --- |
| A class | No step is necessary. Store the reference in a field, and it holds a count |
| A struct that is copyable | Copy the target into a `T` variable or field. Use `Box<T>` when many owners must share one value |
| A struct that is not copyable | Get an owner from C++ (`std.unique_ptr<T>` or `std.shared_ptr<T>`), or derive a Cx class from `T` |

## Result for each C++ type

This table applies the rule to each C++ form of a parameter, a result, or a field.

| C++ type | `T` is a struct | `T` is a class |
| --- | --- | --- |
| `T` | `T` | `T`. A result from C++ goes into a new heap object; a parameter from C++ is allowed only in unsafe code. An argument or a result to C++ is a copy of the object |
| `T&` | `ref T` | `T` |
| `const T&` | `in T` for a parameter, `out T` for a result | `T` |
| `T*` | `T*` | `T?` |
| `const T*` | `readonly T*` | `T?` |
| `T&&` | `T` (the argument moves) | Not available |
| `T*&` | `ref T*` | `ref T?` |
| `T**` | `T**` | The raw `T**`. Access needs `unsafe` |
| Counted pointer, for example `SharedPtr<T>` | Not applicable | `T?` |
| Weak pointer, for example `WeakPtr<T>` | Not applicable | `Weak<T>` |
| `std::shared_ptr<T>` | `std.shared_ptr<T>` | `T?` |
| `std::unique_ptr<T>` | `std.unique_ptr<T>` | `std.unique_ptr<T>` |
| `std::optional<T>` | `T?` | Not applicable |
| `const char*` | `readonly char*`, with the alias `string_ptr`. A parameter also accepts a string literal and a `std.string` | Not applicable |

Notes:

- In a template argument, `T*` is the raw C++ pointer. `vector<Node*>` holds raw pointers, and a read of an element gives a `Node?` without a count. `vector<SharedPtr<Node>>` is `vector<Node?>`.
- A class object by value crosses the C++ boundary between a heap object and a C++ value. C++ builds a result directly in a new heap object: one allocation, and no copy or move. A by-value parameter of a Cx override is allowed only in unsafe code. It stays in caller storage, and the program must take no count on it. Thus each class reference in safe Cx code points to a heap object that its count owns. Safe Cx code has no internal form for a class object in the storage of the caller, because a count operation on such an object deletes memory that `new` did not make. The case is rare: most counted classes cannot be copied.
- `ref T?` for a C++ `T*&` of a class uses a raw temporary. The compiler copies the value in before the call and out after the call.
- The importer drops `const` on a class reference. C# has no readonly object references. This is an open question.
- Cx has no string type of its own. `string` is an alias of `std.string`, and a project can point the alias to a different C++ string type. A string literal converts implicitly to each C++ string type that has a matching constructor, and to a `const char*` parameter. A `std.string` also converts implicitly to a `const char*` parameter, and the pointer is valid for the call. A `const char*` result follows the pointer rule and shows as `readonly char*`. The built-in alias `string_ptr` is the same type: `using string_ptr = readonly char*;`. Cx code converts the pointer explicitly, for example `string s = new(p);`.

A C++ signature does not show ownership, array length, or where an object is stored. The [trust assumptions](09-cpp-interop.md#Trust%20assumptions) in C++ interop supply these facts.

