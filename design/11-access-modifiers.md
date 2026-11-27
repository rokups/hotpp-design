# Access modifiers

Cx has four access modifiers. Each one is one word and has one meaning. Three of them are the C++ access levels, and `internal` adds the module level of C#.

| Modifier | Code that can use the declaration | C++ form |
| --- | --- | --- |
| `public` | All code | `public` |
| `protected` | The type, and each type that derives from it | `protected` |
| `private` | The type only. A nested type is a part of the type | `private` |
| `internal` | All code in the same Cx module | `public`, but the declaration is not in the C++ header that the compiler writes, and the linker does not export it |

A Cx module is the set of source files that the compiler makes into one binary.

## Where each modifier is permitted

| Declaration | Permitted | Default without a modifier |
| --- | --- | --- |
| A type in a namespace | `public`, `internal` | `internal` |
| A member of a class or a struct: field, method, property, constructor, nested type | All four | `private` |
| A `get` or `set` of a property | A level that gives less access than the property | The level of the property |
| A member of an enum or of an interface | None | `public` |

## Rules

- You write the modifier on each declaration, as in C#. Cx has no `public:` labels.
- The defaults are those of C#. A member of a Cx `struct` is thus `private` by default, not `public` as in C++.
- An override has the access level of the function that it replaces. This includes a private C++ virtual function: Cx code can replace it but cannot call it.
- A base type is always a public base. Cx has no protected or private inheritance.
- Access is a compile-time rule. `unsafe` does not change it.

## C++ declarations

- A C++ member keeps its C++ access level. Cx code cannot use a private C++ member. A Cx class that derives from a C++ class can use the protected members.
- Clang does the access check for C++ members. Thus a C++ `friend` declaration has its C++ effect: a C++ class can give access to a Cx class by name.
- Cx has no `friend` declaration of its own. Use `internal` for access between the types of one module.
- If a C++ class has a protected or private base, Cx code cannot convert an object to that base.

## Not in Cx

Cx does not have the C# levels `protected internal`, `private protected`, and `file`.

```csharp
public class Follower : LogicComponent        // other modules and C++ can use it
{
    float speed = 4.0f;                       // private by default
    protected Weak<Node> target;              // derived types can use it
    internal int debugId;                     // only this module can use it

    public Follower(Context? context) : base(context) { }

    public float Speed { get; private set; }  // public get, private set

    public override void Update(float timeStep) { }   // same level as the C++ function
}

class Helper { }                              // internal by default
```

